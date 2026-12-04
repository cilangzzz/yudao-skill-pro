# AI Agent 平台模块 (ai1)

> 本仓库当前的 AI 能力平台模块：基于 Spring AI 实现的「Agent 编排 + AI 创作」一体化平台（artifactId `yudao-module-ai1-springai`）。**背景**：旧 `yudao-module-ai` 模块已从代码库移除（其旧文档 `docs/modules/ai/` 已随之删除），其能力（对话、绘画、音乐、写作、思维导图、知识库、工作流等）整体并入 ai1 并大幅重构——不再按平台枚举硬编码多家 SDK，而是以「模型供应商 + 模型」两层配置 + Spring AI 统一接入（OpenAI 兼容协议 / Anthropic / Ollama / DashScope 等多协议），并在原 ai 模块功能之外新增 Agent 市场、长期记忆、多供应商路由、用量分析、短剧创作、语音（ASR/OCR/TTS）、PPT、数字人视频等域。

## 模块概述

- **模块路径**: `yudao-module-ai1-springai`（单模块布局；当前在 `yudao-server/pom.xml` 中处于注释未启用状态）
- **业务定位**: 分为两大部分——① **Agent 平台**：智能体配置（模型 + 系统指令 + 技能/MCP/知识库/联网/记忆开关）、会话与 SSE 流式生成（Redis Stream 异步架构、断线续传、停止生成）、知识库 RAG（文档解析 → 分段 → 向量化 + Elasticsearch 全文索引 → 召回测试）、MCP 工具、SKILL 技能、工作流（TinyFlow）、用量分析与请求日志；② **AI 创作**：图片、音乐、视频、PPT、思维导图、写作翻译、语音识别/合成、OCR、短剧制作等生成能力。
- **代码基线**: 模块代码为 Spring Boot 3.x 风格（`jakarta.validation` / `jakarta.servlet`，192 个文件全部 jakarta 命名空间），Spring AI 版本为 `cn.iocoder.spring-ai:spring-ai-bom` `2.1.0-jdk8-preview-20261119`（芋道重定位构件，BOM 在 `yudao-dependencies/pom.xml` 统一管理）；本仓库 JDK8 分支根 pom 为 Spring Boot 2.7.18，两套栈不兼容，这也是模块在 yudao-server 保持注释未启用的原因之一（见 [pitfalls.md](pitfalls.md) 1.1）。

## 技术栈（版本从 pom.xml 核实）

| 组件 | 版本 / 构件 | 用途 |
|------|------------|------|
| Spring AI | `cn.iocoder.spring-ai:spring-ai-bom` 2.1.0-jdk8-preview-20261119（yudao-dependencies 统一管理） | ChatModel / EmbeddingModel / ImageModel / TranscriptionModel / RerankModel / VectorStore / ToolCallback |
| Spring AI Alibaba | 1.1.2.2-jdk8-20261119 | 通义千问 DashScope |
| 向量存储 | spring-ai-starter-vector-store-{milvus / qdrant / redis} | 知识库分段向量（运行时按供应商快照构建） |
| Elasticsearch | spring-ai tika reader 之外独立接入（`yudao.ai1.knowledge.elasticsearch`） | 知识库全文/混合检索，索引 `{index-prefix}_chunk` |
| MCP | spring-ai-starter-mcp-server-webmvc + spring-ai-starter-mcp-client（不能引 webflux 变体，见模块 pom 注释） | MCP 服务端与客户端 |
| TinyFlow | dev.tinyflow:tinyflow-java-core 1.2.6 | AI 工作流执行引擎 |
| 厂商 SDK | volcengine-java-sdk-ark-runtime 2.0.34（豆包 Seedream）、tencentcloud-sdk-java 3.1.1373（OCR/TTS）、dashscope-sdk-java 2.23.6（OCR/万相视频）、okhttp-jvm 5.5.1 | 多模态生成直连 |
| 文档解析 | spring-ai-tika-document-reader + PDFBox 2.0.37（Tika 2.9 兼容限制）、POI（经 excel starter）、Docling（可选独立服务） | 知识库文档解析与 PPT 导出 |
| 其它 | MyBatis-Plus、Redisson（RStream/RTopic/RBucket，StringCodec）、Quartz JobHandler（@TenantJob）、FFmpeg/FFprobe（短剧合成与动作参考校验，外部命令） | 基础设施 |

## 核心功能点

| 功能域 | 说明 | 关键实体 |
|-------|------|---------|
| Agent 编排 | 「我的」Agent 创建/编辑/删除 + 资源编排（技能/MCP/知识库三组开关与绑定校验、联网、记忆开关）+ AI 草稿生成 + Agent 市场（公开 + 启用）+ 控制台管理；创建即可用（status=ENABLE） | `AiAgentDO` |
| 长期记忆 | 「用户 × Agent」一条 Markdown 记忆，由 AiMemoryArchiveJob 按水位线增量归档；我的三接口（get-my/update-my/clear-my）+ 管理端 CRUD | `AiAgentMemoryDO` |
| 会话与消息 | 会话生命周期（置顶/换模型/删除）+ 消息 parts 分块存储 + SSE 流式生成（落库占位 → Redis Stream 任务队列 → worker 生成 → 结果流回放），断线续传、跨节点停止生成、worker 扩容 | `AiSessionDO`、`AiSessionMessageDO` |
| 模型与供应商 | 供应商（一把 apiKey 多模型共用，支持 `${ENV}` 占位符、连通测试、远程模型拉取导入）+ 模型（9 种类型、思考档位、输入模态）+ AI 工具登记表；运行时客户端由 `AiModelFactory` 按平台程序化构建并缓存 | `AiModelProviderDO`、`AiModelDO`、`AiToolDO` |
| 知识库 RAG | 知识库 → 文档导入（预览判重 + Redis 锁 + 异步处理链路：解析/分段/向量化/全文索引/图片 OCR）→ 分段管理 → 召回测试（向量/全文/混合 + RRF 融合 + 重排降级）；知识库市场 | `AiKnowledgeDO`、`AiKnowledgeDocumentDO`、`AiKnowledgeChunkDO`、`AiKnowledgeDocumentImageDO` |
| MCP 工具 | 远程 Streamable HTTP / 本地 stdio 配置、连通测试、允许工具清单、`${MCP_*}` 占位符白名单；会话时桥接为 Spring AI ToolCallback，工具多时自动转 Tool Search 代理 | `AiMcpDO` |
| SKILL 技能 | Claude Agent Skills 风格能力包（管理信息 + 文件树，SKILL.md 入口），ZIP 导入、AI 生成 SKILL.md；会话时以 read_skill 工具 + 系统提示清单方式提供 | `AiSkillDO`、`AiSkillFileDO` |
| 工作流 | TinyFlow 图编排（graph JSON），试运行执行（旧 LLM 节点不支持） | `AiWorkflowDO` |
| 用量分析与请求日志 | 用量汇总/趋势/多维明细/「我的」概览（聚合请求日志与会话消息表）；请求日志一行对应一次生成尝试，经 `AiRequestLogAdvisor` 异步采集（bizType 1聊天/2写作/3思维导图/4Agent草稿/5长期记忆） | `AiRequestLogDO`（ai1_usage 无独立表） |
| 多模态生成 | 图片（通用 ImageModel + 字节 Seedream + Midjourney 全套回调）、音乐（Suno 灵感/自定义/续写/拼接/上传）、视频（字节/可灵/MiniMax/阿里/Google Veo + 数字人 + 动作模仿）、PPT（分镜 JSON + 整页文生图 + 断点续跑 + 导出）、思维导图与写作翻译（SSE 流式，写作 7 场景） | `AiImageDO`、`AiMusicDO`、`AiVideoDO`、`AiPptDO`、`AiMindMapDO`、`AiWriteDO` |
| 语音（ASR/OCR/TTS） | 语音识别（同步，成功失败都落库）、OCR 文字识别（多平台 OcrModel、文件头嗅探 MIME）、语音合成（异步 + 腾讯云长文本任务轮询）；三层「提交快照 + 终态条件更新」 | `AiAsrDO`、`AiOcrDO`、`AiSpeechDO` |
| 短剧创作 | 故事 → 剧本版本 → 资产（角色/形象/场景/道具/音频/动作参考）→ 分镜逐场拆分 → 关键帧/镜头视频（requestId 幂等提交）→ FFmpeg 成片合成；画布与 3D 导演工程（JSON + 修订号乐观锁）；生成任务管理端 | `AiDramaProjectDO` 等 12 张表 |

## API 接口索引

共 **32 个 Controller、296 个端点**。按域分节如下，端点明细（路径/方法/权限标识/参数/错误码）见对应 api-*.md：

| 业务域 | Controller（前缀） | 端点数 | 详情文档 |
|-------|-------------------|-------|---------|
| Agent 编排 | AiAgentController（/ai1/agent）、AiAgentMemoryController（/ai1/agent/memory） | 20 | [api-agent.md](api-agent.md) |
| 会话与消息 | AiSessionController（/ai1/session）、AiSessionMessageController（/ai1/session/message） | 13 | [api-session.md](api-session.md) |
| 知识库 | AiKnowledgeController（/ai1/knowledge）、AiKnowledgeDocumentController（/ai1/knowledge/document）、AiKnowledgeChunkController（/ai1/knowledge/chunk）、AiKnowledgeDocumentImageController（/ai1/knowledge/document-image） | 33 | [api-knowledge.md](api-knowledge.md) |
| 模型接入 | AiModelProviderController（/ai1/model-provider）、AiModelController（/ai1/model）、AiToolController（/ai1/tool） | 22 | [api-model.md](api-model.md) |
| 用量分析 | AiUsageController（/ai1/usage）、AiRequestLogController（/ai1/request-log） | 7 | [api-usage.md](api-usage.md) |
| 多模态生成 | AiImageController（/ai1/image）、AiMusicController（/ai1/music）、AiVideoController（/ai1/video）、AiPptController（/ai1/ppt）、AiMindMapController（/ai1/mind-map）、AiWriteController（/ai1/write） | 62 | [api-multimodal.md](api-multimodal.md) |
| 语音 | AiAsrController（/ai1/asr）、AiOcrController（/ai1/ocr）、AiSpeechController（/ai1/speech） | 22 | [api-speech.md](api-speech.md) |
| 短剧创作 | AiDramaProjectController（/ai1/drama/project）、AiDramaScriptController（/ai1/drama/script）、AiDramaAssetController（/ai1/drama/asset）、AiDramaStoryboardController（/ai1/drama/storyboard）、AiDramaCanvasController（/ai1/drama/canvas）、AiDramaTaskController（/ai1/drama/task） | 81 | [api-drama.md](api-drama.md) |
| MCP 工具 | AiMcpController（/ai1/mcp） | 11 | [api-mcp.md](api-mcp.md) |
| SKILL 技能 | AiSkillController（/ai1/skill）、AiSkillFileController（/ai1/skill/file） | 19 | [api-skill.md](api-skill.md) |
| 工作流 | AiWorkflowController（/ai1/workflow） | 6 | [api-workflow.md](api-workflow.md) |

> 权限模型总述：管理端 CRUD/分页接口带 `ai1:{域}:{query|create|update|delete|...}` 权限标识（`@PreAuthorize`）；「我的」类接口（*-my、发送消息、创作提交等）大多只做登录校验，靠 Service 层归属校验（`validateXxxMy`）防越权，且对「不存在」与「非本人」抛同一错误码防探测。市场/公开状态维护接口仅管理员。

## 数据模型概览

共 **37 张业务表**（`dal/dataobject` 下 10 个包），按域分组；完整字段见 [data-model.md](data-model.md)：

| 分组 | 表 | 继承基类 |
|------|----|---------|
| Agent | ai1_agent、ai1_agent_memory | TenantBaseDO |
| 会话 | ai1_session、ai1_session_message | TenantBaseDO |
| 知识库 | ai1_knowledge、ai1_knowledge_chunk | TenantBaseDO |
| 知识库 | ai1_knowledge_document、ai1_knowledge_document_image | BaseDO（无租户列，租户隔离靠链路校验） |
| 模型 | ai1_model_provider、ai1_model、ai1_tool | BaseDO（平台级配置） |
| 观测 | ai1_request_log | BaseDO |
| MCP / SKILL | ai1_mcp、ai1_skill、ai1_skill_file | TenantBaseDO |
| 工作流 | ai1_workflow | BaseDO |
| 多模态创作 | ai1_image、ai1_music、ai1_video、ai1_ppt、ai1_mind_map、ai1_write | BaseDO |
| 语音 | ai1_speech、ai1_asr、ai1_ocr | BaseDO |
| 短剧 | ai1_drama_project、ai1_drama_script、ai1_drama_character、ai1_drama_character_appearance、ai1_drama_location、ai1_drama_visual_asset、ai1_drama_audio、ai1_drama_motion_reference、ai1_drama_storyboard、ai1_drama_video_submission、ai1_drama_canvas、ai1_drama_director | BaseDO |

> 分段向量不落 MySQL：由 `AiModelFactory#getOrCreateVectorStore` 按供应商快照构建 Milvus / Qdrant / Redis VectorStore；全文索引为 Elasticsearch 单索引 `{index-prefix}_chunk`（默认 `yudao_ai1_knowledge_chunk`），全部知识库共用、按 tenant_id + knowledge_id 过滤隔离。Redis 键（任务流 `ai1:session:tasks`、结果流 `ai1:session:result:{messageId}`、停止意图/广播、执行锁、知识库导入锁）见 data-model.md「其他持久化结构」。所有 DO 均标注 `@KeySequence`（Oracle/PG 等序列主键），MySQL 不受影响。

## 设计模式

| 模式 | 应用位置 | 用途 |
|-----|---------|------|
| 多供应商路由 + 客户端缓存 | `AiModelFactoryImpl`（getOrCreateChatModel/EmbeddingModel/ImageModel/OcrModel/RerankModel/Speech/Transcription/VectorStore…） | 按 `AiPlatformEnum` switch 构建各平台 Spring AI 客户端；Guava 缓存 key 含 apiKey/url/headers 指纹，配置变化自然重建；会话级 ChatModel 单独缓存 |
| ToolProvider SPI + Tool Search 降级 | `tool/` 包 `AiToolProvider`（getToolCallbacks + getSystemPrompt）：knowledge/mcp/skill/websearch/function 五类 | 会话生成时统一装配工具回调与系统提示；MCP 工具超阈值（默认 10）转 `mcp_tool_search + mcp_tool_call` 两个代理工具 |
| Redis Stream 异步生成 | `AiSessionStreamRuntime`（投递/worker/结果流/SSE 转发一体） | XADD 任务流（maxLen 5000）→ 消费组 worker → 结果流按助手消息编号回放 → SSE 转发；停止意图 SET + PUBLISH 跨节点广播 |
| 请求日志埋点（Advisor） | `AiRequestLogAdvisor` + `AiRequestLogServiceImpl`（@Async + REQUIRES_NEW，落库前脱敏） | 一次生成尝试一行：流式 chunk 回调中 synchronized 按 requestId 加锁合并用量 |
| 通用生成状态机 | 多模态/语音/短剧各域 | PENDING→IN_PROGRESS→SAVING→SUCCESS/FAIL；所有终态更新走「仍为生成中」条件更新（updateByIdAndStatus 等），迟到回调/超时 Job 互不覆盖；Quartz 超时兜底 Job 按域配置 |
| 外部提交防重与结果治理 | 短剧镜头视频（requestId + parametersHash 幂等）、多模态「先插记录再提交」 | 提交结果未知不自动重试（防重复扣费），由用户 resolve/confirm-fail 人工接管 |
| 条件回写（状态 + 任务编号） | 短剧成片/镜头视频/出图回写 | 以「状态 + taskId」条件更新防旧结果覆盖新一轮 |
| 乐观锁 | PPT attempt 轮次、短剧画布/导演工程修订号（+唯一键兜底 DuplicateKeyException） | 前端并发修改返回「已修改请刷新」 |

详见 [code-patterns.md](code-patterns.md)（含各模式的扩展指南）。

## 依赖关系

- **上游**（本模块依赖）
  - 业务模块: `yudao-module-system`（用户/权限/租户）、`yudao-module-infra`（文件服务预签名、配置）
  - framework starter: biz-tenant（@TenantJob、TenantUtils）、security、mybatis、redis（Redisson）、protection（@RateLimiter）、job（Quartz）、excel（POI）
  - 三方 AI: spring-ai-bom 2.1.0-jdk8-preview（Chat/Embedding/Image/VectorStore/MCP）、spring-ai-alibaba、Milvus/Qdrant/Redis vector-store、TinyFlow 1.2.6、火山方舟/腾讯云/DashScope SDK、Tika/PDFBox
- **下游**（依赖本模块）
  - 仅 `yudao-server` 聚合引用（`yudao-server/pom.xml` 第 107 行附近处于注释未启用状态；无其他业务模块依赖 ai1）。启用前需确认运行分支与 Spring Boot/Jakarta 栈匹配（见 pitfalls.md 1.1）。

## 对外暴露的 API

本模块未提供 `api` 包与跨模块 Api 接口，仅通过 `yudao-server` 以 HTTP 方式对外提供服务（当前注释未启用）。

## 详细文档

- [api-agent.md](api-agent.md) - Agent 编排与长期记忆（资源编排绑定校验、市场、AI 草稿、记忆归档水位线）
- [api-session.md](api-session.md) - 会话与消息（SSE 流式、断线续传、停止生成、parts 分块）
- [api-knowledge.md](api-knowledge.md) - 知识库 RAG（导入、异步处理链路、分段、召回测试、文档图片）
- [api-model.md](api-model.md) - 模型域（供应商、模型、AI 工具、连通测试、远程导入）
- [api-usage.md](api-usage.md) - 用量分析与请求日志
- [api-multimodal.md](api-multimodal.md) - 多模态生成（图片/音乐/视频/PPT/思维导图/写作）
- [api-speech.md](api-speech.md) - 语音创作（ASR / OCR / TTS）
- [api-drama.md](api-drama.md) - 短剧创作（剧本/资产/分镜/成片/画布/任务）
- [api-mcp.md](api-mcp.md) - MCP 工具接入（连接配置、连通测试、工具快照、市场、控制台查询）
- [api-skill.md](api-skill.md) - SKILL 技能（管理 + 文件树、ZIP 导入、AI 草稿、read_skill 工具）
- [api-workflow.md](api-workflow.md) - 工作流（TinyFlow 图编排 CRUD 与试运行）
- [data-model.md](data-model.md) - 数据模型详情（37 张表、Redis 键、向量库与全文索引）
- [pitfalls.md](pitfalls.md) - 注意事项与已知坑点
- [code-patterns.md](code-patterns.md) - 代码模式与扩展指南（新增平台/工具/创作域步骤、关键文件索引）

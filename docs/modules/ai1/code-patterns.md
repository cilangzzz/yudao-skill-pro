# AI1 代码模式与扩展指南 (ai1)

> 本文档描述 `yudao-module-ai1-springai` 模块的分层结构、核心架构模式与扩展指南，内容全部来自 ai1 模块源码（基线 cf6826e781 / upstream v2026.11）。

## 模块分层结构

```text
cn.iocoder.yudao.module.ai1
├── controller
│   ├── admin            # HTTP 接口层：agent / creation(asr/drama/image/mindmap/music/ocr/ppt/speech/video/write) /
│   │                    # knowledge / mcp / model / requestlog / session / skill / usage / workflow
│   └── app              # 预留（仅 package-info）
├── service              # 业务层：校验、落库、生成编排发起
│   ├── agent(+memory) / session(runtime) / knowledge(index|search) / model / mcp / skill / workflow / usage / requestlog
│   └── creation/*       # 创作 11 个子域
├── dal
│   ├── dataobject       # 37 个 DO（10 个包）
│   ├── mysql            # Mapper（条件更新方法集中在各 Mapper，如 updateByIdAndStatus）
│   └── redis            # RedisKeyConstants（会话流/停止/执行锁/导入锁）
├── framework/ai         # AI 基础设施：YudaoAiProperties 配置、AiModelFactory 多平台客户端工厂、
│   └── core/*           # model（23 平台）/ asr / ocr / rerank / speech / video / webserch / reasoning
├── tool                 # 会话工具装配：AiToolProvider SPI + 各提供方（knowledge/mcp/skill/websearch/function）+ AiToolCallbackRecorder
├── job                  # Quartz 定时任务：memory（归档）+ creation（image/music/ppt/speech/video/drama 同步与超时）
├── enums                # 错误码（ErrorCodeConstants，1_040_000 ~ 1_040_024 段）与业务枚举
└── util                 # AiCommonUtils（apiKey 脱敏/比对）等
```

| 层 | 职责 | 边界约定 |
|----|------|---------|
| controller | VO 校验、`@PreAuthorize`、关联名称回填（getXxxMap + MapUtils） | 「我的」端点无 @PreAuthorize，归属校验下沉 Service |
| service | 业务校验、事务、生成编排 | 直接经 AiModelFactory/AiModelService 取客户端；流式生成委托 AiSessionStreamRuntime |
| framework/ai | 平台客户端构建与缓存 | 只依赖 Spring AI 抽象 + 各平台 starter/SDK，不含业务 |
| tool | 模型可调用的工具装配 | 每个 Provider 调用时按会话用户复核资源可用性（下架/停用/无权跳过），不依赖保存时校验 |
| job | 超时兜底与结果同步 | 全部 @TenantJob 按租户执行 |

## 模式一：多供应商模型路由（AiModelFactory）

**位置**: `framework/ai/core/model/AiModelFactoryImpl`（接口 `AiModelFactory`）。

- 平台枚举 `AiPlatformEnum` 23 个平台 ↔ `YudaoAiProperties`（`yudao.ai1.{platform}`）配置一一对应；模型类型 9 种（对话/图片/语音/视频/向量/重排序/音乐/OCR/ASR）。
- `getOrCreateChatModel / EmbeddingModel / ImageModel / OcrModel / RerankModel / TextToSpeechModel / TranscriptionModel / VectorStore / MidjourneyApi / ArkService / SunoApi / TencentTtsApi` 按 platform switch 构建对应 Spring AI 客户端或厂商 SDK 客户端。
- **缓存 key 含配置指纹**：`buildClientCacheKey(类型, platform, apiKey, url, headers 指纹, model...)`，Guava 缓存（如 sessionChatModelCache）。配置变化自然 miss 重建，无需显式 evict 传播。
- **扩展新平台步骤**: ① `AiPlatformEnum` 增加枚举（对齐 yudao.ai1 配置段与字典 ai1_platform）；② `AiModelFactoryImpl` 的对应能力 switch 分支增加平台实现（优先复用 OpenAI 兼容客户端，特殊协议引入厂商 SDK 时在模块 pom 声明并注意依赖冲突排除，参考 dashscope-sdk 的 jsonschema-generator 排除注释）；③ 需要自定义 Header 的平台加入 `HEADERS_CHAT_PLATFORMS` / `HEADERS_EMBEDDING_PLATFORMS` 白名单；④ application.yaml 增加 `yudao.ai1.{platform}` 配置段。

## 模式二：会话工具装配 SPI（AiToolProvider）

**位置**: `tool/` 包。

- 接口契约：`getToolCallbacks(context)` 返回本次回复可用工具（不可用返回空列表**不抛异常**，单个提供方失败跳过）；`getSystemPrompt(context, callbacks)` 返回追加到系统指令末尾的说明（如可用技能清单）。
- 现有提供方：knowledge（knowledge_search）、mcp（MCP 工具桥接为 FunctionToolCallback + Tool Search 代理：工具数超 `yudao.ai1.mcp.tool-search-threshold` 时只暴露 mcp_tool_search / mcp_tool_call）、skill（read_skill + 技能清单提示）、websearch（web_search/web_fetch）、function（内置 Bean 工具：directory_list / user_profile_query；weather_query 示例工具已随 v2026.12 精简删除）。
- **调用链**: `AiSessionStreamRuntime` worker 装配 → 每个 ToolCallback 经 `AiToolCallbackRecorder` 包装，把调用过程登记为消息的 tool 分块（开始执行时缓冲已冻结则不再调用原工具；每条回复调用上限 `tool.max-calls-per-reply` 默认 20；展示副本截断 32000 字符）。
- **扩展新工具**: 登记表型工具在 ai1_tool 登记且 name 能被解析为容器 ToolCallback Bean（1_040_010_001）；能力型工具新建 `tool/{域}/XxxToolProvider implements AiToolProvider` 并注册 @Component，Agent 绑定开关在 AiAgentDO 增加对应 enabled + ids 字段并在 AiAgentServiceImpl 编排校验中补齐「开启须至少绑定一个且资源可用」规则。

## 模式三：会话流异步生成（AiSessionStreamRuntime 一体架构）

**位置**: `service/session/runtime/AiSessionStreamRuntime`（投递入口、worker、结果流、SSE 转发一体承担）。

```text
请求侧：校验 + 落库占位（touchSession 行锁串行化并发；首条消息自动命名 ≤50 字符）
  → XADD ai1:session:tasks（maxLen 5000，消费组 ai1-session-workers）
worker：TenantUtils.execute 还原租户 → checkTaskLock（按 worker 线程编号）
  → 会话模型优先于 Agent 默认模型 → 历史上下文（Token 预算 24000，最早整轮丢弃）
  → AiToolProvider 装配工具 + AiRequestLogAdvisor 埋点 → 流式生成
  → 回填消息 parts + Token 用量 → 写结果流 ai1:session:result:{messageId}（先回填后 done）→ XACK
SSE：XREAD 转发（事件 delta/part/refs/usage，AiSessionStreamEventEnum）
  → 断线按 lastEventId 重放；停止意图 SET + PUBLISH（RTopic 回调 + 1s 定时兜底）
容错：worker 宕机 60s reclaimTasks 认领不重跑；孤儿生成 failStaleMessage 收尾；任务丢失回填 FAILED
```

**扩展约定**: 新增 SSE 事件同步扩展 `AiSessionStreamEventEnum` 并保持 data 为 JSON 字符串；给生成链路加旁路能力（记忆归档、用量统计）复用 advisor / 生成完成回调，不要在 worker 主流程插入阻塞调用；Redis Stream 一律 Redisson RStream + StringCodec（见 pitfalls 2.1）。

## 模式四：请求日志埋点（Advisor + 异步落库）

**位置**: `service/requestlog/AiRequestLogAdvisor` + `AiRequestLogServiceImpl`。

- 一次业务生成尝试一行（bizType：1 聊天 / 2 写作 / 3 思维导图 / 4 Agent 草稿 / 5 长期记忆；status：20 成功 / 30 失败 / 40 取消），requestId 为本地 UUID 并回写到助手消息（或思维导图/写作记录）。
- 采集在流式 chunk 回调中进行，与取消/收尾并发按 `synchronized(createReqDTO)` 单请求加锁合并用量；落库 `@Async + REQUIRES_NEW`，不阻塞响应；落库前 errorMessage / responseMetadata / 请求头统一经 AiSanitizerUtils 脱敏（apiKey/Authorization/MCP headers 不明文落库）。
- **扩展新 bizType**: enums 增加 bizType 值 → 生成入口创建 requestLog 并把 advisor 挂到 ChatClient 调用 → 完成回调中 TenantUtils.execute 补租户落库 → 用量聚合（AiUsageServiceImpl 的 bizType 过滤）按需纳入。

## 模式五：生成任务通用状态机（创作域骨架）

**位置**: 多模态六域 + 语音三域 + 短剧，模式完全一致。

```text
提交：本地校验（模型平台/密钥一致、参数白名单）→ 插入「生成中」记录（platform/model 快照）
  → 提交服务商（不包事务；视频域先构建校验再插记录）→ 失败保留记录置 FAIL 供前端看原因
推进：回调 / Job 轮询同步（AiMidjourneySyncJob、AiMusicSyncJob、AiVideoSyncJob、AiSpeechSyncJob、AiDramaSyncJob）
  → 转存文件服务 → 终态条件更新 updateByIdAndStatus（仍为生成中才写）
兜底：超时 Job（AiImageTimeoutJob / AiMusicSyncJob / AiVideoSyncJob / AiPptTimeoutJob / AiDramaSyncJob）
  → 无进展超时置 FAIL；迟到回调不覆盖终态
```

**扩展新创作域步骤**: ① DO（userId + platform/model 快照 + status 状态机 + publicStatus + taskId）与 Mapper（含 updateByIdAndStatus 条件更新）；② Service 提交（先插记录再远程调用，无事务）+ 轮询/回调同步（终态条件更新）；③ 超时兜底 Job（Quartz JobHandler + @TenantJob，超时时长按域配置）；④ 个人端 my 系列接口（无 @PreAuthorize，归属校验）+ 管理端 page/public-status/delete（ai1:{域}:* 权限）；⑤ 错误码新段号 + 市场公开约束；⑥ 与请求日志埋点、脱敏工具对齐。

## 模式六：外部提交防重与结果治理

- **幂等提交**：短剧镜头视频用 requestId + parametersHash（AiDramaStoryboardServiceImpl#submitStoryboardVideo）：同号同参直接返回、同号异参抛 1_040_018_035；结果未知（超时/5xx）不自动重试，保持待处理由用户 resolve / confirm-fail 人工接管。
- **条件回写**：成片/镜头视频/出图最终结果按「状态 + 任务编号」条件更新（updateByIdAndComposeStatusAndTaskId 等），被标记失败或重新提交后旧结果不覆盖新一轮。
- **快照字段**：提交时把 platform/model/modelId/providerId 快照进记录，异步续查只认快照的 providerId（语音域：密钥删除/平台变更置失败，仅停用仍可查）。
- **回退链**：短剧候选图 selectedIndex + previousImageUrls 撤销、镜头视频提交记录 previousVideo 快照回退、PPT slides.images 历史版本切换。

## 模式七：短剧域编排

**位置**: `service/creation/drama/`（6 Controller / 12 表）。

- **流水线状态推进**: 故事想法 →（create-stream 流式创建）→ 剧本版本（多版本共存，最新为当前）→ 资产（角色/形象/场景/道具/音频/动作参考）→ 逐场并行拆分分镜（场次标题正则切分 + 最多 3 场并发 + 时长预算）→ 关键帧（sourceHash 判可用，一次最多 40 个）→ 镜头视频（幂等提交 + Job 同步）→ FFmpeg 成片合成（镜头快照 + maxStoryboardId 判过期 composeStale）。
- **剧本一致性**: 剧本修改后项目置 SCRIPT_CHANGED，validateScriptNotChanged 拒绝下游生成（1_040_018_027）。
- **JSON 文档 + 修订号乐观锁**: 画布 / 3D 导演工程整体存储，revision 比对失败抛冲突；首次保存并发由唯一键 DuplicateKeyException 转冲突异常。结构校验在保存侧（2MB/500 节点/1500 连线、24fps/2~60s/80 对象），节点执行由前端调用各业务接口，画布不提交任务。
- **流式生成**: chatTasks 按项目串行（内存 Map，单机有效）、cache 支持断线续传 stream-resume、前端断开后台完成。
- **Service 互调**: 循环依赖用 @Lazy 字段注入；异步/事务方法经 getSelf() 代理调用。

## 框架能力（v2026.11 同步）

ai1 实际使用的新增框架能力，写新代码时应优先复用：

### 事务提交后动作：JdbcUtils.executeAfterCommit

知识库全文索引的写入/删除依赖 MySQL 数据已提交（ES 索引可见性以库为准），统一用框架 `cn.iocoder.yudao.framework.mybatis.core.util.JdbcUtils#executeAfterCommit`（`AiKnowledgeKeywordIndexer`）：

```java
JdbcUtils.executeAfterCommit(() -> doIndexChunks(knowledge, chunkIds));
```

- 有事务时注册 afterCommit 回调，无事务时立即执行，替代手写 `TransactionSynchronizationManager.registerSynchronization` 判断。
- afterCommit 里抛出的异常会被 Spring 静默吞掉（只打日志），内部需自捕获并记录失败原因（索引重建由心跳超时 Job 兜底）。

### 宽容 JSON 解析：JsonUtils.parseTreeQuietly

解析大模型 / 第三方返回的非严格 JSON 片段（并行搜索子代理结果、AJ 数据集样例行）时用 `JsonUtils.parseTreeQuietly(text)`：空字符串或解析失败返回 `null`，不抛异常、不打印原文（原文可能含敏感内容）。失败分支由业务自行降级（如跳过该节点、按纯文本处理）。

### SSE 流式接口的异常响应

框架 web starter 新增 `GlobalExceptionContentTypeResolver`：`Accept: text/event-stream` 且不接受任何 JSON 类型的请求抛异常时，预处理器在 `GlobalExceptionHandler` 之前预设 `application/json`，保证返回 `CommonResult` 错误 JSON，而不是内容协商失败转发 `/error` 被 Spring Security 误判 401。会话流（`AiSessionMessageController` 的 SSE 端点）抛业务异常时直接依赖该机制，不要在 Controller 内自行 try/catch 拼错误帧覆盖响应头。

### Mapper 查询与类型绑定

- `BaseMapperX#selectFirstOne(LambdaQueryWrapper)` 新增重载，与 `selectOne` 的区别是不抛 TooManyResults、按排序取第一条；模型配置、会话消息等「取最新一条」场景已使用。
- `BaseMapperX.JDBC_TYPE_DOUBLE` 常量：Wrapper 显式 `set(column, null, "jdbcType=DOUBLE")` 清空浮点字段（如模型温度参数），避免 PostgreSQL 等强类型库 setNull 类型不匹配，用法同 `JDBC_TYPE_INTEGER`。

## 关键文件索引


| 文件 | 说明 |
|------|------|
| framework/ai/config/YudaoAiProperties.java | `yudao.ai1.*` 全量配置（23 平台 chat、midjourney、web-search、mcp、memory.max-length、session.stream/history/tool、knowledge.docling/elasticsearch/image） |
| framework/ai/core/model/AiModelFactoryImpl.java | 多平台客户端工厂（缓存指纹、平台 switch） |
| service/session/runtime/AiSessionStreamRuntime.java | 会话流式生成一体运行时（投递/worker/结果流/SSE/停止/续传） |
| service/session/runtime/AiSessionMessagePartBuffer.java | parts 分块缓冲（同类型追加、引用去重替换、32000 字符上限） |
| tool/AiToolProvider.java + tool/* | 工具装配 SPI 与五类提供方 |
| tool/AiToolCallbackRecorder.java | 工具调用 → tool 分块记录器 |
| service/requestlog/AiRequestLogAdvisor.java | 请求日志采集 Advisor（Token 用量、脱敏、异步落库） |
| service/knowledge/index/AiKnowledgeIndexService*.java | 文档处理链路（解析/分段/图片/向量化/全文索引/心跳超时） |
| service/knowledge/search/AiKnowledgeSearchServiceImpl.java | 三模式召回（混合并行 + RRF/加权和 + 重排降级） |
| dal/redis/RedisKeyConstants.java | Redis 键定义 |
| enums/ErrorCodeConstants.java | 1_040_000 ~ 1_040_024 错误码段 |
| job/creation/*、job/memory/AiMemoryArchiveJob | 各域同步/超时 Job 与记忆归档（@TenantJob） |
| yudao-server/src/main/resources/application.yaml（yudao.ai1 段） | 部署级配置示例 |

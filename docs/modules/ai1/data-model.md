# 数据模型详情

> ai1 模块（yudao-module-ai1-springai）的数据模型：37 张业务表 + Redis 键 + 向量库 / 全文索引 / 外部存储。基线为 upstream v2026.11 合并后的源码（cf6826e781）。

## 1. 实体继承体系

37 个 DO 位于 `cn.iocoder.yudao.module.ai1.dal.dataobject` 下 10 个包（agent / creation / knowledge / mcp / memory / model / requestlog / session / skill / workflow），分两类基类——**平台级配置与创作记录继承 BaseDO，租户内用户数据继承 TenantBaseDO**：

```text
BaseDO（creator/createTime/updater/updateTime/deleted）
│
├── TenantBaseDO（+ tenantId，9 张表：租户内隔离数据）
│   ├── AiAgentDO               （ai1_agent）
│   ├── AiAgentMemoryDO         （ai1_agent_memory）
│   ├── AiSessionDO             （ai1_session）
│   ├── AiSessionMessageDO      （ai1_session_message）
│   ├── AiKnowledgeDO           （ai1_knowledge）
│   ├── AiKnowledgeChunkDO      （ai1_knowledge_chunk）
│   ├── AiMcpDO                 （ai1_mcp）
│   ├── AiSkillDO               （ai1_skill）
│   └── AiSkillFileDO           （ai1_skill_file）
│
├── 模型接入（平台级配置）
│   ├── AiModelProviderDO       （ai1_model_provider）
│   ├── AiModelDO               （ai1_model）
│   └── AiToolDO                （ai1_tool）
├── 观测
│   └── AiRequestLogDO          （ai1_request_log）
├── 工作流
│   └── AiWorkflowDO            （ai1_workflow）
├── 知识库文档（经 AiKnowledgeDO 链路隔离租户，见 pitfalls 4.1）
│   ├── AiKnowledgeDocumentDO   （ai1_knowledge_document）
│   └── AiKnowledgeDocumentImageDO（ai1_knowledge_document_image）
│
└── AI 创作（creation 包 17 张表，用户级数据、platform/model/provider 提交快照）
    ├── 图片/音乐/视频/PPT：AiImageDO（ai1_image）、AiMusicDO（ai1_music）、
    │                        AiVideoDO（ai1_video）、AiPptDO（ai1_ppt）
    ├── 流式生成：AiMindMapDO（ai1_mind_map）、AiWriteDO（ai1_write）
    ├── 语音：AiSpeechDO（ai1_speech）、AiAsrDO（ai1_asr）、AiOcrDO（ai1_ocr）
    └── 短剧 12 张：AiDramaProjectDO / ScriptDO / CharacterDO / CharacterAppearanceDO /
        LocationDO / VisualAssetDO / AudioDO / MotionReferenceDO / StoryboardDO /
        VideoSubmissionDO / CanvasDO / DirectorDO（均 ai1_drama_*）
```

通用规则：

- 所有 37 个 DO 均标注 `@KeySequence`（如 `ai1_agent_seq`），供 Oracle / PostgreSQL / Kingbase / DB2 / H2 序列主键使用，MySQL 不受影响。
- 19 个 DO 标注 `@TableName(autoResultMap = true)`（含 JacksonTypeHandler 的 JSON 字段：headers/options/parts/document 等）；其余 JSON 结构以内嵌静态类 + TypeHandler 描述。
- `sql/` 目录没有 ai1 模块的生产建表语句（`sql/mysql/ruoyi-vue-pro.sql` 仅含 `ai1_platform`、`ai1_image_status` 等字典数据），下文列名由 DO 源码按 MyBatis-Plus 驼峰转下划线映射反推。
- BaseDO 审计字段由 MetaObjectHandler 自动填充；`deleted` 逻辑删除。原生 SQL（如用量统计 Mapper）须手写 `deleted = 0` 过滤，租户条件靠 `TenantLineInnerInterceptor` 对 @Select 的自动改写。

## 2. Agent 域

### 2.1 AiAgentDO (ai1_agent, TenantBaseDO, autoResultMap)

Agent 编排配置：模型 + 系统指令 + 技能/MCP/知识库绑定与开关 + 联网/记忆开关 + 市场（归属/公开）。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号（主键） |
| code | String | code | 内置 Agent 标识（如 default），同租户唯一；只由初始化 SQL 写入，普通 Agent 为空 |
| name / description / avatar | String | name / description / avatar | 名称 / 描述 / 头像 |
| category | Integer | category | 分类（字典 ai_agent_category，0 通用） |
| sort | Integer | sort | 排序 |
| userId | Long | user_id | 所属用户；创建时取登录用户，管理员上架不改变归属 |
| publicStatus | Boolean | public_status | 是否公开到市场（公开且启用才出现在 market-page） |
| status | Integer | status | 状态（CommonStatusEnum）；创建即 ENABLE |
| systemPrompt | String | system_prompt | 系统指令（为空用默认指令，{agentName} 占位符替换） |
| providerId / modelId | Long | provider_id / model_id | 默认供应商 / 默认对话模型（模型必须属于该供应商） |
| temperature / maxTokens | Double / Integer | temperature / max_tokens | 温度 / 单条回复最大 Token，为空用模型配置 |
| welcomeMessage | String | welcome_message | 欢迎语，为空不显示 |
| presetQuestions | List\<String\> | preset_questions | 预设问题（JacksonTypeHandler），最多 5 条 |
| skillEnabled / skillIds | Boolean / List\<Long\> | skill_enabled / skill_ids | 技能开关与绑定（LongListTypeHandler 逗号分隔）；关闭保留绑定 |
| mcpEnabled / mcpIds | Boolean / List\<Long\> | mcp_enabled / mcp_ids | MCP 开关与绑定 |
| knowledgeBaseEnabled / knowledgeBaseIds | Boolean / List\<Long\> | knowledge_base_enabled / knowledge_base_ids | 知识库开关与绑定 |
| webSearchEnabled | Boolean | web_search_enabled | 联网搜索开关 |
| memoryEnabled | Boolean | memory_enabled | 长期记忆开关（影响记忆读写与归档） |

### 2.2 AiAgentMemoryDO (ai1_agent_memory, TenantBaseDO)

「用户 × Agent」一条长期记忆。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| agentId / userId | Long | agent_id / user_id | Agent 编号 / 用户编号 |
| content | String | content | 记忆正文，Markdown 按维度分节；上限 `yudao.ai1.memory.max-length`（默认 2000） |
| lastMessageId | Long | last_message_id | 已归档的最后一条消息编号（增量归档水位线，只增不减） |

## 3. 会话域

### 3.1 AiSessionDO (ai1_session, TenantBaseDO)

登录用户与 Agent 的一次会话。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| agentId / userId | Long | agent_id / user_id | Agent / 用户编号 |
| title | String | title | 标题（默认「新会话」，首条提问自动替换，上限 50 字符截断） |
| modelId | Long | model_id | 会话模型：为空用 Agent 默认；有值时按该模型关联供应商路由（可跨供应商）。置空回退必须用 LambdaUpdateWrapper 显式 SET（updateModelId） |
| pinned / pinnedTime | Boolean / LocalDateTime | pinned / pinned_time | 置顶标记 / 置顶时间（取消置顶需显式清空） |

### 3.2 AiSessionMessageDO (ai1_session_message, TenantBaseDO, autoResultMap)

会话消息，**parts 分块存储**（不再有独立 content/reasoning 列）。助手消息编号同时作为 Redis 结果流标识（`ai1:session:result:{id}`）用于断线续传。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号（助手消息 = 结果流标识） |
| sessionId | Long | session_id | 会话编号 |
| role | String | role | 角色（user / assistant） |
| status | Integer | status | 生成状态（0 生成中 / 1 完成 / 2 失败 / 3 已停止） |
| parts | List\<Part\> | parts | 内容分块 JSON：id（p1/p2…不复用）、type（text/reasoning/tool）、text、toolCall（工具名/入参/展示结果，已脱敏、32000 字符上限，不能用于回放模型工具历史） |
| attachmentUrls | List\<String\> | attachment_urls | 附件地址数组（仅用户消息，图片等） |
| chunkIds | List\<Long\> | chunk_ids | knowledge_search 引用的知识库分块编号 |
| webSearchPages | List\<WebPage\> | web_search_pages | 联网搜索来源网页（web_search / web_fetch 登记） |
| modelId / model | Long / String | model_id / model | 实际使用的模型编号 / 标识快照（会话模型优先于 Agent 默认） |
| requestId | String | request_id | 与 ai1_request_log.request_id 一一对应 |
| inputTokens / outputTokens / totalTokens | Long | input_tokens / output_tokens / total_tokens | Token 用量（total 仅输入输出都已知时记录） |

## 4. 模型域

### 4.1 AiModelProviderDO (ai1_model_provider, BaseDO, autoResultMap)

模型供应商：一把 API 密钥 + 平台 + 地址 + 自定义 Header，多模型共用。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| name / avatar | String | name / avatar | 名称 / 头像 |
| apiKey | String | api_key | API 密钥，支持 `${ENV}` 占位符；接口脱敏返回（前3后4），更新时空值或脱敏值视为不修改 |
| platform | String | platform | 平台（AiPlatformEnum）；变更级联同步其下所有模型 |
| url | String | url | API 地址（OpenAI 兼容端点等；拉取远程模型必填） |
| headers | Map\<String, String\> | headers | 自定义请求 Header（JacksonTypeHandler）；value 支持 {session} 占位符；仅部分平台支持 |
| status | Integer | status | 状态（CommonStatusEnum） |
| remark | String | remark | 备注 |

### 4.2 AiModelDO (ai1_model, BaseDO, autoResultMap)

供应商下的具体模型；默认模型 = 开启且 sort 第一。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| providerId | Long | provider_id | 所属供应商（不可修改） |
| name / description / iconUrl | String | name / description / icon_url | 名称 / 简介 / 图标 |
| model | String | model | 模型标识（如 deepseek-chat） |
| platform | String | platform | 平台（必须与供应商一致，保存时校验） |
| type | Integer | type | 模型类型（AiModelTypeEnum：1 对话 / 2 图片 / 3 语音 / 4 视频 / 5 向量 / 6 重排序 / 7 音乐 / 8 文字识别 / 9 语音识别；不可修改） |
| sort / status | Integer | sort / status | 排序 / 状态 |
| temperature / maxTokens | Double / Integer | temperature / max_tokens | 默认生成参数（OCR 模型归一为 null，经 updateForSave 同条 UPDATE 置空） |
| inputModalities | List\<String\> | input_modalities | 输入模态（StringListTypeHandler，如 text/image） |
| reasoningConfig | ReasoningConfig | reasoning_config | 思考档位配置（JacksonTypeHandler）：levels（档位数组、唯一）+ defaultLevel（必须在数组中）+ options |

### 4.3 AiToolDO (ai1_tool, BaseDO)

AI 工具登记表：name 必须能解析为容器内 ToolCallback Bean（如 directory_list、weather_query、user_profile_query）。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| name | String | name | 工具名（对应 ToolCallback Bean 名） |
| description | String | description | 描述 |
| status | Integer | status | 状态 |

### 4.4 AiRequestLogDO (ai1_request_log, BaseDO, autoResultMap)

请求日志：一行对应一次业务生成尝试；写入经 AiRequestLogAdvisor 采集、@Async + REQUIRES_NEW 异步落库、落库前统一脱敏。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| requestId | String | request_id | 本地 UUID；与助手消息 request_id 对应 |
| userId | Long | user_id | 用户编号 |
| bizType | Integer | biz_type | 业务类型（1 聊天 / 2 写作 / 3 思维导图 / 4 Agent 草稿 / 5 长期记忆） |
| bizId / agentId / sessionId | Long | biz_id / agent_id / session_id | 业务编号 / Agent / 会话 |
| platform / modelId / model | String / Long / String | platform / model_id / model | 平台与模型快照 |
| status | Integer | status | 状态（20 成功 / 30 失败 / 40 取消） |
| errorMessage | String | error_message | 失败信息（脱敏后入库） |
| beginTime / endTime / duration | LocalDateTime / Long | begin_time / end_time / duration | 开始 / 结束 / 耗时（毫秒） |
| inputTokens / outputTokens / totalTokens | Long | input_tokens / output_tokens / total_tokens | Token 用量 |
| cacheReadInputTokens | Long | cache_read_input_tokens | 缓存读取 Token（仅每一轮用量完整且为输入子集时落库，否则 null 不按 0 处理；RespVO 不暴露该字段） |
| responseMetadata | Map\<String, Object\> | response_metadata | 响应元数据快照（JacksonTypeHandler，脱敏后入库） |

## 5. 知识库域

### 5.1 AiKnowledgeDO (ai1_knowledge, TenantBaseDO, autoResultMap)

知识库主表：归属与公开、检索配置、解析配置、去重配置；三组 JSON 配置均 JacksonTypeHandler。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| name / description / avatar | String | name / description / avatar | 名称 / 描述 / 头像 |
| status | Integer | status | 状态 |
| userId / publicStatus | Long / Boolean | user_id / public_status | 归属用户 / 是否公开到市场 |
| retrievalMode | String | retrieval_mode | 检索模式（vector 向量 / keyword 全文 / hybrid 混合） |
| embeddingModelId | Long | embedding_model_id | 向量模型（决定向量库集合写入维度） |
| rerankModelId / rerankModel | Long / String | rerank_model_id / rerank_model | 重排模型编号 + 标识快照 |
| searchConfig | SearchConfig | search_config | 检索配置 JSON（topK、similarityThreshold、neighborChunkCount、recallCandidateCount、fusionStrategy、rrfK、denseWeight、rerankCandidateCount 等平铺字段随配置版本演进） |
| searchIndexStatus | Integer | search_index_status | 全文索引状态（BUILDING 状态机，异步重建） |
| parseConfig | ParseConfig | parse_config | 解析配置 JSON（engine、ocrEnabled、tableStructureEnabled、imageExtractEnabled、imageOcrEnabled 等） |
| ocrModelId | Long | ocr_model_id | OCR 模型（开启图片文字识别时必填） |
| dedupConfig | DedupConfig | dedup_config | 上传去重配置 JSON |

### 5.2 AiKnowledgeDocumentDO (ai1_knowledge_document, **BaseDO 无租户列**, autoResultMap)

文档表：租户隔离完全依赖经 AiKnowledgeDO 的链路校验（见 pitfalls 4.1）。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| knowledgeId | Long | knowledge_id | 所属知识库 |
| name | String | name | 文档名 |
| url | String | url | 文件地址（上传场景，文件服务） |
| content / contentLength | String / Integer | content / content_length | 解析后正文 / 长度 |
| tokens / retrievalCount | Integer | tokens / retrieval_count | Token 数 / 被召回次数 |
| replaceDocumentId | Long | replace_document_id | 覆盖导入时待替换的旧文档（删除失败保留以便重试） |
| processStatus | Integer | process_status | 处理状态（PENDING→PARSING→PROCESSING→COMPLETED/FAILED；带心跳超时判定） |
| processErrorMessage / processDuration | String / Long | process_error_message / process_duration | 失败原因 / 处理耗时 |
| processMetadata | ProcessMetadata | process_metadata | 处理元数据快照（JacksonTypeHandler） |
| chunkCount | Integer | chunk_count | 分段数量 |
| chunkStrategy / chunkMaxTokens / chunkOverlapTokens / delimiter / chunkRegex / chunkModelId | Integer 等 | chunk_strategy 等 6 列 | 分段规则平铺字段（自动/分隔符/正则/智能；智能分段调对话模型计费） |
| fileType / fileSize | String / Long | file_type / file_size | 文件类型 / 大小 |
| source | Integer | source | 来源（粘贴 / 上传） |
| contentHash | String | content_hash | SHA-256，导入判重 |
| pageCount / elementCount / tableCount / imageCount | Integer | page_count 等 | 解析统计 |
| mdContent | String | md_content | Markdown 化内容 |
| parseSnapshot / engineMetadata | Map\<String, Object\> | parse_snapshot / engine_metadata | 解析快照与引擎元数据（JacksonTypeHandler） |
| splitter | String | splitter | 实际使用的分段器 |

### 5.3 AiKnowledgeChunkDO (ai1_knowledge_chunk, TenantBaseDO)

分段表：向量按 vectorId 关联向量库，不存向量本体。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| knowledgeId / documentId | Long | knowledge_id / document_id | 知识库 / 文档 |
| content / contentLength | String / Integer | content / content_length | 分段正文 / 长度 |
| vectorId | String | vector_id | 向量库编号（**空串表示无向量**；启用分段才写向量） |
| tokens / retrievalCount | Integer | tokens / retrieval_count | Token 数 / 被召回次数 |
| status | Integer | status | 启用状态（停用删向量） |
| sort / paragraphIndex | Integer | sort / paragraph_index | 排序 / 段落序号 |
| contentHash | String | content_hash | 内容哈希 |
| source | Integer | source | 来源（10 正文 / 20 图片派生） |

### 5.4 AiKnowledgeDocumentImageDO (ai1_knowledge_document_image, BaseDO)

文档图片：解析时上传文件服务（max-count/maxBytes 裁剪、外链归档、MIME 复判）。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| knowledgeId / documentId | Long | knowledge_id / document_id | 知识库 / 文档 |
| sort / pageNo | Integer | sort / page_no | 顺序 / 页码 |
| caption | String | caption | 图注 |
| figureNo / figureTitle / sectionTitle | String | figure_no 等 | 图编号 / 图标题 / 所属章节标题 |
| chunkId | Long | chunk_id | 关联的图片派生分段（source=20） |
| ocrText | String | ocr_text | OCR 文本（空串=已识别过无文字，null=未识别可重试） |
| url | String | url | 文件服务稳定地址 |

## 6. MCP / SKILL / 工作流域

### 6.1 AiMcpDO (ai1_mcp, TenantBaseDO, autoResultMap)

MCP 服务连接配置（远程 http / 本地 stdio）；个人归属 + 市场公开。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| name | String | name | 名称 |
| transport | String | transport | 传输方式（http 远程 Streamable HTTP / stdio 本地进程，stdio 默认关闭需管理员开启） |
| url / headers | String / Map | url / headers | 服务地址 / 请求头（headers 支持 `${MCP_*}` 占位符白名单） |
| config | String | config | 完整 MCP 配置 JSON（本地必填 command；占位符仅允许 MCP_ 前缀变量） |
| status | Integer | status | 状态 |
| description | String | description | 描述 |
| requestTimeoutMs | Long | request_timeout_ms | 单次请求超时（不超过 yudao.ai1.mcp.max-request-timeout-ms 默认 600000） |
| userId / publicStatus | Long / Boolean | user_id / public_status | 归属用户 / 是否公开（公开需启用且勾选允许工具） |
| allowedTools | List\<String\> | allowed_tools | 允许暴露给模型的工具清单（须来自最近一次测试连接发现结果） |
| snapshotTools | List\<Tool\> | snapshot_tools | 最近测试连接发现的工具快照（name/description） |

### 6.2 AiSkillDO (ai1_skill, TenantBaseDO)

SKILL 技能管理信息；内容文件树在 ai1_skill_file。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| name | String | name | 名称 |
| description | String | description | 描述 |
| version | String | version | 版本 |
| status | Integer | status | 状态 |
| userId / publicStatus | Long / Boolean | user_id / public_status | 归属用户 / 是否公开 |

### 6.3 AiSkillFileDO (ai1_skill_file, TenantBaseDO)

SKILL 内容文件树（parentId 目录树；约定根级 SKILL.md 为入口）。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| skillId | Long | skill_id | 所属技能 |
| parentId | Long | parent_id | 父目录编号（根 0） |
| name | String | name | 名称（SKILL.md 为固定入口） |
| type | Integer | type | 类型（目录 / 文件） |
| fileType | String | file_type | 文件类型 |
| content | String | content | 文件内容 |
| fileSize | Integer | file_size | 文件大小 |
| locked | Boolean | locked | 固定节点不可删改移 |
| sort | Integer | sort | 排序 |

### 6.4 AiWorkflowDO (ai1_workflow, BaseDO, autoResultMap)

TinyFlow 工作流编排。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| name / code | String | name / code | 名称 / 标识（同租户唯一，重复抛 WORKFLOW_CODE_EXISTS） |
| graph | String | graph | 流程图 JSON（TinyFlow 编排；旧 LLM 节点不支持试运行） |
| remark | String | remark | 备注 |
| status | Integer | status | 状态 |

## 7. 多模态创作域（creation 包）

通用特征：userId 归属 + platform/model/modelId/providerId 提交时快照 + status 状态机（终态条件更新）+ publicStatus 市场。

### 7.1 AiImageDO (ai1_image, BaseDO, autoResultMap)

AI 绘画记录：通用 Spring AI ImageModel / 火山 Seedream / Midjourney 三链路。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| userId | Long | user_id | 用户编号 |
| prompt / negativePrompt | String | prompt / negative_prompt | 正 / 负向提示词 |
| inputImages | List\<InputImage\> | input_images | 参考图（图生图） |
| platform / modelId / model / providerId | — | — | 平台与模型快照 |
| mode | Integer | mode | 生成模式 |
| width / height | Integer | width / height | 宽高（通用模型必填；Seedream 未知记 0 成功后回写；Midjourney 按比例估算） |
| status / progress | Integer | status / progress | 状态（10 进行中 / 20 已完成 / 30 已失败）/ 进度 |
| finishTime / errorMessage / picUrl | — | — | 完成时间 / 失败原因 / 结果图 |
| publicStatus | Boolean | public_status | 是否公开（仅已完成可公开；仅管理员维护） |
| options | Options | options | 通用参数 JSON（role/url/quality/aspectRatio/seed/steps/cfgScale/sampler/stylePreset/clipGuidancePreset/version） |
| midjourneyOptions | MidjourneyOptions | midjourney_options | Midjourney 参数 JSON（aspectRatio/quality/stylize/chaos/seed/tile + buttons 回调快照 + finalPrompt） |
| seedreamOptions | SeedreamOptions | seedream_options | Seedream 参数与用量 JSON |
| taskId | String | task_id | 服务商任务编号（Midjourney 回调匹配键） |
| parentId | Long | parent_id | Midjourney 子任务来源（U/V/换脸等 action） |

### 7.2 AiMusicDO (ai1_music, BaseDO, autoResultMap)

AI 音乐（Suno）；一次任务拆分为每首一行，唯一键 (provider_id, task_id, clip_id) 防重。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| userId | Long | user_id | 用户编号 |
| generateMode | Integer | generate_mode | 生成模式（1 灵感 / 2 自定义 / 续写 / 拼接 / 上传） |
| platform / modelId / model / providerId | — | — | 平台与模型快照 |
| title / prompt / lyric / tags | String | title 等 | 标题 / 提示词 / 歌词 / 风格标签 |
| makeInstrumental | Boolean | make_instrumental | 纯音乐 |
| refMusicId / extendSeconds | Long / Integer | ref_music_id / extend_seconds | 续写来源音乐 / 续写秒数 |
| coverUrl / audioUrl / videoUrl / duration | String / Double | cover_url 等 | 封面 / 音频 / 视频（转存文件服务）/ 时长 |
| status / progress | Integer | status / progress | 状态（10 待处理 / 20 生成中 / 30 转存中 / 成功 / 失败）/ 进度 |
| errorMessage / finishTime | — | — | 失败原因 / 完成时间 |
| publicStatus / playCount | Boolean / Integer | public_status / play_count | 是否公开 / 播放计数（原子递增） |
| taskId / clipId | String | task_id / clip_id | 服务商任务 / 单曲编号 |

### 7.3 AiVideoDO (ai1_video, BaseDO, autoResultMap)

AI 视频：多平台路由（字节即梦 Visual/方舟 Seedance、可灵新旧版、MiniMax、阿里 HappyHorse/通义万相、Google Vertex Veo）+ 数字人（OmniHuman）/ 动作模仿（DreamActor）。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| userId | Long | user_id | 用户编号 |
| type | Integer | type | 类型（生成 / 数字人 / 动作模仿） |
| mode | String | mode | 生成模式 |
| platform / modelId / model / providerId | — | — | 平台与模型快照 |
| prompt | String | prompt | 提示词 |
| resolution / ratio / duration / size | — | resolution 等 | 分辨率 / 比例 / 时长 / 文件大小 |
| options | Options | options | 平台参数 JSON（seed/watermark/generateAudio/cameraFixed/negativePrompt/promptExtend/promptExpansionMode/quality/shotType/outputResolution 等） |
| inputUrls | Map\<String, List\<String\>\> | input_urls | 输入文件（按角色分组的地址 JSON；提交前私有存储自动转预签名） |
| status / progress / taskId | — | status 等 | 状态机 / 进度 / 服务商任务编号 |
| errorMessage / finishTime / videoUrl / coverUrl | — | — | 结果字段 |
| publicStatus | Boolean | public_status | 是否公开 |

### 7.4 AiPptDO (ai1_ppt, BaseDO, autoResultMap)

AI PPT：两阶段异步（对话模型生成分镜 JSON → 逐页串行整页文生图），attempt 轮次乐观锁。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| userId | Long | user_id | 用户编号 |
| title | String | title | 标题 |
| source | Integer | source | 来源（粘贴 / 上传） |
| content / fileUrl | String | content / file_url | 粘贴内容 / 上传文件 |
| prompt / mode / language / pageCount | — | — | 生成要求 / 模式 / 语言 / 期望页数 |
| chatModelId / imageModelId | Long | chat_model_id / image_model_id | 分镜对话模型 / 配图模型（绘图平台白名单 OPENAI/SILICONFLOW/ALIBABA，且平台须与密钥一致） |
| slides | List\<Slide\> | slides | 分页 JSON：index/theme/title/points/imagePrompt/imageUrl + images 历史版本（SlideImage：url/prompt/createTime）+ 页级 status/errorMessage |
| coverUrl / slideCount / finishCount | — | cover_url 等 | 封面 / 总页数 / 已完成页数 |
| status / attempt | Integer | status / attempt | 状态机 / 轮次（乐观锁，切版本也 +1） |
| errorMessage / finishTime | — | — | 失败原因 / 完成时间 |

### 7.5 AiMindMapDO (ai1_mind_map, BaseDO)

思维导图：SSE 流式生成 Markdown（最多四级标题），完成后落库。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| userId | Long | user_id | 用户编号 |
| platform / modelId / model | — | — | 平台与模型快照 |
| prompt / generatedContent | String | prompt / generated_content | 提示词 / 生成的 Markdown |
| errorMessage | String | error_message | 失败原因 |
| requestId | String | request_id | 请求编号（先落库再生成） |
| inputTokens / outputTokens / totalTokens | Long | input_tokens 等 | Token 用量（响应帧带最新用量快照） |

### 7.6 AiWriteDO (ai1_write, BaseDO, autoResultMap)

AI 写作翻译：7 种场景（写作/回复/通用/周报/小红书/润色改写/翻译），参数按场景裁剪校验。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| userId | Long | user_id | 用户编号 |
| type | Integer | type | 场景类型 |
| platform / modelId / model | — | — | 平台与模型快照 |
| prompt / originalContent / generatedContent | String | prompt 等 | 提示词 / 原文（润色改写）/ 生成结果 |
| length / format / tone / language | Integer | length 等 | 篇幅 / 格式 / 语气 / 语言（字典 ai1_write_*） |
| sceneParams | SceneParams | scene_params | 场景参数 JSON：period/role（周报）、audience/style/emoji/tagCount（小红书）、mode（通用）、sourceLanguage/targetLanguage/domain/preserveFormat（翻译） |
| errorMessage / requestId | String | — | 失败原因 / 请求编号 |
| inputTokens / outputTokens / totalTokens | Long | input_tokens 等 | Token 用量 |

## 8. 语音域（creation 包 asr/ocr/speech）

三层记录共同模式：platform/model 为提交时快照；成功、失败都落库；终态只走「仍为生成中」条件更新。

### 8.1 AiSpeechDO (ai1_speech, BaseDO)

语音合成（异步生成，前端按编号轮询；腾讯云长文本为异步任务 + taskId 续查）。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| userId | Long | user_id | 用户编号 |
| modelId / platform / model / providerId | — | — | 提交时模型快照 |
| inputText | String | input_text | 合成文本（应用上限 10000 字符，付费调用前由模型 validateOptions 校验） |
| voice / format / speed | String / Double | voice / format / speed | 音色 / 格式 / 语速 |
| status | Integer | status | 状态（10 生成中 / 20 成功 / 30 失败） |
| taskId | String | task_id | 异步任务编号（腾讯云长文本提交后立即保存） |
| audioUrl / audioSize / finishTime | — | audio_url 等 | 结果音频（用户端返回预签名地址，可能为 null） |
| errorMessage | String | error_message | 失败原因（分级脱敏，截断 1024 字符） |

### 8.2 AiAsrDO (ai1_asr, BaseDO) / 8.3 AiOcrDO (ai1_ocr, BaseDO)

语音识别 / OCR 记录：一次识别一行，重新识别是新的一行；同步识别，成功失败都插入（无事务）。

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id | Long | id | 编号 |
| userId | Long | user_id | 用户编号 |
| modelId / modelName / platform / model | — | — | 模型编号与冗余快照 |
| fileName | String | file_name | 文件名 |
| audioUrl / imageUrl | String | audio_url / image_url | 输入音频（文件服务）/ 图片 |
| status | Integer | status | 状态（20 成功 / 30 失败） |
| originalText | String | original_text | 识别结果 |
| errorMessage | String | error_message | 失败原因（按异常类型分级脱敏） |
| duration | Integer | duration | 音频时长（ASR）/ 识别耗时（OCR） |

## 9. 短剧域（creation/drama 包，12 张表，均 BaseDO）

通用特征：projectId 归属 validateProjectMy（「不存在」与「非本人」同码 1_040_018_000）；生成类回写全部以「状态 + 任务编号」条件更新。

### 9.1 AiDramaProjectDO (ai1_drama_project)

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id / userId | Long | id / user_id | 编号 / 归属用户 |
| name / description / idea | String | name 等 | 名称 / 描述 / 故事想法 |
| style | Integer | style | 画风 |
| aestheticSkillId / directorSkillId / storyboardSkillIds | Long / List\<Long\> | aesthetic_skill_id 等 | 美学 / 导演 / 分镜技能绑定 |
| status | Integer | status | 项目状态（含 SCRIPT_CHANGED：剧本修改后拒绝生成视频/关键帧） |
| publicStatus | Boolean | public_status | 是否公开（需成片完成） |
| compose* 系列 | — | compose_aspect_ratio 等 | 成片合成：画幅 / 转场类型与时长 / composeStatus / composeTaskId / composeProgress / composeFileUrl / composeDuration / composeStoryboardCount / composeErrorMessage / composeFinishTime |
| composeVideos | List\<ComposeVideo\> | compose_videos | 镜头视频快照 JSON（合成时快照，maxStoryboardId 判断成片过期） |
| scriptId / storyboardId / videoUrl / maxStoryboardId | Long 等 | script_id 等 | 当前剧本 / 最新分镜编号 / 成片地址 / 成片对应最大分镜编号 |

### 9.2 AiDramaScriptDO (ai1_drama_script)

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id / projectId | Long | id / project_id | 编号 / 项目（多版本共存，最新为当前剧本） |
| title / tone / outline / content | String | title 等 | 标题 / 基调 / 大纲 / 正文 |
| source / creationMode | Integer | source / creation_mode | 来源 / 创作模式 |
| sourceMaterial | String | source_material | 素材 |
| worldbuilding | String | worldbuilding | 世界观 |
| revisionNote | String | revision_note | 修订说明 |

### 9.3 AiDramaCharacterDO / AiDramaCharacterAppearanceDO

角色与其形象（候选图 + 选中 + 上一版撤销）。角色：projectId、name/aliases/roleLevel/sex/ageRange/personalityTags/costumeTier/description/prompt（出图提示词）/referenceImageUrl/voiceDescription/sampleText/sampleAudioId（选用样音）。形象：characterId、appearanceIndex、changeReason、description、referenceImageUrl、imageUrls + imageDescriptions（候选）、selectedIndex、previousImageUrls + previousDescriptions（撤销）、modelId/taskId/status/errorMessage。

### 9.4 AiDramaLocationDO (场景)

projectId、name/description、crowd/crowdDescription（群众演员）、availableSlots（可用站位）、descriptions、referenceImageUrl、imageUrls + imageDescriptions、selectedIndex、previousImageUrls + previousDescriptions、modelId/taskId/status/errorMessage。结构同角色形象。

### 9.5 AiDramaVisualAssetDO (视觉资产：道具/镜头关键帧两用)

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id / projectId | Long | id / project_id | 编号 / 项目 |
| storyboardId | Long | storyboard_id | 关键帧所属镜头（道具为空） |
| parentId | Long | parent_id | 历史版本父资产 |
| kind | Integer | kind | 类型（道具 / 镜头关键帧） |
| title / prompt | String | title / prompt | 标题 / 出图提示词 |
| referenceImages | ReferenceImages | reference_images | 参考图 JSON（referenceImageUrl/urls/propsVersion） |
| imageUrl / previousImageUrl | String | image_url / previous_image_url | 当前图 / 上一版图（撤销） |
| modelId / model | Long / String | model_id / model | 模型快照 |
| sourceHash | String | source_hash | 输入摘要（提示词 + 参考图 + 道具版本的 SHA-256），判关键帧是否可用 |
| taskId / status / errorMessage | — | task_id 等 | 生成任务 / 状态机 |
| shotNumbers | List\<Integer\> | shot_numbers | 道具应用的镜头号 |

### 9.6 AiDramaAudioDO (音频)

projectId、characterId（角色样音/对白）、type（样音/旁白/配乐/参考音频/对白；对白随镜头生成不可上传）、name/text/voice、storyboardId、duration、fileUrl、storyboardIds（配乐应用的分镜）、volume、startOffset、musicId（关联 ai1_music 配乐，需已生成完成）。

### 9.7 AiDramaMotionReferenceDO (动作参考视频)

projectId、name、fileUrl、duration（FFprobe 严格校验编码/时长/帧率/分辨率后入库）。

### 9.8 AiDramaStoryboardDO (分镜, autoResultMap)

| 字段 | 类型 | 数据库列 | 说明 |
|------|------|---------|------|
| id / projectId / scriptId | Long | id 等 | 编号 / 项目 / 所属剧本版本 |
| sceneNo / title / sourceText / sceneText | Integer / String | scene_no 等 | 场次号（以切分场次为准，不信任模型）/ 标题 / 源文本 / 场景文本 |
| sceneType / shotType / cameraMove / duration | Integer / String | scene_type 等 | 场景类型 / 摄影规则 / 运镜 / 时长（秒） |
| photographyRules | Map\<String, Object\> | photography_rules | 摄影规则 JSON |
| actingNotes | List\<ActingNote\> | acting_notes | 表演指导 JSON |
| imagePrompt / videoPrompt | String | image_prompt / video_prompt | 关键帧 / 视频提示词 |
| dialogues | List\<Dialogue\> | dialogues | 台词 JSON（characterId/line） |
| characters | List\<CharacterRef\> | characters | 出场角色引用 |
| locationId / visualAssetIds | Long / List\<Long\> | location_id / visual_asset_ids | 场景 / 道具资产 |
| continuity | Continuity | continuity | 连续性 JSON（承接上一镜尾帧等） |
| taskId / videoStatus / videoUrl / lastFrameUrl | — | task_id 等 | 镜头视频任务 / 状态 / 结果 / 尾帧 |
| videoModelId / videoModel / videoResolution | — | video_model_id 等 | 视频模型快照 / 分辨率 |
| errorMessage | String | error_message | 失败原因 |

### 9.9 AiDramaVideoSubmissionDO (镜头视频提交记录, autoResultMap)

requestId（幂等）+ parametersHash（参数哈希，不一致抛 1_040_018_035）、projectId/storyboardId、modelId/model、firstFrameUrl（首帧快照）、taskId、status、videoUrl/lastFrameUrl、errorMessage、previousVideo（提交前视频快照 VideoSnapshot，支持回退）。结果未知（超时/5xx）保持待处理，由用户 resolve/confirm-fail 治理。

### 9.10 AiDramaCanvasDO / AiDramaDirectorDO (画布 / 3D 导演工程)

JSON 整体存储 + 修订号乐观锁。画布：projectId（唯一）、revision、document（JSON：2MB / 500 节点 / 1500 连线上限、无环校验；节点执行调用各业务接口，画布不提交任务）。导演工程：projectId + nodeId 唯一、revision、document（JSON：24fps、单镜头 2~60 秒、80 对象上限、关节/动作片段/相机校验）。

## 10. 其他持久化结构

### 10.1 Redis 键（dal/redis/RedisKeyConstants）

| 键 | 类型 | 说明 |
|----|------|------|
| ai1:session:tasks | Stream（maxLen 5000） | 生成任务队列，消费组 `ai1-session-workers`；必须 Redisson RStream + StringCodec |
| ai1:session:result:{messageId} | Stream | 结果流：助手消息编号即流名，SSE 续传按 lastEventId 重放，TTL 3600s（yudao.ai1.session.stream.ttl-seconds） |
| ai1:session:task-lock:{messageId} | Lock | 生成执行锁（按 worker 线程编号校验归属） |
| ai1:session:stop:{messageId} | Bucket | 停止生成意图（SET + PUBLISH 广播，1s 定时兜底） |
| ai1:session:stop | Topic | 停止广播（RTopic） |
| ai1:knowledge:document-import-lock:{tenantId}:{knowledgeId} | Lock | 知识库级导入锁（锁内事务「判重+核对+入库」，提交后才释放） |

### 10.2 向量库 / 全文索引 / 文件服务

- **向量库**：`AiModelFactory#getOrCreateVectorStore` 按供应商快照构建 Milvus / Qdrant / Redis VectorStore（三种 starter 均在 pom，按部署选用）；写向量前 metadata 的 knowledgeId/documentId/chunkId 必须 toString（Qdrant 不支持 Long）。不落 MySQL、无集合命名约定文档化（经 VectorStore 配置），分片与分段表靠 vectorId 关联。
- **全文索引**：Elasticsearch 单索引 `{index-prefix}_chunk`（默认 `yudao_ai1_knowledge_chunk`），全部知识库共用、按 tenant_id + knowledge_id 过滤隔离；分词器 AUTO（有 analysis-ik 用 ik，否则 standard）。仅 keyword/hybrid 模式维护。
- **文件服务**（yudao-module-infra）：知识库文档与图片、创作上传输入（预签名上传）、音乐/视频/成片转存、语音结果音频——统一走 FileApi；视频/ASR 提交服务商前私有存储自动 presignGetUrl。
- **短剧外部资源**：FFmpeg（成片合成、素材图渲染镜头视频）、FFprobe（动作参考校验）为服务器外部命令；短剧流式生成的 chatTasks/createTasks 为**内存 Map**（仅单机生效，见 pitfalls 8.6）。

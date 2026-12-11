# AI1 模型域接口 (controller/admin/model 包)

> 管理 AI1 平台的模型接入层：模型供应商（`/ai1/model-provider`，一把 API 密钥 + 平台 + 地址 + 自定义请求 Header，多模型共用）、模型（`/ai1/model`，供应商下的具体模型标识与类型，含温度、输入模态、思考档位等对话配置）与 AI 工具（`/ai1/tool`，登记 Spring AI `ToolCallback` Bean 供 Agent 绑定）。本域共 3 个 Controller、22 个端点，另提供供应商连通测试、远程模型拉取与批量导入、按类型真实验证模型（对话 / 嵌入 / 重排实际调用一次、OCR 只校验配置）能力；所有运行时客户端（ChatModel / EmbeddingModel / ImageModel / OcrModel 等）统一经 `AiModelService` + `AiModelFactory` 按供应商快照创建。

## 控制器索引

| Controller | 路径前缀 | 说明 | 端点数 |
|-----------|---------|------|-------|
| AiModelProviderController | `/ai1/model-provider` | 模型供应商管理（密钥、平台、地址、Header、连通测试、远程模型导入） | 9 |
| AiModelController | `/ai1/model` | 模型管理（CRUD、分页、按类型验证、精简列表） | 7 |
| AiToolController | `/ai1/tool` | AI 工具管理（CRUD、分页、精简列表） | 6 |

---

## 1. 模型供应商（AiModelProviderController）

> 供应商 = 模型提供方配置：一条记录保存一把 API 密钥、平台（`AiPlatformEnum`）、自定义 API 地址与请求 Header，多个模型可共用。`apiKey` 支持 `${ENV}` Spring 占位符（如 `${DEEPSEEK_API_KEY}`，调用前才解析）；`headers` 支持 `{session}` 会话占位符。所有查询接口对 `apiKey` 脱敏返回；更新时密钥留空或传回脱敏值表示不修改。

### 接口表

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/model-provider/create | POST | 创建模型供应商 | `ai1:model-provider:create` | AiModelProviderSaveReqVO（body） | CommonResult&lt;Long&gt; 供应商编号 |
| /ai1/model-provider/update | PUT | 更新模型供应商 | `ai1:model-provider:update` | AiModelProviderSaveReqVO（body，id 必传） | CommonResult&lt;Boolean&gt; true |
| /ai1/model-provider/delete | DELETE | 删除模型供应商 | `ai1:model-provider:delete` | id（query，必填） | CommonResult&lt;Boolean&gt; true |
| /ai1/model-provider/get | GET | 获得模型供应商（apiKey 脱敏） | `ai1:model-provider:query` | id（query，必填） | CommonResult&lt;AiModelProviderRespVO&gt; |
| /ai1/model-provider/page | GET | 获得模型供应商分页（apiKey 脱敏） | `ai1:model-provider:query` | AiModelProviderPageReqVO（query） | CommonResult&lt;PageResult&lt;AiModelProviderRespVO&gt;&gt; |
| /ai1/model-provider/simple-list | GET | 获得精简列表（含禁用，不含密钥/地址/Header） | 已认证（无 @PreAuthorize） | 无 | CommonResult&lt;List&lt;AiModelProviderRespVO&gt;&gt;（仅 id、name、platform、status、avatar） |
| /ai1/model-provider/test | POST | 测试连通性（真实对话调用） | `ai1:model-provider:update` | id（query，必填） | CommonResult&lt;AiModelProviderConnectRespVO&gt; |
| /ai1/model-provider/remote-model-list | GET | 获得远程模型列表（GET /models） | `ai1:model-provider:update` | id（query，必填） | CommonResult&lt;List&lt;String&gt;&gt; 模型标识列表 |
| /ai1/model-provider/import-model-list | POST | 导入远程模型 | `ai1:model:create` | AiModelProviderImportModelsReqVO（body） | CommonResult&lt;Integer&gt; 实际导入数量 |

### 关键请求参数

**AiModelProviderSaveReqVO**（create / update 共用）:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| id | Long | 更新时是 | - | 编号 |
| name | String | 是 | @NotEmpty、@Size(max=255) | 名称，如「文心一言」 |
| apiKey | String | 创建必填 | @Size(max=1024) | API 密钥；修改时留空或传回脱敏值表示不修改；支持 `${ENV}` 占位符 |
| platform | String | 是 | @NotEmpty、@InEnum(AiPlatformEnum) | 平台，如 `OPENAI` |
| url | String | 否 | @Size(max=1024) | 自定义 API 地址；不填时由 SDK 使用默认地址 |
| status | Integer | 是 | @NotNull、@InEnum(CommonStatusEnum) | 状态（0 开启 / 1 禁用） |
| headers | Map&lt;String,String&gt; | 否 | - | 请求 Header，值可含 `{session}` 占位符 |
| remark / avatar | String | 否 | @Size(max=512) | 备注 / 头像 |

**AiModelProviderPageReqVO**（继承 PageParam）: `name`（模糊）、`platform`、`status`。

### 关键业务逻辑

1. **创建**（`createModelProvider`）：`apiKey` 为空直接抛 `1_040_000_008`（密钥不能为空）；headers 先经 `AiCommonUtils.normalizeHeaders` 规范化（空名 / 重复名 / 总长 ≤ 2000，非法抛 `1_040_000_007`）后插入。
2. **更新**（`updateModelProvider`，`@Transactional`）：可空字段（url、headers、remark、avatar）传 null 表示清空（走 `updateForSave` 同一条 UPDATE 置空）；`apiKey` 为空或等于原密钥的脱敏值时置 null 保持原密钥；**平台变更时级联同步**——按 `providerId` 把该供应商下所有模型的 `platform` 更新为新平台（`AiModelProviderServiceImpl` 第 124 行附近），模型的平台随供应商。
3. **删除**：供应商下存在模型（`modelMapper.selectCountByProviderId` > 0）时禁止删除，抛 `1_040_000_003`。
4. **脱敏**（get / page）：`AiCommonUtils.maskApiKey`——保留前 3 位、后 4 位（`******` 掩码）；长度 ≤ 8 全部隐藏；**完整的 `${ENV}` 占位符原样返回**（不是密钥本身，不算泄密）。
5. **连通测试**（`testModelProvider`，无事务）：不开启事务，避免远程请求期间占用数据库连接。填写了 url 时先解析 `${ENV}` 占位符并校验协议；用供应商自己的配置创建 ChatModel（不指定模型，用 SDK 默认模型）真实调用一次 `"hi"`。失败时**不回传异常原文**：从异常链提取结构化 HTTP 状态码（OpenAI / Anthropic SDK 异常、`RestClientResponseException`、Spring AI 错误信息 `code - body` 前缀），401 / 403 提示检查 API 密钥，其他只给状态码或异常类名；ServiceException 为本系统提示可直接返回。
6. **远程模型拉取**（`getRemoteModelList`）：未配置 url 抛 `1_040_000_006`；请求 OpenAI 兼容接口 `GET {baseUrl}/models`（连接 5s / 读取 8s 超时，bearerAuth 携带密钥，值含 `{session}` 占位符的 Header 跳过——拉取不属于会话），解析 `data[].id`；非 200 或解析失败抛 `1_040_000_004`，结果为空抛 `1_040_000_005`。HTTP 客户端异常只回传异常类名（防密钥泄露）。
7. **导入**（`importRemoteModelList`，`@Transactional`）：模型标识按 `LinkedHashSet` 去空白去重、剔除本地已存在（按 providerId 查全量标识 diff）；全部已存在抛 `1_040_001_012`；批量插入——名称取模型标识、类型默认对话（CHAT）、状态开启、sort 默认 100。单次最多导入 200 个（VO `@Size(max = 200)`）。

### 错误码（供应商）

| 错误码 | 常量 | 说明 |
|-------|------|------|
| 1_040_000_000 | MODEL_PROVIDER_NOT_EXISTS | 模型供应商不存在 |
| 1_040_000_001 | MODEL_PROVIDER_DISABLE | 模型供应商已禁用 |
| 1_040_000_003 | MODEL_PROVIDER_HAS_MODEL | 供应商下存在模型，禁止删除 |
| 1_040_000_004 | MODEL_PROVIDER_REMOTE_MODEL_LOAD_FAIL | 模型拉取失败：请检查供应商地址与 API 密钥 |
| 1_040_000_005 | MODEL_PROVIDER_REMOTE_MODEL_EMPTY | 远程未返回可用模型 |
| 1_040_000_006 | MODEL_PROVIDER_URL_EMPTY | 供应商未配置 API 地址，无法测试或拉取模型 |
| 1_040_000_007 | MODEL_PROVIDER_HEADERS_INVALID | 请求 Header 不正确：名称不能为空或重复，合计不超过 2000 字符 |
| 1_040_000_008 | MODEL_PROVIDER_API_KEY_REQUIRED | 密钥不能为空 |
| 1_040_000_009 | MODEL_PROVIDER_HEADERS_NOT_SUPPORTED | 平台({})暂不支持自定义请求 Header |
| 1_040_000_011 | MODEL_PROVIDER_URL_NOT_ALLOWED | 供应商地址不允许：{} |

---

## 2. 模型管理（AiModelController）

> 模型挂在供应商之下：`providerId` 关联 `ai1_model_provider`，平台必须与供应商平台一致（运行时客户端按供应商平台创建、参数按模型平台构建）。默认模型 = 状态开启且 `sort` 排序第一。类型见 `AiModelTypeEnum`（对话 / 嵌入 / 重排 / 文字识别等）；删除受 Agent、知识库引用计数保护，已登记 providerId 的模型不可改挂供应商、类型不可修改。

### 接口表

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/model/create | POST | 创建模型 | `ai1:model:create` | AiModelSaveReqVO（body） | CommonResult&lt;Long&gt; 模型编号 |
| /ai1/model/update | PUT | 更新模型 | `ai1:model:update` | AiModelSaveReqVO（body，id 必传） | CommonResult&lt;Boolean&gt; true |
| /ai1/model/delete | DELETE | 删除模型 | `ai1:model:delete` | id（query，必填） | CommonResult&lt;Boolean&gt; true |
| /ai1/model/get | GET | 获得模型 | `ai1:model:query` | id（query，必填） | CommonResult&lt;AiModelRespVO&gt; |
| /ai1/model/page | GET | 获得模型分页 | `ai1:model:query` | AiModelPageReqVO（query） | CommonResult&lt;PageResult&lt;AiModelRespVO&gt;&gt; |
| /ai1/model/test | POST | 验证模型（按类型实际调用一次） | `ai1:model:update` | id（query，必填） | CommonResult&lt;AiModelTestRespVO&gt; |
| /ai1/model/simple-list | GET | 获得开启状态的模型列表 | 已认证（无 @PreAuthorize） | type、platform（query，均可空） | CommonResult&lt;List&lt;AiModelRespVO&gt;&gt;（含 reasoningConfig） |

### 关键请求参数

**AiModelSaveReqVO**（create / update 共用）:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| id | Long | 更新时是 | - | 编号 |
| providerId | Long | 是 | @NotNull | 供应商编号 |
| name | String | 是 | @NotEmpty、@Size(max=64) | 模型名字 |
| model | String | 是 | @NotEmpty、@Size(max=100) | 模型标识，如 `gpt-4o` |
| platform | String | 是 | @NotEmpty、@InEnum(AiPlatformEnum) | 模型平台 |
| type | Integer | 是 | @NotNull、@InEnum(AiModelTypeEnum) | 类型 |
| sort / status | Integer | 是 | @NotNull、@InEnum(CommonStatusEnum) | 排序 / 状态 |
| temperature | Double | 否 | [0, 2] | 温度参数 |
| maxTokens | Integer | 否 | [0, 8192] | 单条回复最大 Token |
| inputModalities | List&lt;String&gt; | 否 | @InEnum(AiModelInputModalityEnum) | 输入模态（仅对话模型），空视为仅 text |
| reasoningConfig | ReasoningConfig | 否 | 嵌套 @Valid | 思考配置；null 或 levels=[] 表示不配置，修改时清空 |

思考配置嵌套校验（VO `@AssertTrue`）：档位值唯一且匹配 `^[a-z0-9_-]{1,32}$`；默认档位必须在档位数组中（清空时不能提交）；思考参数 JSON 任意层级不允许 null。

**AiModelPageReqVO**（继承 PageParam）: `name`、`model`（模糊）、`platform`、`providerId`、`type`。

### 关键业务逻辑

1. **创建 / 更新**：
   - 平台一致性校验：模型 platform 必须等于所属供应商 platform（`validatePlatformMatchProvider`），不一致抛 `1_040_001_018`；
   - 思考配置校验：未配置（null 或档位为空）跳过；已配置时只有对话模型能通过（`AiReasoningUtils.validateReasoningConfig` 做平台支持、档位支持等校验）；
   - **归一化**（`normalizeModel`）：文字识别（OCR）模型不使用温度、maxTokens、输入模态，保存前统一置 null；未配置的思考配置归一为 null；
   - 更新额外约束：已登记 providerId 的模型不可改挂供应商（`1_040_001_010`）、类型不可修改（`1_040_001_016`）——Agent 以「供应商 + 模型」成对引用；归一为 null 的字段由 `updateForSave` 与普通字段同一条 UPDATE 置空。
2. **删除**：模型被 Agent 使用（`agentService.getAgentCountByModelIds` > 0，抛 `1_040_001_013`）或被知识库使用（`knowledgeService.getKnowledgeCountByModelId` > 0，抛 `1_040_001_015`）时禁止删除。清理顺序必须自底向上：先解除 Agent / 知识库引用 → 再删模型 → 最后删供应商。
3. **验证**（`testModel`，无事务）：按类型分派——
   - **对话**：用供应商配置创建 ChatModel，发最小请求 `"ping"`（maxTokens=1024，留足思考余量），成功消息回显返回字符数；
   - **嵌入**：嵌入 `"ping"`，回显实际向量维度 `dimension`；
   - **重排**：对两段固定候选文本按 `"什么是 Spring AI"` 重排一次，回显返回条数；
   - **OCR**：只校验配置（工厂校验平台支持与密钥、模型标识格式），不发起识别调用，提示「文字识别配置校验通过（未发起识别调用）」；
   - 不抛异常：失败时 `success=false`，`message` 为**脱敏后的根因**（取最内层异常消息、解析 `${ENV}` 后的密钥参与脱敏、限长 300 字符），`elapsedMs` 为耗时。
4. **simple-list**：只返回开启状态且**供应商也开启**的模型（`filterEnabledProvider`），供应商已禁用的模型不出现在可选列表；返回精简字段含 `inputModalities` 与 `reasoningConfig`，不含密钥等敏感信息。
5. **运行时客户端出口**（非端点，供上游域调用）：`getChatModel`（sessionId 可空；思考参数不绑定客户端，由调用方经 `AiChatUtils#buildChatOptions` 放入每次请求的 ChatOptions）、`getImageModel` / `getMidjourneyApi` / `getArkService`（绘图，校验模型与供应商平台一致 `1_040_005_003`）、`getRerankModel`（校验类型为重排 `1_040_001_003`）、`getOcrModel`（平台不一致抛 `1_040_014_001`）、`getOrCreateVectorStore`（校验类型为嵌入 `1_040_001_003`）。统一入口 `validateModelWithProvider`：模型存在 → 未禁用（`1_040_001_001`）→ 供应商存在且未禁用（`1_040_000_000` / `1_040_000_001`），同一调用链只查一次模型、一次供应商。

### 错误码（模型）

| 错误码 | 常量 | 说明 |
|-------|------|------|
| 1_040_001_000 | MODEL_NOT_EXISTS | 模型不存在 |
| 1_040_001_001 | MODEL_DISABLE | 模型({})已禁用 |
| 1_040_001_002 | MODEL_DEFAULT_NOT_EXISTS | 操作失败，找不到默认模型 |
| 1_040_001_003 | MODEL_USE_TYPE_ERROR | 操作失败，该模型的模型类型不正确 |
| 1_040_001_009 | MODEL_REASONING_CONFIG_INVALID | 思考配置不正确：{} |
| 1_040_001_010 | MODEL_NOT_BELONG_PROVIDER | 模型不属于所选供应商 |
| 1_040_001_011 | MODEL_TYPE_NOT_CHAT | 所选模型不是对话模型 |
| 1_040_001_012 | MODEL_IMPORT_ALL_EXISTS | 所选模型均已导入，无需重复导入 |
| 1_040_001_013 | MODEL_USED_BY_AGENT | 模型已被 Agent 使用，禁止删除 |
| 1_040_001_015 | MODEL_USED_BY_KNOWLEDGE | 模型已被知识库使用，禁止删除 |
| 1_040_001_016 | MODEL_TYPE_UPDATE_NOT_ALLOWED | 模型类型不允许修改 |
| 1_040_001_018 | MODEL_PLATFORM_NOT_MATCH_PROVIDER | 模型平台({})与所属供应商平台({})不一致 |
| 1_040_001_006 | MODEL_REASONING_PLATFORM_NOT_SUPPORTED | 平台({})暂不支持思考配置 |
| 1_040_001_007 | MODEL_REASONING_PLATFORM_MISMATCH | 模型平台({})与 API 密钥平台({})不一致，无法使用思考配置 |

---

## 3. AI 工具（AiToolController）

> 工具 = Spring AI `ToolCallback` 的登记表：`name` 对应容器内 Function Bean 的名字（如 `directory_list`），供 Agent 绑定后在对话中以 Tool Calling 调用。记录只是元数据（名称、描述、状态），实际的工具执行由 Spring AI 的 `ToolCallbackResolver` 按 Bean 名解析。

### 接口表

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/tool/create | POST | 创建工具 | `ai1:tool:create` | AiToolSaveReqVO（body） | CommonResult&lt;Long&gt; 工具编号 |
| /ai1/tool/update | PUT | 更新工具 | `ai1:tool:update` | AiToolSaveReqVO（body，id 必传） | CommonResult&lt;Boolean&gt; true |
| /ai1/tool/delete | DELETE | 删除工具 | `ai1:tool:delete` | id（query，必填） | CommonResult&lt;Boolean&gt; true |
| /ai1/tool/get | GET | 获得工具 | `ai1:tool:query` | id（query，必填） | CommonResult&lt;AiToolRespVO&gt; |
| /ai1/tool/page | GET | 获得工具分页 | `ai1:tool:query` | AiToolPageReqVO（query） | CommonResult&lt;PageResult&lt;AiToolRespVO&gt;&gt; |
| /ai1/tool/simple-list | GET | 获得开启状态的工具列表 | 已认证（无 @PreAuthorize） | 无 | CommonResult&lt;List&lt;AiToolRespVO&gt;&gt;（仅 id、name） |

### 关键业务逻辑

1. **创建 / 更新时校验工具名可解析**（`validateToolNameExists`）：通过 `ToolCallbackResolver.resolve(name)` 按名称解析 `ToolCallback` Bean，解析不到抛 `1_040_010_001`（工具({})找不到 Bean）——即必须先注册对应的 Function Bean，再登记工具记录。
2. **分页查询条件**（AiToolPageReqVO，继承 PageParam）：`name`、`description`（模糊）、`status`（@InEnum(CommonStatusEnum)）、`createTime` 时间范围。
3. **simple-list**：只返回开启状态的工具，仅含 id、name 两个字段，供 Agent 绑定工具的下拉选择。

### 错误码（工具）

| 错误码 | 常量 | 说明 |
|-------|------|------|
| 1_040_010_000 | TOOL_NOT_EXISTS | 工具不存在 |
| 1_040_010_001 | TOOL_NAME_NOT_EXISTS | 工具({})找不到 Bean |

---

## 相关文档

- [README.md](README.md) — ai1 模块索引（模块概述、核心功能、API 索引、依赖关系）
- [api-agent.md](api-agent.md) — Agent 管理（模型的消费方：Agent 绑定供应商 + 对话模型）
- [api-knowledge.md](api-knowledge.md) — 知识库与文档（模型的消费方：知识库绑定嵌入模型）
- [api-usage.md](api-usage.md) — 用量统计与请求日志（请求日志按模型快照采集用量）
- [data-model.md](data-model.md) — 数据模型详情（`ai1_model_provider` / `ai1_model` / `ai1_tool` 表结构）
- [code-patterns.md](code-patterns.md) — 代码模式与扩展指南
- [pitfalls.md](pitfalls.md) — 注意事项与已知坑点

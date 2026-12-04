# Agent 编排与长期记忆接口 (AiAgentController / AiAgentMemoryController)

> Agent 是 ai1 模块（yudao-module-ai1-springai）的编排核心：`AiAgentDO`（表 `ai1_agent`，继承 `TenantBaseDO`）以「对话模型（providerId + modelId，须为 CHAT 类型）+ 系统指令 + 技能/MCP/知识库绑定（各自带开关）+ 联网搜索 + 长期记忆开关」把平台的模型、RAG、工具与记忆能力聚合成一个智能体。本域负责 Agent 本身的「我的」管理、市场（公开）浏览与控制台管理，以及「用户 × Agent」维度长期记忆（`AiAgentMemoryDO`，表 `ai1_agent_memory`）的查看、编辑、清空与后台管理；记忆正文由归档任务 `AiAgentMemoryServiceImpl#archiveMemory`（`AiMemoryArchiveJob` 触发）按水位线 `lastMessageId` 增量生成。真正的对话编排发生在会话链路（详见 [api-session.md](api-session.md)）。
>
> 共 2 个 Controller、20 个端点。注意：工具（`AiToolController`）位于 `controller/admin/model` 包，归 model 域（[api-model.md](api-model.md)），不在本域。

## 控制器索引

| Controller | 路径前缀 | 说明 | 端点数 |
|-----------|---------|------|-------|
| AiAgentController | /ai1/agent | Agent 管理：我的 Agent、草稿生成、Agent 市场、可用列表、控制台管理 | 12 |
| AiAgentMemoryController | /ai1/agent/memory | 长期记忆：我的记忆查看/编辑/清空 + 管理端查询/更新/删除 | 8 |

---

## 1. Agent 管理 (AiAgentController)

「我的」系列接口（my-page / get-my / create-my / update-my / delete-my / generate-draft / market-page / simple-list）**无 @PreAuthorize，仅需登录**，按归属与可见性控制访问；控制台系列接口需 `ai1:agent:*` 权限。

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/agent/my-page | GET | 获得【我的】Agent 分页（强制 userId = 登录用户） | 已认证 | AiAgentPageReqVO（name/status/category/publicStatus + 分页） | PageResult\<AiAgentRespVO\> |
| /ai1/agent/get-my | GET | 获得单个 Agent（可见性过滤，他人的不返回系统指令） | 已认证 | Query：id（必填） | AiAgentRespVO（不可见返回 null） |
| /ai1/agent/create-my | POST | 创建【我的】Agent（创建者本人，默认启用、不公开） | 已认证 | AiAgentSaveReqVO | Long（新编号） |
| /ai1/agent/update-my | PUT | 更新【我的】Agent（仅归属者；状态与公开状态不可改） | 已认证 | AiAgentSaveReqVO（id 必传） | Boolean |
| /ai1/agent/delete-my | DELETE | 删除【我的】Agent（只删 Agent，保留会话、消息与长期记忆） | 已认证 | Query：id（必填） | Boolean |
| /ai1/agent/generate-draft | POST | 根据描述生成 Agent 草稿（整份一次返回，只填充未保存表单，不落库） | 已认证 | AiAgentDraftGenerateReqVO（description 必填 ≤500，modelId 可选） | AiAgentDraftRespVO（name/description/welcomeMessage/presetQuestions/systemPrompt） |
| /ai1/agent/market-page | GET | Agent 市场分页（只含已公开且启用；不返回系统指令） | 已认证 | AiAgentPageReqVO | PageResult\<AiAgentRespVO\> |
| /ai1/agent/simple-list | GET | 可用 Agent 精简列表（会话工作台：启用且已公开或属于自己） | 已认证 | 无 | List\<AiAgentRespVO\>（仅 id/code/name/description/avatar/category/userId/publicStatus/modelId/welcomeMessage/presetQuestions/webSearchEnabled/memoryEnabled） |
| /ai1/agent/update-status | PUT | 修改 Agent 状态（启用/停用） | ai1:agent:update | AiAgentUpdateStatusReqVO（id、status，均 @NotNull + @InEnum(CommonStatusEnum)） | Boolean |
| /ai1/agent/update-public-status | PUT | 上架 / 下架 Agent 市场 | ai1:agent:update | Query：id、publicStatus（均必填） | Boolean |
| /ai1/agent/page | GET | Agent 分页（租户内全部，控制台列表） | ai1:agent:query | AiAgentPageReqVO | PageResult\<AiAgentRespVO\> |
| /ai1/agent/admin-simple-list | GET | Agent 精简列表（控制台筛选：同租户全部，含私有、关闭的） | ai1:agent:query | Query：status（可选过滤） | List\<AiAgentRespVO\>（仅 id/name/avatar） |

### 关键业务逻辑（AiAgentServiceImpl）

1. **可见性 `isAgentVisible(agent, userId)`**（AiAgentServiceImpl.java L275）：`publicStatus=true`、或归属本人、或（有登录用户且经 `PermissionCommonApi#hasAnyPermissions` 持有 `ai1:agent:update` 权限）三者之一。`get-my` 不可见时返回 null（不抛错）；`validateAgentUsable`（会话链路使用）在停用时抛 AGENT_DISABLE、不可见时抛 AGENT_NOT_ACCESSIBLE。权限判断按传入 userId 而非登录态，兼容会话运行时、归档等无登录上下文场景。
2. **`get-my` 的系统指令保护**（AiAgentController.java L73）：非归属者且未持有 `ai1:agent:update` 权限时，`systemPrompt` 置 null 后返回（市场分页则对所有记录统一置 null）。
3. **创建/更新（create-my / update-my）**：`buildAgent` 把 5 个布尔开关（skill/mcp/knowledge/webSearch/memoryEnabled）空值按 false 处理，`category`/`sort` 空值默认 0，预设问题过滤空白项（数量 ≤5、单条 ≤100 由 VO `@Size` + `@AssertTrue` 校验）。创建固定 `userId=登录用户`、`publicStatus=false`、`status=ENABLE`（创建即可用，与旧版「初始关闭」不同）；更新走 `validateAgentEditable`（非归属者抛 AGENT_NOT_ACCESSIBLE）后 `userId` 沿用原值，且 SaveReqVO 不含 status/publicStatus 字段，`updateById` 不会覆盖这两列。
4. **配置校验 `validateAgentConfig(existing, agent)`**（AiAgentServiceImpl.java L370）：① `AiModelService#validateChatModel(providerId, modelId)` —— 模型存在且启用（否则 MODEL_NOT_EXISTS / MODEL_DISABLE）、归属所选供应商（MODEL_NOT_BELONG_PROVIDER）、类型为 CHAT（MODEL_TYPE_NOT_CHAT）；② `validateAgentResourceList` 逐项校验技能/MCP/知识库绑定 —— 开关开启时必须至少选择一个（AGENT_SKILL_REQUIRED / AGENT_MCP_REQUIRED / AGENT_KNOWLEDGE_REQUIRED）并校验全部绑定「属于创建者或已公开」（不可用抛 AGENT_RESOURCE_NOT_ACCESSIBLE）；开关关闭时保留绑定、只校验本次新增的编号（`CollUtil.subtractToList(ids, oldIds)`）；③ 已公开的 Agent 编辑时，新增绑定只允许「已公开且启用」的资源（`validateAgentPublicResourceList`）；开关由关闭变开启时即使 ID 未变也全量重校验（关闭期间保留的旧绑定可能已不是公开资源）。
5. **上架校验（update-public-status）**：上架（publicStatus=true）时先按所有者校验开启能力的全部绑定可用，再校验全部绑定均为公开资源；下架无附加校验。
6. **草稿生成 `generateAgentDraft`**（AiAgentServiceImpl.java L178）：指定 modelId 时校验为启用的对话模型（`validateChatModel(null, modelId)`，不校验供应商归属），否则取系统默认对话模型（`getRequiredDefaultModel(CHAT)`，无可用默认模型抛 MODEL_DEFAULT_NOT_EXISTS）；用固定系统指令（要求只输出 JSON）+ 用户描述组装 Prompt，温度固定 0.7、maxTokens 固定 8192；经 `AiRequestLogAdvisor` 同步调用 ChatModel 并采集用量，业务类型 `AiRequestLogBizTypeEnum.AGENT_DRAFT(4)`；应答按完整 JSON 解析（**不剥离代码块围栏与前后多余文字**），解析失败或缺少 name/systemPrompt 时记录失败日志并抛 AGENT_DRAFT_GENERATE_FAIL；请求日志经线程池异步写入（拒绝时仅后台记 error，不影响返回）。
7. **查询拼接**：分页/详情统一经 `buildAgentRespVOList` 回填 `providerName`（供应商）与 `modelName`（模型）；`simple-list` 与 `admin-simple-list` 手工挑字段返回（后者 Mapper 仅 select id/name/avatar 三列）。
8. **删除（delete-my → deleteAgent）**：只删除 Agent 本身，**保留会话、消息与长期记忆**（删除后归档任务检测到 Agent 已删除即放弃写入）。
9. **分页排序**：`AiAgentMapper#selectPage` 按 `sort` 升序 + `id` 降序；列表类查询同序。

### 错误码（enums/ErrorCodeConstants.java）

| 错误码 | 常量 | 说明 |
|-------|------|------|
| 1_040_019_000 | AGENT_NOT_EXISTS | Agent 不存在 |
| 1_040_019_001 | AGENT_DISABLE | Agent({}) 已停用 |
| 1_040_019_002 | AGENT_NOT_ACCESSIBLE | Agent({}) 不可用：不存在或无权使用 |
| 1_040_019_004 | AGENT_SKILL_REQUIRED | 已开启 Skills，请至少选择一个技能 |
| 1_040_019_005 | AGENT_MCP_REQUIRED | 已开启 MCP，请至少选择一个 MCP 服务 |
| 1_040_019_006 | AGENT_KNOWLEDGE_REQUIRED | 已开启知识库，请至少选择一个知识库 |
| 1_040_019_007 | AGENT_RESOURCE_NOT_ACCESSIBLE | {}({}) 不可用：不存在、已停用或无权使用（技能/MCP/知识库可用性校验） |
| 1_040_019_009 | AGENT_DRAFT_GENERATE_FAIL | 生成 Agent 草稿失败：{}（模型调用失败或应答无法解析） |
| 1_040_001_000 / 1_040_001_001 | MODEL_NOT_EXISTS / MODEL_DISABLE | 模型不存在 / 模型({}) 已禁用（对话模型校验） |
| 1_040_001_002 | MODEL_DEFAULT_NOT_EXISTS | 找不到默认模型（草稿生成未指定 modelId 且无可用默认对话模型） |
| 1_040_001_010 | MODEL_NOT_BELONG_PROVIDER | 模型不属于所选供应商 |
| 1_040_001_011 | MODEL_TYPE_NOT_CHAT | 所选模型不是对话模型 |

---

## 2. 长期记忆 (AiAgentMemoryController)

记忆没有手工创建入口（除用户主动编辑外）：每个「用户 × Agent」一条未删除记忆，由 `AiMemoryArchiveJob` 按租户调用 `AiAgentMemoryServiceImpl#archiveMemory` 基于水位线 `lastMessageId` 之后的已完成（SUCCESS）消息增量生成；人工修改正文不推进水位线，归档写入前比对「编号 + 原水位线 + 原正文」检测到人工变更即放弃本次结果；删除为逻辑删除，之后由归档根据历史对话重新生成。

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/agent/memory/get-my | GET | 获得【我的】长期记忆（Agent 须启用且可见；不存在返回 null） | 已认证 | Query：agentId（必填） | AiAgentMemoryRespVO |
| /ai1/agent/memory/update-my | PUT | 修改【我的】长期记忆（Agent 须开启长期记忆；不存在则插入） | 已认证 | AiAgentMemoryUpdateMyReqVO（agentId、content 均必填） | Boolean |
| /ai1/agent/memory/clear-my | DELETE | 清空【我的】长期记忆（已有对话不会再被归档） | 已认证 | Query：agentId（必填） | Boolean |
| /ai1/agent/memory/update | PUT | 更新长期记忆（仅改正文，不提供水位线修改入口） | ai1:memory:update | AiAgentMemoryUpdateReqVO（id、content 均必填） | Boolean |
| /ai1/agent/memory/delete | DELETE | 删除长期记忆（逻辑删除，之后根据历史对话重新生成） | ai1:memory:delete | Query：id（必填） | Boolean |
| /ai1/agent/memory/delete-list | DELETE | 批量删除长期记忆 | ai1:memory:delete | Query：ids（编号列表，必填） | Boolean |
| /ai1/agent/memory/get | GET | 获得长期记忆（拼接 agentName / userNickname） | ai1:memory:query | Query：id（必填） | AiAgentMemoryRespVO |
| /ai1/agent/memory/page | GET | 获得长期记忆分页（条件：agentId、userId） | ai1:memory:query | AiAgentMemoryPageReqVO | PageResult\<AiAgentMemoryRespVO\> |

### 关键业务逻辑（AiAgentMemoryServiceImpl）

1. **正文长度校验 `validateContentLength`**（AiAgentMemoryServiceImpl.java L193）：去除首尾空白后不得超过 `yudao.ai1.memory.max-length`（默认 2000 字符，`YudaoAiProperties.Memory.DEFAULT_MAX_LENGTH`），**超长直接拒绝（MEMORY_CONTENT_TOO_LONG），不静默截断**；返回 trim 后正文。注意 update-my / update 的 VO `@Size(max=2000)` 只校验原始长度，Service 再按 trim 后长度二次校验，两处上限同一配置。
2. **「我的」编辑（update-my）**：① `validateMemoryAgent` —— `validateAgentUsable`（启用 + 可见）且 `memoryEnabled=true`，否则抛 MEMORY_DISABLED；② 不存在则插入 `lastMessageId=0` 的新记录，存在则只更新正文；水位线均不变，之后的归档写入前检测到正文变化会放弃本次生成结果，保证人工修改不被覆盖。
3. **「我的」清空（clear-my）**：水位线只推进到该用户在该 Agent 下**当时最新的已完成（SUCCESS）消息编号**（不含生成中、失败的消息，避免生成中的回复完成后被跳过）；记录不存在则插入 `content=""` 的新记录，存在则经 `AiAgentMemoryMapper#updateContentAndLastMessageIdMax` 在同一条 SQL 内用 `CASE WHEN` **保证水位线只增不减**（归档已推进到更后时保留归档的水位线），正文置空。
4. **管理端更新（update）**：校验存在 + 正文长度，仅更新 `content`；水位线不变，归档写入前 CAS 校验到正文变化时放弃，人工修改不被归档覆盖。
5. **删除（delete / delete-list）**：逐个校验存在后 `deleteByIds` 逻辑删除；进行中的归档写入会因记录已删除而放弃，之后由下次归档基于历史消息重新生成。
6. **归档机制（`archiveMemory`，供 Job 调用，无 HTTP 入口）**：遍历「启用且开启记忆」的 Agent（`AiAgentMapper#selectListByStatusAndMemoryEnabled`）× 其下每个用户；先收尾水位线之后超时的孤儿生成（`AiSessionStreamRuntime#failStaleMessage`），再取「水位线 → 第一条 GENERATING 消息」之间的安全前缀（最多 `ARCHIVE_BATCH_SIZE=100` 条）交给 `AiMemoryTool#generate`（「历史记忆 + 新消息」经模型生成）；写入时首次归档校验 Agent 未删除且无重复记录，再次归档以「编号 + 原水位线 + 原正文」为条件更新（`updateContentAndLastMessageIdIfUnchanged`，正文为空时用 IS NULL），影响行数为 0 即放弃。校验与写入之间不加锁：并发下极少数重复插入靠读取时取一条兜底。
7. **响应拼接**：`buildMemoryRespVOList` 回填 `agentName`（Agent）与 `userNickname`（system 模块 AdminUserApi）；分页按 id 降序。

### 错误码

| 错误码 | 常量 | 说明 |
|-------|------|------|
| 1_040_022_000 | MEMORY_NOT_EXISTS | 长期记忆不存在 |
| 1_040_022_001 | MEMORY_DISABLED | 当前 Agent 未开启长期记忆 |
| 1_040_022_004 | MEMORY_CONTENT_TOO_LONG | 记忆正文不能超过 {} 个字符，当前 {} 个字符 |
| 1_040_019_001 / 1_040_019_002 | AGENT_DISABLE / AGENT_NOT_ACCESSIBLE | get-my / update-my / clear-my 复用 Agent 可用性校验 |

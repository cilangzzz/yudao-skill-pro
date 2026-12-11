# 会话接口 (cn.iocoder.yudao.module.ai1.controller.admin.session)

> 会话域管理登录用户与 Agent（智能体）的会话生命周期与消息收发：会话的创建 / 重命名 / 置顶 / 切换模型 / 删除、消息的查询与回放，以及核心的 **SSE 流式发送、断线续传、停止生成** 三个流式接口。消息生成采用「请求侧落库占位 + Redis Stream 任务队列 + worker 异步生成 + 结果流回放」的异步架构（`AiSessionStreamRuntime` 一体承担投递 / 续传入口、生成 worker、结果流与 SSE 转发），SSE 连接与生成完全解耦，任意节点均可转发与续传，worker 可独立扩容。共 2 个 Controller、13 个端点。

## 控制器索引

| Controller | 路径前缀 | 说明 | 端点数 |
|-----------|---------|------|-------|
| AiSessionController | /ai1/session | 会话管理：用户侧「我的」6 个 + 管理端分页 1 个 | 7 |
| AiSessionMessageController | /ai1/session/message | 会话消息：用户侧查询/收发/停止 4 个 + 管理端查看 2 个 | 6 |

权限说明：用户侧端点（create-my / update-my / update-model-my / delete-my / get-my / my-list、消息 my-list / send-stream / resume-stream / stop-my）无 `@PreAuthorize`，仅要求登录（已认证），归属校验统一在 `validateSessionMy` 内做（对「不存在」与「非本人会话」统一抛 SESSION_NOT_EXISTS，防越权探测）；管理端会话分页用 `ai1:session:query`，消息正文查看用 `ai1:session:query-message`（两个端点均带 `@ApiAccessLog` 操作日志「查看会话消息正文」）。

---

## 1. AiSessionController（/ai1/session，Tag「管理后台 - AI 会话」）

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/session/create-my | POST | 创建【我的】会话 | 已认证 | Body：AiSessionCreateMyReqVO | CommonResult\<Long\>（新会话编号） |
| /ai1/session/update-my | PUT | 修改【我的】会话（标题、置顶） | 已认证 | Body：AiSessionUpdateMyReqVO | CommonResult\<Boolean\> |
| /ai1/session/update-model-my | PUT | 切换【我的】会话模型 | 已认证 | Body：AiSessionUpdateModelReqVO | CommonResult\<Boolean\> |
| /ai1/session/delete-my | DELETE | 删除【我的】会话（连带删除消息） | 已认证 | Query：id | CommonResult\<Boolean\> |
| /ai1/session/get-my | GET | 获得【我的】会话 | 已认证 | Query：id | CommonResult\<AiSessionRespVO\> |
| /ai1/session/my-list | GET | 获得【我的】会话列表 | 已认证 | Query：agentId（可选） | CommonResult\<List\<AiSessionRespVO\>\> |
| /ai1/session/page | GET | 获得会话分页（管理端） | ai1:session:query | Query：AiSessionPageReqVO | CommonResult\<PageResult\<AiSessionRespVO\>\> |

### 1.1 创建【我的】会话（create-my）

**请求参数 (AiSessionCreateMyReqVO)**:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| agentId | Long | 是 | @NotNull("Agent 编号不能为空") | Agent 编号 |

**业务逻辑**: 1. `agentService.validateAgentUsable(agentId, userId)` 三重校验——存在（AGENT_NOT_EXISTS）、开启（AGENT_DISABLE）、对当前用户可见（AGENT_NOT_ACCESSIBLE：公开 `publicStatus=true`，或本人创建，或拥有 `ai1:agent:update` 权限）。2. 插入 `AiSessionDO`：绑定当前用户，title 固定 `TITLE_DEFAULT`（"新会话"），pinned=false；首条消息发送后由 `createRoundMessages` 自动命名（见 2.2）。

### 1.2 修改【我的】会话（update-my）

**请求参数 (AiSessionUpdateMyReqVO)**:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| id | Long | 是 | @NotNull | 会话编号 |
| title | String | 否 | @Size(max = 50) | 新标题；为空时不修改（字段级「空即不改」语义） |
| pinned | Boolean | 否 | - | 是否置顶；为空时不修改 |

**业务逻辑**: 1. `validateSessionMy` 校验归属。2. title 与 pinned 均为空时直接返回，不产生更新。3. `AiSessionMapper#updateTitleAndPinned` 一次 UPDATE：title 为 null 不修改；pinned 非 null 时显式写 `pinnedTime`（置顶写当前时间、取消置顶**清空**），实体触发更新时间的自动填充（即刷新最近活跃时间）。

### 1.3 切换【我的】会话模型（update-model-my）

**请求参数 (AiSessionUpdateModelReqVO)**:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| id | Long | 是 | @NotNull | 会话编号 |
| modelId | Long | 否 | - | 会话模型编号；**为空表示恢复使用 Agent 的默认模型** |

**业务逻辑**: 1. `validateSessionMy` 校验归属。2. modelId 非 null 时 `modelService.validateChatModel(null, modelId)` 校验存在且为 CHAT 类型（MODEL_NOT_EXISTS / MODEL_TYPE_NOT_CHAT）；传 null 表示置空。3. `updateModelId` 用 LambdaUpdateWrapper **显式 SET**（不能用 updateById 的 null 忽略语义），支持把会话模型置空回退到 Agent 默认。会话模型有值时按该模型关联的供应商路由，可跨供应商，只影响当前会话；worker 生成时同样以会话模型优先（见第 3 节 generate 第 1.2 步）。

### 1.4 删除【我的】会话（delete-my）

**请求参数**: Query 参数 id（会话编号）。

**业务逻辑**: `@Transactional` 事务内三步：1. `sessionMessageService.cancelSessionMessageGeneration` 取消仍在生成的回复（`AiSessionStreamRuntime#cancel` 跨节点中断）；2. `sessionMapper.deleteById(id)` 删会话（逻辑删除）；3. `deleteSessionMessageListBySessionIds` 按 sessionId 连带删除全部消息。Agent 删除时的级联清理走同构链路。

### 1.5 获得【我的】会话（get-my）与 1.6 会话列表（my-list）

**业务逻辑**: 两者都经 `buildSessionList` 统一回填：批量查询 `agentService.getAgentList`（回填 agentName / agentAvatar）、`modelService.getModelMap`（回填 modelName）、`adminUserApi.getUserMap`（回填 userNickname），关联对象已删除时字段保持 null 不报错。差异：

- get-my：`validateSessionMy` 校验归属后返回单条（同样回填归属信息）。
- my-list：agentId 可选，为空时返回当前用户全部会话；排序为 `pinned desc → pinnedTime desc → updateTime desc → id desc`，即置顶在前（同类置顶按置顶时间），其余按最近活跃时间倒序——前端会话侧边栏直接按返回顺序渲染。

**AiSessionRespVO 关键字段**: id、agentId/agentName/agentAvatar、userId/userNickname、title、pinned/pinnedTime、modelId/modelName、messageCount（仅管理端分页返回）、createTime、updateTime（即最近活跃时间，每轮发送时 `touchSession` 刷新）。

### 1.7 获得会话分页（page，管理端）

**请求参数 (AiSessionPageReqVO，继承 PageParam)**:

| 字段 | 类型 | 必填 | 说明 |
|-----|------|------|------|
| agentId | Long | 否 | Agent 编号筛选 |
| title | String | 否 | 标题模糊匹配 |
| userId | Long | 否 | 用户编号筛选 |
| createTime | LocalDateTime[] | 否 | 创建时间区间（yyyy-MM-dd HH:mm:ss） |
| pageNo / pageSize | Integer | 否 | 分页参数 |

**业务逻辑**: 1. `LambdaQueryWrapperX`：eqIfPresent(agentId) + likeIfPresent(title) + eqIfPresent(userId) + betweenIfPresent(createTime)，orderByDesc(id)。2. `buildSessionList` 回填归属信息后，`sessionMessageService.getSessionMessageCountMap` 按本页会话逐个 `selectCountBySessionId` 统计消息数回填 messageCount（N 次单表 count，无聚合 SQL）。

---

## 2. AiSessionMessageController（/ai1/session/message，Tag「管理后台 - AI 会话消息」）

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/session/message/my-list | GET | 获得【我的】会话消息列表 | 已认证 | Query：sessionId | CommonResult\<List\<AiSessionMessageRespVO\>\> |
| /ai1/session/message/send-stream | POST | 发送消息（流式，SSE） | 已认证 | Body：AiSessionMessageSendReqVO | SseEmitter（非 CommonResult） |
| /ai1/session/message/resume-stream | POST | 断线续传（流式，SSE） | 已认证 | Query：messageId、lastEventId（可选） | SseEmitter（非 CommonResult） |
| /ai1/session/message/stop-my | POST | 停止【我的】会话生成 | 已认证 | Query：sessionId | CommonResult\<Boolean\> |
| /ai1/session/message/page | GET | 获得会话消息分页（管理端） | ai1:session:query-message | Query：AiSessionMessagePageReqVO | CommonResult\<PageResult\<AiSessionMessageRespVO\>\> |
| /ai1/session/message/list | GET | 获得会话消息列表（管理端） | ai1:session:query-message | Query：sessionId | CommonResult\<List\<AiSessionMessageRespVO\>\> |

### 2.1 获得【我的】会话消息列表（my-list）

**业务逻辑**: 1. Controller 先 `sessionService.validateSessionMy(getLoginUserId(), sessionId)` 防越权。2. `selectListBySessionId`（eq sessionId，orderByAsc(id)）全量返回。3. `buildSessionMessageRespList` 统一回填（所有消息查询端点共用）：batch 查询消息 `chunkIds` 引用的知识库分块（`AiKnowledgeChunkService`）与所属文档名，拼成 `chunks`（ChunkRef：chunkId/knowledgeId/documentId/documentName/content）；附件 URL 转为 `attachments`（文件名从 URL 去参后取 `FileNameUtil.getName` + 原始访问地址）；`webSearchPages` 直传。

### 2.2 发送消息（流式，send-stream）

**请求参数 (AiSessionMessageSendReqVO)**:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| sessionId | Long | 是 | @NotNull("会话编号不能为空") | 会话编号 |
| content | String | 是 | @NotBlank("请输入内容")、@Size(max = 20000) | 提问内容，最长 2 万字符 |
| webSearch | Boolean | 否 | - | 本轮是否提供联网搜索，默认关闭 |
| attachmentUrls | List\<String\> | 否 | @Size(max = 10) | 附件地址数组，最多 10 个 |
| reasoningLevel | String | 否 | - | 本轮思考档位，为空时使用模型默认档位 |

**响应**: SseEmitter（produces text/event-stream；事件协议见第 4 节）。

**业务逻辑**（`AiSessionMessageServiceImpl#sendSessionMessageStream`，生成 worker 侧见第 3 节）:

1. **校验**: `validateSessionMy`（会话归属）→ `validateAgentUsable(session.getAgentId(), userId)`（Agent 对当前用户可用）；本轮 webSearch=true 但 Agent 未开启联网搜索时抛 SESSION_WEB_SEARCH_DISABLED；快速检查无 GENERATING 助手消息（SESSION_MESSAGE_GENERATING，先快速拒绝，事务内还会再校验）；`normalizeAttachmentUrls` 整理附件（去空白、去重、全无效返回 null）。
2. **落库**: 经 `getSelf()`（SpringUtil 取 AOP 代理，解决自调用事务失效）执行 `@Transactional` 的 `createRoundMessages`：
   - `touchSession` 更新会话活跃时间——更新语句同时取得会话**行锁**并持有到提交，同一会话并发的发送在此串行；
   - 行锁内**重新校验**无生成中回复（后到者读到先到者已提交的占位，返回明确错误码）；
   - 首条消息判定为「title == "新会话" 且 `selectCountBySessionId` == 0」双条件：以提问内容 `StrUtil.cleanBlank` 作标题，超过 `TITLE_MAX_LENGTH`（50）截断至 47 字符拼接 `"..."`；
   - 同一事务插入 user 消息（parts=正文分块，status=SUCCESS）与 assistant 占位（parts=空数组，status=GENERATING）；**assistant 占位编号即结果流标识**，前端刷新后按它续传。
3. **投递**: `AiSessionStreamRuntime#submit` 把任务字段（tenantId 可选 / messageId / agentId / sessionId / content / webSearch / attachmentUrls / reasoningLevel）XADD 到任务流 `ai1:session:tasks`，`maxLen(5000).trimNonStrict()` 近似裁剪；投递异常时 `failSubmittedMessage` 补偿——按「id + status=GENERATING」条件（`updateByIdAndStatus`）仅把仍生成中的占位回填 FAILED，避免覆盖 worker 已回填的终态；补偿自身失败只记日志，之后由结果流丢失检查兜底。
4. **建连**: `open(messageId, null)` 创建 SseEmitter（超时 `yudao.ai1.session.stream.timeout-ms` 默认 180s），提交 sseExecutor（SynchronousQueue 有界线程池，`sse.max-connections` 默认 64，满时 AbortPolicy 直接返回「服务繁忙，请稍后重试」error）。转发线程循环 XREAD 结果流 `ai1:session:result:{messageId}`（阻塞 5s、批 50 条）实时转发增量，空闲发 ping 心跳，收到 done / error 终态结束；临近连接超时（预留两个阻塞读窗口）且结果流仍不存在时判定任务丢失，回写 FAILED 并下发 error（`LOST_MESSAGE`「生成任务已丢失，请重新发送」）。
5. **失败兜底**: 校验 / 落库 / 投递失败**不抛异常**，捕获后返回只含 `error` 事件的 SSE（ServiceException 为错误码文案；其他异常为「会话提交失败，请稍后重试」），前端按普通 SSE 错误分支渲染。

### 2.3 断线续传（流式，resume-stream）

**请求参数**: Query 参数 messageId（助手消息编号，即结果流标识）、lastEventId（已收到的最后一个事件编号，格式 `毫秒时间戳-序号`，为空时从头重放）。

**业务逻辑**: 1. `selectById` 校验消息存在且为 assistant 角色（否则 SESSION_MESSAGE_NOT_EXISTS），再 `validateSessionMy(message.getSessionId())` 校验所属会话归属当前用户。2. `open(messageId, lastEventId)` 从断点之后 XREAD 重放结果流，**不重新生成**。由于生成与连接解耦（worker 只写结果流，SSE 只读转发），刷新后可在任意节点续传；任务丢失判定与「服务繁忙」兜底同发送链路。注意该端点仅校验归属与角色，**不校验消息状态**——已结束的消息按结果流剩余内容重放（结果流 TTL `stream.ttl-seconds` 默认 3600s，过期后续传直接收到 error/结束）。

### 2.4 停止【我的】会话生成（stop-my）

**请求参数**: Query 参数 sessionId（会话编号）。

**业务逻辑**（跨节点生效，`AiSessionStreamRuntime#cancel`）: 1. `validateSessionMy` 校验会话归属。2. `getGeneratingAssistantMessageIdList` 按请求时刻定位 GENERATING 的助手消息（之后发送的新一轮不受影响）。3. 对每条消息：a) `SET ai1:session:stop:{messageId}` 写停止意图（TTL 与结果流一致 3600s，worker 执行前、执行中都会检查）；b) `PUBLISH ai1:session:stop` Topic 广播，执行节点即时中断本节点生成线程（`RunContext#cancel`，中断由订阅回调转入 `stopChecker` 检查线程执行，避免阻塞 Redisson 订阅线程；另有 1s 定时 `checkStopRequests` 兜底订阅断开期间丢失的通知）；c) `cancelQueuedTask` 尝试抢执行锁 `ai1:session:task-lock:{messageId}`，抢到说明任务仍在排队无 worker 在生成，直接保留部分结果 + 置 STOPPED（3 已停止）并补写 done。执行节点收到停止后保留已生成内容、冻结缓冲（仍在执行的工具改为「结果未知」），人工停止置 STOPPED 只写 done。

### 2.5 会话消息管理端查看（page / list）

**业务逻辑**:

- page（`AiSessionMessagePageReqVO`：sessionId 必填 @NotNull + 分页参数）：`selectPage` eq sessionId，orderByDesc(id) 取**最新一页**，Service 层 `Collections.reverse` 反转为时间正序返回，前端无需再排序。
- list：`selectListBySessionId` 升序全量返回，**无归属校验**，管理端可跨用户查看任意会话正文；与 page 同样经 `buildSessionMessageRespList` 回填引用与附件。
- 两个端点均 `@ApiAccessLog(operateModule="AI 会话", operateName="查看会话消息正文", operateType=GET)` 记录操作日志——正文含用户隐私对话，访问留痕。

---

## 3. 生成 worker 链路（AiSessionStreamRuntime，非端点）

`AiSessionStreamRuntime` 实现 SmartLifecycle：启动时创建 SSE 转发线程池 → 初始化任务消费组（MKSTREAM 幂等）→ 订阅停止通知 + 1s 定时检查线程 → 按配置 `worker.count`（默认 4）拉起消费线程（消费者名「实例前缀 + worker-实例-序号」隔离）。核心流程：

1. **消费**（consumeLoop）：每 60s 先 `reclaimTasks` 认领 PEL 中空闲超过（SSE 超时 + 60s）的超时任务，再 `XREADGROUP` 阻塞读取新任务（每次 1 条）；异常退避 1s，NOGROUP（消费组丢失，如 Redis 清库）时重建后继续。
2. **执行**（executeTask）：抢执行锁 `ai1:session:task-lock:{messageId}`（看门狗续期）→ `TenantUtils.execute(tenantId)` 还原租户（存在租户才携带；**禁止 executeIgnore**，会跨租户读取）→ 消息不存在 / 已回填终态（补齐缺失的 error、done）/ 已有结果流（接管任务不重跑，按中断收尾保留部分内容）三种短路 → 否则登记 RunContext 并生成。
3. **生成**（generate）：
   1. 重新校验会话存在、Agent 对会话用户仍可用（生成可能发生在其他节点）；模型取**会话改选的 modelId 优先**，否则 Agent 默认 provider+model，均需 `validateChatModel` 开启且为对话类型。
   2. 系统指令：Agent 未配置时用默认模板替换 `{agentName}` 占位；开启长期记忆时合入用户在该 Agent 下的记忆（`AiMemoryTool`）。
   3. 工具：各 `AiToolProvider`（Skills、MCP、知识库、联网等）按 Agent 绑定与会话用户装配，单个提供方失败跳过不阻断；`AiToolCallbackRecorder.wrap` 统一记录工具调用（`maxCallsPerReply` 默认 20 达到上限后拒绝继续调用）。
   4. 消息：系统指令 + `buildHistoryMessages`（按 `history.max-tokens` 默认 24000 的 Token 预算从最早整轮开始丢弃，`maxMessages` 默认 200 限单次查询量；跳过未完成的助手占位；只回放正文分块，思考与工具过程不进上下文）+ 当前提问 + 附件消息（图片附件一律以 URL 形式作为 `Media` 随消息发送、由供应商读取，不再预下载也不再判断模型图片输入模态；非图片附件读取为文本，`<Attachment>` 模板包裹，单个读取失败跳过）。
   5. 思考参数：模型未配置思考为空；档位不适配当前模型时**降级为不思考**不报错（会话切换模型后档位可能失效）。思考参数不绑定在 ChatModel 客户端上，随本次请求的 ChatOptions 发送（DeepSeek 族平台整体作为 `DeepSeekChatOptions` 的 extraBody）。
   6. 流式会话：一次生成写一行请求日志（biz_id 指向助手消息，requestId 与 `ai1_request_log.request_id` 一一对应），`AiRequestLogAdvisor` 在 ChatClient 内逐轮采集用量；每 chunk 经 `AiSessionMessagePartBuffer#appendDelta` 增量写入结果流。
   7. 结束后下发 usage 事件（实际模型与 Token 用量）。
4. **收尾**（finishMessage）：统一「先回填终态、再补 error（可选）、最后 done」；每次写入前 `checkTaskLock` 校验执行锁归属（增量回调可能在模型线程执行，按 worker 线程编号校验），失去执行权的旧 worker 不再改动消息或结果流。

**容错链路**:

| 场景 | 兜底机制 |
|------|---------|
| 任务投递失败 | `failSubmittedMessage` 仅把仍 GENERATING 的占位按条件回填 FAILED |
| SSE 连接断开 / 刷新 | 前端按 stream 事件的 messageId + lastEventId 调 resume-stream 重放结果流，不重新生成 |
| worker 执行中实例宕机 | consumeLoop 每 60s reclaimTasks 认领 PEL 中空闲超阈值的任务，接管后不重跑、按中断收尾 |
| 转发临近超时且结果流不存在 | 判定任务丢失，回写 FAILED 并下发 error「生成任务已丢失，请重新发送」 |
| 孤儿生成（无结果流、无 worker） | 长期记忆归档前置 `failStaleMessage` 按超时（SSE 超时 + 60s）抢锁收尾，避免永久阻塞归档水位线 |
| 人工停止 | 停止意图 + Topic 广播跨节点中断，保留部分内容置 STOPPED 只写 done |
| 回填成功但 XACK 失败 | 接管时 `completeTaskResult` 补齐缺失的 error / done 后确认，不再调用模型 |

---

## 4. SSE 事件协议（AiSessionStreamEventEnum）

send-stream / resume-stream 共用同一套事件，事件 **data 均为 JSON 字符串**，事件 **id 为结果流条目编号**（`毫秒时间戳-序号`），前端保存最后一个 id 作为 lastEventId 续传：

| 事件 | 名称 | data 内容 | 说明 |
|------|------|----------|------|
| stream | 结果流标识 | 助手消息编号 | 连接建立时首先下发，前端以此锚定续传的 messageId |
| delta | 文本增量 | `{partId, partType, text}` | 正文（text）/ 思考（reasoning）增量，按 partId 追加，未见过则新建 |
| part | 分块整体替换 | 完整 Part（目前只用于 tool） | 按 id 替换，未见过则追加；工具调用入参脱敏、有上限 |
| refs | 引用来源 | `{chunks, webSearchPages}` | 当前完整的去重集合，**替换语义**；知识库段落按编号、网页按 URL 去重 |
| usage | 用量与模型 | `{modelId, model, inputTokens, outputTokens, totalTokens}` | 生成结束后下发实际模型与 Token 用量 |
| ping | 空闲心跳 | `""` | 结果流无新事件时保活；worker 生成开始前先写一条，长思考无增量时续传不会误判任务丢失 |
| done | 生成结束 | `{status}` | 终态事件，连接正常结束 |
| error | 生成失败 | 错误提示 | 终态事件，连接异常结束 |

**关键约定**:

1. 消息正文、思考、工具过程统一保存在 `AiSessionMessageDO.parts`（JSON 分块数组，type：text / reasoning / tool），**不再有单独的正文列与思考列**；Part 内 ToolCall 展示数据已脱敏、有上限，不能用来回放模型的工具历史。
2. 内容分块缓冲（`AiSessionMessagePartBuffer`）切段规则：text、reasoning 与上一分块同类型时追加，否则新建；工具调用总是新建分块。展示预算：工具展示合计与思考合计各 32000 字符，超出后不再展示（思考截断标记「…（思考过长，已截断）」）。所有修改与事件下发在同一把锁内，保证结果流事件顺序与分块顺序一致；冻结（停止 / 结束）后不再接受修改，仍在执行的工具状态改 UNKNOWN（40 结果未知）。
3. done / error 为终态（isTerminal），驱动连接结束；人工停止只写 done、节点停机中断写 error（「生成任务已中断，请重新发送」，保留部分内容置 FAILED）。
4. `TERMINATED_NOTICE`（本条回复已被人工终止）只用于运行上下文区分停止原因，**不写入正文**；`FAILED_NOTICE`（本条回复生成失败，不拼接原始异常）作为 error 事件 data 下发；`TRANSPORT_ERROR_MESSAGE`（会话连接异常，请刷新后重试）仅表示转发异常，后台生成不受影响可刷新后续传。

---

## 附：本域错误码汇总（ErrorCodeConstants，1_040_020 段）

| 错误码 | 说明 | 触发点 |
|-------|------|--------|
| 1_040_020_000 | 会话不存在 | `validateSessionMy` 对「会话不存在或非本人」统一抛出（防越权探测），覆盖全部用户侧端点 |
| 1_040_020_100 | 会话消息不存在 | resume-stream 校验消息不存在或非 assistant 角色时抛出 |
| 1_040_020_101 | 上一条回复仍在生成中，请稍后再发送 | send-stream 的快速检查与 createRoundMessages 行锁内复查 |
| 1_040_020_102 | 读取图片附件({})失败，请重新上传后重试 | 已定义、当前不再抛出（v2026.12 起图片附件改为 URL Media 直传，不再预下载） |
| 1_040_020_103 | 当前 Agent 未开启联网搜索 | send-stream 请求 webSearch=true 但 Agent `webSearchEnabled` 非 true |

**关联域错误码**（会话链路向上游传播）：

| 错误码 | 说明 | 触发点 |
|-------|------|--------|
| 1_040_019_000 | Agent 不存在 | create-my / send-stream 校验、worker generate 第 1 步 |
| 1_040_019_001 | Agent({})已停用 | `validateAgentUsable` 状态校验 |
| 1_040_019_002 | Agent({})不可用：不存在或无权使用 | `validateAgentUsable` 可见性校验 |
| 1_040_001_000 | 模型不存在! | update-model-my 校验、worker 模型解析 |
| 1_040_001_011 | 所选模型不是对话模型 | update-model-my / worker 的 `validateChatModel`；worker 阶段异常统一按失败收尾，客户端 error 事件只收到通用提示「本条回复生成失败」，具体信息仅记日志 |

模块错误码段号说明：ai1 模块统一使用 1_040_000_000 段，本域占用会话 1_040_020_000 起、会话消息 1_040_020_100 起两个子段。

## 相关文档

- [api-agent.md](api-agent.md) — 长期记忆（会话开启记忆后注入上下文，归档 Job 依赖消息水位线；记忆域文档已并入 Agent 域）
- [data-model.md](data-model.md) — `ai1_session` / `ai1_session_message` 表结构与 ER 关系

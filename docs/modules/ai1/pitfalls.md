# 注意事项与已知坑点

> 使用 ai1 模块（yudao-module-ai1-springai）时的常见问题、易踩坑点与最佳实践。基线为 upstream v2026.11 合并后源码；除特别说明外，源码路径均相对 `yudao-module-ai1-springai/src/main/java/cn/iocoder/yudao/module/ai1/`。

## 1. 分支与构建

### 1.1 模块代码是 jakarta 命名空间（Boot 3 风格），在本仓库 JDK8 分支保持未启用

**现象**: 根 `pom.xml` 为 `2026.11-jdk8-SNAPSHOT`（Spring Boot 2.7.18 / Spring Framework 5.3.39 / javax 栈），而模块内 192 个文件全部 import `jakarta.validation` / `jakarta.servlet`，且 spring-ai 版本为 `cn.iocoder.spring-ai` 重定位 BOM `2.1.0-jdk8-preview-20261119`。模块在 `yudao-server/pom.xml` 中注释未启用。

**后果与解决**: 在 Boot 2.7 运行时下，VO 上的 jakarta 校验注解不会被 hibernate-validator 6（javax 体系）识别，参数校验**静默失效**（历史上旧 ai1 版本 javax/jakarta 混用即此坑，现在整模块 jakarta 化后更隐蔽）；Spring MVC 5.x 也不识别 jakarta `@Valid`。启用模块前必须确认运行分支与 Boot 3.x / jakarta 栈匹配，不要在 JDK8 分支直接取消注释上线；新增代码统一使用 jakarta 命名空间，不要引入 javax.validation。

### 1.2 MCP starter 不能用 webflux 变体

模块 pom 明确注释：项目是 SpringMVC 而非 WebFlux，引入 `spring-ai-starter-mcp-server-webflux` / `mcp-client-webflux` 会导致 SSE Server 失效。只能用 `-server-webmvc` 与 `-client`。

## 2. 会话流与 SSE 相关

### 2.1 Redis Stream 必须用 Redisson 原生 RStream + StringCodec

`AiSessionStreamRuntime` 类注释【关键约定】：① 项目 RedisTemplate 的 JSON 序列化会破坏 Stream 字段（字段按纯字符串存取）；② Spring Data `opsForStream` 在阻塞读无数据时抛 ClassCastException，且阻塞超时会占满连接池。扩展任务流/结果流必须沿用 `redissonClient.getStream(key, StringCodec.INSTANCE)`；SSE data 统一 `JsonUtils.toJsonString` 后发送（含换行文本会被 SSE 协议按行切分导致前端错乱）。

### 2.2 worker / 回调线程无登录上下文：租户用 TenantUtils.execute 还原，禁止 executeIgnore

消费线程与 SSE 转发线程脱离 HTTP 请求，`TenantContextHolder` 无值；投递任务时存在租户才携带 tenantId，worker 用 `TenantUtils.execute` 还原（executeIgnore 关闭租户过滤会跨租户读取）。同样地，思维导图/写作等在 Flux 回调里落库的代码必须用 `TenantUtils.execute(requestLog.getTenantId())` 补租户（AiWriteServiceImpl#finishWrite），否则多租户更新失败。

### 2.3 执行锁校验传 worker 线程编号，而非当前线程

流式增量回调可能在 Spring AI 的模型线程执行。`AiSessionStreamRuntime#checkTaskLock` 显式接收 workerThreadId 做锁归属校验，worker 侧每步写库/写流前校验，失去执行权的旧 worker 不再写消息或结果流。自己实现「执行权校验」时，锁归属一律用发起执行时的线程编号判断，不要在回调里用 `Thread.currentThread()`。

### 2.4 回填先于 done；XACK 在成功路径末尾

数据库回填与结果流写入非同一事务，worker 可能两者之间退出：回填成功后才写 done，保证前端收到 done 时能读到完整消息；XACK 失败靠终态补偿补齐 error/done。补偿用 `updateByIdAndStatus` 条件更新（仅 GENERATING 时置 FAILED），避免覆盖 worker 已回填的终态；XACK 不能放 finally 无条件确认。

### 2.5 同一会话并发发送靠行锁串行化

快速检查只是预检；真正的防重是 `touchSession` 行锁 + `createRoundMessages` 事务内复查（AiSessionMessageServiceImpl L155-181），并发时后到者由行锁保证返回 `1_040_020_101`（SESSION_MESSAGE_GENERATING）。`getSelf()` 经 SpringUtil.getBean 取代理调 createRoundMessages 解决自调用 @Transactional 失效——同类内新增事务/异步方法必须沿用 getSelf() 模式（该模式在 drama/asset、speech、music 等多个域同样存在）。

### 2.6 置空 / 清空字段必须显式 SET，不能用 updateById

会话换模型后置空 modelId 回退 Agent 默认，必须用 `AiSessionMapper#updateModelId` 的 LambdaUpdateWrapper 显式 SET；`updateTitleAndPinned` 显式写 pinnedTime（取消置顶清空）。MyBatis-Plus `updateById` 忽略 null 字段，无法置空。同类的还有 MCP 保存（updateForSave）、模型保存（updateForSave 把 OCR 归一 null 字段同条 UPDATE 置空）。

### 2.7 resume-stream 不校验消息状态，结果流过期即无法续传

resume-stream 只校验消息存在、assistant 角色、会话归属。已结束的消息按结果流剩余内容重放；结果流 TTL（默认 3600s）过期后断线续传失效。前端应尽快重连或走消息列表回放。

### 2.8 历史上下文只回放正文分块

buildHistoryMessages 跳过 GENERATING 占位、思考与工具过程分块，按 `yudao.ai1.session.history.max-tokens`（默认 24000，CHARS_PER_TOKEN=2 估算）从最早整轮丢弃。给消息新增会影响模型的分块类型时必须同步调整此处。思考档位在会话切换模型后不适配时只降级不报错（降级为不思考）。

## 3. Agent 与长期记忆

### 3.1 草稿解析不剥离代码块围栏

AiAgentServiceImpl L217 注释明确「不再剥离代码块围栏」：模型输出带 ``` 围栏时 `JsonUtils.parseObject` 直接失败抛 `1_040_019_009`（AGENT_DRAFT_GENERATE_FAIL）。适配新对话模型时需确认其严格输出纯 JSON。

### 3.2 记忆正文上限双处校验，可能不一致

VO 的 `@Size` 写死 2000（YudaoAiProperties.Memory.DEFAULT_MAX_LENGTH），Service 端 validateContentLength 用可配置 `yudao.ai1.memory.max-length`（AiAgentMemoryServiceImpl L193）。把配置调大到 2000 以上时仍会被 VO 校验拦截；调整上限需两处同步。

### 3.3 记忆水位线并发约定

清空记忆的「水位线只增不减」靠 SQL CASE WHEN（AiAgentMemoryMapper#updateContentAndLastMessageIdMax）；归档写入按「编号+原水位线+原正文」条件更新（正文为空需 IS NULL 分支），影响行数=0 即放弃。无锁、极少数并发首次插入会产生重复记录（源码注释承认，读取时 selectFirstOne 取一条兜底）。人工改正文不影响水位线，删除为逻辑删除、之后由历史对话重新生成。

### 3.4 权限语义两处判断，漏一处出现不一致

可见性/可用性校验走 `PermissionCommonApi#hasAnyPermissions(userId,...)`（AiAgentServiceImpl L289），而 Controller 端 get-my 用 securityFrameworkService.hasPermission 判断当前登录人。修改权限模型时两处必须同步，否则出现「控制台权限用户在 get-my 看得到 systemPrompt 但 isAgentVisible 判不可见」之类不一致。

### 3.5 预留错误码与参数覆盖

`1_040_019_008`（AGENT_PRESET_QUESTION_INVALID）与 `1_040_019_010`（AGENT_USED_BY_SESSION）当前无调用点（预设问题改由 VO 的 @Size + @AssertTrue 校验）。market-page 复用 AiAgentPageReqVO 并强制 `setUserId(null)+publicStatus(true)+status(ENABLE)`，前端传这三个参数会被覆盖（AiAgentController L110）。

## 4. 知识库相关

### 4.1 文档表继承 BaseDO 无租户列

`AiKnowledgeDocumentDO` / `AiKnowledgeDocumentImageDO` 继承 BaseDO，租户隔离完全依赖经 AiKnowledgeDO 的链路校验。直接按 documentId 查文档不经过知识库时注意租户过滤缺失，禁止在管理端之外暴露「仅按 documentId」的查询。

### 4.2 导入提交依赖 Redis 锁 + 自代理

`AiKnowledgeDocumentServiceImpl#getSelf` 自代理使 @Transactional 的 importDocuments 生效；Redis 知识库级导入锁在事务提交后才释放。锁内流程是「判重 + 核对预期 + 入库」，批内重复只导第一份、REJECT 整批拦截。

### 4.3 处理中判定带心跳超时，抢占用 CAS

PARSING/PROCESSING 且 updateTime 超过 `yudao.ai1.knowledge.document-process-timeout`（默认 30 分钟）视为任务丢失，允许重试/删除；rechunk/reprocess 用 CAS markPending 抢占。直接 update 状态会绕过并发防护，必须走 `markPending + updateByIdAndProcessStatusInOrUpdateTimeLt`。

### 4.4 向量模式不维护全文索引；索引删除在事务提交后执行

VECTOR 模式的新分段写入/重建只在 KEYWORD/HYBRID 且 ES 可用时执行，失败仅 warn 由索引状态与重建兜底；切换到全文/混合靠 updateKnowledgeMy 触发全量重建。分段删除/更新的向量与全文索引删除在事务提交后执行（IndexService 本类不开事务，KeywordIndexer 在 afterCommit 执行）——不要把 ES/向量库写入包进 DB 事务。

### 4.5 写向量前 metadata 必须 toString

部分 VectorStore 实现（如 Qdrant）不支持 Long 类型 metadata：knowledgeId/documentId/chunkId 必须 `toString` 后写入（writeVectors 内注释）。

### 4.6 智能分段实际调用对话模型计费；召回失败一律降级

split-estimate 端点专门用于预估调用次数，文档上应提示用户会产生模型调用费用。召回测试/检索链路「任何失败都降级为保持输入顺序」（重排失败保序、混合单路失败标记 degraded），不会抛错中断；diagnostics.costMs 是同步 Map（两路并行写入）。相似度阈值只过滤向量路。

### 4.7 覆盖导入与图片保存的已知容忍行为

覆盖导入的旧文档删除失败会保留 replaceDocumentId 以便重试（旧文档与新文档同时存在直到删除成功）；文档图片保存与 OCR 无事务，单图失败跳过仅 warn；OCR 空串表示「已识别过无文字」，null 才会重试。

## 5. 模型 / 供应商相关

### 5.1 apiKey 防覆盖已内置，但平台变更会级联

`isApiKeyUnchanged`（AiCommonUtils L70）把「空值或等于原密钥脱敏值」都视为不修改——前端原样回传脱敏值不会覆盖密钥（与旧版「回传脱敏值存成废密钥」不同）。但供应商**平台变更会级联改其下所有模型的 platform**（AiModelProviderServiceImpl L124-126），且模型保存时又强制平台与供应商一致（1_040_001_018）。

### 5.2 模型 providerId 与 type 不可修改；删除有互锁

providerId/type 不可改（1_040_001_010 / 1_040_001_016）；模型被 Agent（1_040_001_013）或知识库（1_040_001_015）使用时禁止删除，供应商下有模型禁止删除（1_040_000_003）。模型归一 null 字段（OCR 温度/maxTokens/输入模态、未配置思考档位）必须走 updateForSave 置空，普通 updateById 不会生效。

### 5.3 连通问题看服务端日志，不看接口返回

模型验证 / 供应商连通测试失败 message 均经脱敏与限长（TEST_MESSAGE_MAX_LENGTH=300，异常只回传类名），排查需看服务端日志。拉取远程模型要求供应商已配 url（1_040_000_006）；值含 `{session}` 占位符的 Header 在探测请求中被跳过。

## 6. 多模态生成通用

### 6.1 终态只走「仍为生成中」条件更新，超时兜底时间按域不同

所有状态更新带 whereStatus 条件（updateByIdAndStatus / updateByIdAndStatusAndAttempt），迟到回调、迟到结果、超时 Job 互不覆盖；直接 updateById 会破坏该保证。超时兜底：图片 10 分钟、音乐 30 分钟、视频 60 分钟、PPT 30 分钟且要求期间无进展（update_time 未变化）、语音无 taskId 10 分钟 / 有 taskId 24 小时、短剧 60 分钟（AiDramaSyncJob）。

### 6.2 生成提交不用事务包远程调用；视频先校验再插记录

图片/Music/Midjourney：先插记录再提交服务商，提交失败保留记录置 FAIL 供前端看原因；视频：先本地构建校验请求、不通过不插记录。新增生成域时二选一并注明，避免「远程调用在事务里长时间占连接」与「记录丢失无因可查」两类问题。

### 6.3 Midjourney 回调是 @PermitAll + @TenantIgnore 免登录入口

`/ai1/image/midjourney/notify` 仅按 taskId 匹配记录；回调归属多个 providerId（不同租户中转复用同一任务编号）时直接忽略，交给 AiMidjourneySyncJob 按密钥同步——日志「属于多个 API 密钥，忽略回调」属正常行为。

### 6.4 平台限制与文件上传细节

PPT 绘图平台白名单只有 OPENAI/SILICONFLOW/ALIBABA（AiPptServiceImpl#IMAGE_PLATFORMS），且要求模型平台与密钥平台一致（1_040_012_014）；Seedream 宽高未知记 0 成功后回写，通用模型宽高必填（1_040_005_005）；上传音乐按文件内容识别 MIME（只认 audio/mpeg、audio/vnd.wave，改扩展名无效，1_040_006_010）；视频提交服务商时私有存储自动转预签名，中转/服务商需能访问该地址。

### 6.5 删除生成中记录被拒绝；SSE 错误走第一帧 error

音乐/视频/语音删除均要求任务已结束（MUSIC_STATUS_NOT_FINISHED / VIDEO_STATUS_NOT_FINISHED / SPEECH_STATUS_NOT_FINISHED），否则同步任务会把结果写回已删除的行。思维导图/写作的模型校验失败不抛异常而是返回 Flux 错误帧（SSE 第一帧 error），前端按帧处理。图片 get-my 对非本人记录返回 success(null) 而删除【我的】抛 IMAGE_NOT_EXISTS——越权表现不一致，前端分别处理。

### 6.6 PPT attempt 乐观锁

切换图片版本也会 attempt+1，前端基于旧数据并发修改收到 1_040_012_015；导出仅 SUCCESS 状态可执行；PPT 超时结算按每页是否有图，其它页都有图时回到已完成而非失败。

## 7. 语音（ASR/OCR/TTS）

- **腾讯云长文本 TTS 是异步任务**：synthesize 返回 null 表示时限内未完成，记录保持生成中靠 taskId 续查，不能重新提交；等待时限内 fetchSpeech 故意不重复查询避免重复下载转存。异步续查依赖提交时绑定的 providerId——密钥已删除或平台已变更直接置失败（仅停用仍可查）。未部署 AiSpeechSyncJob（@TenantJob）时只能靠前端轮询 getSpeechMy 的同步兜底推进。
- **错误信息分级脱敏**：非预期异常（网络异常等）消息可能含请求地址等敏感信息，只记日志、errorMessage 写通用提示；只有 IllegalState/IllegalArgument/ServiceException 消息经 sanitize 后才入库（speech/asr/ocr 三处各自实现，语义需保持一致）。
- ASR/OCR 识别接口不开事务且「成功、失败都插入」：失败也是一条 status=30 记录而非抛异常，前端按 status 判断；get-my 对非本人按「不存在」处理。
- 用户端 RespVO 不含 providerId/taskId，audioUrl 为预签名地址且生成中/失败时为 null。

## 8. 短剧相关

### 8.1 回写必须保持「状态 + 任务编号」条件

成片合成/镜头视频/出图的最终回写全部以「状态 + 任务编号」为条件（updateByIdAndComposeStatusAndTaskId 等，AiDramaProjectServiceImpl#executeCompose、AiDramaStoryboardServiceImpl#fetchStoryboardVideo）——被标记失败或重新提交后旧结果不再覆盖新一轮；改造回写逻辑时必须保持该条件。

### 8.2 越权校验统一走 validateProjectMy

新增 my 接口必须复用 validateProjectMy（对「不存在」与「非本人」抛同一 `1_040_018_000` 防探测），不要 selectById 后直接用。

### 8.3 @Async / 事务必须 getSelf()；循环依赖用 @Lazy

Service 内异步与事务方法经 getSelf()（SpringUtil.getBean 代理）调用，同包 this 调用失效；Service 间存在循环依赖，多处用 @Lazy 注入（ProjectServiceImpl 注入 Script/Asset/Storyboard/Canvas）——新增互调不要改成构造器注入。

### 8.4 幂等与结果治理

镜头视频提交 requestId + parametersHash 幂等：同号同参直接返回、同号异参抛 1_040_018_035；结果未知（超时/5xx）保持待处理由用户 resolve/confirm-fail 接管——导入视频/素材渲染会把镜头 taskId 置空串，使旧提交不能再接管。

### 8.5 剧本变更即拒绝生成

剧本修改后项目置 SCRIPT_CHANGED，生成视频/关键帧/批量提交全部拒绝（1_040_018_027）；市场接口与我的项目分页里镜头数只统计当前剧本版本分镜，历史版本分镜保留不展示。

### 8.6 流式串行与批量生成的边界

chatTasks（按项目串行）与 createTasks（按用户去重）是**内存 Map**，仅单机生效，多实例部署不跨实例。逐场拆分分镜无跨任务检查点：任一场模型调用/解析失败整体失败，重试全部重新规划；sceneNumber 以切分场次为准，不信任模型返回。关键帧可用性靠 sourceHash（提示词+参考图+道具版本的 SHA-256）判断，批量生成跳过输入未变的镜头；一键补齐图片只覆盖形象/场景/道具三类，不含镜头关键帧。

## 9. 用量与请求日志

- **查询结束时间必须截到微秒**：MySQL 绑定 23:59:59.999999999 会四舍五入到次日 0 点，导致上一周期多算（AiUsageServiceImpl L253-255）。
- **用量明细是内存分组+排序+分页**：大时间范围可能拉取大量分组；pageSize=-1 返回全部；趋势补零上限 1000 点，超出只返回有数据的时间点，前端画图需处理稀疏轴。
- **缓存命中率口径**：分子分母来自同一覆盖集合（用量完整且 cache_read ∈ [0, input]），不是单条命中率的平均；无覆盖请求时为 null。AiRequestLogRespVO 不暴露 cacheReadInputTokens，缓存命中指标只能从 /ai1/usage 聚合接口拿。
- **采集并发安全**：流式 chunk 在 Reactor 线程回调，与取消/收尾并发按 `synchronized(createReqDTO)` 单请求加锁（AiRequestLogServiceImpl#setCreateReqDTO）；落库前 errorMessage 与 responseMetadata 统一脱敏（AiSanitizerUtils）。

## 10. 通用工程约定

### 10.1 限量查询用 selectListLimitN，不拼字面 LIMIT

`BaseMapperX.selectListLimitN(wrapper, limit)` / `selectFirstOne(wrapper)` 由分页插件按数据库生成 LIMIT/FETCH FIRST/OFFSET FETCH，不执行 COUNT；`limit=0` 返回空、负数抛 IllegalArgumentException。会话消息、短剧、音乐、语音、视频等 Mapper 的限量查询均已使用；新增不要用 `QueryWrapperX.limitN` 或 `last("LIMIT ...")`，且显式排序（SQL Server 要求 ORDER BY）。原生统计 SQL（AiUsageMapper 等）须手写 `deleted = 0` 并依赖租户插件自动改写 tenant 条件；方言片段由 SqlDialectUtils 生成（`${}` 只包方言表达式，业务值一律 `#{}`），未登记的数据库产品直接抛异常。

### 10.2 个人端接口普遍无 @PreAuthorize

会话/知识库文档分段/短剧/多模态创作等「我的」端点仅登录校验，防越权靠 Service 归属校验；管理端权限标识为 `ai1:{域}:{query|update|delete|...}`。新增个人端接口必须显式做归属校验，不要默认 Spring Security 已隔离。知识库域 33 个端点仅 2 个带 @PreAuthorize（控制台 page/update-public-status）。

### 10.3 错误码段速查（ErrorCodeConstants）

供应商 1_040_000、模型 1_040_001、绘画 1_040_005、音乐 1_040_006、写作 1_040_007、思维导图 1_040_008、知识库 1_040_009（工具 1_040_010、工作流 1_040_011、PPT 1_040_012、语音 1_040_013、OCR 1_040_014、技能 1_040_015、ASR 1_040_016、视频 1_040_017、短剧 1_040_018、Agent 1_040_019、会话 1_040_020、MCP 1_040_021、长期记忆 1_040_022、跨域归属（SKILL/KNOWLEDGE/MCP NOT_OWNER、USED_BY_AGENT）1_040_023、用量 1_040_024）。旧文档引用的 `1_041_xxx` 段全部失效。

### 10.4 已删除能力勿再引用

旧版 harness 编排层（Ai1LlmChatTool / Ai1SessionStreamTool / Ai1SkillToolFactory 物化 / Ai1RagTool / Ai1McpClientTool）、controller/admin/home 首页统计包（Ai1HomeController / Ai1HomeMapper）已不存在：首页统计由用量域 `/ai1/usage` 取代；SKILL 改为 read_skill 工具回调（AiSkillToolProvider + AiSkillToolCallback，不再落盘物化到本地沙箱）；MCP 客户端逻辑并入 AiMcpToolProvider + AiMcpService#callMcpTool。对应旧文档 api-home.md 已删除、api-memory.md 已并入 api-agent.md。

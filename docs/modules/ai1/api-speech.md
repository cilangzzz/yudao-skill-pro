# 语音创作接口 (creation: asr/ocr/speech)

> creation 包下的语音子域，提供三类能力：**语音识别 ASR**（`/ai1/asr`，音频 → 文字，同步调用 Spring AI `TranscriptionModel`）、**OCR 文字识别**（`/ai1/ocr`，图片 → 文字，走 `AiModelService.getOcrModel` 构建的多平台识别模型）、**语音合成 TTS**（`/ai1/speech`，文字 → 音频，异步合成，腾讯云长文本走异步任务轮询）。三者共同模式：用户端接口（recognize/generate、my-page、get-my、delete-my）只做登录校验、按 `userId` 隔离数据；管理端接口（page、get、delete）需要 `ai1:{域}:query` / `ai1:{域}:delete` 权限并拼接用户昵称。本域含 3 个 Controller、22 个端点。

## 控制器索引

| Controller | 路径前缀 | 说明 | 端点数 |
|-----------|---------|------|-------|
| AiAsrController | `/ai1/asr` | AI 语音识别（同步识别 + 我的记录 + 管理端） | 7 |
| AiOcrController | `/ai1/ocr` | OCR 文字识别（模型列表 + 同步识别 + 我的记录 + 管理端） | 8 |
| AiSpeechController | `/ai1/speech` | AI 语音合成（异步合成 + 我的语音 + 管理端） | 7 |

---

## 1. 语音识别（AiAsrController，`/ai1/asr`）

> 同步识别：不开事务，远程调用结束后只做一次插入，成功、失败都会新增一条记录（重新识别是新的一行，不修改已有记录）。音频由前端先上传到文件服务，接口只接收 `fileUrl`。

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| `/ai1/asr/recognize` | POST | 识别音频中的语音 | 已认证 | Body: AiAsrRecognizeReqVO | CommonResult&lt;AiAsrRespVO&gt; |
| `/ai1/asr/my-page` | GET | 获得【我的】识别记录分页 | 已认证 | Query: PageParam | CommonResult&lt;PageResult&lt;AiAsrRespVO&gt;&gt; |
| `/ai1/asr/get-my` | GET | 获得【我的】识别记录 | 已认证 | Query: id (Long, 必填) | CommonResult&lt;AiAsrRespVO&gt; |
| `/ai1/asr/delete-my` | DELETE | 删除【我的】识别记录 | 已认证 | Query: id (Long, 必填) | CommonResult&lt;Boolean&gt; |
| `/ai1/asr/page` | GET | 获得识别记录分页 | ai1:asr:query | Query: AiAsrPageReqVO | CommonResult&lt;PageResult&lt;AiAsrRespVO&gt;&gt; |
| `/ai1/asr/get` | GET | 获得识别记录 | ai1:asr:query | Query: id (Long, 必填) | CommonResult&lt;AiAsrRespVO&gt; |
| `/ai1/asr/delete` | DELETE | 删除识别记录 | ai1:asr:delete | Query: id (Long, 必填) | CommonResult&lt;Boolean&gt; |

### 关键参数

**AiAsrRecognizeReqVO**:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|-----|---------|------|
| modelId | Long | 是 | @NotNull | 模型编号，必须是 ASR 类型模型 |
| fileUrl | String | 是 | @NotEmpty、@Size(max = 1024) | 音频文件地址，先上传到文件服务 |

**AiAsrPageReqVO**（继承 PageParam）: `userId`、`platform`、`status`（@InEnum AiAsrStatusEnum）、`fileName`（模糊匹配）、`createTime`（LocalDateTime[] 区间）。

**AiAsrRespVO**: id、userId、userNickname（仅管理端）、modelId、modelName、platform、model、fileName、audioUrl、status、originalText、errorMessage、duration（毫秒）、createTime、updateTime。

### 关键业务逻辑

**recognizeAsr**（`AiAsrServiceImpl`）:
1. 校验模型与其当前密钥：`modelService.validateModel` 校验模型、密钥启用状态；模型类型必须为 `AiModelTypeEnum.ASR`，否则抛 MODEL_USE_TYPE_ERROR；模型 platform 与密钥 platform 必须一致，否则抛 ASR_MODEL_PLATFORM_MISMATCH；
2. `modelService.getTranscriptionModel(provider, model)` 创建 Spring AI `TranscriptionModel`（此时不发请求），平台不支持抛 ASR_MODEL_NOT_SUPPORTED；
3. 下载音频：私有存储时通过 `fileApi.presignGetUrlQuietly(fileUrl)` 生成预签名地址后 `HttpUtil.downloadBytes` 下载；
4. 同步识别：`transcriptionModel.call(new AudioTranscriptionPrompt(...))`；音频格式、大小、采样率由各平台模型在调用前校验。异常分级处理：IllegalArgumentException（音频校验不通过）记录「音频不正确：原因」；IllegalStateException（平台返回失败，消息已脱敏）直接记录；其它非预期异常只记录异常类型到日志，errorMessage 写「识别服务异常，请稍后重试」，避免泄露请求地址等敏感信息；
5. 成功、失败都插入一条记录（`duration` 为识别耗时毫秒数），无事务，失败记录不会被回滚吞掉。

**get-my / delete-my**: `validateAsrMyExists` 校验记录存在且属于本人（不是本人的按不存在处理，抛 ASR_NOT_EXISTS），删除为逻辑删除、音频文件保留。

**管理端 page/get**: `buildAsrList` 通过 `adminUserApi.getUserMap` 批量拼接用户昵称。

### 错误码

| 错误码 | 说明 |
|-------|------|
| 1_040_016_000 | 操作失败，语音识别模型的平台（{}）与 API 密钥的平台（{}）不一致，请修改模型配置 |
| 1_040_016_001 | 操作失败，语音识别模型({})不可用：{} |
| 1_040_016_002 | 语音识别记录不存在 |

---

## 2. OCR 文字识别（AiOcrController，`/ai1/ocr`）

> 同步识别，模式与 ASR 一致；差异在于先提供「可用 OCR 模型列表」接口，且识别走 ai1 自建的 `OcrModel` 抽象（多模态大模型 / 平台 OCR API），不限制图片大小、类型，由识别服务判断。

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| `/ai1/ocr/model-list` | GET | 获得可用的文字识别模型列表 | 已认证 | 无 | CommonResult&lt;List&lt;AiModelRespVO&gt;&gt; |
| `/ai1/ocr/recognize` | POST | 识别图片中的文字 | 已认证 | Body: AiOcrRecognizeReqVO | CommonResult&lt;AiOcrRespVO&gt; |
| `/ai1/ocr/my-page` | GET | 获得【我的】识别记录分页 | 已认证 | Query: PageParam | CommonResult&lt;PageResult&lt;AiOcrRespVO&gt;&gt; |
| `/ai1/ocr/get-my` | GET | 获得【我的】识别记录 | 已认证 | Query: id (Long, 必填) | CommonResult&lt;AiOcrRespVO&gt; |
| `/ai1/ocr/delete-my` | DELETE | 删除【我的】识别记录 | 已认证 | Query: id (Long, 必填) | CommonResult&lt;Boolean&gt; |
| `/ai1/ocr/page` | GET | 获得识别记录分页 | ai1:ocr:query | Query: AiOcrPageReqVO | CommonResult&lt;PageResult&lt;AiOcrRespVO&gt;&gt; |
| `/ai1/ocr/get` | GET | 获得识别记录 | ai1:ocr:query | Query: id (Long, 必填) | CommonResult&lt;AiOcrRespVO&gt; |
| `/ai1/ocr/delete` | DELETE | 删除识别记录 | ai1:ocr:delete | Query: id (Long, 必填) | CommonResult&lt;Boolean&gt; |

### 关键参数

**AiOcrRecognizeReqVO**: `modelId`（Long，@NotNull）、`fileUrl`（String，@NotEmpty、@Size(max = 1024)，图片先上传到文件服务）。

**AiOcrPageReqVO**（继承 PageParam）: `userId`、`platform`、`status`（@InEnum AiOcrStatusEnum）、`fileName`（模糊匹配）、`createTime` 区间。

**AiOcrRespVO**: id、userId、userNickname（仅管理端）、modelId、modelName、platform、model、fileName、imageUrl、status、originalText、errorMessage、duration（毫秒）、createTime、updateTime。

**model-list 响应**: 只返回 `id`、`name`、`model`、`platform`、`description`、`iconUrl` 六个字段，**不返回密钥**。

### 关键业务逻辑

**getOcrModelList**: `modelService.getOcrModelList()` 只返回模型、API 密钥均启用且平台支持文字识别的模型；Controller 手动挑字段构建 `AiModelRespVO`，密钥不外泄。

**recognizeOcr**（`AiOcrServiceImpl`）:
1. 先下载图片：同样走 `presignGetUrlQuietly` + `HttpUtil.downloadBytes`，并用 `FileTypeUtils.getMineType(content)` 从文件头嗅探 MIME 类型（不限制大小、类型）；
2. 校验模型：`validateModel`（模型、密钥的状态、类型、平台、密钥格式）+ `modelService.getOcrModel(model.getId())` 创建识别模型；
3. 同步识别：`ocrModel.call(new OcrPrompt(new Media(mimeType, content)))`。异常分级：`OcrException`（消息已脱敏，可直接展示）记录原消息；其它非预期异常只记异常类型到日志，errorMessage 写「识别服务异常，请稍后重试」；
4. 成功、失败都插入一条记录（`duration` 为识别耗时毫秒数），无事务。

**get-my / delete-my / 管理端 page/get**: 同 ASR，`validateOcrMyExists` 校验本人所有权（OCR_NOT_EXISTS），删除为逻辑删除、图片文件保留。

### 错误码

| 错误码 | 说明 |
|-------|------|
| 1_040_014_000 | 文字识别记录不存在 |
| 1_040_014_001 | 操作失败，文字识别模型的平台（{}）与 API 密钥的平台（{}）不一致，请修改模型配置 |
| 1_040_014_002 | 平台({})暂不支持文字识别 |
| 1_040_014_005 | 文字识别配置不正确：{} |

---

## 3. 语音合成（AiSpeechController，`/ai1/speech`）

> 异步合成：generate 只校验并落一条「生成中」记录，随后 `@Async` 调用服务商；前端按返回的编号轮询 my/get-my。终态只通过「仍为生成中」的条件更新（`updateByIdAndStatus`）写入，迟到的结果不会覆盖。腾讯云长文本 TTS 原生为异步任务：提交后立即保存任务编号，时限内未完成的由 `AiSpeechSyncJob`（@TenantJob 定时任务）和前端轮询继续按任务编号查询，不重新提交。

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| `/ai1/speech/generate` | POST | 合成语音 | 已认证 | Body: AiSpeechGenerateReqVO | CommonResult&lt;Long&gt; |
| `/ai1/speech/my-page` | GET | 获得【我的】语音分页 | 已认证 | Query: PageParam | CommonResult&lt;PageResult&lt;AiSpeechRespVO&gt;&gt; |
| `/ai1/speech/get-my` | GET | 获得【我的】语音 | 已认证 | Query: id (Long, 必填) | CommonResult&lt;AiSpeechRespVO&gt; |
| `/ai1/speech/delete-my` | DELETE | 删除【我的】语音 | 已认证 | Query: id (Long, 必填) | CommonResult&lt;Boolean&gt; |
| `/ai1/speech/page` | GET | 获得语音分页 | ai1:speech:query | Query: AiSpeechPageReqVO | CommonResult&lt;PageResult&lt;AiSpeechRespVO&gt;&gt; |
| `/ai1/speech/get` | GET | 获得语音 | ai1:speech:query | Query: id (Long, 必填) | CommonResult&lt;AiSpeechRespVO&gt; |
| `/ai1/speech/delete` | DELETE | 删除语音 | ai1:speech:delete | Query: id (Long, 必填) | CommonResult&lt;Boolean&gt; |

### 关键参数

**AiSpeechGenerateReqVO**:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|-----|---------|------|
| modelId | Long | 是 | @NotNull | 模型编号，必须是 VOICE 类型模型 |
| inputText | String | 是 | @NotBlank、@Size(max = 10000) | 朗读文本，上限按模型（字符数或 GBK 字节），最多 10000 字符（应用上限：不切分、不拼接） |
| voice | String | 是 | @NotBlank、@Size(max = 64) | 音色，如 `male-qn-qingse` |
| format | String | 是 | @NotBlank | 音频格式，如 `mp3`、`wav`、`flac`、`ogg_opus` |
| speed | Double | 否 | - | 语速倍数，最多两位小数，为空时为 1 |

**AiSpeechPageReqVO**（继承 PageParam）: `userId`、`platform`、`status`（@InEnum AiSpeechStatusEnum）、`inputText`（模糊匹配）、`createTime` 区间。

**AiSpeechRespVO**: id、userId、userNickname（仅管理端）、modelId、platform、model、inputText、voice、format、speed、status（10 生成中 / 20 已完成 / 30 已失败）、audioUrl、audioSize（字节）、errorMessage、createTime、finishTime。**不返回 providerId、taskId**。audioUrl 经 `fileApi.presignGetUrlQuietly` 预签名；生成中、失败（无音频地址）时返回 null。

### 关键业务逻辑

**generateSpeech**（`AiSpeechServiceImpl`）:
1. 校验模型与其当前密钥：模型类型必须为 `AiModelTypeEnum.VOICE`（否则 MODEL_USE_TYPE_ERROR）；模型 platform 与密钥 platform 一致（否则 SPEECH_MODEL_PLATFORM_MISMATCH）；
2. `modelService.getTextToSpeechModel` 创建 `AiSpeechModel`（不发请求），平台/模型标识不支持、凭证格式不正确等配置问题在插入记录前抛 SPEECH_MODEL_NOT_SUPPORTED；
3. `speechModel.validateOptions` 由模型自身校验文本长度、音色、格式、语速，全部在付费调用之前；超限直接拒绝，不截断文本、不替换为其它值（抛 SPEECH_OPTION_INVALID）；
4. 插入「生成中（IN_PROGRESS, 10）」记录：用户、平台、模型标识、密钥编号均为提交时快照；
5. `getSelf().executeSpeech(...)`（`SpringUtil.getBean` 取代理解决 @Async AOP 生效问题）绑定当前租户（`TenantUtils.execute`）异步合成，立即返回记录编号。

**executeSpeech（异步）**:
1. `speechModel.synthesize` 只调用服务商一次、不自动重试；腾讯云长文本提交后通过回调 `updateSpeechTaskId` 立即保存任务编号（同样走「仍为生成中」条件更新）；
2. 合成线程在时限内等待结果；返回 null 表示时限内未完成，保持生成中，之后由 Job / 轮询按任务编号查询，不重新提交；
3. 成功：`saveSpeech` 先用 `AiSpeechUtils.validateAudio` 校验音频（非空、文件头与格式一致、不超过 `MAX_AUDIO_SIZE`），转存到文件服务（命名为 `speech-{id}.{ext}`，不保存服务商临时地址），再按「仍为生成中」条件更新为已完成（SUCCESS, 20，写 audioUrl/audioSize/finishTime）；条件更新影响 0 行说明已结束（如已超时置失败），不再覆盖；
4. 失败：`updateSpeechFail` 按「仍为生成中」条件更新为已失败（FAIL, 30），errorMessage 经 `buildErrorMessage` 处理——IllegalState/IllegalArgument/ServiceException 的消息脱敏后保留，其它异常只写「语音生成失败，请稍后重试」，并截断到 1024 字符。

**getSpeechMy（轮询入口）**:
1. 校验本人语音存在（不是本人的按不存在处理，抛 SPEECH_NOT_EXISTS）；已结束的直接返回；
2. 生成中的先同步一次：超过时限的置为已失败；未超时且已有任务编号的调 `fetchSpeech` 查询一次腾讯云任务结果（等待时限内由合成线程负责，不重复查询避免重复下载转存）。未开启定时任务时，前端轮询也能拿到结果。

**deleteSpeechMy / deleteSpeech**: 均要求语音已结束（`validateSpeechFinished`，生成中删除后迟到的结果会写回已删除的记录，故抛 SPEECH_STATUS_NOT_FINISHED）；只删记录，文件保留。

**同步 Job（AiSpeechSyncJob，`job/creation/speech/AiSpeechSyncJob`）**: @TenantJob 逐租户执行 `syncSpeech`：先查询生成中、已有任务编号的任务（每轮最多 200 条，使用提交时绑定的密钥——密钥已删除或平台已变更的直接置失败，只停用照常查询），单个失败保持生成中下轮重试，一直失败由超时兜底；再把超过时限的生成中记录置为已失败（无任务编号 10 分钟 SYNC_TIMEOUT，有任务编号 24 小时 TASK_TIMEOUT，与腾讯云任务结果保留时间一致）。各步异常互相独立，不影响后续步骤。

### 错误码

| 错误码 | 说明 |
|-------|------|
| 1_040_013_000 | 语音不存在 |
| 1_040_013_001 | 操作失败，语音模型的平台（{}）与 API 密钥的平台（{}）不一致，请修改模型配置 |
| 1_040_013_002 | 操作失败，语音模型({})不可用：{} |
| 1_040_013_003 | 语音参数不正确：{} |
| 1_040_013_004 | 语音还在生成中，暂不能删除 |

另：模型类型不符复用 model 域的 `MODEL_USE_TYPE_ERROR`（`AiSpeechServiceImpl` / `AiAsrServiceImpl` 校验环节抛出）。

# 短剧创作接口 (controller.admin.creation.drama)

> AI1 创作模块下的短剧制作域：从故事想法 → 剧本 → 资产（角色/场景/道具/音频）→ 分镜 → 关键帧/镜头视频 → 成片合成的全流程。共 6 个 Controller、81 个端点。个人创作接口（`my` 后缀）走登录用户归属校验（无 `@PreAuthorize`，仅「已认证」），管理端接口（项目分页/详情、公开状态、删除、生成任务）使用 `ai1:drama:*` 权限标识。成片合成走 FFmpeg 异步任务，镜头视频走「提交服务商 → Job 轮询同步 → 转存文件服务」的异步链路，画布与 3D 导演工程为带乐观锁修订号的 JSON 整体存储。

## 控制器索引

| Controller | 路径前缀 | 说明 | 端点数 |
|-----------|---------|------|-------|
| AiDramaProjectController | `/ai1/drama/project` | 项目、成片合成、短剧市场、管理 | 12 |
| AiDramaScriptController | `/ai1/drama/script` | 剧本版本、AI 生成、分镜拆分、流式生成 | 14 |
| AiDramaAssetController | `/ai1/drama/asset` | 角色/形象/场景/道具/音频/动作参考资产 | 29 |
| AiDramaStoryboardController | `/ai1/drama/storyboard` | 分镜、关键帧、镜头视频、提交记录、声音 | 18 |
| AiDramaCanvasController | `/ai1/drama/canvas` | 画布与 3D 导演工程 | 4 |
| AiDramaTaskController | `/ai1/drama/task` | 生成任务（管理员） | 4 |

---

## 1. 项目（AiDramaProjectController）

接口路径均以 `/ai1/drama/project` 为前缀。

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /create | POST | 创建项目 | 已认证 | body: AiDramaProjectSaveReqVO | Long（项目编号） |
| /update-my | PUT | 修改【我的】项目 | 已认证 | body: AiDramaProjectSaveReqVO（id 必填） | Boolean |
| /delete-my | DELETE | 删除【我的】项目 | 已认证 | query: id | Boolean |
| /my-page | GET | 获得【我的】项目分页 | 已认证 | query: name、status、composeStatus、publicStatus + PageParam | PageResult\<AiDramaProjectRespVO\> |
| /get-detail-my | GET | 获得【我的】项目详情（工作台，含剧本、资产、分镜） | 已认证 | query: id | AiDramaProjectDetailRespVO |
| /compose | POST | 合成成片（异步，前端轮询详情） | 已认证 | body: AiDramaComposeReqVO | Boolean |
| /market-page | GET | 短剧市场分页（同租户已公开、成片完成） | 已认证 | query: keyword、aspectRatio、durationType + PageParam | PageResult\<AiDramaPublicRespVO\> |
| /market-detail | GET | 短剧市场详情（成片、梗概、角色） | 已认证 | query: id | AiDramaPublicRespVO |
| /page | GET | 项目分页（短剧制作管理） | `ai1:drama:query` | query: userId、name、status、composeStatus、publicStatus、aspectRatio、createTime + PageParam | PageResult\<AiDramaProjectRespVO\> |
| /get-detail | GET | 项目详情（管理只读查看） | `ai1:drama:query` | query: id | AiDramaProjectDetailRespVO |
| /update-public | PUT | 修改项目的公开状态 | `ai1:drama:update` | body: id、publicStatus | Boolean |
| /delete | DELETE | 删除项目（管理） | `ai1:drama:delete` | query: id | Boolean |

**关键业务逻辑**：

1. **创建/修改项目**：创建时画风为空默认 `SCRIPT_TONE`（随剧本基调）、画幅为空默认 `9:16`、转场默认无转场 + 0.5 秒、状态为草稿、默认不公开。修改走 `updateForSave`，分镜技能为空时按空数组保存（有序多选，清空即不使用）。
2. **归属校验统一口径**：`validateProjectMy(id, userId)` 对「不存在」与「非本人项目」统一抛 `1_040_018_000`（短剧项目不存在），防越权探测。
3. **成片合成（compose）**：① 合成中（`AiDramaStatusEnum.isRunning(composeStatus)`）不能重复提交（`1_040_018_011`）；② 校验提交的镜头属于该项目且视频已完成（`1_040_018_012`），按提交顺序合成；③ 旁白音频须为项目的 NARRATION 类型（`1_040_018_008`）；④ 配乐按「使用分镜」换算为本次合成的镜头下标混入，本次没用到的不混入。之后记录镜头视频快照（含提交时最大镜头编号 `maxStoryboardId`，作为「提交后新增镜头」的边界）、生成合成任务编号（UUID）并置为合成中，再通过 `getSelf()` 代理 `@Async` 调 FFmpeg 合成；最终回写以「仍为合成中且仍是本次任务编号」为条件（防标记失败/重新合成后被旧结果覆盖），成功后按内容摘要转存成片。
4. **成片过期判断（composeStale）**：详情接口按项目全部版本分镜判断是否需要重新合成：镜头被删除、镜头视频被替换（videoUrl 与快照不一致）、同剧本版本新增并完成视频的镜头（按 `maxStoryboardId` 判断）、当前剧本版本已有完成视频的分镜而成片未使用该版本 → 返回对应 `AiDramaComposeStaleReasonEnum` 原因。
5. **个人端不返回公开状态**：`my-page`、`get-detail-my` 把 `publicStatus` 置 null，公开状态只由管理员在管理页维护。
6. **镜头数统计**：分页列表的镜头数只统计当前剧本版本的分镜（与详情、合成一致），成功数按 `videoStatus = SUCCESS` 计。
7. **市场接口**：只返回同租户 `publicStatus = true` 且成片已完成的项目；画幅、镜头数使用成片实际的（`composeAspectRatio`、`composeStoryboardCount`）；市场详情附加梗概与角色（取角色第 1 个形象选用的图，没有时取参考图）。
8. **公开状态管理**：只有成片已完成才能公开（`1_040_018_001`），取消公开不限制。
9. **删除项目**：`@Transactional` 级联删除资产（角色、形象、场景、视觉资产、音频、动作参考）、分镜（含视频提交记录与关键帧）、剧本、画布与 3D 导演工程，最后删项目。`delete-my` 通过代理调用使事务生效。

---

## 2. 剧本（AiDramaScriptController）

接口路径均以 `/ai1/drama/script` 为前缀。

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /update | PUT | 保存【我的】剧本（指定 id 更新版本，未指定新增版本） | 已认证 | body: projectId、id?、title、tone、outline、content、creationMode、sourceMaterial、worldbuilding、revisionNote | Long（剧本编号） |
| /list | GET | 剧本版本列表（新的在前，第一条为当前；只读不支持回滚） | 已认证 | query: projectId | List\<AiDramaScriptRespVO\> |
| /generate | POST | 根据故事想法生成剧本（同步，新增版本） | 已认证 | body: AiDramaChatReqVO（projectId、modelId?） | AiDramaScriptRespVO |
| /polish | POST | 按修改意见打磨剧本（同步，新增版本） | 已认证 | body: AiDramaScriptPolishReqVO（ChatReqVO + note） | AiDramaScriptRespVO |
| /analyze-asset-list | POST | 从剧本分析角色、场景、道具（只新增名称不重复的） | 已认证 | body: AiDramaChatReqVO | Boolean |
| /generate-storyboard-list | POST | 由剧本拆分分镜（替换当前剧本的分镜） | 已认证 | body: AiDramaChatReqVO | Boolean |
| /plan-storyboard-list | POST | 由剧本规划分镜（只返回不保存，审阅后导入） | 已认证 | body: AiDramaChatReqVO | List\<AiDramaStoryboardRespVO\>（含 planWarnings） |
| /import-storyboard-list | POST | 导入审阅后的分镜（替换当前剧本的分镜） | 已认证 | body: projectId、scriptId、storyboards（≤500 个） | Boolean |
| /generate-photography-rules | POST | 为分镜生成摄影规则（当前剧本全部分镜） | 已认证 | body: AiDramaChatReqVO | Boolean |
| /generate-acting-notes | POST | 为分镜生成表演指导 | 已认证 | body: AiDramaChatReqVO | Boolean |
| /plan-frame-list | POST | 为分镜规划关键帧（画面描述与画面焦点） | 已认证 | body: AiDramaChatReqVO | Boolean |
| /stream | POST（text/event-stream） | 流式生成（生成/打磨剧本、分析资产、拆分分镜） | 已认证 | body: type、note? + AiDramaChatReqVO | Flux\<CommonResult\<String\>\>（SSE 增量文本） |
| /create-stream | POST（text/event-stream） | 从故事想法创建项目（流式生成初版剧本，成功后创建项目） | 已认证 | body: AiDramaScriptCreateReqVO（项目设置 + 故事想法） | Flux\<CommonResult\<AiDramaScriptCreateRespVO\>\>（最后一条返回项目编号） |
| /stream-resume | GET（text/event-stream） | 接续流式生成（先重放已生成内容） | 已认证 | query: projectId | Flux\<CommonResult\<String\>\> |

**关键业务逻辑**：

1. **剧本版本化**：保存时指定 id 更新该版本、未指定新增版本（来源 MANUAL）；当前剧本的正文/大纲/基调/世界观变化时项目置为「剧本已变更」（`AiDramaProjectStatusEnum.SCRIPT_CHANGED`），需重新拆分分镜；修改历史版本不影响当前分镜。字段未传视为不修改。
2. **同项目串行**：所有对话生成为前先检查内存中 `chatTasks`（key 为项目编号），存在进行中的流式任务即抛 `1_040_018_021`（该项目正在{}）；从想法创建项目用 `createTasks` 按用户去重，抛 `1_040_018_040`。
3. **拆分分镜的逐场并行规划（planStoryboards）**：按场次标题正则（「第一场」「场景 1」「内景/外景」「1-2 日 内 车厢」等）切分剧本；识别不出多场时整部一次拆分，否则逐场构建提示词（带本场角色——按名称/别名出现在本场原文或上一场结尾 1000 字内、时长预算——标题「预计 N 秒」或按原文长度分配 120 秒、上一场结尾）在弹性线程中并行（最多 3 场并发），按原场次顺序合并，任一场失败整体失败，无跨任务场级检查点。
4. **导入分镜**：规划时的剧本须仍是当前剧本（否则参数错误「剧本已有新版本」）；镜头序号重复拒绝；替换当前剧本的分镜（连带删除关键帧、视频提交记录），项目置为「分镜就绪」。
5. **流式生成（stream）**：校验不通过直接返回一条错误 SSE；任务 Flux 逐段返回增量文本并累积，结束后在请求时的租户上下文下解析入库，入库失败追加一条错误；`cache()` 供断线续传，`flux.subscribe()` 后台订阅——前端断开不影响生成；`doFinally` 移除任务登记。`stream-resume` 重放缓存，无进行中任务时直接结束。
6. **技能注入**：项目配置的美学/导演/分镜技能（AiSkillService）以提示词前置注入，输出格式要求保持在提示词最后。
7. **错误**：模型调用/解析失败抛 `1_040_018_003`（{}失败：{}）；前置条件不满足（如拆分时剧本不存在）抛 `1_040_018_002`。

---

## 3. 资产（AiDramaAssetController）

接口路径均以 `/ai1/drama/asset` 为前缀。

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /character/create | POST | 创建角色（同时创建主形象，序号 0） | 已认证 | body: AiDramaCharacterSaveReqVO | Long |
| /character/update | PUT | 修改角色 | 已认证 | body: AiDramaCharacterSaveReqVO（id 必填） | Boolean |
| /character/delete | DELETE | 删除角色（一并删除形象、样音） | 已认证 | query: id | Boolean |
| /appearance/create | POST | 创建角色形象 | 已认证 | body: AiDramaAppearanceSaveReqVO | Long |
| /appearance/update | PUT | 修改角色形象（可修改选用的候选图） | 已认证 | body: AiDramaAppearanceSaveReqVO | Boolean |
| /appearance/delete | DELETE | 删除角色形象 | 已认证 | query: id | Boolean |
| /appearance/generate-image | POST | 生成角色形象的候选图（异步） | 已认证 | body: id（形象编号）、modelId | Boolean |
| /appearance/delete-candidate | DELETE | 删除形象的一张候选图（出图中不允许；删除前记为上一版可撤销） | 已认证 | query: id、index（从 0 开始） | Boolean |
| /appearance/undo-image | PUT | 撤销形象的上次候选图变更（只能撤销一次） | 已认证 | query: id | Boolean |
| /location/create | POST | 创建场景 | 已认证 | body: AiDramaLocationSaveReqVO | Long |
| /location/update | PUT | 修改场景（可修改选用的候选图） | 已认证 | body: AiDramaLocationSaveReqVO | Boolean |
| /location/delete | DELETE | 删除场景 | 已认证 | query: id | Boolean |
| /location/generate-image | POST | 生成场景的候选图（异步） | 已认证 | body: id、modelId | Boolean |
| /location/delete-candidate | DELETE | 删除场景的一张候选图 | 已认证 | query: id、index | Boolean |
| /location/undo-image | PUT | 撤销场景的上次候选图变更 | 已认证 | query: id | Boolean |
| /visual-asset/create | POST | 创建道具 | 已认证 | body: AiDramaVisualAssetSaveReqVO | Long |
| /visual-asset/update | PUT | 修改道具 | 已认证 | body: AiDramaVisualAssetSaveReqVO | Boolean |
| /visual-asset/delete | DELETE | 删除道具（历史版本一并删除） | 已认证 | query: id | Boolean |
| /visual-asset/generate-image | POST | 生成道具图片（已有图片先归档为历史版本；异步） | 已认证 | body: id、modelId | Boolean |
| /visual-asset/undo-image | PUT | 撤销上次出图（道具、关键帧通用：与最近历史版本互换） | 已认证 | query: id | Boolean |
| /generate-missing-images | POST | 一键补齐图片（没有图片且不在生成中的资产全部提交出图） | 已认证 | body: id（项目编号）、modelId | Integer（提交数） |
| /audio/create | POST | 上传音频（样音/旁白/配乐/参考音频；对白不能上传） | 已认证 | body: AiDramaAudioCreateReqVO | Long |
| /audio/update | PUT | 修改配乐、参考音频（名称、使用分镜、音量、起始偏移） | 已认证 | body: AiDramaAudioUpdateReqVO | Boolean |
| /audio/generate | POST | 生成音频（语音模型同步合成；有角色为样音，否则旁白） | 已认证 | body: AiDramaAudioGenerateReqVO | Long |
| /audio/select | PUT | 选用样音（记录为角色选用的样音） | 已认证 | query: id | Boolean |
| /audio/delete | DELETE | 删除音频（是角色选用样音时取消选用） | 已认证 | query: id | Boolean |
| /audio/create-music | POST | 选用 AI 音乐为配乐（须已生成成功） | 已认证 | body: projectId、musicId、storyboardIds? | Long |
| /motion-reference/create | POST | 添加动作参考视频（2~30 秒、24~60fps 的 H.264/H.265） | 已认证 | body: AiDramaMotionReferenceCreateReqVO | Long |
| /motion-reference/delete | DELETE | 删除动作参考视频 | 已认证 | query: id | Boolean |

**关键业务逻辑**：

1. **形象候选图生成链路**：先同步校验绘画模型可用（`1_040_018_010`），再记录任务编号、置为生成中，通过 `getSelf()` 代理 `@Async` 出图；形象参考图优先、其次角色参考图；回写以「状态 + 任务编号」为条件。候选图删除/撤销维护 `previousImageUrls`（上一版），只能撤销一次。
2. **一键补齐**：只提交角色形象、场景、道具（不含关键帧）中没有图片且不在生成中的资产；返回提交数量。
3. **出图撤销（visual-asset/undo-image）**：道具、关键帧通用——当前图片与最近历史版本互换，没有历史版本抛 `1_040_018_022`。
4. **音频类型约束**：上传时对白（DIALOGUE）直接拒绝（对白随镜头视频生成，`1_040_018_013`）；样音必须关联本项目角色，配乐、参考音频可设置「使用的分镜」（为空表示候选）；`update` 仅限配乐、参考音频。
5. **语音合成（audio/generate）**：校验语音模型与渠道密钥、平台一致（不一致抛 `1_040_018_014`），同步合成（异步任务型平台超时限直接报错），按内容摘要 SHA-256 命名转存，有角色时类型为 SAMPLE、否则 NARRATION。
6. **AI 音乐配乐**：音乐须为当前用户的、状态成功且有音频地址（`1_040_018_038`）；插入配乐时复制文件地址、时长，音量取 FFmpeg 默认配乐音量。
7. **动作参考校验（validateMotionVideo）**：FFprobe 读取后校验编码（h264/hevc）、时长 2~30 秒、fps 23.9~60.1、宽高 300~6000、宽高比 0.4~2.5、像素 409600~8295044（不低于 480p），不符合抛 `1_040_018_033`。
8. **删除角色**：级联删除全部形象与样音；样音删除时若为角色选用样音则清空 `sampleAudioId`（`@Transactional`）。

---

## 4. 分镜（AiDramaStoryboardController）

接口路径均以 `/ai1/drama/storyboard` 为前缀。

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /create | POST | 创建分镜 | 已认证 | body: AiDramaStoryboardSaveReqVO | Long |
| /update | PUT | 修改分镜（镜头视频生成中时不允许） | 已认证 | body: AiDramaStoryboardSaveReqVO（id 必填） | Boolean |
| /delete | DELETE | 删除分镜（连带关键帧、视频提交记录） | 已认证 | query: id | Boolean |
| /get | GET | 获得分镜（含历史剧本版本的） | 已认证 | query: id | AiDramaStoryboardRespVO |
| /list | GET | 获得剧本版本的分镜列表（只读查看历史版本） | 已认证 | query: scriptId | List\<AiDramaStoryboardRespVO\> |
| /generate-video | POST | 生成镜头视频（提交服务商后由 Job 查询） | 已认证 | body: AiDramaStoryboardVideoReqVO（id=分镜编号、modelId、resolution?、requestId?） | Boolean |
| /generate-video-batch | POST | 批量生成镜头视频（id=项目编号；未生成、已失败的逐个提交） | 已认证 | body: AiDramaStoryboardVideoReqVO（+scriptId?） | Integer（提交数） |
| /generate-frame | POST | 生成镜头关键帧（异步；有修正说明时以当前关键帧为参考） | 已认证 | body: id（分镜编号）、modelId、revisePrompt? | Boolean |
| /generate-frame-batch | POST | 批量生成镜头关键帧（一次最多 40 个） | 已认证 | body: projectId、modelId、startSceneNo、endSceneNo | Integer（提交数） |
| /use-previous-last-frame | PUT | 承接上一镜头（上一镜尾帧作为本镜起始帧） | 已认证 | query: id | Boolean |
| /render-material | POST | 素材图片渲染为镜头视频（FFmpeg） | 已认证 | query: id | Boolean |
| /import-video | POST | 导入外部视频为镜头视频（直接作为已完成） | 已认证 | body: id、fileUrl | Boolean |
| /get-voice | GET | 获得镜头的声音预览（发言角色、参考音频） | 已认证 | query: id | AiDramaStoryboardVoiceRespVO |
| /update-speakers | PUT | 设置镜头的发言角色（为空按台词自动识别） | 已认证 | body: id、characterIds?（≤10 个） | Boolean |
| /video-submission/list | GET | 获得镜头视频的提交记录（新的在前） | 已认证 | query: storyboardId | List\<AiDramaVideoSubmissionRespVO\> |
| /video-submission/resolve | PUT | 确认提交结果未知的任务编号（镜头改为生成中） | 已认证 | body: id（提交记录编号）、taskId | Boolean |
| /video-submission/confirm-fail | PUT | 确认提交结果未知的提交为已失败 | 已认证 | query: id | Boolean |
| /video-submission/use-video | PUT | 使用提交记录的视频（previous=true 恢复提交前视频） | 已认证 | query: id、previous | Boolean |

**关键业务逻辑**：

1. **镜头视频提交（submitStoryboardVideo）**：① 本地构建请求并校验（剧本未修改——项目为 `SCRIPT_CHANGED` 状态时拒绝 `1_040_018_027`）；② 请求编号幂等——同一 requestId 重复提交且参数哈希一致直接返回，不一致拒绝 `1_040_018_035`；③ 待处理时镜头任务编号先记为请求编号，后续回写以它为条件（防标记失败后重新提交被旧结果覆盖）；④ 提交明确失败记录为已失败，结果未知（超时/网络中断/5xx）保持待处理，由用户核对后 resolve 或 confirm-fail。
2. **镜头模型优先**：镜头设置了 `videoModelId` 时使用镜头的模型与分辨率，否则用请求参数；批量提交时镜头模型不可用记为该镜头已失败并继续下一个。
3. **批量关键帧上限**：一次最多 40 个（FRAME_BATCH_MAX）；跳过已有可用关键帧（出图成功且输入摘要 `sourceHash` 对应当前提示词/参考图/道具版本）、出图中、视频生成中的镜头；修正构图（revisePrompt）要求已有关键帧（`1_040_018_026`），以当前关键帧为第 1 张参考图。
4. **承接上一镜头（use-previous-last-frame）**：取同一剧本版本内序号的上一个镜头，视频须已完成（`1_040_018_023`）；尾帧优先用生成时已截取的，否则 FFmpeg 现截并回写到上一镜；写入本镜 `continuity.manualStartFrame` 并置 `useFirstFrame = true`。
5. **素材渲染/导入视频**：都要求视频不在生成中；渲染按项目画幅、镜头时长 FFmpeg 合成，导入用 FFprobe 校验（边长不超过上限、时长 > 0）；两者把镜头直接置为已完成，任务编号置为空串（使之前结果未知的提交不能再接管镜头），尾帧为最后一张素材/FFmpeg 截取。
6. **同步链路（AiDramaSyncJob 每轮）**：查询生成中、转存中的镜头视频——按生成时的模型取当前密钥（已删除则直接置失败），首帧按本次提交记录（可灵查询路径依赖创建时是否有首帧），成功先置转存中再转存视频、FFmpeg 截取尾帧，回写全部以「状态 + 任务编号」为条件；Job 同时处理超时（60 分钟）。
7. **提交记录治理**：resolve 只允许「结果未知且仍是镜头当前提交（taskId = requestId）」的记录，确认后镜头改为生成中；confirm-fail 时若镜头仍在本提交则一并置失败；use-video 支持 `previous` 恢复提交前视频或使用本次成功视频，无视频抛 `1_040_018_037`。
8. **声音**：`get-voice` 返回与生成镜头视频时一致的发言角色识别（显式设置的 `voiceSpeakerIds` 或按台词自动识别）、角色样音地址与参考音频说明；`update-speakers` 校验角色属于本项目，为空即恢复自动识别。

---

## 5. 画布与 3D 导演工程（AiDramaCanvasController）

接口路径均以 `/ai1/drama/canvas` 为前缀。

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /get | GET | 获得【我的】项目的画布（未保存过时修订号 0、文档空） | 已认证 | query: projectId | AiDramaCanvasRespVO（revision、document） |
| /save | PUT | 保存画布（修订号不一致拒绝；返回新修订号） | 已认证 | body: projectId、revision、document | Long（新修订号） |
| /get-director | GET | 获得 3D 导演工程（按画布预演节点） | 已认证 | query: projectId、nodeId | AiDramaDirectorRespVO |
| /save-director | PUT | 保存 3D 导演工程（预演节点须已在画布中） | 已认证 | body: projectId、nodeId、revision、document | Long（新修订号） |

**关键业务逻辑**：

1. **乐观锁保存**：画布每个项目一份、导演工程按预演节点各一份，文档整体存 JSON 不拆表；保存时比对修订号（未保存过为 0），不一致抛 `1_040_018_028` / `1_040_018_030`；首次保存捕获 `DuplicateKeyException` 转冲突异常；再次保存以 `updateByIdAndRevision` 条件更新，更新不到即冲突。修订号成功后 +1 返回。
2. **画布文档校验（validateCanvasDocument）**：schema=1；上限 2MB、500 节点、1500 连线；节点类型限 text/script/image/video/audio/group/previs，编号唯一（≤180 字符）、坐标有限数字；连线端点存在、不连自身、不连分组，DFS 校验无环；分组只能属于分组节点且不能嵌套。违规抛 `1_040_018_029`。
3. **导演工程校验（validateDirectorDocument）**：帧率固定 24、时长 2~60 秒、画幅 16:9 / 9:16、上限 1MB、80 个对象；对象类型（actor/box/wall/door/castle/cannon）、颜色格式、关键帧从第 0 帧严格递增；大炮 `fireFrame` 在时间轴内、`targetId` 必须指向城门/城墙；相机机位与拍摄目标不能重合、跟随对象有效；actor 动作片段按时间排列不重叠、过渡不超过片段一半；关节姿态限 18 个关节、角度 ±180。违规抛 `1_040_018_031`。
4. **画布执行不含任务提交**：保存只校验结构与上限；节点的生成剧本、出图、生成视频等调用各自业务接口，画布接口本身不提交任何任务。

---

## 6. 生成任务（AiDramaTaskController，管理员）

接口路径均以 `/ai1/drama/task` 为前缀。

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /page | GET | 生成任务分页（由各实体状态汇总） | `ai1:drama:query` | query: type?、status?、userId?、projectId?、modelId?、updateTime[] + PageParam | PageResult\<AiDramaTaskRespVO\> |
| /resubmit | PUT | 重新提交（只支持已失败；使用上次的模型） | `ai1:drama:task` | body: AiDramaTaskActionReqVO（type、id） | Boolean |
| /sync | PUT | 同步状态（只支持生成中、转存中的镜头视频） | `ai1:drama:task` | body: AiDramaTaskActionReqVO | Boolean |
| /update-fail | PUT | 标记失败（只支持进行中的任务） | `ai1:drama:task` | body: AiDramaTaskActionReqVO | Boolean |

**关键业务逻辑**：

1. **无独立任务表**：任务由角色形象（出图）、场景（出图）、视觉资产（道具/关键帧出图）、分镜（镜头视频）、项目（成片合成）五种实体的状态字段汇总；任务类型见 `AiDramaTaskTypeEnum`（APPEARANCE/LOCATION/VISUAL_ASSET/STORYBOARD/COMPOSE）。
2. **全部类型分页**：不指定类型时每类取前 `pageNo * pageSize` 条，合并后按更新时间倒序再内存分页（total 为各类之和）；指定类型直接分页（COMPOSE 不支持按模型筛选，传 modelId 返回空）。
3. **超时标记**：更新时间早于 60 分钟前的进行中任务标记 `timeout = true`；超时兜底由 `AiDramaSyncJob` → `timeoutTasks()` 统一置为失败（出图、镜头视频、成片三类）。
4. **操作按类型分发**：重新提交走各实体独立的 resubmit（找不到上次模型抛 `1_040_018_019`）；关键帧重新出图前校验镜头视频不在生成中（视频查询依赖起始帧）；同步状态仅 STORYBOARD 支持（`1_040_018_017`）；标记失败写入「管理员标记失败」原因，全部以「读取到的状态 + 任务编号」为条件更新，避免误结束新的一轮。

---

## 错误码（本域：1_040_018_xxx）

| 错误码 | 说明 |
|-------|------|
| 1_040_018_000 | 短剧项目不存在（含非本人项目的防探测口径） |
| 1_040_018_001 | 只有成片已完成的项目才能公开 |
| 1_040_018_002 | 剧本不存在，请先生成或填写剧本 |
| 1_040_018_003 | {}失败：{}（对话模型调用/解析失败） |
| 1_040_018_004 | 角色不存在 |
| 1_040_018_005 | 角色形象不存在 |
| 1_040_018_006 | 场景不存在 |
| 1_040_018_007 | 视觉资产不存在 |
| 1_040_018_008 | 音频不存在（含旁白类型不匹配） |
| 1_040_018_009 | 分镜不存在 |
| 1_040_018_010 | 操作失败，所选模型不是可用的绘画模型：{} |
| 1_040_018_011 | 正在生成中，请稍后再试（成片合成中重复提交等） |
| 1_040_018_012 | 镜头（{}）的视频未完成，不能合成 |
| 1_040_018_013 | 音频类型不正确：{}（对白不能上传等） |
| 1_040_018_014 | 音频生成失败：{}（语音模型） |
| 1_040_018_015 | 只有已失败的任务才能重新提交 |
| 1_040_018_016 | 只有进行中的任务才能执行该操作 |
| 1_040_018_017 | 只有镜头视频支持同步状态 |
| 1_040_018_018 | 选用的候选图不存在 |
| 1_040_018_019 | 找不到上次使用的模型，请用户在工作台重新生成 |
| 1_040_018_020 | 同步状态失败：{} |
| 1_040_018_021 | 该项目正在{}，请等待完成后再试（流式生成串行） |
| 1_040_018_022 | 没有可撤销的上一张图片 |
| 1_040_018_023 | 没有上一个镜头，或上一个镜头的视频未完成 |
| 1_040_018_024 | {}失败：{}（FFmpeg/FFprobe） |
| 1_040_018_025 | 请先上传素材图片 |
| 1_040_018_026 | 当前没有关键帧，不能修正构图 |
| 1_040_018_027 | 剧本已修改，请重新分析资产和生成分镜后再生成 |
| 1_040_018_028 | 画布已在另一窗口更新，请重新加载后继续编辑 |
| 1_040_018_029 | 画布无效：{} |
| 1_040_018_030 | 导演工程已在另一窗口更新，请先导出备份，再重新加载 |
| 1_040_018_031 | 导演工程无效：{} |
| 1_040_018_032 | 动作参考不存在 |
| 1_040_018_033 | 动作参考视频不符合要求：{} |
| 1_040_018_034 | 视频提交记录不存在 |
| 1_040_018_035 | 该请求编号已用于不同的视频参数，请重新提交 |
| 1_040_018_036 | 只有提交结果未知、且仍是镜头当前提交的记录才能处理 |
| 1_040_018_037 | 该提交没有可使用的视频 |
| 1_040_018_038 | AI 音乐不存在或未生成完成 |
| 1_040_018_039 | 当前剧本还没有分镜，请先拆分分镜 |
| 1_040_018_040 | 初版剧本正在生成，请等待完成后再试 |

另使用通用参数错误（`invalidParamException`，如镜头序号重复、批量关键帧超 40 个）与 `1_040_006_00x` 系列模型校验错误（MODEL_USE_TYPE_ERROR 等，见 model 域）。

## 相关 Job

- `AiDramaSyncJob`（`job/creation/drama/AiDramaSyncJob.java`，Quartz + `@TenantJob`）：每轮 `syncStoryboardVideo()`（查询生成中/转存中的镜头视频并转存，单轮上限 SYNC_LIMIT）+ `timeoutTasks()`（出图、镜头视频、成片 60 分钟超时置失败）。

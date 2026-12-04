# 知识库接口 (cn.iocoder.yudao.module.ai1.controller.admin.knowledge)

> 管理 AI 知识库的全生命周期：知识库基础信息（向量模型 / 重排模型 / OCR 模型、检索配置、解析配置、上传去重配置）与市场公开机制、文档导入（导入预览 → 去重判别 → 异步处理链路：解析 → 分段 → 向量化 → 全文索引 → 图片提取与 OCR）、分段管理（手工增删改、启停、分段预览、智能分段预估、召回测试）以及文档图片查询。共 4 个 Controller、33 个端点。
>
> **权限模型**：资源级操作（文档、分段、图片）不走 `@PreAuthorize`，统一按「知识库归属当前用户」校验（`AiKnowledgeService#validateKnowledgeOwned`）——公开库的他人与管理员都不可操作文档 / 分段 / 图片；仅控制台分页与上下架走 `@PreAuthorize('ai1:knowledge:*')`。处理链路收口在 `service/knowledge/index`（`AiKnowledgeIndexService`），检索收口在 `service/knowledge/search`（`AiKnowledgeSearchService`，管理端召回测试与会话域 `knowledge_search` 工具共用）。

## 控制器索引

| Controller | 路径前缀 | 说明 | 端点数 |
|-----------|---------|------|-------|
| AiKnowledgeController | /ai1/knowledge | 知识库：我的 / 市场 / 控制台 | 11 |
| AiKnowledgeDocumentController | /ai1/knowledge/document | 知识库文档：导入、处理、预览、删除 | 12 |
| AiKnowledgeChunkController | /ai1/knowledge/chunk | 知识库分段：增删改、启停、分段预览、召回测试 | 9 |
| AiKnowledgeDocumentImageController | /ai1/knowledge/document-image | 知识库文档图片查询 | 1 |

---

## 1. 知识库（AiKnowledgeController，/ai1/knowledge）

### 1.1 接口表

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/knowledge/my-page | GET | 获得【我的】知识库分页（服务端强制 userId=登录用户、publicStatus=null） | 已认证 | AiKnowledgePageReqVO（Query） | PageResult\<AiKnowledgeRespVO\> |
| /ai1/knowledge/create-my | POST | 创建【我的】知识库（归属登录用户，默认不公开，全文索引状态 NOT_BUILT） | 已认证 | AiKnowledgeSaveReqVO（Body） | Long |
| /ai1/knowledge/update-my | PUT | 更新【我的】知识库；公开后本人仍可更新；更换向量模型会重建向量 | 已认证 | AiKnowledgeSaveReqVO（Body） | Boolean |
| /ai1/knowledge/update-search-config | PUT | 保存检索配置（召回测试的「保存为库配置」）；searchConfig 与库配置逐字段合并，rerankModelId 为空表示关闭重排 | 已认证 | AiKnowledgeUpdateSearchConfigReqVO（Body） | Boolean |
| /ai1/knowledge/rebuild-index | POST | 重建【我的】知识库全文索引（异步，状态见 searchIndexStatus，失败可重试） | 已认证 | id（Query，必填） | Boolean |
| /ai1/knowledge/delete-my | DELETE | 删除【我的】知识库（被 Agent 使用时不能删除） | 已认证 | id（Query，必填） | Boolean |
| /ai1/knowledge/market-page | GET | 知识库市场分页（同租户、已公开且启用；只返回摘要） | 已认证 | AiKnowledgePageReqVO（Query） | PageResult\<AiKnowledgeRespVO\>（摘要字段） |
| /ai1/knowledge/simple-list | GET | 可用知识库精简列表（启用，且已公开或属于自己；用于 Agent 绑定下拉） | 已认证 | 无 | List\<AiKnowledgeRespVO\>（精简字段） |
| /ai1/knowledge/get | GET | 获得知识库详情（本人、已公开可读；管理员可读全部） | 已认证 | id（Query，必填） | AiKnowledgeRespVO |
| /ai1/knowledge/page | GET | 获取知识库分页（控制台，租户内全部） | ai1:knowledge:query | AiKnowledgePageReqVO（Query） | PageResult\<AiKnowledgeRespVO\> |
| /ai1/knowledge/update-public-status | PUT | 上架、下架知识库市场（仅管理员；上架前提：知识库启用且至少一份处理完成的文档） | ai1:knowledge:update | id、publicStatus（Query，必填） | Boolean |

### 1.2 请求/响应 VO 要点

**AiKnowledgePageReqVO**（继承 PageParam）：name（模糊）、status、createTime 区间、publicStatus（仅控制台筛选）、userId（【我的】分页由服务端写入，控制台可筛选）。Mapper 按 `likeIfPresent(name) + eqIfPresent(status/publicStatus/userId) + betweenIfPresent(createTime)`，`orderByDesc(id)`（`AiKnowledgeMapper#selectPage`）。

**AiKnowledgeSaveReqVO**：name（必填，≤100）、description（≤500）、avatar（≤512）、embeddingModelId（必填）、rerankModelId（可空）、ocrModelId（可空）、retrievalMode（必填，枚举 AiKnowledgeRetrievalModeEnum：VECTOR/KEYWORD/HYBRID）、status（必填）、searchConfig（必填）、parseConfig、dedupConfig。三组内嵌配置：

- **SearchConfig**：topK（1-100，保存时必填）、similarityThreshold（0-1，只过滤向量路）、neighborChunkCount（0-3）、recallCandidateCount（1-500，空值由 Top K 推导）、fusionStrategy（1 RRF、2 加权和）、rrfK（1-200，缺省 60）、denseWeight（0-1，缺省 0.5）、rerankCandidateCount（1-200）。
- **ParseConfig**：engine（1 内置、2 Docling）、ocrEnabled（扫描页 OCR，仅 Docling）、tableStructureEnabled（仅 Docling）、imageExtractEnabled（缺省 true）、imageOcrEnabled（缺省 false）。
- **DedupConfig**：strategy（0 不判重、1 按文件名、2 按内容、3 按文件名或内容，缺省 2）、action（0 拒绝、1 跳过、2 覆盖，缺省 0）。

**AiKnowledgeRespVO**：基础字段 + embeddingModel/embeddingModelName（按编号从模型表拼接）、rerankModel（标识快照）、searchIndexStatus（0 未构建、10 构建中、20 就绪、30 失败）、documentCount/chunkCount（仅处理完成的文档统计）、agentNames/agentCount（引用本库的 Agent）、ownerName（所有者昵称）。

### 1.3 关键业务逻辑

1. **创建 / 更新（buildKnowledge 归一化，`AiKnowledgeServiceImpl#buildKnowledge`）**：① 校验向量模型存在且 `AiModelTypeEnum.EMBEDDING`（否则 1_040_009_004）；② 检索配置 topK 必填、召回候选数与重排候选数不得小于 topK（1_040_009_005），补全缺省值（`AiKnowledgeUtils#fillSearchConfig`）；③ 解析配置 `fillParseConfig` 补缺省，开启图片 OCR 且提取图片时必须选已启用的 OCR 模型（1_040_009_003）；④ 去重配置补缺省；⑤ 重排模型校验为启用的 RERANK 模型（1_040_009_002），并冗余写入标识快照 `rerankModel`，为空时 `rerankModelId`/`rerankModel` 两列同时清空。解析引擎只校验枚举，不探测 Docling 运行状态（未启用、连接失败由解析时报错）。
2. **更新（updateKnowledgeMy）**：先校验本人的库（`validateKnowledgeOwned`，1_040_023_002），`updateById` 更新非空字段后再 `updateNullableFields` 显式置空 description/avatar/rerankModelId/rerankModel/ocrModelId；随后联动索引——更换向量模型 → `reindexKnowledgeChunkByKnowledgeIdAsync`（异步清理旧模型向量 + 重写新向量 + 全文索引重建）；未换模型但检索模式从 VECTOR 切到全文/混合 → `rebuildKnowledgeKeywordIndexAsync`。
3. **保存检索配置（updateKnowledgeSearchConfigMy）**：与库配置逐字段合并（`AiKnowledgeUtils#mergeSearchConfig`）后校验，`fillSearchConfig` 补缺省再保存；重排模型为空时显式清空两列。
4. **重建全文索引（rebuildKnowledgeIndexMy）**：向量模式不支持（1_040_009_005「向量检索模式不使用全文索引」）→ 校验 Elasticsearch 可用（1_040_009_410）→ 校验没有正在重建（1_040_009_411）→ 先置 `searchIndexStatus=BUILDING` 再后台异步重建，失败置为失败可重试。
5. **删除（deleteKnowledgeMy，@Transactional）**：校验本人的库 → 被 Agent 绑定时禁止删除（1_040_023_005，`agentService.getAgentListByKnowledgeIds`）→ 依次删文档（连带分段、向量、全文索引、图片）、删全文索引、删图片记录，最后删知识库本身（配置需在文档之后才能取到）。
6. **市场与控制台**：market-page 固定 `publicStatus=true + status=ENABLE` 且只回填摘要字段（id/name/description/avatar/userId/ownerName/retrievalMode/embeddingModelName/documentCount/chunkCount/agentCount/updateTime）；simple-list 走 `selectListByStatusAndOwnerOrPublic`（启用且「已公开或本人」）；get 走 `validateKnowledgeReadable`（console = 当前用户是否有 `ai1:knowledge:query` 权限；他人的库必须「已公开且启用」才可读，停用后仅本人和管理员可见，1_040_023_002）；update-public-status 上架前提为启用 + 至少一份 `COMPLETED` 文档（1_040_009_007），下架不受限。
7. **VO 拼接（buildKnowledgeList）**：文档数/分段数来自 `documentMapper.selectStatsList`（仅统计 `COMPLETED` 文档；不同数据库列名大小写不同，按忽略大小写读取）；向量模型名称按编号从模型表读取；所有者昵称走 `AdminUserApi#getUserMap`；agentNames 按 `AiAgentDO#knowledgeBaseIds` 包含判断筛选。

---

## 2. 知识库文档（AiKnowledgeDocumentController，/ai1/knowledge/document）

### 2.1 接口表

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/knowledge/document/page | GET | 获取文档分页（只允许本人的知识库） | 已认证 | AiKnowledgeDocumentPageReqVO（Query：knowledgeId 必填、name 模糊、processStatus） | PageResult\<AiKnowledgeDocumentRespVO\> |
| /ai1/knowledge/document/get | GET | 获取文档详情 | 已认证 | id（Query，必填） | AiKnowledgeDocumentRespVO |
| /ai1/knowledge/document/get-process-list | GET | 获取文档处理进度列表（用于轮询处理状态） | 已认证 | ids（Query，逗号分隔，必填） | List\<AiKnowledgeDocumentProcessRespVO\> |
| /ai1/knowledge/document/preview | GET | 预览文档（type：ORIGINAL 原文、MARKDOWN、SUMMARY 解析摘要，缺省 ORIGINAL） | 已认证 | id（必填）、type（可空） | AiKnowledgeDocumentPreviewRespVO |
| /ai1/knowledge/document/import-preview | POST | 导入预览：按知识库的去重配置逐个文件返回重复提示，不落库 | 已认证 | AiKnowledgeDocumentImportPreviewReqVO（Body） | List\<AiKnowledgeDocumentImportPreviewRespVO\> |
| /ai1/knowledge/document/create | POST | 新建文档（单个，被跳过时返回 null） | 已认证 | AiKnowledgeDocumentCreateReqVO（Body） | Long |
| /ai1/knowledge/document/create-list | POST | 新建文档（多个）：提交时重新复查去重；带预期时与预期不一致的文件不导入并标记 changed；不带预期时动作为拒绝且有重复则整批报错 | 已认证 | AiKnowledgeDocumentCreateListReqVO（Body） | AiKnowledgeDocumentCreateListRespVO |
| /ai1/knowledge/document/update | PUT | 更新文档（名称与分段规则；不会自动重切，重切请调用 rechunk） | 已认证 | AiKnowledgeDocumentUpdateReqVO（Body） | Boolean |
| /ai1/knowledge/document/rechunk | POST | 仅重切：沿用已解析的正文按当前分段规则重新分段；智能分段会重新调用模型 | 已认证 | id（Query，必填） | Boolean |
| /ai1/knowledge/document/reprocess | POST | 重新处理（重新解析 + 重切；处理失败后的重试同样走这里） | 已认证 | ids（Query，逗号分隔，必填） | Boolean |
| /ai1/knowledge/document/delete | DELETE | 删除文档 | 已认证 | id（Query，必填） | Boolean |
| /ai1/knowledge/document/delete-list | DELETE | 批量删除文档 | 已认证 | ids（Query，逗号分隔，必填） | Boolean |

### 2.2 请求/响应 VO 要点

- **AiKnowledgeChunkRuleReqVO**（create / create-list / update / split 的公共父类，分段规则）：chunkStrategy（1 自动、2 按分隔符、3 正则、4 智能，缺省 1）、chunkMaxTokens（1-100000）、chunkOverlapTokens（≥0，空值按切分器默认，处理后回写实际生效值）、delimiter（单个字面量，按分隔符时必填）、chunkRegex（Java 正则，正则时必填）、chunkModelId（智能分段对话模型，智能时必填）。联动校验（必填项、方式与字段匹配）在 Service 的 `AiKnowledgeChunkSplitter#validateAndNormalizeChunkRule` 中完成。
- **AiKnowledgeDocumentCreateListReqVO**：knowledgeId、expectedDedupStrategy / expectedDedupAction（预览时的去重设置，提交时核对）、list（name ≤255、url ≤1024 且 @URL、source 10 上传 / 20 远程链接、fileType、fileSize、expectedResult 预览结论、expectedMatchedDocumentId 预览命中文档）。
- **AiKnowledgeDocumentCreateListRespVO**：ids（实际创建的文档编号，含覆盖创建的新文档）+ items（逐文件 result / documentId / message / changed，与请求顺序一致）。
- **AiKnowledgeDocumentRespVO**：基础字段 + 处理状态 processStatus（0 待处理、1 解析中、2 处理中、3 处理完成、4 处理失败）、processErrorMessage、processDuration、chunkCount/imageCount/pageCount/elementCount/tableCount、contentLength/tokens/retrievalCount、contentHash、分段规则平铺字段（chunkStrategy 等 6 个）。
- **AiKnowledgeDocumentProcessRespVO**（轮询用）：id、processStatus、processErrorMessage、processDuration、chunkCount、imageCount。
- **AiKnowledgeDocumentPreviewRespVO**：ORIGINAL 返回解析后纯文本 content；MARKDOWN 返回 mdContent + mdSource（DOCLING=Docling 产出 / ORIGINAL=Markdown 源文件原文）或 mdEmptyReason；SUMMARY 返回 pageCount/elementCount/tableCount/imageCount/chunkCount/contentLength/tokens + parseSnapshot / engineMetadata / splitter。

### 2.3 关键业务逻辑

1. **归属校验（Controller 私有方法）**：单个操作 `validateDocumentOwned`（文档存在 → 所属知识库属于当前用户）；批量操作 `validateDocumentListOwned` 按入参顺序逐个校验（最先出现的缺失或越权先报错）、同一知识库只校验一次；公开库的他人与管理员都不可操作文档。
2. **导入预览（previewKnowledgeDocumentImport）**：按知识库去重配置判重（`decide`）；内容判重策略（BY_CONTENT / BY_NAME_OR_CONTENT）下先**锁外预解析**取正文 SHA-256（走解析缓存 `AiKnowledgeParseCache`，单文件解析失败不阻塞只提示 parseError）；返回值带上本次实际使用的 dedupStrategy / dedupAction，供提交时原样带回核对。
3. **判重决策（decide）**：NONE 策略直接导入；批内互相重复只导入第一份（SKIP，duplicateType=BATCH）；与库内已有文档按文件名 / 内容哈希匹配（duplicateType：NAME / CONTENT / NAME_AND_CONTENT），再按冲突动作分派——SKIP 跳过；OVERWRITE 时命中多份无法确定覆盖对象 → CONFLICT、旧文档处理中 → CONFLICT、否则 OVERWRITE（新文档处理成功后替换旧文档）；REJECT 提示移除后再提交。
4. **批量导入（createKnowledgeDocumentList）**：① 校验知识库存在 + 分段规则 `validateAndNormalizeChunkRule`；② 同一知识库经 **Redis 导入锁**（`AiKnowledgeDocumentLockRedisDAO#lockKnowledge`）串行，锁内通过代理 `getSelf()` 调用 `@Transactional importDocuments`，使「判重 + 核对预期 + 入库」在同一事务完成、方法返回即提交（REJECT / SKIP / OVERWRITE 不会被并发提交绕过）；③ 锁内先按最新去重设置复查：expectedDedupStrategy/Action 与当前设置不一致 → 整批标记 changed 不导入；REJECT 且未带预期 → 整批不提交抛 1_040_009_107，带预期则标记 changed；带预期的文件逐个核对结论与命中文档，不一致标记 changed；④ 提交后逐个文件触发 `processKnowledgeDocumentAsync(documentId, true)` 异步处理（避免异步任务读到未提交数据）。`create` 单个文档复用批量链路（单元素列表）。
5. **更新（updateKnowledgeDocument）**：校验不在处理中（处理中含超时判断见下）；分段规则按「未传字段沿用文档当前值」合并后整体校验，与当前方式无关的字段显式置空（`updateNameAndChunkRule`）；**不会自动重切**。
6. **仅重切（rechunk）与重新处理（reprocess）**：rechunk 要求文档已有解析正文（没有则请用 reprocess，1_040_009_108）；两者都先 **CAS 抢占**（`markPending`：`updateByIdAndProcessStatusInOrUpdateTimeLt`，仅当前状态为 COMPLETED / FAILED、或处理中但 updateTime 超过 `document-process-timeout` 时置为 PENDING，并发只有一个成功，1_040_009_106），reprocess 自动跳过处理中的文档、全部处理中时整批报错；随后异步执行 `processKnowledgeDocumentAsync`（rechunk=false 仅重切，reprocess=true 重新解析 + 重切）。
7. **删除（@Transactional）**：处理中文档不可删（批量时有一个处理中就整批不删）；删除顺序为分段（连带向量、全文索引、图片关联）→ 图片记录 → 文档。知识库整体删除（`deleteKnowledgeDocumentByKnowledgeId`）不再要求文档不在处理中。
8. **文档处理链路（`AiKnowledgeIndexServiceImpl#processKnowledgeDocument`，异步执行）**：状态流转 PENDING → PARSING → PROCESSING → COMPLETED / FAILED，各阶段开始前 `updateTouch` 刷新心跳（长耗时的智能分段、向量化不会被误判为任务丢失）；① 解析（needParse 时）：按 `parseConfig.engine` 分派内置（Tika/PDFBox，Markdown 源文件保留原文为 mdContent）或 Docling 独立服务（不支持的类型自动降级内置，快照记录实际引擎），落库正文、tokens、contentHash、mdContent、页数/元素/表格/图片统计与解析快照，图片上传文件服务入库（见第 4 节）；② 分段：先清理旧分段（含向量、全文索引、图片关联），文本分段 + 图片派生分段（追加在正文之后）入库并维护 chunkCount；③ 向量化（每批 10 条，metadata 写 knowledgeId/documentId/chunkId 字符串，仅启用分段）+ 全文索引写入（仅全文/混合模式且 ES 可用，失败只记录由重建兜底）；④ 完成：回写实际生效的 chunkOverlapTokens、splitter 快照、耗时，清空失败消息；覆盖导入的 `replaceDocumentId` 在此步删除旧文档，失败保留编号下次重试；⑤ 任何异常：清理分段（quietly）→ 置 FAILED + 失败消息（≤500 字符）。
9. **预览（previewKnowledgeDocument）**：type 大小写不敏感，缺省 ORIGINAL；MARKDOWN 标明来源（内置解析的 Markdown 源文件为 ORIGINAL，Docling 产出为 DOCLING），为空时给出原因（未完成解析 / Docling 未产出 / 内置解析不产出），不把纯文本冒充 Markdown（1_040_009_109）。

---

## 3. 知识库分段（AiKnowledgeChunkController，/ai1/knowledge/chunk）

### 3.1 接口表

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/knowledge/chunk/get | GET | 获取分段详情（不存在返回 null） | 已认证 | id（Query，必填） | AiKnowledgeChunkRespVO |
| /ai1/knowledge/chunk/page | GET | 获取分段分页（按文档内顺序） | 已认证 | AiKnowledgeChunkPageReqVO（Query：documentId 必填、id 精确、content 关键字、status） | PageResult\<AiKnowledgeChunkRespVO\> |
| /ai1/knowledge/chunk/create | POST | 创建分段（文档须处理完成；同步向量化 + 全文索引） | 已认证 | AiKnowledgeChunkSaveReqVO（Body：documentId 必填、content 必填） | Long |
| /ai1/knowledge/chunk/update | PUT | 更新分段内容（删除旧向量 → 更新 → 重新索引） | 已认证 | AiKnowledgeChunkSaveReqVO（Body：id 必填、content 必填） | Boolean |
| /ai1/knowledge/chunk/update-status | PUT | 启禁用分段（停用即删除向量；全文索引始终同步） | 已认证 | AiKnowledgeChunkUpdateStatusReqVO（Body：id、status 必填） | Boolean |
| /ai1/knowledge/chunk/delete | DELETE | 删除分段（事务提交后删向量、全文索引） | 已认证 | id（Query，必填） | Boolean |
| /ai1/knowledge/chunk/split | POST | 分段预览（导入第二步：按分段规则解析并切分，不落库；智能分段会调用模型） | 已认证 | AiKnowledgeChunkSplitReqVO（Body） | List\<AiKnowledgeChunkRespVO\>（临时对象） |
| /ai1/knowledge/chunk/split-estimate | POST | 智能分段调用预估（只解析、不调用模型；非智能分段为 0） | 已认证 | AiKnowledgeChunkSplitReqVO（Body） | AiKnowledgeChunkSplitEstimateRespVO |
| /ai1/knowledge/chunk/search | POST | 召回测试（searchConfig、rerankModelId、retrievalMode 只随本次请求生效，逐字段回落到库配置） | 已认证 | AiKnowledgeChunkSearchReqVO（Body） | AiKnowledgeChunkSearchRespVO |

**AiKnowledgeChunkRespVO**：id/knowledgeId/documentId/documentName/vectorId/content/contentLength/tokens/retrievalCount/status（0 启用、1 禁用）/sort（文档内从 1 起）/paragraphIndex（原文段落序号从 0 起）/source（10 文档正文、20 图片）/contentHash/createTime。

### 3.2 关键业务逻辑

1. **归属校验**：每个端点都经 `knowledgeService.validateKnowledgeOwned` 校验知识库属于当前用户（get/page/create 经分段或文档反查 knowledgeId）。
2. **创建（createKnowledgeChunk）**：文档须 `COMPLETED`（1_040_009_108）；内容 Token 数不得超过文档 `chunkMaxTokens`（`TokenCountEstimator.estimate`，1_040_009_203）；sort 取文档当前最大 sort+1，入库字段含 contentLength/tokens/contentHash(SHA-256)/vectorId 置空串/source=TEXT；随后 `indexKnowledgeChunkList` 同步向量化（仅启用分段，写向量后回写 vectorId）与全文索引。
3. **更新（updateKnowledgeChunk）**：先删除旧向量 → 更新内容/长度/tokens/contentHash → `reindexKnowledgeChunk`（启用则重新写向量，停用则删向量；全文索引始终同步写入，含 status）。
4. **启停（updateKnowledgeChunkStatus）**：先 `validateKnowledgeVectorStore` 确认向量库可用（提前失败，不更新状态）→ 更新状态 → 按更新后的状态写 / 删向量；全文索引始终同步（停用的分段带 status 写入，由 ES 端过滤）。
5. **删除（deleteKnowledgeChunk，@Transactional）**：删分段记录并刷新文档 chunkCount（按未删除分段总数含停用）；向量与全文索引删除在**事务提交后**执行（`deleteKnowledgeChunkIndexList`；知识库已不存在时仍删全文索引、跳过向量）；同时清空引用该分段的图片记录 `chunkId`。
6. **分段预览（split）与预估（split-estimate）**：按请求规则 `validateAndNormalizeChunkRule` 后解析（走解析缓存）+ 切分，不落库；split-estimate 仅智能分段返回 `AiKnowledgeSmartChunkSplitter.estimateCalls` 的预计模型调用次数（按所选模型计费，重新分段会再次调用）。
7. **召回测试（search，`AiKnowledgeSearchServiceImpl#searchKnowledgeChunk`）**：链路为「向量召回 → 全文召回 → 融合 → 重排 → 阈值 → 邻近扩展」；① 本次参数与库配置逐字段合并（`resolveSearchConfig`），候选数小于 topK 时钳制为 topK；需要融合或重排时每路召回数放大为 topK×4；② 检索模式：本次请求覆盖优先，否则库配置，缺省 VECTOR；混合模式两路**并行**（全文路只访问 ES、放独立线程池 `RECALL_EXECUTOR`，满载退化调用线程执行；向量路在当前线程），单路失败返回另一路并标记 degraded + degradeReasons，两路都失败抛 1_040_009_301；③ 只保留「分段启用 + 文档处理完成」的命中，融合前两路各自过滤失效命中；④ 融合按 fusionStrategy（RRF 平滑常数 rrfK / 加权和 denseWeight）；⑤ 重排模型（rerankModelId 本次覆盖或库配置）调用失败**降级为保持输入顺序**不抛异常；⑥ 相似度阈值只过滤向量路；⑦ 邻近扩展按 neighborChunkCount 前后各取 N 段启用正文分段（单命中上下文上限 2000 字符）；⑧ 响应带 diagnostics（各路命中数、融合/重排条数、embeddingAndVector/keyword/fusion/rerank/neighbor/total 各阶段耗时）与 effective（实际生效参数），命中图片分段（source=20）时返回图片证据列表；管理端召回测试与会话域 `knowledge_search` 工具共用本服务。

---

## 4. 知识库文档图片（AiKnowledgeDocumentImageController，/ai1/knowledge/document-image）

### 4.1 接口表

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/knowledge/document-image/list | GET | 获得文档的图片列表（按文档内顺序返回） | 已认证 | documentId（Query，必填） | List\<AiKnowledgeDocumentImageRespVO\> |

**AiKnowledgeDocumentImageRespVO**：id/knowledgeId/documentId/sort/pageNo（来源页码，PPTX 为幻灯片序号，无可靠分页的 DOCX 为空）/caption（完整图注）/figureNo/figureTitle/sectionTitle/chunkId（关联的图片派生检索分段）/ocrText/url（文件服务地址，私有存储读取时按文档权限生成临时访问地址）。

### 4.2 关键业务逻辑

1. **查询（getDocumentImageList）**：校验文档存在（1_040_009_101）+ 知识库属于当前用户——与文档、分段、召回测试一致，公开库的他人和管理员都不可访问图片。
2. **图片的产生与消费（Service 侧，`AiKnowledgeDocumentImageServiceImpl`）**：
   - **入库**：解析阶段 `saveKnowledgeDocumentImageList` 先清理旧图（重新解析以本次结果为准）、按 sort 排序后受 `yudao.ai1.knowledge.image.max-count / max-bytes` 上限裁剪；外链图片先下载再上传归档，MIME 声明不可信时按实际内容复判，非图片内容 / 超限 / 上传失败跳过并 log.warn；上传到文件服务默认目录，命名 `doc{documentId}-{sort}.{ext}`。保存与 OCR 均为长耗时远程调用，**不开事务**：文件上传成功后逐条插入，失败的图片跳过。
   - **图片派生分段**：`buildKnowledgeDocumentImageChunkList` 拼接「图注（缺省图号+图题）+ 章节标题 + OCR 文本（已包含在前文的不重复）」，上限 1000 字符，内容为空的图片不生成分段；分段追加在正文分段之后（source=IMAGE）并与图片绑定 `chunkId`。开启图片 OCR（`parseConfig.imageOcrEnabled` 且 `ocrModelId` 非空）时对未识别过的图片调用 OCR 模型回写 `ocrText`（无文字为空串表示已识别过），OCR 模型不可用 / 调用失败只记录日志、下次处理重试。
   - **清理**：文档或知识库删除时删除图片记录；分段删除时 `chunkId` 置空。

---

## 附：本域错误码汇总（ErrorCodeConstants，1-040-009 段为主）

**知识库段 1_040_009_000 / 资源归属段 1_040_023_xxx**

| 错误码 | 常量 | 说明 | 触发场景 |
|-------|------|------|---------|
| 1_040_009_000 | KNOWLEDGE_NOT_EXISTS | 知识库不存在! | 各处校验 |
| 1_040_009_001 | KNOWLEDGE_NOT_ENABLE | 知识库未启用! | 启用校验 |
| 1_040_009_002 | KNOWLEDGE_RERANK_MODEL_INVALID | 重排模型必须是已启用的重排序模型! | 保存 / 检索配置 |
| 1_040_009_003 | KNOWLEDGE_OCR_MODEL_INVALID | 开启图片文字识别时，必须选择已启用的 OCR 模型! | 保存 |
| 1_040_009_004 | KNOWLEDGE_EMBEDDING_MODEL_INVALID | 向量模型必须是已启用的向量模型! | 保存 |
| 1_040_009_005 | KNOWLEDGE_SEARCH_CONFIG_INVALID | 检索配置不合法：{} | 保存 / 重建索引（向量模式不支持） |
| 1_040_009_006 | KNOWLEDGE_PARSE_CONFIG_INVALID | 解析配置不合法：{} | 解析配置校验 |
| 1_040_009_007 | KNOWLEDGE_PUBLIC_NEED_COMPLETED_DOCUMENT | 公开前知识库必须已启用，且至少有一份处理完成的文档! | 上架市场 |
| 1_040_023_002 | KNOWLEDGE_NOT_OWNER | 只能操作自己创建的知识库 | validateKnowledgeOwned / validateKnowledgeReadable |
| 1_040_023_005 | KNOWLEDGE_USED_BY_AGENT | 知识库已被 Agent 使用，禁止删除 | 删除知识库 |

**文档段 1_040_009_1xx**

| 错误码 | 常量 | 说明 |
|-------|------|------|
| 1_040_009_101 | KNOWLEDGE_DOCUMENT_NOT_EXISTS | 文档不存在! |
| 1_040_009_102 | KNOWLEDGE_DOCUMENT_FILE_EMPTY | 文档内容为空! |
| 1_040_009_103 | KNOWLEDGE_DOCUMENT_FILE_DOWNLOAD_FAIL | 文件下载失败! |
| 1_040_009_104 | KNOWLEDGE_DOCUMENT_FILE_READ_FAIL | 文档加载失败! |
| 1_040_009_105 | KNOWLEDGE_DOCUMENT_CHUNK_RULE_INVALID | 分段规则不合法：{} |
| 1_040_009_106 | KNOWLEDGE_DOCUMENT_PROCESSING | 文档正在处理中，请稍后再试! |
| 1_040_009_107 | KNOWLEDGE_DOCUMENT_DUPLICATE | 文档重复：{} |
| 1_040_009_108 | KNOWLEDGE_DOCUMENT_NOT_COMPLETED | 只有处理完成的文档才能执行该操作! |
| 1_040_009_109 | KNOWLEDGE_DOCUMENT_PREVIEW_UNSUPPORTED | 不支持的预览类型：{} |
| 1_040_009_110 | KNOWLEDGE_DOCUMENT_OVERWRITE_CHANGED | 待覆盖的文档已变化，请重新预览：{} |

**分段与检索段 1_040_009_2xx / 3xx、kb-enh 段 4xx**

| 错误码 | 常量 | 说明 |
|-------|------|------|
| 1_040_009_202 | KNOWLEDGE_CHUNK_NOT_EXISTS | 分段不存在! |
| 1_040_009_203 | KNOWLEDGE_CHUNK_CONTENT_TOO_LONG | 内容 Token 数为 {}，超过最大限制 {} |
| 1_040_009_204 | KNOWLEDGE_CHUNK_SMART_FAIL | 智能分段失败：{}，可改用自动分段后重试 |
| 1_040_009_301 | KNOWLEDGE_SEARCH_FAIL | 知识库检索失败：{} |
| 1_040_009_401 | KNOWLEDGE_DOCLING_NOT_AVAILABLE | Docling 解析服务未启用或不可用：{} |
| 1_040_009_402 | KNOWLEDGE_DOCLING_PARSE_FAIL | Docling 解析失败：{} |
| 1_040_009_403 | KNOWLEDGE_DOCLING_FILE_TYPE_UNSUPPORTED | Docling 不支持的文件类型：{} |
| 1_040_009_410 | KNOWLEDGE_KEYWORD_INDEX_UNAVAILABLE | 全文检索服务（Elasticsearch）未启用或不可用 |
| 1_040_009_411 | KNOWLEDGE_KEYWORD_INDEX_REBUILDING | 全文索引正在重建，请稍后再试 |
| 1_040_009_420 | KNOWLEDGE_DOCUMENT_IMAGE_NOT_EXISTS | 文档图片不存在! |

**跨域引用**

| 错误码 | 常量 | 说明 | 触发场景 |
|-------|------|------|---------|
| 1_040_019_007 | AGENT_RESOURCE_NOT_ACCESSIBLE | {}({})不可用：不存在、已停用或无权使用 | Agent 绑定知识库时 `validateKnowledgeListUsable` / `validateKnowledgeListPublic` 校验 |
| 1_040_001_015 | MODEL_USED_BY_KNOWLEDGE | 模型已被知识库使用，禁止删除 | 模型域反向校验（`getKnowledgeCountByModelId` 统计向量/重排/OCR 三类引用） |
| 1_040_001_016 | MODEL_TYPE_UPDATE_NOT_ALLOWED | 模型类型不允许修改 | 模型域反向校验（同上） |

## 相关文档

- [README.md](README.md) — ai1 模块总览与文档索引
- [api-model.md](api-model.md) — 模型域（向量 / 重排 / OCR 模型配置；模型删除、改类型对本域的反向防护）
- [api-agent.md](api-agent.md) — Agent 域（绑定知识库下拉 simple-list、删除防护 1_040_023_005）
- [api-session.md](api-session.md) — 会话域（Agent 对话经 `knowledge_search` 工具复用召回链路）
- [data-model.md](data-model.md) — `ai1_knowledge` / `ai1_knowledge_document` / `ai1_knowledge_chunk` / `ai1_knowledge_document_image` 表结构与 ER 关系
- [code-patterns.md](code-patterns.md) — 知识库处理链路、Redis 导入锁 + CAS 抢占、JSON 配置字段等代码模式
- [pitfalls.md](pitfalls.md) — 已知踩坑点

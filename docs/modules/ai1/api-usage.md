# AI1 用量统计域接口 (controller/admin/usage + requestlog 包)

> AI1 平台的用量观测层：用量分析（`/ai1/usage`，消息数查会话消息表、其余指标查对话请求日志，提供汇总 / 趋势 / 多维明细 / 「我的」概览四类只读聚合）与请求日志（`/ai1/request-log`，一次业务生成尝试一行——聊天回复、写作、思维导图等，含 Token 用量、耗时、状态、响应元数据快照）。本域共 2 个 Controller、7 个端点，全部为查询接口（无写端点）；请求日志的写入由各业务链路经 `AiRequestLogAdvisor` / `AiRequestLogService.createRequestLogAsync` 异步采集，不暴露 HTTP 接口。

## 控制器索引

| Controller | 路径前缀 | 说明 | 端点数 |
|-----------|---------|------|-------|
| AiUsageController | `/ai1/usage` | 用量分析（汇总、趋势、明细、我的概览） | 4 |
| AiRequestLogController | `/ai1/request-log` | 请求日志（单条、分页、统计） | 3 |

---

## 1. 用量分析（AiUsageController）

> 消息数来自会话消息表（`AiUsageMessageMapper`，排除已删除会话），其余指标（请求、成功 / 失败 / 取消、Token、耗时、活跃用户 / Agent / 会话数、缓存命中）来自**对话业务类型**（`biz_type = CHAT`）的请求日志（`AiUsageMapper`）。汇总、趋势、明细共用同一组筛选条件 `AiUsageReqVO`。

### 接口表

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/usage/summary | GET | 获得用量汇总 | `ai1:usage:query` | AiUsageReqVO（query） | CommonResult&lt;AiUsageSummaryRespVO&gt; |
| /ai1/usage/trend | GET | 获得用量趋势（默认按日，可按小时） | `ai1:usage:query` | AiUsageReqVO（query） | CommonResult&lt;List&lt;AiUsageTrendRespVO&gt;&gt; |
| /ai1/usage/page | GET | 获得用量明细分页（按维度分组） | `ai1:usage:query` | AiUsageReqVO（query，dimension） | CommonResult&lt;PageResult&lt;AiUsageDetailRespVO&gt;&gt; |
| /ai1/usage/summary-my | GET | 获得【我的】使用概览 | 已认证（无 @PreAuthorize，不需要用量分析权限） | days（query，默认 7） | CommonResult&lt;AiUsageMyRespVO&gt; |

### 关键请求参数

**AiUsageReqVO**（summary / trend / page 共用，继承 PageParam）:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| beginTime | LocalDateTime[] | 否 | @DateTimeFormat(yyyy-MM-dd HH:mm:ss) | 时间范围：会话侧按消息创建时间，请求侧按请求开始时间 |
| agentId | Long | 否 | - | Agent 编号 |
| modelId | Long | 否 | - | 模型编号（按实际使用的模型） |
| userId | Long | 否 | - | 用户编号 |
| granularity | String | 否 | - | 趋势粒度：`day`（默认）/ `hour` |
| dimension | String | 否 | - | 明细维度：`user`（默认）/ `agent` / `model` / `date` |
| pageNo / pageSize | Integer | 是 | 同 PageParam | 分页参数；明细接口 pageSize=-1 时返回全部 |

### 关键业务逻辑

1. **汇总**（`getUsageSummary`）：两条查询合并——`usageMessageMapper.selectUsageCount`（消息数）+ `usageMapper.selectSummaryMap`（请求侧聚合）。列名按**大小写不敏感**读取（`CaseInsensitiveMap`，兼容 Oracle、达梦等返回大写列名的数据库）。`unknownUsageCount = requestCount - knownUsageCount`；**缓存命中率** = 覆盖请求的缓存读取 Token 合计 ÷ 覆盖请求的完整输入 Token 合计 × 100（保留 2 位小数，HALF_UP）——分子分母来自同一覆盖集合（`CACHE_COVERED_CONDITION`：total_tokens、input_tokens、cache_read_input_tokens 均非空且 cache_read ∈ [0, input]），不是单条命中率的平均；没有覆盖请求或分母为 0 时为 null。
2. **趋势**（`getUsageTrendList`）：
   - 时间范围缺省最近 7 天；按 `granularity=hour` 切换到小时粒度；
   - 先生成连续时间轴（`TreeMap` 保持升序）：没有数据的时间点计数补 0，缓存命中率保持为空；**时间点超过 1000 个时不补零**，只返回有数据的时间点（防超大时间范围生成大量空点）；
   - 消息侧、请求侧各查一次 GROUP BY，按时间键（按日 `yyyy-MM-dd`、按小时 `yyyy-MM-dd HH:00`）合并；有请求但用量全部未知时 Token 合计为空（不显示为 0）。
3. **明细**（`getUsageDetailPage`）：
   - 消息侧与请求侧**两组 GROUP BY 各查一次**，按分组键合并（任一侧出现的分组都计入全集）；`dimension` 非法值归一为 `user`；除按日期外，分组值为空的请求不生成分组（`isNotNull` 过滤）；
   - 排序在内存中完成：默认按消息数、请求数倒序（分组键升序兜底），按日期时按日期倒序；
   - 分页在内存中完成（`CollUtil.page`），`pageSize = -1` 时返回全部；
   - Controller 层拼接名称：批量查用户昵称（`adminUserApi.getUserMap`）、Agent 名称、模型名称，对象已删除时对应名称为空。
4. **【我的】概览**（`getUsageMy`）：
   - 只统计当前登录用户（`SecurityFrameworkUtils.getLoginUserId`）与当前租户，不接受用户编号参数；未登录（userId 为空）抛全局 UNAUTHORIZED；
   - `days` 限制在 [1, 366]，越界抛 `1_040_024_002`（USAGE_DAYS_INVALID）；
   - 复用汇总（本周期 + 上一周期会话数 / 消息数对比）、按日趋势、按 Agent 明细（只保留有消息的 Agent）；Agent 名称、头像只取当前用户可用的 Agent（`agentService.getUsableAgentList`），避免暴露已不可见的 Agent 信息；
   - **查询的结束时间截到微秒**（`truncatedTo(MICROS)`）：MySQL 绑定 `23:59:59.999999999` 会四舍五入到次日 00:00:00，导致上一周期纳入本周期零点的记录。

### 错误码（用量分析）

| 错误码 | 常量 | 说明 |
|-------|------|------|
| 1_040_024_002 | USAGE_DAYS_INVALID | 统计天数必须在 1 到 {} 天之间 |

---

## 2. 请求日志（AiRequestLogController）

> 一行对应一次业务生成尝试（一次聊天回复、一次写作、一次思维导图生成），不承诺对应每一次底层 HTTP 调用。`bizType` 见 `AiRequestLogBizTypeEnum`：1 聊天、2 写作、3 思维导图、4 Agent 草稿、5 长期记忆；`status` 见 `AiRequestLogStatusEnum`：20 成功、30 失败、40 取消。日志由业务链路经 `AiRequestLogAdvisor`（Spring AI CallAdvisor / StreamAdvisor，紧挨 ChatModel 调用之前）采集，`createRequestLogAsync` 异步落库，本 Controller 只负责查询。

### 接口表

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/request-log/get | GET | 获得请求日志 | `ai1:request-log:query` | id（query，必填） | CommonResult&lt;AiRequestLogRespVO&gt;（不存在时 data 为 null） |
| /ai1/request-log/page | GET | 获得请求日志分页 | `ai1:request-log:query` | AiRequestLogPageReqVO（query） | CommonResult&lt;PageResult&lt;AiRequestLogRespVO&gt;&gt; |
| /ai1/request-log/statistics | GET | 获得请求日志统计 | `ai1:request-log:query` | AiRequestLogPageReqVO（query，同分页筛选） | CommonResult&lt;AiRequestLogStatisticsRespVO&gt; |

### 关键请求参数

**AiRequestLogPageReqVO**（继承 PageParam）:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| requestId | String | 否 | - | 请求编号（本地 UUID，与厂商响应 id 不同） |
| userId | Long | 否 | - | 用户编号 |
| bizType | Integer | 否 | @InEnum(AiRequestLogBizTypeEnum) | 业务类型（1 聊天 / 2 写作 / 3 思维导图 / 4 Agent 草稿 / 5 长期记忆） |
| agentId / sessionId | Long | 否 | - | Agent 编号 / 会话编号（非 Session 请求为空） |
| platform | String | 否 | - | 平台 |
| modelId | Long | 否 | - | 模型编号 |
| model | String | 否 | - | 模型标识，模糊匹配 |
| status | Integer | 否 | @InEnum(AiRequestLogStatusEnum) | 状态（20 成功 / 30 失败 / 40 取消） |
| beginTime | LocalDateTime[] | 否 | @DateTimeFormat(yyyy-MM-dd HH:mm:ss) | 开始时间范围 |

### 关键业务逻辑

1. **查询**（get / page）：Mapper 查出 DO 后由 Controller 私有方法 `buildRequestLogList` 拼接用户昵称（`adminUserApi.getUserMap` 批量查询），用户不存在时昵称为空、前端展示用户编号；单条查询不存在时直接返回 null data（不抛异常）。
2. **统计**（`getRequestLogStatistics`）：统计全部匹配筛选条件的记录（不受分页参数影响）：请求总数、成功 / 失败 / 取消数、已知输入 / 输出 / 合计 Token（没有任何已知值时为 null）、完整用量条数（输入、输出、合计都已知）与不完整 / 未知条数。
3. **响应不含缓存读取 Token**：`AiRequestLogRespVO` 未暴露 `cacheReadInputTokens` 字段，缓存命中指标只在用量分析域（`/ai1/usage/*`）按聚合口径输出。
4. **写入链路（非端点，供理解字段来源）**：
   - `buildCreateReqDTO` 在调用模型前生成快照：本地 UUID requestId、请求开始时捕获的用户与租户、业务类型 / 编号、平台与模型快照；
   - 流式期间 `setCreateReqDTO` 按**单个请求加锁**（chunk 回调在 Reactor 线程、取消与收尾可能并发）合并各轮用量快照：多轮模型调用（如工具调用后继续生成）输入 / 输出 Token 累加，合计由 getter 按二者计算；缓存读取只在**每一轮**的完整输入、输出、缓存读取都明确返回且落在 [0, 该轮输入] 时才汇总，否则为 null（不按 0 处理）；响应元数据按非空值合并（generations 按 index 合并、快照错误去重）；
   - `createRequestLog`（`@Async` + `REQUIRES_NEW` 独立事务）：结束时间在后台写入时记录（耗时可能含线程池排队时间）；缓存读取只在用量完整且为输入子集时落库；落库前统一脱敏（errorMessage、responseMetadata 中的 apiKey / Authorization / Bearer / MCP headers 等秘密值不得明文落库）；异步结束时无登录上下文，创建者 / 更新者使用请求开始时捕获的用户，插入按请求开始时捕获的租户执行。

### 错误码（请求日志）

本域查询接口无专属业务错误码（单条不存在返回 null data，不抛异常）；写入链路校验失败复用模型域错误码（见 [api-model.md](api-model.md)）。

---

## 相关文档

- [README.md](README.md) — ai1 模块索引（模块概述、核心功能、API 索引、依赖关系）
- [api-model.md](api-model.md) — 模型域（请求日志按模型快照采集平台与模型标识）
- [api-session.md](api-session.md) — 会话与消息（用量分析的消息数来源、bizType=CHAT 的产生方）
- [api-agent.md](api-agent.md) — Agent 管理（请求日志的 agentId 来源；bizType=MEMORY 为长期记忆链路）
- [data-model.md](data-model.md) — 数据模型详情（`ai1_request_log` 表结构）
- [code-patterns.md](code-patterns.md) — 代码模式与扩展指南
- [pitfalls.md](pitfalls.md) — 注意事项与已知坑点

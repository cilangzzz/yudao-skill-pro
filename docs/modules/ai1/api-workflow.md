# AI1 工作流域接口 (controller/admin/workflow 包)

> AI1 平台的工作流编排域：基于 TinyFlow 的图编排配置管理（graph JSON）与试运行执行。工作流以「标识 + 名称 + 流程图 JSON」存储，创建后可随时试运行验证编排效果；会话生成链路不直接消费本域（Agent 编排不绑定工作流），试运行是唯一的执行入口。共 1 个 Controller、6 个端点，全部为管理端接口。

## 控制器索引

| Controller | 路径前缀 | 说明 | 端点数 |
|-----------|---------|------|-------|
| AiWorkflowController | `/ai1/workflow` | AI 工作流 CRUD 与试运行 | 6 |

---

## 1. AI 工作流（AiWorkflowController）

> `AiWorkflowDO` 继承 BaseDO（平台级配置，无租户列，见 [data-model.md](data-model.md) 6.4）；graph 为 TinyFlow 编排 JSON（`dev.tinyflow:tinyflow-java-core` 1.2.6 执行）。

### 接口表

| 接口路径 | HTTP方法 | 说明 | 权限标识 |
|---------|---------|------|---------|
| /ai1/workflow/create | POST | 创建 AI 工作流 | `ai1:workflow:create` |
| /ai1/workflow/update | PUT | 更新 AI 工作流 | `ai1:workflow:update` |
| /ai1/workflow/delete | DELETE | 删除 AI 工作流 | `ai1:workflow:delete` |
| /ai1/workflow/get | GET | 获得 AI 工作流 | `ai1:workflow:query` |
| /ai1/workflow/page | GET | 获得 AI 工作流分页 | `ai1:workflow:query` |
| /ai1/workflow/test | POST | 测试（试运行）AI 工作流 | `ai1:workflow:test` |

### 关键请求参数

**AiWorkflowSaveReqVO**（create / update 共用）:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| id | Long | update 必填 | - | 工作流编号（新增时不传） |
| code | String | 是 | @NotEmpty | 工作流标识，全表唯一（重复抛 `1_040_011_001`） |
| name | String | 是 | @NotEmpty | 工作流名称 |
| remark | String | 否 | - | 备注 |
| graph | String | 是 | @NotEmpty | 工作流模型 JSON（TinyFlow 编排格式） |
| status | Integer | 是 | @NotNull | 状态（CommonStatusEnum：0 开启 / 1 停用；仅 @NotNull，无 @InEnum 枚举校验） |

**AiWorkflowPageReqVO**（继承 PageParam）:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| name | String | 否 | - | 名称，模糊匹配 |
| code | String | 否 | - | 标识，模糊匹配 |
| status | Integer | 否 | @InEnum(CommonStatusEnum) | 状态 |
| createTime | LocalDateTime[] | 否 | @DateTimeFormat(yyyy-MM-dd HH:mm:ss) | 创建时间范围 |

**AiWorkflowTestReqVO**（test）:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| id | Long | 与 graph 二选一 | 类级 @AssertTrue（「工作流或模型，必须传递一个」） | 工作流编号（按库中已存 graph 试运行） |
| graph | String | 与 id 二选一 | 同上 | 直接传入的 graph JSON（不经存在性校验，优先于 id） |
| params | Map&lt;String, Object&gt; | Swagger 标注必填 | 无校验注解 | 试运行入参变量；服务端未强制校验，缺省时传 null 交由 TinyFlow 处理 |

### 关键业务逻辑

1. **创建**（`createWorkflow`）：先 `validateCodeUnique(null, code)`（`selectByCode` 精确匹配，已存在抛 `1_040_011_001`），再插入并返回编号。
2. **更新**（`updateWorkflow`）：先 `validateWorkflowExists`（id 为 null 或记录不存在均抛 `1_040_011_000`），再校验 code 唯一（查到的记录 id 与入参 id 不同即抛 `1_040_011_001`），最后 `updateById` 全量更新。
3. **删除**（`deleteWorkflow`）：仅校验存在后 `deleteById`（逻辑删除）。**无引用校验**——源码未定义「工作流被引用禁止删除」类错误码，删除前不检查任何绑定关系。
4. **查询**（get / page）：Mapper 查出 DO 后 Controller 内 `BeanUtils.toBean` 转 RespVO；get 不存在时 data 为 null（不抛异常）；page 条件拼接见 `AiWorkflowMapper#selectPage`（name/code LIKE、status 等值、createTime between）。
5. **试运行**（`testWorkflow`，无事务）：
   - graph 取值：入参 graph 非 null 直接使用（**不校验工作流存在性**，支持未保存草稿试跑）；否则按 id `validateWorkflowExists` 后取库中 graph；
   - `parseFlowParam`：fastjson2 解析 graph，遍历 `nodes` 数组，任一节点 `type == "llmNode"` 抛 `1_040_011_002`（旧 LLM 节点已断开模型桥接，执行时缺少 LlmProvider，直接拒绝；源码留有 `TODO @lesan：可以使用 jackson` 注释）；
   - 构建 `Tinyflow` 后 `toChain().executeForResult(params)` 同步执行，返回值类型为 Object（由编排内容决定）。

### 错误码

| 错误码 | 常量 | 说明 |
|-------|------|------|
| 1_040_011_000 | WORKFLOW_NOT_EXISTS | 工作流不存在 |
| 1_040_011_001 | WORKFLOW_CODE_EXISTS | 工作流标识已存在 |
| 1_040_011_002 | WORKFLOW_LLM_NODE_NOT_SUPPORTED | 旧的大模型（LLM）节点暂无法执行，请移除后再试运行 |

---

## 相关文档

- [README.md](README.md) — ai1 模块索引（模块概述、核心功能、API 索引、依赖关系）
- [api-agent.md](api-agent.md) — Agent 编排（Agent 侧技能/MCP/知识库编排与本域相互独立）
- [api-session.md](api-session.md) — 会话与消息（会话生成的工具装配链路，不走工作流）
- [data-model.md](data-model.md) — 数据模型详情（`ai1_workflow` 表结构，6.4 节）
- [code-patterns.md](code-patterns.md) — 代码模式与扩展指南
- [pitfalls.md](pitfalls.md) — 注意事项与已知坑点

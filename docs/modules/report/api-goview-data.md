# GoView 数据查询接口 (GoViewDataController)

> 为 GoView 大屏提供数据源查询能力，支持通过 SQL 直接查询项目数据源（仅单条只读 SELECT），并提供 HTTP 查询示例接口。

## 接口路径前缀

/report/go-view/data  (Controller: GoViewDataController)

## 1. 数据查询（GoViewDataController）

### 1.1 使用 SQL 查询数据

- **路径**: POST /report/go-view/data/get-by-sql
- **权限**: report:go-view-data:get-by-sql
- **说明**: 接收前端传入的 SQL 语句，在项目配置的默认数据源上执行查询，返回数据维度（列名）与数据明细列表，供 GoView 大屏图表渲染。仅允许**单条只读 SELECT**（详见下方业务逻辑），且只支持 MySQL、MariaDB、PostgreSQL 数据库。

**请求参数 (GoViewDataGetBySqlReqVO)**:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|-----|-----|---------|-----|
| sql | String | 是 | @NotBlank | SQL 语句，如 `SELECT * FROM user`（此前为 @NotEmpty，现已改为 @NotBlank） |

**响应**: CommonResult<GoViewDataRespVO>

| 字段 | 类型 | 说明 |
|-----|-----|-----|
| dimensions | List&lt;String&gt; | 数据维度，即查询结果的全部列名 |
| source | List&lt;Map&lt;String, Object&gt;&gt; | 数据明细列表，每行为「列名 -&gt; 值」的 Map |

**业务逻辑** (GoViewDataServiceImpl):
1. SQL 加固校验（执行前逐项检查，任一不满足直接报错）：
   - SQL 长度 ≤ 100000（MAX_SQL_LENGTH）
   - 仅允许**单条** SELECT 语句：使用 Druid `WallProvider`（MySQL 用 `MySqlWallProvider`、PostgreSQL 用 `PGWallProvider`）做防火墙校验，并执行 Druid 校验后输出的 SQL
   - 禁止注释、HINT、变量赋值（COLONEQ）及 deny 函数集合中的函数
   - 不支持在多数据源本地事务（`@DSTransactional`）中执行，检测到直接拒绝（GO_VIEW_SQL_TRANSACTION_NOT_SUPPORTED 1_003_000_003）
   - 按 `connection.getMetaData().getProductName()` 判断数据库类型，仅支持 MySQL、MariaDB、PostgreSQL，否则报 GO_VIEW_SQL_DB_NOT_SUPPORTED（1_003_000_002）
2. 查询执行：MySQL/PostgreSQL 额外执行 `SET TRANSACTION READ ONLY`、`SET SQL_SELECT_LIMIT` 强化只读与行数限制；语句级 `setQueryTimeout(300)`（QUERY_TIMEOUT_SECONDS）与 `setMaxRows(100001)`（MAX_ROWS + 1），只对当前语句生效，不修改共享的 jdbcTemplate、事务管理器
3. 通过结果集元数据解析全部列名作为数据维度 `dimensions`；逐行遍历，将每行各列以「列名 -&gt; 值」写入 Map 追加到 `source` 明细列表（使用 LinkedList）
4. 结果超过 100000 行（MAX_ROWS）报 GO_VIEW_SQL_ROWS_EXCEED（1_003_000_004）

> 补充说明：可读取的表、列与租户范围仍取决于本接口的菜单权限与数据库账号的权限；相关坑点见 [pitfalls.md](pitfalls.md) 2.1。

### 1.2 使用 HTTP 查询数据

- **路径**: 任意 HTTP 方法（`@RequestMapping` 未限定，常用 POST） /report/go-view/data/get-by-http
- **权限**: report:go-view-data:get-by-http
- **说明**: 示例接口，返回固定维度加随机生成的模拟数据，演示 GoView 大屏数据源的对接格式；实际使用时应为每个查询编写真实的业务接口。

**请求参数**: 无固定 ReqVO —— 接口按需可选接收 query 参数 `params`（Map&lt;String, String&gt;，required = false）与请求体 `body`（String，required = false），两者仅作为示例占位，接口逻辑并不使用其内容。

**响应**: CommonResult<GoViewDataRespVO>

| 字段 | 类型 | 说明 |
|-----|-----|-----|
| dimensions | List&lt;String&gt; | 固定为 `["日期", "PV", "UV"]`（PV 为每天访问次数，UV 为每天访问人数） |
| source | List&lt;Map&lt;String, Object&gt;&gt; | 12 条明细数据，覆盖 2021-01 至 2021-12 月份，PV 随机取值 1000~10000、UV 随机取值 100~1000 |

**业务逻辑** (Controller 内直接实现):
1. 新建 GoViewDataRespVO 响应对象
2. 设置数据维度 `dimensions` 为 `["日期", "PV", "UV"]`
3. 循环生成 12 个月份（2021-01 ~ 2021-12）的明细，随机生成 PV（1000~10000）与 UV（100~1000），以「日期/PV/UV」键值 Map 形式追加到 `source` 明细列表
4. 返回组装好的模拟数据结果

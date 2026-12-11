# 数据模型详情

> report 模块的核心数据模型，包括 DO、DTO、VO 及其之间的关系。

report 模块是数据可视化模块，基于积木报表（JimuReport）与积木仪表盘（JimuBI）提供报表与大屏设计能力，内置 GoView 大屏项目管理与数据集查询 API，集成 UReport2 提供中国式报表，并完整迁入 AJ-Report（统一报表表、大屏、数据集、数据源、数据报表、打印模板、分享）。模块自身的持久化层：**8 个 DO**——GoView 域 1 个（`GoViewProjectDO` 对应表 `report_go_view_project`）、UReport2 域 1 个（`UReport2FileDO` 对应表 `report_ureport_file`）、AJ-Report 域 6 个（`report_aj_*` 表）。积木报表/仪表盘所需的 `jimu_*`、`onl_drag_*` 等表均由第三方 starter（`jimureport-spring-boot-starter`，版本锁定 2.3.4）自动建表并维护，不在本仓库 DO 层管理。UReport2 另使用 Redis 保存模板版本号（无对应的持久化表）；AJ 分享码输错计数存 Redis，AJ 数据集结果缓存为节点内存缓存（不走 Redis）。

> 重要：6 张 `report_aj_*` 表的生产 DDL 目前**不在种子 SQL**（`sql/mysql/ruoyi-vue-pro.sql` 只含 5 个 AJ 字典类型 `report_aj_data_source_type`、`report_aj_data_set_type`、`report_aj_data_set_transform_type`、`report_aj_report_type`（含 screen/excel/word/pdf/print 五项）、`report_aj_share_valid_days` 及其字典项）；表结构唯一来源是测试资源 `yudao-module-report/src/test/resources/sql/create_tables.sql`（H2 方言），生产建表需自行转换方言。

## 1. 实体继承体系

```
cn.iocoder.yudao.framework.mybatis.core.dataobject.BaseDO        ← 框架通用基类（yudao-spring-boot-starter-mybatis）
│   ├── creator      String          创建者，存 SysUser 用户编号（String 类型预留扩展性，INSERT 自动填充）
│   ├── createTime   LocalDateTime   创建时间（INSERT 自动填充）
│   ├── updater      String          更新者，存 SysUser 用户编号（INSERT_UPDATE 自动填充）
│   ├── updateTime   LocalDateTime   最后更新时间（INSERT_UPDATE 自动填充）
│   └── deleted      Boolean         是否删除（@TableLogic 逻辑删除，查询自动拼接 deleted = 0）
│
└── cn.iocoder.yudao.framework.tenant.core.db.TenantBaseDO       ← 多租户基类（yudao-spring-boot-starter-biz-tenant）
        └── tenantId  Long            多租户编号（配合租户插件自动拼接租户过滤条件）

cn.iocoder.yudao.module.report.dal.dataobject.goview.GoViewProjectDO
        └── 继承 BaseDO（不继承 TenantBaseDO）

cn.iocoder.yudao.module.report.dal.dataobject.ureport2.UReport2FileDO
        └── 继承 TenantBaseDO（含 tenant_id，多租户表）

AJ-Report 域（dal/dataobject/ajreport/ 下 6 个 DO，均标注 @KeySequence 兼容序列主键）：
cn.iocoder.yudao.module.report.dal.dataobject.ajreport.report.AjReportDO          └── 继承 BaseDO（report_aj_report，统一报表表：五类报表一行一条，无 @Version，版本号由 AjReportMapper 显式条件更新）
cn.iocoder.yudao.module.report.dal.dataobject.ajreport.dataset.AjDataSetDO        └── 继承 BaseDO（report_aj_data_set）
cn.iocoder.yudao.module.report.dal.dataobject.ajreport.dataset.AjDataSetParamDO   └── 继承 BaseDO（report_aj_data_set_param）
cn.iocoder.yudao.module.report.dal.dataobject.ajreport.dataset.AjDataSetTransformDO └── 继承 BaseDO（report_aj_data_set_transform）
cn.iocoder.yudao.module.report.dal.dataobject.ajreport.datasource.AjDataSourceDO  └── 继承 BaseDO（report_aj_data_source）
cn.iocoder.yudao.module.report.dal.dataobject.ajreport.share.AjShareDO            └── 继承 TenantBaseDO（report_aj_share，AJ 域唯一显式租户 DO）
```

**使用规则**：

- `BaseDO`：通用审计字段基类，适用于无多租户隔离诉求的表。`GoViewProjectDO` 即继承它 —— 大屏项目按**创建人**隔离（`creator` 字段实现"我的项目"过滤），DO 中没有 `tenantId` 字段。**但建表仍必须包含 `tenant_id` 列**：`TenantDatabaseInterceptor#computeIgnoreTable` 只对「继承 `TenantBaseDO`」或「标注 `@TenantIgnore`」的实体放行，`GoViewProjectDO` 两者都不满足，租户插件会自动为它的 SQL 追加 `tenant_id` 条件、INSERT 时自动补该列（详见 [pitfalls.md](pitfalls.md) 1.1）。**AJ-Report 域同型**：6 张 `report_aj_*` 表中除 `AjShareDO` 外的 5 个 DO 都继承 `BaseDO`，但测试 DDL 中每张表均含 `tenant_id` 列，依赖租户插件自动追加条件（见 [pitfalls.md](pitfalls.md) 7.1）。
- `TenantBaseDO`：需要租户隔离的表使用，新增 `tenantId` 字段并由租户插件自动过滤。`UReport2FileDO` 继承它 —— UReport2 报表模板按租户隔离，`report_ureport_file` 必须有 `tenant_id` 列。AJ 分享表 `AjShareDO` 同样继承它（匿名分享按分享记录定位租户）。
- `BaseDO` 同时实现 `TransPojo`（Easy-Trans 简单翻译模式），并提供 `clean()` 方法在落库前清空前端可能传入的审计字段。

## 2. 核心 DO 实体

### 2.1 GoView 大屏项目聚合

模块内唯一的业务聚合：一个大屏可视化项目对应一条 `GoViewProjectDO` 记录，大屏的全部图表配置以 JSON 字符串整体存放在 `content` 字段中（无子表拆分）。

#### GoViewProjectDO (report_go_view_project)

| 字段 | 类型 | 数据库列 | 说明 |
|-----|------|---------|------|
| id | Long | id | 编号，数据库自增主键（`@TableId`） |
| name | String | name | 项目名称 |
| picUrl | String | pic_url | 预览图片 URL（大屏缩略图） |
| content | String | content | 报表内容，GoView 大屏 JSON 配置，使用字符串整体存储 |
| status | Integer | status | 发布状态，复用框架 `CommonStatusEnum`：0 - 已发布、1 - 未发布 |
| remark | String | remark | 项目备注 |
| creator | String | creator | 创建者（继承自 BaseDO），存 SysUser 用户编号，"我的项目"过滤依据 |
| createTime | LocalDateTime | create_time | 创建时间（继承自 BaseDO，自动填充） |
| updater | String | updater | 更新者（继承自 BaseDO，自动填充） |
| updateTime | LocalDateTime | update_time | 最后更新时间（继承自 BaseDO，自动填充） |
| deleted | Boolean | deleted | 逻辑删除标记（继承自 BaseDO，`@TableLogic`） |
| tenantId（DO 中无此字段） | Long | tenant_id | 租户编号：由租户插件在 INSERT 时自动补值、查询时自动追加过滤条件，建表必须包含该列 |

**继承**: `BaseDO`（未继承 `TenantBaseDO`，DO 中无 `tenantId` 字段；但受租户插件约束，物理表仍需 `tenant_id` 列）

**索引**:

- 主键：`id`（自增）。
- 无其他唯一索引或普通索引（仓库内仅有 H2 测试建表脚本 `yudao-module-report/src/test/resources/sql/create_tables.sql`，其中仅声明 `PRIMARY KEY ("id")`）。
- 该表的建表语句不在当前仓库 `sql/` 目录中（历史脚本 `sql/mysql/optional/go-view.sql` 已被删除），历史脚本中除主键外同样没有 `creator` 等普通索引。
- "我的项目"过滤通过 `creator` 字段等值查询实现（`GoViewProjectMapper` 按当前登录用户编号筛选），未单独建索引，数据量大时可视情况补 `creator` 普通索引。
- 类上标注 `@KeySequence("report_go_view_project_seq")`，仅用于 Oracle、PostgreSQL、Kingbase、DB2、H2 等数据库的序列主键自增，MySQL 下不生效；`@TableName(autoResultMap = true)` 开启自动结果映射以支持 TypeHandler。

### 2.2 UReport2 报表模板聚合

UReport2 的中国式报表模板：一个模板对应一条 `UReport2FileDO` 记录，模板的 XML 内容整体存放在 `content` 字段中（无子表拆分）。模板按租户隔离，由 UReport2 自带的 `ReportProvider`（前缀 `db:`）负责读写。

#### UReport2FileDO (report_ureport_file)

| 字段 | 类型 | 数据库列 | 说明 |
|-----|------|---------|------|
| id | Long | id | 编号，数据库自增主键（`@TableId`） |
| name | String | name | 模板名称，不包含存储前缀（如 `demo.ureport.xml`）；长度上限 128，与 `UReport2FileSaveReqVO` 的 `@Size(max = 128)` 一致 |
| content | String | content | 模板内容，UReport2 的 XML 格式（可能包含数据源的账号密码，禁止写入日志） |
| creator | String | creator | 创建者（继承自 BaseDO），存 SysUser 用户编号 |
| createTime | LocalDateTime | create_time | 创建时间（继承自 BaseDO，自动填充） |
| updater | String | updater | 更新者（继承自 BaseDO，自动填充） |
| updateTime | LocalDateTime | update_time | 最后更新时间（继承自 BaseDO，自动填充） |
| deleted | Boolean | deleted | 逻辑删除标记（继承自 BaseDO，`@TableLogic`） |
| tenantId | Long | tenant_id | 租户编号（继承自 TenantBaseDO，租户插件自动过滤） |

**继承**: `TenantBaseDO`（多租户表，含 `tenant_id` 列）

**索引**:

- 主键：`id`（自增）。
- 除主键外**无唯一索引或普通索引**（仓库内仅有 H2 测试建表脚本 `yudao-module-report/src/test/resources/sql/create_tables.sql`，其中仅声明 `PRIMARY KEY ("id")`）。因此并发新增同名模板没有数据库兜底。
- 类上标注 `@KeySequence("report_ureport_file_seq")`，仅用于 Oracle、PostgreSQL、Kingbase、DB2、H2 等数据库的序列主键自增，MySQL 下不生效。
- `name` 使用 MySQL `utf8mb4_bin` 排序规则（区分大小写，但属 PAD SPACE，尾部 ASCII 空格会被忽略），详见 [pitfalls.md](pitfalls.md) 中的名称规范化说明。

### 2.3 AJ-Report 聚合

AJ-Report 域 6 个 DO。核心表 `report_aj_report` 一行承载一张报表（或打印模板）的基本信息与设计内容（screen/excel/word/pdf/print 五类，type 列区分），版本号不使用乐观锁插件，由 AjReportMapper 显式条件更新（基本信息与设计共用一个版本号）；同租户未删除的编码唯一由生成列 active_code + 唯一索引 uk_report_aj_report_active_code 兜底，逻辑删除后同编码可重建。其余关联：数据集的查询参数与数据转换按 `set_code` 关联；分享按 `report_code` + `report_type` 关联报表。均无外键约束。

#### AjReportDO (report_aj_report)

| 字段 | 类型 | 数据库列 | 说明 |
|-----|------|---------|------|
| id | Long | id | 编号，数据库自增主键 |
| code | String | code | 报表编码，创建后不可修改；同租户未删除的唯一由生成列 active_code + 唯一索引兜底；删除后同编码可重新创建 |
| name | String | name | 报表名称 |
| groupName | String | group_name | 分组名称 |
| type | String | type | 报表类型：screen（大屏）/ excel / word / pdf / print（打印模板），字典 report_aj_report_type |
| picUrl | String | pic_url | 预览图片 URL |
| description | String | description | 描述 |
| author | String | author | 作者 |
| downloadCount | Long | download_count | 下载次数（加一不动版本号，且原样写回 update_time 避免列表因下载重排） |
| status | Integer | status | 状态（CommonStatusEnum；关闭后分享链接不可访问） |
| viewScope | Integer | view_scope | 可见范围（AjReportViewScopeEnum）：0 全部 / 1 指定（仅创建人、指定用户、指定角色、管理员） |
| viewUserIds | List\<Long\> | view_user_ids | 指定可见的用户编号（LongListTypeHandler，库里存逗号分隔字符串，varchar(1024)） |
| viewRoleIds | List\<Long\> | view_role_ids | 指定可见的角色编号（LongListTypeHandler，varchar(1024)） |
| setCodes | List\<String\> | set_codes | 归属登记的数据集编码（JacksonTypeHandler，库里存 JSON 字符串数组，varchar(2048)；null 和空数组都表示没有登记；打印模板至多 1 个） |
| setParam | String | set_param | 数据集默认查询参数 JSON，格式 {数据集编码: {参数名: 参数值}}（varchar(1024)；大屏、打印模板为空） |
| content | String | content | 设计内容：Excel、Word、PDF 是各自的 Univer 快照，大屏是 {dashboard, widgets}，打印模板是 {paper, template}；从未保存过时为 null。列表、元数据查询不读这一列（见 AjReportMapper） |
| version | Integer | version | 版本号：修改基本信息、保存设计内容都校验它并加一（同一张报表只有这一个版本号）；由 AjReportMapper.updateByIdAndVersion 显式条件更新，不使用乐观锁插件 |

**继承**: `BaseDO`（物理表含 tenant_id 列；`@TableName(autoResultMap = true)`）

**索引**:

- 主键：`id`（自增）。
- 唯一索引：`uk_report_aj_report_active_code(tenant_id, active_code)`——`active_code` 是只对未删除行有值的生成列（deleted = FALSE 时取 code，否则 NULL），仅给索引用、不进 DO；逻辑删除后同编码可重建。

#### AjDataSetDO (report_aj_data_set)

| 字段 | 类型 | 数据库列 | 说明 |
|-----|------|---------|------|
| id | Long | id | 编号，数据库自增主键 |
| code | String | code | 数据集编码，创建后不可修改 |
| name | String | name | 数据集名称 |
| description | String | description | 描述 |
| type | String | type | 类型：sql / http，字典 report_aj_data_set_type |
| sourceCode | String | source_code | 数据源编码，关联 report_aj_data_source.code |
| query | String | query | 查询配置（SQL，支持 MyBatis 动态标签；HTTP 数据集为请求配置 JSON） |
| sampleResult | String | sample_result | 结果样例 |
| status | Integer | status | 状态（CommonStatusEnum） |
| cacheTime | Integer | cache_time | 结果缓存秒数，0 不缓存（节点内存缓存 AjDataSetResultCache） |
| version | Integer | version | 乐观锁版本号 |

**继承**: `BaseDO`（物理表含 tenant_id 列）。子表：AjDataSetParamDO（report_aj_data_set_param：set_code、name、description、type、sample_value、required、validation_script（JS 校验）、sort；其中 description、type、sample_value、validation_script 使用 `@TableField(updateStrategy = ALWAYS)` 允许更新为 null）、AjDataSetTransformDO（report_aj_data_set_transform：set_code、type（js/javaBean/dict，字典 report_aj_data_set_transform_type）、transform_script（updateStrategy = ALWAYS）、stage、sort）。

#### AjDataSourceDO (report_aj_data_source)

| 字段 | 类型 | 数据库列 | 说明 |
|-----|------|---------|------|
| id | Long | id | 编号，数据库自增主键 |
| code | String | code | 数据源编码，创建后不可修改（AJ_DATA_SOURCE_IMMUTABLE 1_003_002_029） |
| name | String | name | 数据源名称 |
| description | String | description | 描述 |
| type | String | type | 数据源类型（15 种，枚举 AjDataSourceTypeEnum；是否启用由字典 report_aj_data_source_type 控制） |
| config | String | config | 连接配置 JSON：JDBC 类含 jdbc_url/driver_name/host/port/database/password 等；HTTP 类含 api_url/method/header/body/auth 等；详情接口口令与第三方鉴权密钥一律置空返回 |
| status | Integer | status | 状态（CommonStatusEnum） |
| version | Integer | version | 乐观锁版本号 |

**继承**: `BaseDO`（物理表含 tenant_id 列）

#### AjShareDO (report_aj_share)

| 字段 | 类型 | 数据库列 | 说明 |
|-----|------|---------|------|
| id | Long | id | 编号，数据库自增主键 |
| code | String | code | 分享编码，唯一索引 uk_report_aj_share_code（不含 deleted，分享编码不复用） |
| validDays | Integer | valid_days | 有效天数（0 永久，字典 report_aj_share_valid_days） |
| expireTime | LocalDateTime | expire_time | 过期时间 |
| tokenSeed | String | token_seed | 每条分享私有的 32 字节随机种子，未配置全局 token-secret 时派生 HS256 签名密钥 |
| url | String | url | 分享 URL |
| password | String | password | 分享码（口令），只在创建响应出现一次，分页仅返回 passwordEnabled 布尔 |
| reportCode | String | report_code | 报表编码 |
| reportType | String | report_type | 报表类型（screen/excel/word/pdf/print） |
| reportName | String | report_name | 报表名称（冗余） |
| tenantId | Long | tenant_id | 租户编号（继承自 TenantBaseDO） |

**继承**: `TenantBaseDO`（AJ 域唯一显式租户 DO）。表结构不变；行为变化：删除报表时在同一事务内撤销其全部分享（deleteShareListByReportCode），创建/延期分享时校验创建人在报表的可见范围内。

### 2.4 VO 数据传输对象

模块 VO 位于 `controller/admin/` 下，分 goview（项目管理与数据查询）、ureport2（报表模板）与 ajreport（AJ 看表入口/大屏/数据集/数据源/数据报表/打印模板/分享）三组；全部通过 `BeanUtils.toBean` 与 DO 互转（原 GoView 域的 `GoViewProjectConvert`（MapStruct）已删除）：

| VO | 层级 | 字段 | 说明 |
|----|------|------|------|
| GoViewProjectCreateReqVO | 请求 | name（必填） | 创建大屏项目，仅传名称 |
| GoViewProjectUpdateReqVO | 请求 | id（必填）、name（可选）、status（可选）、content、picUrl、remark | 更新项目；`status` 用 `@InEnum(CommonStatusEnum.class)` 校验取值；`name`、`status` 均无必填校验 |
| GoViewProjectRespVO | 响应 | id、name、status、content、picUrl、remark、creator、createTime | 项目详情/列表响应，额外返回 creator 与 createTime |
| GoViewDataGetBySqlReqVO | 请求 | sql（必填，@NotBlank） | 按原生 SQL 查询图表数据源 |
| GoViewDataRespVO | 响应 | dimensions（List\<String\>）、source（List\<Map\<String, Object\>\>） | GoView 图表数据格式：维度列表 + 明细行 |
| UReport2FilePageReqVO | 请求 | name（模糊匹配）、pageNo、pageSize | 报表模板分页查询，继承 `PageParam` |
| UReport2FileSaveReqVO | 请求 | name（`@NotBlank`、`@Size(max = 128)`）、content（`@NotNull`） | 供 UReport2 Provider 保存模板使用（非管理后台接口入参） |
| UReport2FileRespVO | 响应 | id、name、createTime、updateTime | 模板列表响应，**不含 content**（避免传输大字段） |
| AjReport 系列 VO | 请求/响应 | AjReportSaveReqVO（code/name/type 等 + 可见范围三字段）、AjReportCopyReqVO、AjReportPageReqVO（name/code/author/type）、AjReportRespVO（id/name/code/groupName/type/picUrl/description/author/downloadCount/status/setCodes/version/createTime/updateTime/viewScope/viewUserIds/viewRoleIds；viewScope 与名单只在详情返回，列表、按编码获取时为空） | 大屏、数据报表、打印模板三个功能域共用的报表元数据 VO（增删改查下放后各域 Controller 复用） |
| AjDashboardDesignReqVO / RespVO | 请求/响应 | reportId、reportCode、content（{dashboard, widgets} JSON）、version；响应同源并带报表编号、类型、版本号 | 大屏设计内容获取与保存（原 AjDashboardObjectVO 已删除拆分） |
| AjDashboardGetDataReqVO | 请求 | 数据集编码、查询参数、contextData（pageNo/pageSize） | 大屏取数与表格分页取数（原 AjDashboardChartReqVO 改名） |
| AjDocumentDesignReqVO / RespVO | 请求/响应 | reportId、reportCode、setCodes、setParam（≤1024）、content（Univer 快照 JSON，UTF-8 ≤ 16777215 字节）、version；响应带报表编号、类型、版本号与填数后的 content | 数据报表（Excel/Word/PDF）设计内容获取与保存 |
| AjDocumentPreviewReqVO | 请求 | reportId、reportCode、setParam | 数据报表预览与导出请求 |
| AjDocumentImportRespVO | 响应 | content、fileName（仅 PDF）、pageCount（仅 PDF）、warnings（List\<Warning\>：code/message/count） | 导入文件为设计内容：xlsx/docx/PDF 转 Univer 快照（只转换不保存），warnings 为不保留、降级、去掉的内容清单 |
| AjDataSet 系列 VO | 请求/响应 | AjDataSetSaveReqVO（含 params/transforms 子列表）、AjDataSetTestReqVO/RespVO、AjDataSetCodeRespVO（get-by-code 最少披露）、AjDataSetImportRespVO | AJ 数据集 CRUD、测试预览、导入结果 |
| AjDataSource 系列 VO | 请求/响应 | AjDataSourceSaveReqVO（config JSON）、AjDataSourceTestReqVO、AjDataSourceTypeRespVO（表单字段）、AjDataSourceRespVO | AJ 数据源 CRUD、连接测试、类型表单 |
| AjPrint 系列 VO | 请求/响应 | AjPrintSaveReqVO（code/name/content/setCode/remark/version；update 只用名称、备注）、AjPrintDesignReqVO（id/content/setCode/version）、AjPrintCopyReqVO、AjPrintRespVO（含 content、setCode）、AjPrintDataReqVO | HiPrint 打印模板创建/修改/设计/复制/取数 |
| AjShare 系列 VO | 请求/响应 | AjShareCreateReqVO/RespVO（分享码只在创建响应出现）、AjSharePageReqVO、AjShareRespVO（passwordEnabled）、AjShareDelayReqVO | AJ 分享管理 |
| AjShareAccess 系列 VO | 请求/响应 | AjShareVerifyReqVO/RespVO、AjShareInfoRespVO、AjShareDocumentReqVO/RespVO（setParam、exportType；响应按类型裁剪字段）、AjSharePrintReqVO/RespVO（setParam；响应含模板名称、版式、setDataSetBound） | 匿名分享访问（原 AjShareExcelReqVO/RespVO 已删除） |

> 注意：`GoViewDataController` 的 get-by-sql 端点已收窄为**仅 POST**（`@PostMapping`），且 Service 层有单条只读 SELECT 校验（见 [api-goview-data.md](api-goview-data.md)）；get-by-http 仍是 `@RequestMapping` 未限定方法（示例接口）。`GoViewProjectUpdateReqVO` 中 `name`、`status` 均无必填校验，与 CreateReqVO 的校验强度不一致，使用时需留意。

## 3. 实体关系

report 模块内部按业务域分聚合：GoView 一张表单聚合、UReport2 一张表单聚合、AJ-Report 域 6 张表构成「统一报表表（五类报表一行一条）→ 数据集 → 数据源 → 分享」的聚合群；均无表间外键，与外部模块和第三方表均为逻辑关联（AJ 域的关联关系见 2.3，通过 set_codes（JSON 数组）、source_code 逻辑关联，报表间不再按 report_code 挂子表）：

```
                ┌──────────────────────────────┐
                │  BaseDO（框架基类，5 个审计字段）│
                └──────────────┬───────────────┘
                               │ 继承
                ┌──────────────▼───────────────┐
                │        GoViewProjectDO       │
                │    report_go_view_project    │
                │  （大屏项目，content 存 JSON）  │
                └──┬───────────────────────┬───┘
     creator 逻辑关联│                       │ JSON 配置渲染
        （非外键）    │                       │
        ┌───────────▼────────┐    ┌──────────▼──────────────────┐
        │ system_users 用户表 │    │ GoView 前端大屏（Vue 组件）   │
        │（yudao-module-system）│  └─────────────────────────────┘
        └────────────────────┘

                ┌──────────────────────────────┐
                │  BaseDO（5 个审计字段）        │
                └──────────────┬───────────────┘
                               │ 继承
                ┌──────────────▼───────────────┐
                │        TenantBaseDO          │  tenant_id：租户编号
                └──────────────┬───────────────┘
                               │ 继承
                ┌──────────────▼───────────────┐
                │         UReport2FileDO        │
                │    report_ureport_file       │
                │  （报表模板，content 存 XML）  │
                └──┬───────────────────────┬───┘
   tenant_id 逻辑关联│                       │ ReportProvider（db: 前缀）读写
        （非外键）    │                       │
        ┌───────────▼────────┐    ┌──────────▼──────────────────┐
        │ system_tenant 租户表 │    │ UReport2 设计器 / 预览页面    │
        │（yudao-module-system）│  │  /ureport/**（starter 提供） │
        └────────────────────┘    └─────────────────────────────┘

  第三方表（jimureport-spring-boot-starter 自建自管，本仓库无 DO）：
  ┌─────────────────────┐        ┌─────────────────────┐
  │ jimu_*（积木报表）    │        │ onl_drag_*（积木仪表盘）│
  └──────────┬──────────┘        └──────────┬──────────┘
             │ starter 内部读写               │ 通过 IOnlDragExternalService
             │                              │ 桥接（JmOnlDragExternalServiceImpl）
             └──────────────┬───────────────┘
                            │ HTTP 端点 /jmreport/**、/drag/**、/jimubi/**
                ┌───────────▼────────────┐
                │ JmReportTokenServiceImpl │← token 校验（OAuth2TokenCommonApi）
                │ / SecurityConfiguration  │← permitAll 放行
                └────────────────────────┘
```

关系说明：

- **GoViewProjectDO → system_users（逻辑关联）**：`creator` 字段存创建人用户编号，用于"我的项目"过滤，无数据库外键约束；用户鉴权与权限校验依赖上游 `yudao-module-system` 的 `RoleCodeEnum`（超管角色编码）及 framework common biz 的 `OAuth2TokenCommonApi`、`PermissionCommonApi`。
- **GoViewProjectDO ↔ jimu_*/onl_drag_*（集成关系，非数据关系）**：积木报表/仪表盘的自建表由 starter 维护，与 `report_go_view_project` 之间无外键、无关联查询。本模块通过 `JmReportTokenServiceImpl`（为积木端点提供登录态）、`JmOnlDragExternalServiceImpl`（为积木仪表盘提供字典/日志桥接，当前均为默认实现）接入。
- **UReport2FileDO → system_tenant（逻辑关联）**：`tenant_id` 存租户编号，由租户插件自动过滤，无数据库外键约束。
- **UReport2FileDO ↔ UReport2 设计器（集成关系）**：模板 XML 由 UReport2 的 `UReportServlet` 通过自定义 `ReportProvider`（前缀 `db:`）读写；模板解析后的定义缓存在各实例本地，Redis 只保存版本号（Key `report:ureport2_file_version:{tenantId}:{file}`），无对应的持久化表。
- **GoView 数据查询无落库**：`GoViewDataController` 的 SQL 查询端点直接执行 SQL 返回 `GoViewDataRespVO`，不产生新的持久化数据。

## 4. 全部数据表清单

| 表名 | DO | 说明 |
|------|----|------|
| report_go_view_project | GoViewProjectDO | GoView 大屏项目表，一个大屏项目一条记录，JSON 配置整体存于 content 字段 |
| report_ureport_file | UReport2FileDO | UReport2 报表模板表，一个模板一条记录，XML 内容整体存于 content 字段，按 tenant_id 隔离 |
| report_aj_report | AjReportDO | AJ 统一报表表，一行承载一张报表（或打印模板）的基本信息与设计内容，五类：screen/excel/word/pdf/print；唯一索引 uk_report_aj_report_active_code(tenant_id, active_code) |
| report_aj_data_set | AjDataSetDO | AJ 数据集表，sql/http 两类，含缓存与结果样例 |
| report_aj_data_set_param | AjDataSetParamDO | AJ 数据集查询参数表，按 set_code 关联 |
| report_aj_data_set_transform | AjDataSetTransformDO | AJ 数据集数据转换表，按 set_code 关联 |
| report_aj_data_source | AjDataSourceDO | AJ 数据源表，15 种类型，连接配置 JSON 存 config |
| report_aj_share | AjShareDO | AJ 报表分享表，唯一索引 uk_report_aj_share_code（code，不含 deleted） |

> 附注：积木报表/仪表盘由 starter 自建自管的 `jimu_*`（报表）、`onl_drag_*`（仪表盘拖拽设计）等表，表结构定义在第三方 jar 内，不属于本模块 DO 层管理范围，故不计入上表。UReport2 的模板版本号存于 Redis（`report:ureport2_file_version:{tenantId}:{file}`），不是数据库表。6 张 `report_aj_*` 表的生产 DDL 不在种子 SQL，唯一来源是测试资源 `yudao-module-report/src/test/resources/sql/create_tables.sql`（H2 方言；每张表均含 `tenant_id bigint NOT NULL DEFAULT 0`），生产建表需自行转换方言。

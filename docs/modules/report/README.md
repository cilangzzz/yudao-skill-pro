# 数据报表模块 (report)

> 基于积木报表（JimuReport）与积木仪表盘（JimuBI）提供数据可视化报表与大屏设计能力，内置 GoView 大屏项目管理与数据集查询 API，集成 UReport2 提供中国式报表的设计、预览与导出，并完整迁入 AJ-Report 提供报表看表入口、大屏设计、数据报表（Excel/Word/PDF）、打印模板、数据集/数据源与匿名分享能力。

## 模块概述

- **模块路径**: yudao-module-report（单模块布局，非多子模块）
- **业务定位**: 提供数据可视化报表能力，包括打印设计、报表设计、图形设计、大屏设计等。报表与仪表盘设计器整体由积木报表（jimureport-spring-boot-starter）与积木仪表盘（jimubi-spring-boot-starter）官方组件提供，本模块只做"薄壳集成"——负责将 yudao 的登录认证、租户、权限体系桥接给积木组件，并自带一套 GoView 大屏项目管理与数据集查询接口。此外，模块集成 UReport2（中国式报表），模板以 XML 存于 `report_ureport_file` 表并按租户隔离，通过自定义 `ReportProvider`（`db:` 前缀）实现数据库存储与多实例缓存一致性，并由自建 `UReport2SecurityFilter` 补齐 `/ureport/**` 的登录、租户与权限校验。模块还完整迁入 AJ-Report（大屏报表 + 数据报表 + 打印模板）：一张统一的 `report_aj_report` 表承载全部报表（screen/excel/word/pdf/print 五类），大屏设计、数据报表（Excel/Word/PDF 的 Univer 快照 + Word/PDF/打印排版引擎）、打印模板（HiPrint）、数据集（sql/http）、数据源（15 种类型）、分享与匿名访问全部为 yudao 自研实现，数据落在 6 张 `report_aj_*` 表。
- **技术栈**: Spring Boot 2.7.18 / MyBatis-Plus / 积木报表 jimureport-spring-boot-starter 2.3.4 / 积木仪表盘 jimubi-spring-boot-starter 2.3.2 / UReport2 ureport2-spring-boot-starter 2.0.1（cn.iocoder 的 JDK8 适配分支）/ AJ-Report 自研迁移（Groovy 数据转换 / Univer 快照 / POI XWPF Word 排版 / PDFBox 导 PDF 与套打 / fastjson2 / Druid WallProvider SQL 校验）/ Redis / MapStruct / JdbcTemplate

## 设计原则

| 原则 | 说明 |
|-----|------|
| 薄壳集成 | 报表/大屏设计器的前后端能力整体委托给积木官方 starter，模块自身不实现设计器逻辑，只保留集成桥接与少量自研 API |
| Token 桥接 | 实现 JimuReport 的 `JmReportTokenServiceI`，把积木前端传递的 `X-Access-Token` 换为 yudao 的 `Authorization: Bearer` 头，复用 yudao OAuth2 Token 校验体系 |
| 安全豁免 + 内部认证 | `/jmreport/**`、`/drag/**`、`/jimubi/**` 在 Spring Security 层 `permitAll`，认证改由 `JmReportTokenServiceImpl.verifyToken` 完成，权限由 `getRoles`/`getPermissions` 映射（yudao 超管映射为积木 admin 及全部 drag、jmreport 权限指令） |
| 租户透传 | 积木报表前端请求不携带 `tenant-id` Header，通过 `getTenantId()` 从 LoginUser 补齐租户上下文；token 校验期间临时忽略租户以便查询 accessToken |
| 数据库存储模板 | UReport2 通过自定义 `ReportProvider`（前缀 `db:`）从 `report_ureport_file` 表读写 XML 模板，取代 UReport2 默认的文件存储；模板按租户隔离 |
| 多实例缓存一致性 | 解析后的模板定义仅缓存在本地（key = 租户编号:规范化模板名），Redis 只保存随机版本号；保存/删除先落库（无外层事务、自动提交）再刷新版本号，各实例版本号不一致即重新加载解析 |
| 过滤器补齐安全 | `/ureport/**` 不属于 `/admin-api`，`TenantSecurityWebFilter` 不处理，由自建 `UReport2SecurityFilter` 补齐登录校验（必须为 ADMIN 用户）、租户上下文注入与越权比对、租户合法性校验与权限分级 |
| 多数据库适配 | DO 使用 `@KeySequence` 兼容 Oracle、PostgreSQL、Kingbase、DB2、H2 的主键自增 |
| 数据直查 | GoView 数据集查询直接基于 `JdbcTemplate` 执行 SQL（Druid WallProvider 校验为单条只读 SELECT），返回 `dimensions`（列名元数据）+ `source`（明细行 Map 列表）的通用图表结构 |
| AJ 脚本分级管控 | AJ 数据集的 JS/Groovy 脚本由独立权限 `report:aj:data-set:script` 控制：新增/修改/复制含脚本的内容、测试预览未保存脚本、校验参数均要求该权限（Service 内动态校验） |
| 报表统一存储 + 功能域分治 | 一张 `report_aj_report` 表承载五类报表（screen/excel/word/pdf/print），基本设计与内容都放在 `content` 列（Excel/Word/PDF 为各自的 Univer 快照，大屏为 {dashboard, widgets}，打印模板为 {paper, template}）；报表的增删改查下放到各功能域 Controller（大屏 AjDashboardController、数据报表 AjDocumentController、打印模板 AjPrintController），`/report/aj/report` 只保留按编码的看表入口 |
| 版本号显式条件更新 | 同一张报表基本信息与设计内容共用一个 `version`：修改基本信息、保存设计都校验并加一（下载次数加一不动它）；不走 MyBatis-Plus 乐观锁插件，由 `AjReportMapper.updateByIdAndVersion` 显式条件更新，冲突按子域报 AJ_DATA_VERSION_CONFLICT 或 AJ_PRINT_VERSION_CONFLICT |
| 报表可见范围 | `view_scope`（AjReportViewScopeEnum：0 全部 / 1 指定）+ `view_user_ids`/`view_role_ids` 控制单张报表的可见性；详情、看表入口、创建/延期分享均校验 `validateReportReadable`（范围外报 AJ_REPORT_NO_ACCESS 1_003_002_115；看表入口统一按「不存在」处理）；列表分页不按可见范围过滤 |
| 同租户编码唯一由数据库兜底 | `report_aj_report` 用生成列 `active_code`（仅未删除行有值）+ 唯一索引 `uk_report_aj_report_active_code(tenant_id, active_code)` 保证同租户未删除的编码唯一，逻辑删除后同编码可重建；应用层仍先校验（AJ_REPORT_CODE_DUPLICATE） |
| 删除报表连带撤销分享 | 逻辑删除报表时在同一事务内撤销其全部分享（deleteShareListByReportCode），删除后同编码可重建，旧分享链接与令牌不会恢复 |
| 匿名分享最小披露 | AJ 匿名分享按库中分享记录定位租户（不信任请求头租户编号）；分享码只在创建响应出现一次；document/print 匿名接口按校验令牌时确认的报表编号取内容（不按请求编码再查，防同编码重建后读错）；PDF 报表匿名只返回按渲染白名单组装的公开快照；登录即可访问的精简接口（data-set/simple-list、data-set/get-by-code、data-source/simple-list）只返回最少字段 |

## 核心功能点

| 功能域 | 说明 | 关键实体 |
|-----|------|---------|
| GoView 项目管理 | GoView 大屏项目的创建、更新、删除、查询与"我的项目"分页（按 creator 过滤） | GoViewProjectDO |
| GoView 数据查询 | 为大屏图表提供 SQL 数据集查询与 HTTP 数据集查询示例接口；SQL 查询经 Druid WallProvider 校验为单条只读 SELECT（超时 300s、结果上限 10 万行、禁注释/HINT/变量赋值/deny 函数），仅支持 MySQL/MariaDB/PostgreSQL | 无（直连 JdbcTemplate） |
| 积木报表集成 | 打印设计、报表设计、图形设计等报表能力，Token/角色/租户/权限桥接 | 无（表由 starter 自建） |
| 积木仪表盘集成 | JimuBI 大屏/仪表盘设计能力，字典与日志扩展服务（已注册为 Bean 并 @Primary，当前为接口默认实现，可在其中对接 yudao 字典/日志） | 无（表由 starter 自建） |
| UReport2 中国式报表集成 | 模板以 XML 存于数据库（按租户隔离），支持设计、预览、打印与 Excel/PDF/Word 导出；多实例模板缓存通过 Redis 版本号保持一致；`/ureport/**` 由自建过滤器完成登录、租户与设计/查看权限分级校验；管理后台仅提供模板列表与删除 | UReport2FileDO |
| AJ-Report 报表/大屏/数据报表/打印模板 | 统一报表表（screen/excel/word/pdf/print 五类）承载基本信息与设计内容；大屏设计（组件整组替换 + 版本号、导出/导入 ZIP）；数据报表（Excel/Word/PDF 的 Univer 快照，xlsx/docx/PDF 导入、xlsx/PDF/docx 导出与 Word 打印）；打印模板（HiPrint 版式 + 关联数据集取数）；数据集（sql/http + 查询参数/数据转换/JS/Groovy 脚本/动态 SQL/内存缓存）；数据源（15 种类型，连接配置 JSON 存储）；报表分享（分享码 + HS256 访问令牌）与匿名访问；报表可见范围（全部/指定用户与角色） | AjReportDO（统一报表表）、AjDataSetDO、AjDataSourceDO、AjShareDO 等 6 张 report_aj_* 表 |

## API 接口索引

### GoView 项目 (GoViewProjectController)

前缀：`/report/go-view/project`

| 接口路径 | HTTP方法 | 说明 | 权限标识 |
|---------|---------|------|---------|
| /report/go-view/project/create | POST | 创建项目 | report:go-view-project:create |
| /report/go-view/project/update | PUT | 更新项目 | report:go-view-project:update |
| /report/go-view/project/delete | DELETE | 删除 GoView 项目 | report:go-view-project:delete |
| /report/go-view/project/get | GET | 获得项目 | report:go-view-project:query |
| /report/go-view/project/my-page | GET | 获得我的项目分页（按当前登录用户 creator 过滤） | report:go-view-project:query |

### GoView 数据 (GoViewDataController)

前缀：`/report/go-view/data`

| 接口路径 | HTTP方法 | 说明 | 权限标识 |
|---------|---------|------|---------|
| /report/go-view/data/get-by-sql | POST | 使用 SQL 查询数据，返回 dimensions + source 结构；仅允许单条只读 SELECT（Druid WallProvider 校验），超时 300s、上限 10 万行 | report:go-view-data:get-by-sql |
| /report/go-view/data/get-by-http | 任意（@RequestMapping 未限定方法） | 使用 HTTP 查询数据（仅为示例接口，返回随机 PV/UV 数据，实际应为每个查询单独写接口） | report:go-view-data:get-by-http |

### AJ-Report 报表看表入口 / 大屏 / 数据集 / 数据源 / 数据报表 / 打印模板 / 分享 (AjReportController 等 8 个 Controller)

前缀：`/report/aj/*`，共 75 个端点（含 11 个匿名分享访问端点），明细见 [api-ajreport.md](api-ajreport.md)

| 接口组 | 前缀 | 端点数 | 说明 |
|-------|------|-------|------|
| AJ 报表看表入口 | /report/aj/report | 1 | get-by-code：业务菜单看表页按编码拿报表基本信息（只返回 id/code/name/type/status）；打印模板类型与无权限、不可见等情况统一按「不存在」处理 |
| AJ 大屏 | /report/aj/dashboard | 13 | 大屏报表 CRUD（SCREEN_TYPES 限定）、分页（不读 content 大列）、设计内容获取/保存（get-design/design，组件整组替换 + 版本号）、单图层数据、表格分页取数、导出/导入 ZIP |
| AJ 数据集 | /report/aj/data-set | 13 | sql/http 数据集 CRUD、复制、测试预览、导出/导入 JSON、JS 参数校验、simple-list 与 get-by-code（最少披露） |
| AJ 数据源 | /report/aj/data-source | 9 | 15 种数据源 CRUD（口令脱敏返回）、连接测试、类型表单字段、simple-list |
| AJ 数据报表 | /report/aj/document | 13 | Excel/Word/PDF 三类报表共用：CRUD、分页、设计内容获取/保存（Univer 快照）、预览（填数）、导入（xlsx/docx/PDF 转快照）、导出（xlsx/PDF/docx）、打印（PDF inline，目前仅 Word 报表支持） |
| AJ 打印模板 | /report/aj/print | 10 | HiPrint 打印模板 CRUD、设计（版式 + 关联数据集）、get-by-code（登录即可，业务页打印用）、关联数据集最少披露、按模板取数 |
| AJ 报表分享 | /report/aj/share | 5 | 创建（分享码只在创建响应出现一次，按报表类型动态校验 dashboard/document/print share 权限）、分页、延期（校验可见范围）、删除、批量删除 |
| AJ 匿名分享访问 | /report/aj/share-access | 11 | @PermitAll + @TenantIgnore；分享码换 HS256 访问令牌（请求头默认 Aj-Share-Token），按分享记录定位租户；document 四接口 + print 两接口按校验令牌确认的报表编号取内容 |

### UReport2 报表模板 (UReport2FileController)

前缀：`/report/ureport2/file`

| 接口路径 | HTTP方法 | 说明 | 权限标识 |
|---------|---------|------|---------|
| /report/ureport2/file/page | GET | 获得 UReport2 报表模板分页（按 name 模糊匹配、id 倒序，不返回 content） | report:ureport:query 或 report:ureport:design |
| /report/ureport2/file/delete | DELETE | 按编号逻辑删除模板，并发布新版本号使各实例缓存失效 | report:ureport:design |

### UReport2 设计器 / 预览 / 导出 (UReportServlet，由 ureport2-spring-boot-starter 提供)

前缀：`/ureport/**`（代码不在本仓库，由 starter 的 `UReportServlet` 按 Action 分发；`UReport2SecurityFilter` 负责登录、租户与权限校验）

| 接口路径 | HTTP方法 | 说明 | 权限标识 |
|---------|---------|------|---------|
| /ureport/designer/**、/ureport/datasource/**、/ureport/import、/ureport/image 等 | 任意（按 Action 分发） | 报表设计、保存、删除、加载、脚本校验、数据源测试与 SQL 执行、导入等 | report:ureport:design |
| /ureport/preview/**、/ureport/excel(97)/**、/ureport/pdf/**、/ureport/word、/ureport/chart/storeData | 任意（按 Action 分发） | 已保存报表的预览、分页、打印与 Excel/PDF/Word 导出、图表图片回传；`_u` 参数必须以 `db:` 开头 | report:ureport:query（白名单内的 Action 才放行） |
| /ureport/res/ureport-asserts/** | GET | UReport2 设计器/预览页静态资源 | 无（permitAll，免登录） |

### 积木报表 / 积木仪表盘 (starter 提供，非本仓库代码)

报表与仪表盘的全部端点由 `jimureport-spring-boot-starter`（`/jmreport/**`）与 `jimubi-spring-boot-starter`（`/drag/**`、`/jimubi/**`）提供，代码不在本仓库中，不计入模块端点数。本模块通过以下桥接类完成集成：

| 桥接类 | 作用 |
|-------|------|
| JmReportTokenServiceImpl | 实现 JimuReport `JmReportTokenServiceI`：verifyToken 校验、getUsername 用户编号、getRoles 超管映射 jimu admin、getPermissions 映射 drag 权限指令、getTenantId 租户透传、customApiHeader 解决 API 数据集 Token 传递 |
| JmOnlDragExternalServiceImpl | 实现 JimuBI `IOnlDragExternalService`：字典、分类树、用户/部门字典与日志查询（已注册为 Bean 并 @Primary，当前为接口默认实现，可在其中对接 yudao 字典/日志体系） |
| SecurityConfiguration | 对 `/jmreport/**`、`/drag/**`、`/jimubi/**` 放行 Spring Security 过滤，并放行 `GET /ureport/res/ureport-asserts/**`（UReport2 静态资源） |
| JmReportConfiguration | `@ComponentScan("org.jeecg.modules.jmreport")` 扫描积木包并注册上述 Bean；另注册 AI 助手兼容处理器（Spring AI 2.x 无 OpenAiApi 时，把积木扫描到的 `IJimuAiAssistantService` 实现替换为「未配置」实现，避免启动失败，普通报表/大屏不受影响） |

## 数据模型

| 表名 | 说明 | 继承基类 | 关键字段 |
|-----|------|---------|---------|
| report_go_view_project | GoView 项目表，每个大屏图表对应一个项目 | BaseDO | name（项目名称）、pic_url（预览图 URL）、content（报表内容，JSON 字符串）、status（发布状态，复用 CommonStatusEnum：0 已发布/1 未发布）、remark（备注） |
| report_ureport_file | UReport2 报表模板表，按租户隔离，存储 UReport2 的 XML 模板内容 | TenantBaseDO | name（模板名称，不含存储前缀，varchar(128)）、content（UReport2 XML 模板内容）、tenant_id（租户编号） |
| report_aj_report | AJ 统一报表表，一行承载一张报表（或打印模板）的基本信息与设计内容，五类：screen/excel/word/pdf/print | BaseDO | code（编码，生成列 active_code + uk_report_aj_report_active_code(tenant_id, active_code) 唯一）、name、type、status、view_scope（可见范围 0 全部/1 指定）、view_user_ids/view_role_ids（LongListTypeHandler 逗号分隔）、set_codes（JacksonTypeHandler JSON 数组）、set_param、content（设计内容快照）、version（显式条件更新，基本信息与设计共用） |
| report_aj_data_set | AJ 数据集表，sql/http 两类 | BaseDO | code（编码）、type、source_code（数据源编码）、query（查询配置/动态 SQL）、cache_time（缓存秒数）、version（乐观锁） |
| report_aj_data_set_param | AJ 数据集查询参数表，按 set_code 关联 | BaseDO | set_code、name、description、type、sample_value、required、validation_script（JS 校验）、sort |
| report_aj_data_set_transform | AJ 数据集数据转换表，按 set_code 关联 | BaseDO | set_code、type（js/javaBean/dict）、transform_script、stage、sort |
| report_aj_data_source | AJ 数据源表，连接配置 JSON 存 config | BaseDO | code（编码）、type（15 种）、config（JSON，口令详情接口置空返回）、version（乐观锁） |
| report_aj_share | AJ 报表分享表，分享码只在创建响应出现一次 | TenantBaseDO | code（分享编码，唯一索引）、expire_time、token_seed（32 字节随机种子）、password（分享码）、report_code、report_type（screen/excel/word/pdf/print） |

> 说明：模块自建 8 个 DO——GoView 域 1 个（`GoViewProjectDO` 对应表 `report_go_view_project`）、UReport2 域 1 个（`UReport2FileDO` 对应表 `report_ureport_file`）、AJ-Report 域 6 个（`report_aj_*` 表）。仅 `UReport2FileDO`、`AjShareDO` 继承 TenantBaseDO，其余 DO 继承 BaseDO，但物理表全部含 `tenant_id` 列，依赖租户插件自动追加条件（与 `report_go_view_project` 同型，见 [pitfalls.md](pitfalls.md)）。6 张 `report_aj_*` 表的生产 DDL 目前不在种子 SQL（`sql/mysql/ruoyi-vue-pro.sql` 只有 5 个 AJ 字典类型及字典项，其中 `report_aj_report_type` 已补 word/pdf/print 三项），表结构唯一来源是测试资源 `yudao-module-report/src/test/resources/sql/create_tables.sql`（H2 方言）。积木报表/仪表盘运行所需的 `jimu_*`、`onl_drag_*` 等表由官方 starter 维护，不属于本模块 DO。UReport2 另依赖 Redis 存储模板版本号（`report:ureport2_file_version:{tenantId}:{file}`）；AJ 分享码输错计数存 Redis（`report:aj:share_verify_fail:{shareCode}`），AJ 数据集结果缓存为节点内存缓存（不走 Redis）。

## 设计模式

| 模式 | 应用位置 | 用途 |
|-----|---------|------|
| 适配器模式 | JmReportTokenServiceImpl（实现 `JmReportTokenServiceI`）、JmOnlDragExternalServiceImpl（实现 `IOnlDragExternalService`） | 将积木报表/仪表盘的外部扩展点适配到 yudao 的 OAuth2 认证、权限（PermissionCommonApi）与租户上下文体系 |
| 适配器模式（UReport2） | UReport2DatabaseReportProvider（实现 `ReportProvider`） | 将 UReport2 的模板读写抽象适配到数据库存储（`report_ureport_file`），取代其默认文件存储 |
| 缓存一致性模式 | UReport2ReportDefinitionCache（实现 `ReportDefinitionCache`） | 本地缓存解析后的模板定义，Redis 只存版本号，通过版本号比对实现多实例缓存失效 |
| 请求包装器模式 | UReport2SessionRequestWrapper、UReport2ErrorLogRequestWrapper | 包装 HttpServletRequest，分别提供稳定 Session 编号与异常日志脱敏 |
| 策略模式（AJ 数据源） | AjDataSourceTypeEnum（Family JDBC/HTTP/MONGODB/REDIS）+ AjDataSourceExecutor | 按 15 种数据源类型路由到不同取数实现（JDBC/HTTP/MongoDB/Redis） |
| 策略模式（AJ 数据报表） | AjDocumentHandler 接口 + Excel/Word/Pdf 三个实现（service/ajreport/document/handler） | 按报表类型分派快照校验、填数预览、文件导出与打印，三种类型各自公开的字段由处理类决定 |
| SQL 模板模式（AJ） | AjSqlTemplate、AjSqlXmlTemplate | 数据集 SQL 参数绑定与 MyBatis 动态标签（动态 SQL）解析 |
| 版本号条件更新（AJ） | AjReportDO 的 version 字段 + AjReportMapper.updateByIdAndVersion | 同一张报表基本信息与设计内容共用一个版本号，修改基本信息、保存设计都校验并加一；冲突报 AJ_DATA_VERSION_CONFLICT（1_003_002_001）或 AJ_PRINT_VERSION_CONFLICT（1_003_003_002） |
| 乐观锁模式（AJ） | AjDataSetDO/AjDataSourceDO 的 version 字段（@Version 插件） | 数据集、数据源保存带版本号，冲突报 AJ_DATA_VERSION_CONFLICT（1_003_002_001） |

## 依赖关系

- **上游**（本模块依赖）:
  - Framework starter: yudao-spring-boot-starter-web、yudao-spring-boot-starter-security、yudao-spring-boot-starter-mybatis、yudao-spring-boot-starter-biz-tenant、yudao-spring-boot-starter-redis、yudao-spring-boot-starter-excel、yudao-spring-boot-starter-test
  - 业务模块: yudao-module-system（提供 `RoleCodeEnum` 超管角色编码；另通过 framework 的 OAuth2TokenCommonApi、PermissionCommonApi 完成 token 校验与权限查询）
  - 第三方: jimureport-spring-boot-starter 2.3.4（积木报表）、jimubi-spring-boot-starter 2.3.2（积木仪表盘）、ureport2-spring-boot-starter 2.0.1（UReport2，版本由 yudao-dependencies 管理）
  - AJ-Report 相关: groovy（数据集 Groovy javaBean 数据转换）、fastjson2（Univer 快照与 AJ 报表内部对象序列化）、pdfbox（Excel/Word 报表与打印导出 PDF、PDF 套打）、mongodb-driver-sync（optional，MongoDB 数据源）、com.sap.cloud.db.jdbc:ngdbc（optional，SAP HANA）
  - 中间件: Redis（UReport2 模板版本号缓存、AJ 分享码输错计数；由 yudao-spring-boot-starter-redis 提供）
- **下游**（依赖本模块）: 无。模块在根 `pom.xml` 的 `<modules>` 与 `yudao-server/pom.xml` 的依赖中默认被注释，未随 yudao-server 启用；启用需手动取消两处注释。
- **运行期开关**: UReport2 由 `ureport.enabled` 控制（`@ConditionalOnProperty`，默认开启）；关闭后不注册模板缓存、ReportProvider 与 SecurityFilter，但 `UReport2FileService` 仍可保存与删除模板。

## 详细文档

- [api-goview-project.md](api-goview-project.md) - GoView 项目管理
- [api-goview-data.md](api-goview-data.md) - GoView 数据查询
- [api-jmreport.md](api-jmreport.md) - 积木报表集成
- [api-ureport2.md](api-ureport2.md) - UReport2 中国式报表集成
- [api-ajreport.md](api-ajreport.md) - AJ-Report 看表入口/大屏/数据集/数据源/数据报表/打印模板/分享
- [data-model.md](data-model.md) - 数据模型详情
- [pitfalls.md](pitfalls.md) - 注意事项与已知坑点
- [code-patterns.md](code-patterns.md) - 代码模式与扩展指南

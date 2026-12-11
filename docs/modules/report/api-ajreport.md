# AJ-Report 集成接口 (AjReportController 等)

> 迁移自 AJ-Report 的报表能力域：报表看表入口、大屏设计、数据集、数据源、数据报表（Excel/Word/PDF 三类共用）、打印模板（HiPrint）、报表分享与匿名访问。接口为 yudao 自研实现（复用 AJ-Report 的表结构与能力模型），权限标识统一为 `report:aj:模块:动作` 格式。五类报表（screen/excel/word/pdf/print）统一存于一张 `report_aj_report` 表，增删改查下放到各功能域 Controller，`/report/aj/report` 只保留按编码的看表入口。

## 接口路径前缀

- `/report/aj/report`  (Controller: AjReportController，看表入口)
- `/report/aj/dashboard`  (Controller: AjDashboardController)
- `/report/aj/data-set`  (Controller: AjDataSetController)
- `/report/aj/data-source`  (Controller: AjDataSourceController)
- `/report/aj/document`  (Controller: AjDocumentController)
- `/report/aj/print`  (Controller: AjPrintController)
- `/report/aj/share`  (Controller: AjShareController)
- `/report/aj/share-access`  (Controller: AjShareAccessController，匿名访问)

## 1. AJ 报表看表入口 (AjReportController)

业务菜单挂载的看表页按编码打开报表时，先在这里拿到报表的类型，再用对应类型的查看器。报表的增删改查在数据报表（AjDocumentController）、大屏报表（AjDashboardController）、打印模板（AjPrintController）各自的接口里。

### 1.1 接口清单

| 接口路径 | HTTP方法 | 说明 | 权限标识 |
|---------|---------|------|---------|
| /report/aj/report/get-by-code | GET | 按编码获得 AJ 报表的基本信息（只返回 id/code/name/type/status，其余字段为空） | 无 @PreAuthorize（Service 内按功能域动态校验） |

**业务逻辑**:
1. 报表不存在、是打印模板（print 类型走自己的接口）、没有所属功能域的权限（大屏 report:aj:dashboard:query/design、数据报表 report:aj:document:query/design 任一）、已关闭且没有设计权限——统一报 AJ_REPORT_NOT_EXISTS（1_003_002_110），不区分原因
2. 可见范围校验 validateReportReadable：不在范围内时报「没有该报表的访问权限」（AJ_REPORT_NO_ACCESS 1_003_002_115；列表已让同功能域的人知道报表存在，所以这里区分提示）
3. 可见范围名单、版本号等不返回

## 2. AJ 大屏 (AjDashboardController)

大屏报表（screen）的完整 CRUD 与设计能力；报表基本信息（含可见范围）与设计内容都在统一报表表上，由大屏域接管（AjReportTypeEnum.SCREEN_TYPES 限定，数据报表/打印模板碰不到大屏行，反之亦然）。

### 2.1 接口清单

| 接口路径 | HTTP方法 | 说明 | 权限标识 |
|---------|---------|------|---------|
| /report/aj/dashboard/create | POST | 创建 AJ 大屏报表 | report:aj:dashboard:create |
| /report/aj/dashboard/update | PUT | 修改 AJ 大屏报表（基本信息、可见范围；必须带版本号） | report:aj:dashboard:update |
| /report/aj/dashboard/delete | DELETE | 删除 AJ 大屏报表（逻辑删除，同时撤销它的全部分享；删除后同编码可重建） | report:aj:dashboard:delete |
| /report/aj/dashboard/delete-list | DELETE | 批量删除 AJ 大屏报表 | report:aj:dashboard:delete |
| /report/aj/dashboard/copy | POST | 复制 AJ 大屏报表（基本信息、可见范围、设计内容一起复制；分享不复制） | report:aj:dashboard:create |
| /report/aj/dashboard/get | GET | 获得 AJ 大屏报表的基本信息（基本信息、可见范围；不含设计内容；校验可见范围） | report:aj:dashboard:query、report:aj:dashboard:update、report:aj:dashboard:design 任一 |
| /report/aj/dashboard/page | GET | 获得 AJ 大屏报表分页（不按可见范围过滤；不读 content 大列，只含列表展示字段） | report:aj:dashboard:query、report:aj:dashboard:design 任一 |
| /report/aj/dashboard/get-design | GET | 获得 AJ 大屏的设计内容（报表目录里没有该编码时，返回所有属性为空的对象；大屏尚未保存时 content 为空） | report:aj:dashboard:query、report:aj:dashboard:design 任一 |
| /report/aj/dashboard/design | PUT | 保存 AJ 大屏的设计内容（整组替换该报表的全部组件；带主表版本号做乐观锁，返回保存后的版本号） | report:aj:dashboard:design |
| /report/aj/dashboard/get-data | POST | 获取 AJ 大屏单个图层的数据（返回数据行数组） | report:aj:dashboard:query、report:aj:dashboard:design 任一 |
| /report/aj/dashboard/get-data-page | POST | 分页获取表格组件的数据（只支持表格组件，见 2.3） | report:aj:dashboard:query、report:aj:dashboard:design 任一 |
| /report/aj/dashboard/export | GET | 导出大屏 ZIP（showDataSet 0/1/2，见 2.4） | report:aj:dashboard:export |
| /report/aj/dashboard/import | POST | 导入大屏 ZIP（覆盖式，见 2.5） | report:aj:dashboard:import（含数据集定义另需 report:aj:data-set:create，含脚本另需 report:aj:data-set:script） |

### 2.2 保存设计（design）与版本号

- **说明**: 请求 `AjDashboardDesignReqVO` 带 reportId、reportCode、content（设计器生成的 `{dashboard, widgets}` JSON 串，原样写入报表行的 content 列）与 version。版本号与库里不一致时拒绝（整组替换组件、content 落在统一报表表上，与基本信息共用同一个版本号，由 AjReportMapper 显式条件更新），成功返回保存后的版本号。
- **版本号语义**: 修改基本信息（update）与保存设计（design）都校验并加一同一个版本号；下载次数加一不动它。前端设计器保存后，基本信息编辑页持有的版本号即过期，反之亦然，需重新打开页面获取。

### 2.3 分页取数（get-data-page）

- **说明**: 只有表格组件支持分页取数（否则报 AJ_DASHBOARD_DATA_PAGE_TABLE_ONLY 1_003_002_138）；请求 `contextData` 带 `pageNo`、`pageSize`，返回当页数据行（PageResult）与真实总数，不补全时间轴。
- **SQL Server 等限制**: TOP/OFFSET 分页要求最外层 ORDER BY 是查询结果里的列，否则报 1_003_002_073 / 1_003_002_074（见第 10 节错误码）。

### 2.4 导出大屏（export）

- **参数**: `reportCode`（必填）、`showDataSet`（默认 1）——0 不含数据集；1 含数据集引用（不带定义）；2 完整包附带数据集定义（dataset.json），另需 `report:aj:data-set:query` 权限（缺权限报 1_003_002_137）
- **响应**: ZIP 文件流（ServletUtils.writeAttachment），文件名 `{reportCode}.zip`

### 2.5 导入大屏（import）

- **参数**: `reportCode`（必填）、`file`（multipart ZIP 文件）
- **说明**: 覆盖指定报表的设计；导入文件带数据集定义时另需 `report:aj:data-set:create`（缺权限拒绝整个导入，报 1_003_002_134），数据集定义含 JS/Groovy 脚本时另需 `report:aj:data-set:script`

## 3. AJ 数据集 (AjDataSetController)

数据集分 sql、http 两类，是图表取数的统一入口；含查询参数（param）与数据转换（transform）两组子表。

### 3.1 接口清单

| 接口路径 | HTTP方法 | 说明 | 权限标识 |
|---------|---------|------|---------|
| /report/aj/data-set/create | POST | 创建数据集（含 JS/Groovy 脚本另需 script 权限） | report:aj:data-set:create |
| /report/aj/data-set/update | PUT | 修改数据集（脚本有变化另需 script 权限） | report:aj:data-set:update |
| /report/aj/data-set/delete | DELETE | 删除数据集（连带删除查询参数、数据转换） | report:aj:data-set:delete |
| /report/aj/data-set/delete-list | DELETE | 批量删除数据集 | report:aj:data-set:delete |
| /report/aj/data-set/get | GET | 获得数据集（连同查询参数、数据转换） | report:aj:data-set:query |
| /report/aj/data-set/page | GET | 获得数据集分页 | report:aj:data-set:query |
| /report/aj/data-set/copy | POST | 复制数据集（连同参数、转换；被复制的数据集含脚本另需 script 权限） | report:aj:data-set:copy |
| /report/aj/data-set/test | POST | 测试预览数据集（见 3.2） | report:aj:data-set:create、report:aj:data-set:update 任一 |
| /report/aj/data-set/export | GET | 导出数据集 JSON（格式同大屏 ZIP 内 dataset.json，不含数据源连接配置） | report:aj:data-set:query |
| /report/aj/data-set/import | POST | 导入数据集（同编码跳过；含脚本另需 script 权限） | report:aj:data-set:create |
| /report/aj/data-set/verify-param | POST | 校验查询参数（执行 JS 校验规则，返回布尔或替换后的字符串） | report:aj:data-set:script |
| /report/aj/data-set/simple-list | GET | 开启中的数据集精简列表（登录即可，仅返回 id/code/name/description/type） | 无（登录即可） |
| /report/aj/data-set/get-by-code | GET | 按编码获得数据集（最少披露，见 3.3） | report:aj:data-set:query、report:aj:dashboard:design、report:aj:document:design、report:aj:print:design 任一 |

### 3.2 测试预览（test）

- **说明**: 请求里出现 JS/Groovy 转换或 JS 校验规则时另需 `report:aj:data-set:script`（否则报 AJ_DATA_SET_SCRIPT_FORBIDDEN 1_003_002_056）；例外：带编号、有 `report:aj:data-set:update` 权限、且提交的脚本与库里一致时不需要。
- **缓存**: 结果按数据集 `cacheTime`（秒，0 不缓存）做节点内存缓存（`AjDataSetResultCache`，不走 Redis）；全局上限由 `yudao.report.ajreport.cache.*` 控制。

### 3.3 最少披露（simple-list 与 get-by-code）

- `simple-list`（登录即可访问）只返回编号、编码、名称、描述、类型，不带 query、sampleResult。
- `get-by-code`（大屏、Excel、Word、PDF、打印模板设计器绑定数据集使用）不返回 query、sourceCode、脚本、sampleResult。
- 修改这两个接口时不能带出敏感字段（同 `data-source/simple-list` 的约定）。

## 4. AJ 数据源 (AjDataSourceController)

数据源连接配置以 JSON 存于 `config` 字段；编码与类型创建后不可修改（报 1_003_002_029）。支持 15 种数据源类型（枚举 `AjDataSourceTypeEnum`：mysql/oracle/mssqlserver/postgresql/dameng/openGauss/Kingbase/sap_hana/elasticsearch_sql/kudu_impala/jdbc/http/tdengine/mongodb/redis），类型是否启用由字典 `report_aj_data_source_type` 控制。

### 4.1 接口清单

| 接口路径 | HTTP方法 | 说明 | 权限标识 |
|---------|---------|------|---------|
| /report/aj/data-source/create | POST | 创建数据源（@ApiAccessLog sanitizeKeys="config" 脱敏） | report:aj:data-source:create |
| /report/aj/data-source/update | PUT | 修改数据源（编码、类型不可改；@ApiAccessLog 脱敏） | report:aj:data-source:update |
| /report/aj/data-source/delete | DELETE | 删除数据源 | report:aj:data-source:delete |
| /report/aj/data-source/delete-list | DELETE | 批量删除数据源 | report:aj:data-source:delete |
| /report/aj/data-source/get | GET | 获得数据源（返回配置原文，口令与 HTTP 第三方鉴权密钥置空） | report:aj:data-source:query |
| /report/aj/data-source/page | GET | 获得数据源分页（不返回 config） | report:aj:data-source:query |
| /report/aj/data-source/simple-list | GET | 数据源精简列表（登录即可，仅返回 code/name/type） | 无（登录即可） |
| /report/aj/data-source/test-connection | POST | 测试数据源连接（@ApiAccessLog 脱敏） | report:aj:data-source:query |
| /report/aj/data-source/type-list | GET | 数据源类型的连接表单字段（登录即可） | 无（登录即可） |

### 4.2 敏感信息处理

- **详情（get）**: 解析库中 config 原文返回；`password` 一律置空（修改时重新输入）；HTTP 类型的请求头、请求体原样返回（编辑需要），第三方鉴权（auth）内的 header/body 密钥置空。
- **分页（page）**: 不返回 config。
- **simple-list**: 登录即可访问，只返回编码、名称、类型，不带 config。
- **type-list**: 表单字段定义——口令用 password 框且不预填默认值，请求头/请求体/jdbcUrl/apiUrl/connectUrl 用 textarea；类型名称、排序、启用状态取宿主字典 `report_aj_data_source_type`。

### 4.3 HTTP 数据源

- 第三方鉴权：config 的 `auth` 节点放账号、密钥（header/body），请求时自动附加。
- 响应体上限与超时可配：`yudao.report.ajreport.http.max-response-bytes`（默认 0 不限制，超限报 1_003_002_009）、connect/read-timeout-ms 等（见第 9 节）。

## 5. AJ 数据报表 (AjDocumentController)

Excel、Word、PDF 三类「数据报表」共用的功能域（AjReportTypeEnum.DOCUMENT_TYPES）。设计内容为各自类型的 Univer 快照（IWorkbookData JSON），存在统一报表表的 content 列；Excel 报表已从原 Luckysheet 工作簿迁移到 Univer 快照。

### 5.1 接口清单

| 接口路径 | HTTP方法 | 说明 | 权限标识 |
|---------|---------|------|---------|
| /report/aj/document/create | POST | 创建 AJ 数据报表 | report:aj:document:create |
| /report/aj/document/update | PUT | 修改 AJ 数据报表（基本信息、可见范围；必须带版本号） | report:aj:document:update |
| /report/aj/document/delete | DELETE | 删除 AJ 数据报表（逻辑删除，同时撤销它的全部分享；删除后同编码可重建） | report:aj:document:delete |
| /report/aj/document/delete-list | DELETE | 批量删除 AJ 数据报表 | report:aj:document:delete |
| /report/aj/document/copy | POST | 复制 AJ 数据报表（基本信息、可见范围、设计内容一起复制；分享不复制） | report:aj:document:create |
| /report/aj/document/get | GET | 获得 AJ 数据报表（基本信息、可见范围；不含设计内容） | report:aj:document:query、report:aj:document:update、report:aj:document:design 任一 |
| /report/aj/document/page | GET | 获得 AJ 数据报表分页（不按可见范围过滤；不读 content 大列，只含列表展示字段） | report:aj:document:query、report:aj:document:design 任一 |
| /report/aj/document/get-design | GET | 获得 AJ 数据报表的设计内容（始终带报表编号、类型和版本号；还没保存过内容时只返回元数据；报表不存在或不是数据报表时返回空） | report:aj:document:query、report:aj:document:design 任一 |
| /report/aj/document/design | PUT | 保存 AJ 数据报表的设计内容（带报表编号和版本号，版本号与库里不一致时拒绝；内容按库里报表的类型校验；返回保存后的版本号） | report:aj:document:design |
| /report/aj/document/preview | POST | 预览 AJ 数据报表（服务端把数据集数据填进库里保存的内容，返回填好数据的快照；PDF 报表由浏览器按快照生成 PDF） | report:aj:document:query、report:aj:document:design 任一 |
| /report/aj/document/import | POST | 导入文件为设计内容：xlsx/docx/PDF 转成对应类型的 Univer 快照返回（只转换不保存），返回 content/fileName（仅 PDF）/pageCount（仅 PDF）/warnings（不保留、降级、去掉的内容清单） | report:aj:document:design |
| /report/aj/document/export | POST | 导出数据报表：返回文件流，内容同预览。Excel 报表按 exportType 导 xlsx/PDF/Word（docx），Word 报表导 docx，PDF 报表导 PDF（@ApiAccessLog operateType=EXPORT） | report:aj:document:query、report:aj:document:design 任一 |
| /report/aj/document/print | POST | 打印数据报表：返回 PDF 文件流（inline），内容同预览；权限、取数同导出。目前只有 Word 报表支持，否则报 AJ_DOCUMENT_PRINT_UNSUPPORTED 1_003_002_140 | report:aj:document:query、report:aj:document:design 任一 |

- **保存设计**: 请求 `AjDocumentDesignReqVO` 带 reportId（取自设计详情，报表删除后同编码重建时旧设计器的保存被拒绝）、reportCode、setCodes、setParam、content 与 version。content 为报表类型对应的 Univer 快照 JSON 串，UTF-8 编码后 ≤ 16777215 字节；版本号与基本信息共用（同 2.2）。
- **导出类型**: exportType 取值 excel/pdf/word（AjExcelExportTypeEnum）；AJ-Report 源的 gaea_template_excel/gaea_template_pdf 不再接受；word 为芋道新增（第一个工作表写成可编辑表格）。不支持导出类型报 AJ_DOCUMENT_EXPORT_TYPE_UNSUPPORTED 1_003_002_141。
- **PDF/Word 导出**: 需服务器有中文字体（同 Excel，见第 9 节配置与 [pitfalls.md](pitfalls.md) 7.4）；可配 `yudao.report.ajreport.excel.pdf-font-path`。
- **Service 内策略分派**: AjDocumentService 按报表类型路由到 AjDocumentHandler 的三个实现（Excel/Word/Pdf），各自决定快照校验、填数预览、导出与打印，以及对外公开的字段。

## 6. AJ 打印模板 (AjPrintController)

HiPrint 打印模板域（AjReportTypeEnum.PRINT），模板也是统一报表表里 type=print 的一行，content 为 `{paper, template}` JSON（paper 纸张、template 为 HiPrint 模板），至多关联 1 个数据集（set_codes）。

### 6.1 接口清单

| 接口路径 | HTTP方法 | 说明 | 权限标识 |
|---------|---------|------|---------|
| /report/aj/print/create | POST | 创建打印模板 | report:aj:print:create |
| /report/aj/print/update | PUT | 修改打印模板的基本信息（名称、备注；必须带版本号。版式、关联的数据集在保存设计的接口里改） | report:aj:print:update |
| /report/aj/print/design | PUT | 保存打印模板的设计内容（版式 content 与关联数据集 setCode；必须带版本号，返回保存后的版本号；冲突报 AJ_PRINT_VERSION_CONFLICT 1_003_003_002） | report:aj:print:design |
| /report/aj/print/delete | DELETE | 删除打印模板 | report:aj:print:delete |
| /report/aj/print/copy | POST | 复制打印模板（内容同源，使用新编码、新名称；读取源模板版式需同时有查看或设计权限） | report:aj:print:create 且（report:aj:print:query、report:aj:print:design 任一） |
| /report/aj/print/get | GET | 获得打印模板 | report:aj:print:query、report:aj:print:design 任一 |
| /report/aj/print/get-by-code | GET | 按编码获得打印模板（业务页打印用：登录即可，同租户按编码精确匹配，只取开启的打印模板） | 无 @PreAuthorize（登录即可） |
| /report/aj/print/page | GET | 获得打印模板分页（不按可见范围过滤；只含列表展示的字段，与大屏、文档列表一致） | report:aj:print:query、report:aj:print:design 任一 |
| /report/aj/print/get-data-set | GET | 获得打印模板关联的数据集（最少披露：字段、查询参数，不含 query、脚本；未关联、数据集已删除时返回空） | report:aj:print:query、report:aj:print:design 任一 |
| /report/aj/print/data | POST | 按模板关联的数据集取数（后台预览、打印用：数据集取自库里保存的模板，查询参数只取该数据集声明过的；返回已转换数据行） | report:aj:print:query、report:aj:print:design 任一 |

- **内容校验**: 保存设计时按最低安全规则校验（AjPrintContentValidator），不合法报 AJ_PRINT_CONTENT_INVALID 1_003_003_003。
- **取数**: 未关联数据集时报 AJ_PRINT_DATA_SET_NOT_BOUND 1_003_003_004；模板被修改（如更换了数据集）后旧页面取数报 AJ_PRINT_DATA_VERSION_CHANGED 1_003_003_007。

## 7. AJ 报表分享 (AjShareController)

分享码（口令）只在创建响应里出现一次，其他接口都不返回（分页只返回 `passwordEnabled` 布尔值）。

| 接口路径 | HTTP方法 | 说明 | 权限标识 |
|---------|---------|------|---------|
| /report/aj/share/create | POST | 创建分享（Service 内按报表类型要求 dashboard:share（大屏）、document:share（Excel/Word/PDF）或 print:share（打印模板），并校验创建人在报表的可见范围内） | 无 @PreAuthorize（动态校验 report:aj:dashboard:share / report:aj:document:share / report:aj:print:share） |
| /report/aj/share/page | GET | 获得分享分页 | report:aj:share:query |
| /report/aj/share/delay | PUT | 延期分享（原过期时间顺延，不换令牌种子；校验当前用户在报表的可见范围内，锁定分享行并重读） | report:aj:share:delay |
| /report/aj/share/delete | DELETE | 删除分享 | report:aj:share:delete |
| /report/aj/share/delete-list | DELETE | 批量删除分享 | report:aj:share:delete |

- **创建**: 生成分享编码与分享码（口令）；`token_seed` 为每条分享私有的 32 字节随机种子，未配置全局 `token-secret` 时由它派生 HS256 签名密钥；创建时按 `report_type` 动态校验权限（类型不允许报 1_003_002_192）并校验可见范围。
- **延期**: 在原过期时间上顺延 validDays；不重新生成令牌种子，已打开页面持有的访问令牌继续可用。报表已删除时它的分享已一并撤销，按分享不存在处理。

## 8. 匿名分享访问 (AjShareAccessController)

不需要登录：类级 `@PermitAll + @TenantIgnore`。先用分享编码（和分享码）换取访问令牌，再带着请求头访问（请求头名默认 `Aj-Share-Token`，可配 `yudao.report.ajreport.share.token-header`）。匿名请求没有可信的租户：按库里的分享记录定位租户（不采用请求头的租户编号），校验租户可用后用 `TenantUtils.execute` 切换到该租户完成请求；任何校验失败统一返回「分享链接已失效」（1_003_002_191）。

| 接口路径 | HTTP方法 | 说明 | 权限标识 |
|---------|---------|------|---------|
| /report/aj/share-access/get | GET | 获得分享基本信息（只返回报表类型、报表名称、是否需要分享码） | 无（匿名） |
| /report/aj/share-access/verify | POST | 校验分享码换取访问令牌（输错 5 次锁 600s，见第 9 节配置） | 无（匿名） |
| /report/aj/share-access/dashboard | GET | 匿名获得大屏详情 | 无（匿名） |
| /report/aj/share-access/dashboard-data | POST | 匿名获取大屏单个图层数据（数据集必须在该大屏已保存组件的引用范围内） | 无（匿名） |
| /report/aj/share-access/dashboard-data-page | POST | 匿名分页获取表格组件数据 | 无（匿名） |
| /report/aj/share-access/document | GET | 匿名获得数据报表（Excel 报表带工作簿模板、查询参数、数据集编码；Word、PDF 报表只返回报表名称、类型，不返回模板原文、查询参数） | 无（匿名） |
| /report/aj/share-access/document-preview | POST | 匿名预览数据报表（请求体只接受查询参数 setParam；PDF 报表只返回按渲染白名单组装的公开快照，由浏览器生成 PDF） | 无（匿名） |
| /report/aj/share-access/document-export | POST | 匿名导出数据报表（请求体带 setParam 与 exportType；Excel 按 exportType 导 xlsx/PDF/docx，Word 导 docx，PDF 导 PDF） | 无（匿名） |
| /report/aj/share-access/document-print | POST | 匿名打印数据报表（返回 PDF 文件流 inline，放进 iframe 打印；校验、取数同匿名导出；目前只有 Word 报表支持） | 无（匿名） |
| /report/aj/share-access/print | GET | 匿名获得打印模板（只读预览用：返回模板名称和保存的版式；不接收业务数据，不能编辑） | 无（匿名） |
| /report/aj/share-access/print-data | POST | 匿名按打印模板关联的数据集取数（数据集只取库里保存的关联，查询参数只取该数据集声明过的；没有关联数据集时返回空列表） | 无（匿名） |

- **verify**: 校验分享码成功后签发 HS256 访问令牌（TTL 默认 900 秒）；输错计数存 Redis `report:aj:share_verify_fail:{shareCode}`，达到 `verify-max-failures`（默认 5）次后锁定 `verify-lock-seconds`（默认 600 秒）。
- **document 四接口**: 内容按 `validateDocumentAccess` 校验令牌时确认的那一行报表取（按编号取行，不按分享记录里的编码再查——防同编码重建后读错），请求不带报表编码和类型；数据集和内容只用库里保存的，请求体只接受查询参数和导出类型；数据集不在分享访问范围内报 1_003_002_197。
- **PDF 公开快照**: PDF（套打）报表的匿名详情/预览只返回按渲染白名单组装的公开快照（逐字段赋值，不按同名字段拷贝，防止带出查询参数、数据集编码），不返回原快照、底图原文件。
- **print 两接口**: 按校验令牌时确认的报表编号取打印模板，不使用请求里的任何编码；模板未关联数据集时 print-data 返回空列表。

## 9. 配置（yudao.report.ajreport.*）

配置类 `AjReportProperties`（前缀 `yudao.report.ajreport`）：

| 配置段 | 关键项 | 默认值 |
|-------|--------|--------|
| sql | max-rows（查询结果上限，0 不限）、query-timeout-seconds（0 不限）、read-only | 0 / 0 / false |
| http | connect-timeout-ms、read-timeout-ms、connection-request-timeout-ms、retry-times、max-total-connect、max-connect-per-route、keep-alive-seconds、keep-alive-target-host、trust-all-ssl、max-response-bytes | 2000 / 30000 / 200 / 2 / 1000 / 200 / 60 / 空 / true / 0 |
| share | token-secret（必须 ≥32 字符，@AssertTrue 启动校验）、token-header（默认 Aj-Share-Token）、access-token-ttl-seconds、verify-max-failures、verify-lock-seconds | 空 / Aj-Share-Token / 900 / 5 / 600 |
| excel | pdf-font-path（Excel/Word 报表导出 PDF 与打印输出共用的中文字体文件路径，见 AjPdfFontLoader） | 空 |
| cache | max-ttl-seconds、max-total-rows、max-entry-rows（数据集结果内存缓存上限） | 3600 / 100000 / 5000 |

- 不配置 `share.token-secret` 时，每条分享用私有 `token_seed` 派生 HS256 签名密钥（派生域 `yudao:ajreport:share-access-token:hs256:`）。
- 数据集结果缓存为节点内存缓存（`AjDataSetResultCache`），不走 Redis；Redis 仅存分享码输错计数 `report:aj:share_verify_fail:{shareCode}`。
- Word/PDF 报表导出与打印的字体复用 `excel.pdf-font-path` 配置（AjWordPdfWriter/AjPdfWriter 走 AjPdfFontLoader，同 Excel 导出 PDF）。

## 10. 错误码说明

AJ-Report 域使用 `1_003_002_000 ~ 1_003_002_279` 段与独立的打印模板段 `1_003_003_000` 起（ErrorCodeConstants），按小模块分段：通用 000–019、数据源 020–049、数据集 050–089、数据集脚本 090–109、报表 110–129、大屏 130–159、Excel 160–189、分享 190–219、Word 220–249、PDF 250–279；打印模板独立段 1_003_003_000 起。

| 错误码 | 常量 | 消息 | 分组 |
|-------|------|------|------|
| 1_003_002_001 | AJ_DATA_VERSION_CONFLICT | 数据已被他人修改，请刷新后重试 | 通用 |
| 1_003_002_002 | AJ_PARAM_TOO_LONG | {} 长度不能超过 {} | 通用 |
| 1_003_002_003 | AJ_PARAM_REQUIRED | {} 不能为空 | 通用 |
| 1_003_002_009 | AJ_HTTP_RESPONSE_TOO_LARGE | 响应体超过 {} 字节，请缩小查询范围 | 通用 |
| 1_003_002_020 | AJ_DATA_SOURCE_NOT_EXISTS | 数据源不存在 | 数据源 |
| 1_003_002_021 | AJ_DATA_SOURCE_CODE_DUPLICATE | 数据源编码已存在 | 数据源 |
| 1_003_002_022 | AJ_DATA_SOURCE_TYPE_NOT_SUPPORTED | 数据源类型 {} 不支持 | 数据源 |
| 1_003_002_023 | AJ_DATA_SOURCE_CONFIG_INVALID | 数据源连接配置不合法：{} | 数据源 |
| 1_003_002_025 | AJ_DATA_SOURCE_CONNECTION_FAILED | 数据源连接失败：{} | 数据源 |
| 1_003_002_026 | AJ_DATA_SOURCE_EXECUTE_FAILED | 数据源执行失败：{} | 数据源 |
| 1_003_002_027 | AJ_DATA_SOURCE_QUERY_TIMEOUT | 数据源查询超时（{} 秒），请缩小查询范围 | 数据源 |
| 1_003_002_028 | AJ_DATA_SOURCE_ROWS_EXCEED | 数据源查询结果超过 {} 行，请缩小查询范围 | 数据源 |
| 1_003_002_029 | AJ_DATA_SOURCE_IMMUTABLE | 数据源的编码和类型创建后不可修改 | 数据源 |
| 1_003_002_031 | AJ_DATA_SOURCE_VERSION_REQUIRED | 缺少版本号，请刷新后重试 | 数据源 |
| 1_003_002_032 | AJ_DATA_SOURCE_TYPE_DISABLED | 数据源类型 {} 未启用，请在字典 report_aj_data_source_type 中启用 | 数据源 |
| 1_003_002_033 | AJ_DATA_SOURCE_AUTH_FAILED | HTTP 数据源鉴权失败：{} | 数据源 |
| 1_003_002_050 | AJ_DATA_SET_NOT_EXISTS | 数据集不存在 | 数据集 |
| 1_003_002_051 | AJ_DATA_SET_CODE_DUPLICATE | 数据集编码已存在 | 数据集 |
| 1_003_002_052 | AJ_DATA_SET_IMMUTABLE | 数据集的编码创建后不可修改 | 数据集 |
| 1_003_002_053 | AJ_DATA_SET_VERSION_REQUIRED | 缺少版本号，请刷新后重试 | 数据集 |
| 1_003_002_054 | AJ_DATA_SET_TYPE_NOT_SUPPORTED | 数据集类型 {} 不支持，仅支持 sql、http | 数据集 |
| 1_003_002_055 | AJ_DATA_SET_TRANSFORM_TYPE_NOT_SUPPORTED | 数据转换类型 {} 不支持，仅支持 js、javaBean、dict | 数据集 |
| 1_003_002_056 | AJ_DATA_SET_SCRIPT_FORBIDDEN | 没有脚本权限（report:aj:data-set:script），不能新增、修改含 JS/Groovy 脚本的内容 | 数据集 |
| 1_003_002_058 | AJ_DATA_SET_PARAM_VERIFY_FAILED | 查询参数校验未通过 | 数据集 |
| 1_003_002_059 | AJ_DATA_SET_PARAM_INCOMPLETE | 查询参数替换不完整，请检查占位符对应的参数 | 数据集 |
| 1_003_002_060 | AJ_DATA_SET_SQL_TEMPLATE_INVALID | SQL 里的参数无法绑定：{} | 数据集 |
| 1_003_002_061 | AJ_DATA_SET_SQL_DYNAMIC_INVALID | 动态 SQL 指令不合法：{} | 数据集 |
| 1_003_002_064 | AJ_DATA_SET_PAGE_INVALID | 分页参数不合法：{} | 数据集 |
| 1_003_002_065 | AJ_DATA_SET_PAGE_NOT_SUPPORTED | 数据源类型 {} 不支持分页取数 | 数据集 |
| 1_003_002_066 | AJ_DATA_SET_HTTP_CONFIG_INVALID | HTTP 数据集配置不合法：{} | 数据集 |
| 1_003_002_067 | AJ_DATA_SET_RESULT_PARSE_FAILED | 解析返回数据失败：{} | 数据集 |
| 1_003_002_068 | AJ_DATA_SET_DICT_INVALID | 字典转换配置不合法：{} | 数据集 |
| 1_003_002_069 | AJ_DATA_SET_DEFINITION_INVALID | 数据集定义不合法：{} | 数据集 |
| 1_003_002_070 | AJ_DATA_SET_CHILD_ID_DUPLICATE | 数据集{}的编号 {} 重复，请刷新后重试 | 数据集 |
| 1_003_002_071 | AJ_DATA_SET_TRANSFORM_STAGE_INVALID | 数据转换的执行阶段不合法：{} | 数据集 |
| 1_003_002_072 | AJ_DATA_SET_QUERY_INVALID | 数据集查询配置不合法：{} | 数据集 |
| 1_003_002_073 | AJ_DATA_SET_PAGE_ORDER_REQUIRED | 数据源类型 {} 分页取数需要 SQL 带最外层的 ORDER BY，请按唯一键（或含唯一键的列组合）排序后重试 | 数据集 |
| 1_003_002_074 | AJ_DATA_SET_PAGE_ORDER_NOT_COLUMN | 数据源类型 {} 的 SQL 已用 TOP 或 OFFSET 限定行数，分页取数时最外层 ORDER BY 须是查询结果里的列（列名、别名或序号；库区分大小写时须与查询中的大小写相同） | 数据集 |
| 1_003_002_075 | AJ_DATA_SET_SQL_XML_INVALID | SQL 的 MyBatis 动态标签不合法：{} | 数据集 |
| 1_003_002_091 | AJ_SCRIPT_EXECUTE_ERROR | 脚本执行错误：{} | 数据集脚本 |
| 1_003_002_110 | AJ_REPORT_NOT_EXISTS | 报表不存在 | 报表 |
| 1_003_002_111 | AJ_REPORT_CODE_DUPLICATE | 报表编码已存在 | 报表 |
| 1_003_002_112 | AJ_REPORT_TYPE_NOT_SUPPORTED | 报表类型 {} 不支持 | 报表 |
| 1_003_002_113 | AJ_REPORT_IMMUTABLE | 报表的编码和类型创建后不可修改 | 报表 |
| 1_003_002_114 | AJ_REPORT_VERSION_REQUIRED | 缺少版本号，请刷新后重试 | 报表 |
| 1_003_002_115 | AJ_REPORT_NO_ACCESS | 没有该报表的访问权限 | 报表 |
| 1_003_002_129 | AJ_DASHBOARD_CONTENT_INVALID | 大屏设计内容不是合法的 JSON 对象 | 大屏 |
| 1_003_002_130 | AJ_DASHBOARD_REPORT_TYPE_INVALID | 报表 {} 不是大屏报表 | 大屏 |
| 1_003_002_131 | AJ_DASHBOARD_NOT_DESIGNED | 大屏尚未保存设计内容，无法导出 | 大屏 |
| 1_003_002_132 | AJ_DASHBOARD_IMPORT_FILE_INVALID | 导入文件不合法：{} | 大屏 |
| 1_003_002_133 | AJ_DASHBOARD_IMPORT_LIMIT_EXCEEDED | 导入文件超出限制：{} | 大屏 |
| 1_003_002_134 | AJ_DASHBOARD_IMPORT_PERMISSION_DENIED | 导入文件包含数据集定义，需要权限 {}，当前账号没有该权限，已拒绝整个导入 | 大屏 |
| 1_003_002_135 | AJ_DASHBOARD_EXPORT_FAILED | 导出大屏失败：{} | 大屏 |
| 1_003_002_136 | AJ_DASHBOARD_EXPORT_TYPE_INVALID | 导出方式 {} 不支持，只能是 0、1、2 | 大屏 |
| 1_003_002_137 | AJ_DASHBOARD_EXPORT_PERMISSION_DENIED | 导出完整包（含数据集定义）需要权限 {}，当前账号没有该权限 | 大屏 |
| 1_003_002_138 | AJ_DASHBOARD_DATA_PAGE_TABLE_ONLY | 只有表格组件支持分页取数 | 大屏 |
| 1_003_002_139 | AJ_DASHBOARD_DATA_SET_NOT_ALLOWED | 数据集不在该大屏的访问范围内 | 大屏 |
| 1_003_002_140 | AJ_DOCUMENT_PRINT_UNSUPPORTED | 该类型的报表不支持打印 | 数据报表（Excel、Word、PDF 共用） |
| 1_003_002_141 | AJ_DOCUMENT_EXPORT_TYPE_UNSUPPORTED | 该类型的报表不支持导出为 {} | 数据报表（Excel、Word、PDF 共用） |
| 1_003_002_162 | AJ_EXCEL_CONTENT_NOT_EXISTS | 报表尚未保存内容，请先在设计器中保存 | Excel |
| 1_003_002_163 | AJ_EXCEL_JSON_INVALID | 报表内容不是合法的工作簿 JSON | Excel |
| 1_003_002_164 | AJ_EXCEL_JSON_TOO_LARGE | 报表内容过大（{} 字节），不能超过 {} 字节 | Excel |
| 1_003_002_165 | AJ_EXCEL_SET_PARAM_INVALID | 查询参数不是合法的 JSON 对象：{} | Excel |
| 1_003_002_166 | AJ_EXCEL_EXPORT_TYPE_UNSUPPORTED | 不支持的导出类型：{} | Excel |
| 1_003_002_168 | AJ_EXCEL_EXPORT_FAILED | 报表导出失败：{} | Excel |
| 1_003_002_169 | AJ_EXCEL_PDF_FONT_NOT_FOUND | 导出 PDF 找不到可用的中文字体，请在服务器安装中文字体，或配置 yudao.report.ajreport.excel.pdf-font-path 指向一个带 TrueType 轮廓的中文字体文件（.ttf、.ttc，如文泉驿微米黑；CFF 轮廓的 .otf、Noto Sans CJK 不支持子集嵌入） | Excel |
| 1_003_002_170 | AJ_EXCEL_PDF_FONT_INVALID | yudao.report.ajreport.excel.pdf-font-path 配置的字体文件无法使用：{} | Excel |
| 1_003_002_171 | AJ_EXCEL_LAYOUT_UNSUPPORTED | 模板暂不支持：{}，请调整模板后重试 | Excel |
| 1_003_002_172 | AJ_EXCEL_IMPORT_FAILED | Excel 文件导入失败：{} | Excel |
| 1_003_002_190 | AJ_SHARE_NOT_EXISTS | 分享不存在 | 分享 |
| 1_003_002_191 | AJ_SHARE_LINK_INVALID | 分享链接已失效 | 分享 |
| 1_003_002_192 | AJ_SHARE_NO_PERMISSION | 没有权限分享该类型的报表 | 分享 |
| 1_003_002_194 | AJ_SHARE_CODE_GENERATE_FAILED | 生成分享编码失败，请重试 | 分享 |
| 1_003_002_195 | AJ_SHARE_VERIFY_FAILED | 分享码输入不正确 | 分享 |
| 1_003_002_196 | AJ_SHARE_VERIFY_LOCKED | 分享码输错次数过多，请稍后再试 | 分享 |
| 1_003_002_197 | AJ_SHARE_DATA_SET_NOT_ALLOWED | 数据集不在该分享的访问范围内 | 分享 |
| 1_003_002_222 | AJ_WORD_JSON_INVALID | 报表内容不是合法的文档 JSON | Word |
| 1_003_002_223 | AJ_WORD_JSON_TOO_LARGE | 报表内容过大（{} 字节），不能超过 {} 字节 | Word |
| 1_003_002_224 | AJ_WORD_SET_PARAM_INVALID | 查询参数不是合法的 JSON 对象：{} | Word |
| 1_003_002_225 | AJ_WORD_CONTENT_NOT_EXISTS | 报表尚未保存内容，请先在设计器中保存 | Word |
| 1_003_002_226 | AJ_WORD_TEMPLATE_UNSUPPORTED | 模板暂不支持：{}，请调整模板后重试 | Word |
| 1_003_002_227 | AJ_WORD_EXPORT_FAILED | 报表导出失败：{} | Word |
| 1_003_002_228 | AJ_WORD_IMPORT_FAILED | Word 文件导入失败：{} | Word |
| 1_003_002_252 | AJ_PDF_JSON_INVALID | 报表内容不是合法的 PDF 快照 JSON | PDF |
| 1_003_002_253 | AJ_PDF_JSON_TOO_LARGE | 报表内容过大（{} 字节），不能超过 {} 字节 | PDF |
| 1_003_002_254 | AJ_PDF_SET_PARAM_INVALID | 查询参数不是合法的 JSON 对象：{} | PDF |
| 1_003_002_255 | AJ_PDF_CONTENT_NOT_EXISTS | 报表尚未保存内容，请先在设计器中保存 | PDF |
| 1_003_002_256 | AJ_PDF_TEMPLATE_UNSUPPORTED | 模板暂不支持：{}，请调整模板后重试 | PDF |
| 1_003_002_257 | AJ_PDF_EXPORT_FAILED | 报表导出失败：{} | PDF |
| 1_003_002_258 | AJ_PDF_IMPORT_FAILED | PDF 文件导入失败：{} | PDF |
| 1_003_003_000 | AJ_PRINT_NOT_EXISTS | 打印模板不存在 | 打印模板 |
| 1_003_003_001 | AJ_PRINT_CODE_DUPLICATE | 打印模板编码已存在 | 打印模板 |
| 1_003_003_002 | AJ_PRINT_VERSION_CONFLICT | 打印模板已被他人修改，请刷新后重试 | 打印模板 |
| 1_003_003_003 | AJ_PRINT_CONTENT_INVALID | 打印模板内容不合法：{}（{}） | 打印模板 |
| 1_003_003_004 | AJ_PRINT_DATA_SET_NOT_BOUND | 打印模板未关联数据集，请先在设计器中选择并保存 | 打印模板 |
| 1_003_003_006 | AJ_PRINT_SET_PARAM_INVALID | 查询参数不是合法的 JSON 对象：{} | 打印模板 |
| 1_003_003_007 | AJ_PRINT_DATA_VERSION_CHANGED | 打印模板已被修改（如更换了数据集），请重新打开后再取数 | 打印模板 |

- 字典类型 5 个（已入种子 SQL）：`report_aj_data_source_type`、`report_aj_data_set_type`、`report_aj_data_set_transform_type`、`report_aj_report_type`（含 screen/excel/word/pdf/print 五项）、`report_aj_share_valid_days`（常量见 `enums/DictTypeConstants`）。
- 操作日志：AJ 各 ServiceImpl 约 20 处 `@LogRecord`，常量集中在 `enums/LogRecordConstants`。

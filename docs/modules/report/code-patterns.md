# 报表代码模式与扩展指南 (report)

> 本文档移植自模块 Skill 知识库（skill-report.yaml），提供该模块的代码模式、扩展指南与关键文件索引。

## 代码模式

### Controller 层规范

标准注解组合：

- `@Tag(name = "管理后台 - XXX")`
- `@RestController`
- `@RequestMapping("/report/xxx")`
- `@Validated`
- `@PreAuthorize("@ss.hasPermission(...)")`

示例（GoViewProjectController）：

```java
@Tag(name = "管理后台 - GoView 项目")
@RestController
@RequestMapping("/report/go-view/project")
@Validated
public class GoViewProjectController {

    @Resource
    private GoViewProjectService goViewProjectService;

    @PostMapping("/create")
    @Operation(summary = "创建项目")
    @PreAuthorize("@ss.hasPermission('report:go-view-project:create')")
    public CommonResult<Long> createProject(@Valid @RequestBody GoViewProjectCreateReqVO createReqVO) {
        return success(goViewProjectService.createProject(createReqVO));
    }
}
```

### Service 层规范

- 接口模式：定义接口 + 使用 `@Service` 注解的实现类
- 实现模式：使用 `@Validated` 注解支持参数校验，依赖注入使用 `@Resource`

```java
public interface GoViewProjectService {

    Long createProject(@Valid GoViewProjectCreateReqVO createReqVO);
    void updateProject(@Valid GoViewProjectUpdateReqVO updateReqVO);
    void deleteProject(Long id);
    GoViewProjectDO getProject(Long id);
    PageResult<GoViewProjectDO> getMyProjectPage(PageParam pageReqVO, Long userId);
}

@Service
@Validated
public class GoViewProjectServiceImpl implements GoViewProjectService {

    @Resource
    private GoViewProjectMapper goViewProjectMapper;

    @Override
    public Long createProject(GoViewProjectCreateReqVO createReqVO) {
        GoViewProjectDO goViewProject = BeanUtils.toBean(createReqVO, GoViewProjectDO.class)
                .setStatus(CommonStatusEnum.DISABLE.getStatus());
        goViewProjectMapper.insert(goViewProject);
        return goViewProject.getId();
    }
}
```

### 框架能力：平台共享数据租户编号（`TenantUtils.GLOBAL_TENANT_ID`）

框架在 `TenantUtils` 新增常量 `GLOBAL_TENANT_ID = 0L`，表示「平台共享数据」的租户编号——它是有明确含义的租户 0，区别于「未设置租户上下文」时的 `null`。UReport2 的报表定义缓存与文件元数据按「当前租户优先、无租户上下文时归入平台」读写：

```java
// UReport2ReportDefinitionCache / UReport2FileServiceImpl
private static Long getTenantId() {
    return ObjUtil.defaultIfNull(TenantContextHolder.getTenantId(), TenantUtils.GLOBAL_TENANT_ID);
}
```

适用场景与注意：
- 需要把数据归档到「所有租户共享」的空间、或读取平台级模板/定义时，用 `GLOBAL_TENANT_ID` 作为租户条件，不要自己写魔法值 `0L`
- 不要把「租户上下文未设置」（`TenantContextHolder.getTenantId() == null`）与「平台共享」（租户 0）混为一谈：落库前先按 `defaultIfNull` 归一化，查询平台数据时按 `tenant_id = GLOBAL_TENANT_ID` 精确过滤
- 写平台级共享数据若表受租户插件管控，需配合 `TenantUtils.executeIgnore(...)` 并显式 `setTenantId(GLOBAL_TENANT_ID)`，避免租户拦截器按当前租户改写（同 hrm 工资条模板的做法）

### DAL 层规范

Mapper 继承 `BaseMapperX<DO>`，使用 default 方法实现自定义查询：

```java
@Mapper
public interface GoViewProjectMapper extends BaseMapperX<GoViewProjectDO> {

    default PageResult<GoViewProjectDO> selectPage(PageParam reqVO, Long userId) {
        return selectPage(reqVO, new LambdaQueryWrapperX<GoViewProjectDO>()
                .eq(GoViewProjectDO::getCreator, userId)
                .orderByDesc(GoViewProjectDO::getId));
    }
}
```

### 版本号：乐观锁插件（@Version）与显式条件更新并存

框架 mybatis starter 全局装配了 MyBatis-Plus 的 `OptimisticLockerInnerInterceptor`：DO 带 `@Version` 字段且版本值非空时，`updateById` 会自动追加 `version = ?` 条件并回写 `version + 1`，更新影响 0 行即并发冲突。**但该插件在版本号为 null 时会跳过检查**，AJ 报表子域因此分两种做法：

- **AjDataSetDO、AjDataSourceDO 仍用 `@Version` 插件**（数据集、数据源的 update 走 updateById）：

```java
// DO 侧
@Version
private Integer version; // 建议列默认值 0，NOT NULL

// Service 侧：updateById 返回 false 即版本冲突，转换为业务异常
if (dataSetMapper.updateById(dataSet) == 0) {
    throw exception(AJ_DATA_VERSION_CONFLICT); // 1_003_002_001「数据已被他人修改，请刷新后重试」
}
```

- **AjReportDO（统一报表表）不用 @Version 插件**：由 `AjReportMapper.updateByIdAndVersion(updateObj, id, types, version)` 显式条件更新（`WHERE id = ? AND type IN (...) AND version = ?` 并 `SET version = version + 1`），Service 不直接调用 updateById、deleteById。大屏报表、数据报表（Excel/Word/PDF）、打印模板共表，基本信息与设计内容**共用一个版本号**：修改基本信息、保存设计都校验并加一（下载次数加一不动它）；大屏/数据报表冲突报 AJ_DATA_VERSION_CONFLICT（1_003_002_001），打印模板冲突报 AJ_PRINT_VERSION_CONFLICT（1_003_003_002）。

注意事项：乐观锁插件只对 `updateById(entity)` 生效，`LambdaUpdateWrapper` 的 `update` 不带版本条件；新增 DO 想接入插件时同步在建表 SQL 加 `version` 列；查询回显时必须把 version 带给前端、提交时原样带回，否则永远冲突或永远不拦截。走显式条件更新的报表域同理——基本信息编辑页与设计器持有的版本号会互相失效（保存任一侧后另一侧的版本号即过期）。

### 宽容 JSON 解析（JsonUtils.parseTreeQuietly）

数据集字段预览/样例解析（`AjDataSetServiceImpl`）对第三方数据源返回的 JSON 使用 `JsonUtils.parseTreeQuietly`：空串或解析失败返回 `null` 而非抛异常，失败时按「无样例数据」降级展示，不要让格式异常阻断数据集保存。

### 框架能力：文件输出 ServletUtils.writeInline / writeAttachment（可指定 contentType）与 ContentTypeEnum

框架 `ServletUtils`（yudao-common）补齐了字节型文件输出能力：`writeAttachment` 新增可指定内容类型的重载，新增 `writeInline`（Content-Disposition 为 inline，浏览器直接打开而不是触发下载）；配套新增 `ContentTypeEnum` 提供 PDF、DOCX、PNG/JPEG/GIF/BMP 等常用 MIME 常量。AJ 数据报表的导出与打印即按该组合实现：

```java
// Service 侧：导出结果 BO 统一携带文件名 + 内容 + contentType（取自 ContentTypeEnum）
// AjDocumentPdfHandler
return new AjDocumentExportBO(report.getCode() + ".pdf", pdf, ContentTypeEnum.PDF.getType());
// 图片类型按扩展名映射，见 AjWordDocxImporter#mimeType（PNG/JPEG/GIF/BMP）

// Controller 侧：下载用 attachment（匿名分享导出），打印/预览用 inline（返回 PDF 供 iframe 直接打开）
ServletUtils.writeAttachment(response, file.getFileName(), file.getContentType(), file.getContent()); // AjShareAccessController#document-export
ServletUtils.writeInline(response, file.getFileName(), file.getContentType(), file.getContent());     // AjDocumentController#printDocument、AjShareAccessController#document-print
```

适用场景与注意：

- 新增导出/下载端点不要手写 `Content-Disposition` + `URLEncoder`：文件名由框架统一按 UTF-8 编码（空格编码为 `+`），并自动设置 contentType 与 `Content-Length`
- 旧的两参重载 `writeAttachment(response, filename, content)` 仍可用（固定 `application/octet-stream`）；需要浏览器按真实类型处理（PDF 直接预览、图片回显）时，用带 contentType 的重载或 `writeInline`
- 响应头必须在写内容之前设置：内容超过响应缓冲区时响应会被提交，之后再设置的响应头不生效（`ServletUtils` 内部已保证先设头后写内容，勿在其后又追加响应头）
- 大文件流式转发（边读边写、不设置 Content-Length）走 infra 的 `FileTypeUtils.writeAttachment`（见 [api-file.md](../infra/api-file.md)）；`ServletUtils` 适合内存中已有的 byte[] 一次性输出

### 异常处理

错误码段：`1_003_000_xxx`（GoView 域）、`1_003_001_xxx`（UReport2 域）、`1_003_002_xxx`（AJ-Report 域，000~279 按小模块再分段）、`1_003_003_xxx`（AJ 打印模板域）

| 错误码 | 消息 | 常量名 |
|-------|------|--------|
| 1_003_000_000 | GoView 项目不存在 | GO_VIEW_PROJECT_NOT_EXISTS |
| 1_003_000_001 | GoView SQL 不合法：{} | GO_VIEW_SQL_INVALID |
| 1_003_000_002 | GoView SQL 查询不支持当前数据库，仅支持 MySQL、MariaDB、PostgreSQL | GO_VIEW_SQL_DB_NOT_SUPPORTED |
| 1_003_000_003 | GoView SQL 查询不能在多数据源本地事务（@DSTransactional）中执行 | GO_VIEW_SQL_TRANSACTION_NOT_SUPPORTED |
| 1_003_000_004 | GoView SQL 查询结果超过 {} 行，请缩小查询范围 | GO_VIEW_SQL_ROWS_EXCEED |
| 1_003_001_000 | UReport2 报表模板不存在 | UREPORT2_FILE_NOT_EXISTS |
| 1_003_002_001 | 数据已被他人修改，请刷新后重试 | AJ_DATA_VERSION_CONFLICT |
| 1_003_002_029 | 数据源的编码和类型创建后不可修改 | AJ_DATA_SOURCE_IMMUTABLE |
| 1_003_002_056 | 没有脚本权限（report:aj:data-set:script），不能新增、修改含 JS/Groovy 脚本的内容 | AJ_DATA_SET_SCRIPT_FORBIDDEN |
| 1_003_002_169 | 导出 PDF 找不到可用的中文字体 | AJ_EXCEL_PDF_FONT_NOT_FOUND |
| 1_003_002_191 | 分享链接已失效 | AJ_SHARE_LINK_INVALID |
| 1_003_003_002 | 打印模板已被他人修改，请刷新后重试 | AJ_PRINT_VERSION_CONFLICT |

> AJ-Report 域完整错误码清单（约 90 个，1_003_002_000~279，另打印模板独立段 1_003_003_000 起）见 [api-ajreport.md](api-ajreport.md) 第 10 节。使用方式：

```java
if (goViewProjectMapper.selectById(id) == null) {
    throw exception(GO_VIEW_PROJECT_NOT_EXISTS);
}
// UReport2 模板
if (file == null) {
    throw exception(UREPORT2_FILE_NOT_EXISTS);
}
// AJ-Report（数据源编码/类型不可改）
if (ObjUtil.notEqual(dataSource.getCode(), reqVO.getCode())) {
    throw exception(AJ_DATA_SOURCE_IMMUTABLE);
}
```

> 新增错误码时按子域顺延：GoView 域继续使用 `1_003_000_xxx`，UReport2 域使用 `1_003_001_xxx`，AJ-Report 域使用 `1_003_002_xxx`（数据报表段 140–141、Word 段 220–249、PDF 段 250–279 已占用），打印模板域使用 `1_003_003_xxx`；注意避开 system 的 `1_002` 段与 member 的 `1_004` 段。

### 统一响应

- 成功：`CommonResult.success(data)`
- 失败：`throw exception(ERROR_CODE)`

### 权限标识

业务代码中动态校验的权限标识集中定义于 `enums/PermissionConstants`，与菜单配置保持一致；接口上的 `@PreAuthorize` 仍直接书写权限标识字符串。

| 常量 | 权限标识 | 说明 |
|-----|---------|------|
| UREPORT2_QUERY | report:ureport:query | 查看：查看报表列表，预览、打印、导出已保存的报表 |
| UREPORT2_DESIGN | report:ureport:design | 设计：新建、设计、保存、删除报表，配置数据源；包含查看权限的全部功能 |
| AJ_DATA_SOURCE_UPDATE | report:aj:data-source:update | 数据源详情接口据此决定是否返回请求头、请求体等连接配置 |
| AJ_DATA_SET_QUERY | report:aj:data-set:query | 导出大屏完整包（含数据集定义）需要 |
| AJ_DATA_SET_CREATE | report:aj:data-set:create | 导入大屏（含数据集定义）需要 |
| AJ_DATA_SET_UPDATE | report:aj:data-set:update | 没有脚本权限者修改数据集时，脚本未改动的测试预览需要 |
| AJ_DATA_SET_SCRIPT | report:aj:data-set:script | 含 JS/Groovy 脚本的数据集操作、参数校验 |
| AJ_DASHBOARD_SHARE | report:aj:dashboard:share | 创建大屏报表的分享（Service 内动态校验） |
| AJ_DASHBOARD_DESIGN | report:aj:dashboard:design | 保存大屏设计；看表入口据此决定是否放宽状态限制 |
| AJ_DASHBOARD_QUERY | report:aj:dashboard:query | 大屏报表查看；看表入口的动态校验用 |
| AJ_DOCUMENT_SHARE | report:aj:document:share | 创建数据报表（Excel/Word/PDF）的分享（Service 内动态校验） |
| AJ_DOCUMENT_DESIGN | report:aj:document:design | 保存数据报表设计、文件转换；看表入口的动态校验用 |
| AJ_DOCUMENT_QUERY | report:aj:document:query | 数据报表查看；看表入口的动态校验用 |
| AJ_PRINT_SHARE | report:aj:print:share | 创建打印模板的分享（Service 内动态校验） |

> `UReport2SecurityFilter` 使用上述常量做动态权限校验；`UReport2FileController` 的接口仍直接书写 `report:ureport:query`、`report:ureport:design` 字符串。AJ 域接口上的 `@PreAuthorize` 直接书写 `report:aj:模块:动作` 字符串，Service 内动态校验（脚本权限、分享权限、看表入口的功能域权限）使用常量。GoView 相关权限（`report:go-view-project:*`、`report:go-view-data:*`）只在接口注解中使用，未收敛到常量类。

### AJ 排版与快照引擎（framework/ajreport/core）

AJ 数据报表（Excel/Word/PDF）的设计内容统一为各自类型的 **Univer 快照**（IWorkbookData JSON，fastjson2 序列化），引擎按子包分层，Service 层不直接碰排版细节：

| 子包 | 关键类 | 职责 |
|------|--------|------|
| core/excel | AjUniverSnapshotUtil / AjUniverSnapshotReader / AjUniverSnapshotWriter | Univer 快照（IWorkbookData）与内部表格模型互转（Excel 报表已从 Luckysheet 工作簿整体迁移到 Univer 快照，AjLuckysheetConstants 已改名 AjExcelSheetConstants） |
| core/excel | AjXlsxSnapshotImporter、AjXlsDocxWriter、AjXlsExportUtil、AjXlsPdfWriter、AjExcelSheetExpander、AjExcelPreviewUtil | xlsx 导入转快照、xlsx 导 Word（可编辑表格）、xlsx/PDF 导出、数据展开与预览填数 |
| core/excel | AjPdfFont、AjPdfFontLoader、AjPdfSystemFontFinder | 服务端中文字体加载（`yudao.report.ajreport.excel.pdf-font-path`），Excel/Word/PDF 导出与打印共用 |
| core/word | AjWordDocBody、AjWordDocxImporter、AjWordDocxWriter、AjWordSnapshotFiller、AjWordPdfWriter | docx 导入导出、快照填数、Word 报表服务端排版 PDF（打印载体），基于 POI XWPF + PDFBox；只区分一种服务端中文字体，粗体斜体为模拟 |
| core/pdf | AjPdfImporter、AjPdfSanitizer、AjPdfSnapshotFiller、AjPdfWriter、AjPdfPublicSnapshot | PDF 套打：底图导入与净化、快照填数、服务端出 PDF、匿名分享的渲染白名单公开快照 |
| core/print | AjPrintContentValidator | HiPrint 打印模板内容的最低安全校验 |

Service 层配套的策略族在 `service/ajreport/document/handler`：`AjDocumentHandler` 接口 + Excel/Word/Pdf 三个实现（AjDocumentExcelHandler/AjDocumentWordHandler/AjDocumentPdfHandler）+ `AjDocumentSetParamUtils`（参数合并），按报表类型分派快照校验、填数预览、导出与打印。快照与内部对象统一用 **fastjson2**（模块 pom 新增 `com.alibaba.fastjson2:fastjson2`）。

## 扩展指南

### 新增报表功能

1. 在 dal/dataobject 下创建 DO 实体类，继承 BaseDO
2. 在 dal/mysql 下创建 Mapper 接口，继承 BaseMapperX
3. 在 controller/admin/vo 下创建请求/响应 VO
4. Controller/Service 中使用 `BeanUtils.toBean` 做 DO/VO 转换（本模块已统一，不再建 MapStruct Convert）
5. 在 service 下创建 Service 接口和实现类
6. 在 controller/admin 下创建 Controller
7. 在 enums/ErrorCodeConstants 添加错误码

### 新增数据源类型

GoView 数据集查询目前支持 SQL 与 HTTP 两种数据源，新增其他数据源类型的步骤：

1. 在 GoViewDataController 中新增查询方法，如 getDataByElasticsearch
2. 在 GoViewDataService 接口中定义新方法
3. 在 GoViewDataServiceImpl 中实现查询逻辑
4. 创建对应的请求 VO（如 GoViewDataGetByEsReqVO）
5. 添加权限注解 `@PreAuthorize("@ss.hasPermission(...)")`

示例（新增 Elasticsearch 数据源查询）：

```java
@RequestMapping("/get-by-es")
@Operation(summary = "使用 Elasticsearch 查询数据")
@PreAuthorize("@ss.hasPermission('report:go-view-data:get-by-es')")
public CommonResult<GoViewDataRespVO> getDataByEs(@Valid @RequestBody GoViewDataGetByEsReqVO reqVO) {
    return success(goViewDataService.getDataByEs(reqVO));
}
```

### 新增 AJ 数据源类型

AJ 数据源类型由枚举 `AjDataSourceTypeEnum`（含 Family：JDBC/HTTP/MONGODB/REDIS 与表单字段定义）+ 字典 `report_aj_data_source_type`（控制名称、排序、启用）共同定义，新增类型步骤：

1. 在 `AjDataSourceTypeEnum` 中新增枚举项（type、label、sort、Family、表单字段）；类型取值必须是枚举子集，字典只控制展示与启用
2. JDBC 族类型由 `AjJdbcManager` 通用处理（需确认驱动依赖，如 SAP HANA 的 `com.sap.cloud.db.jdbc:ngdbc` 为 optional 依赖，需在 yudao-server 显式引入）
3. 非 JDBC 族（HTTP/MONGODB/REDIS）需在对应 Executor（`AjHttpExecutor` 等）补充取数实现
4. 种子 SQL 中向 `report_aj_data_source_type` 字典补充字典项

### 新增 AJ 业务子域

AJ-Report 域按「统一报表表 + 功能域 Controller」组织（大屏 AjDashboardController、数据报表 AjDocumentController、打印模板 AjPrintController 共用 report_aj_report，type 列区分），新增功能域类型时：

1. 在 `enums/ajreport/report/AjReportTypeEnum` 新增类型与类型组常量（DOCUMENT_TYPES/SCREEN_TYPES/PRINT_TYPES 同型），并在字典 `report_aj_report_type` 种子 SQL 补字典项
2. 在 `controller/admin/ajreport/{子域}` 创建 VO 与 Controller（报表元数据直接复用 `report/vo` 下的 AjReport 系列 VO），权限标识统一 `report:aj:模块:动作`
3. 在 `service/ajreport/{子域}` 创建 Service；读报表元数据一律走 `AjReportMapper` 的 selectMeta*/selectWithContent* 方法（按 types 限定功能域、不读 content 大列），写操作走 `updateByIdAndVersion` 显式条件更新；写操作加 `@LogRecord`（常量集中在 `enums/LogRecordConstants`）
4. 在 `enums/ErrorCodeConstants` 的 AJ-Report 段（`1_003_002_xxx`）内按小模块分段顺延错误码，或新开 `1_003_003_xxx` 段
5. 涉及敏感字段的接口按「最少披露」原则处理（参考 data-source/simple-list 与 get 的脱敏做法）

### 扩展 UReport2 模板存储与缓存

UReport2 通过自定义 `ReportProvider` 把模板读写落到数据库，通过 `ReportDefinitionCache` 在多实例间保持一致。扩展时注意以下约定：

1. **模板名称先规范化**：所有以名称为身份的地方（数据库读写、本地缓存、Redis 版本号）都先调用 `UReport2FileNameUtils#normalize`（去掉尾部 ASCII 空格，与 MySQL PAD SPACE 比较规则一致）。
2. **先落库再发布版本号**：`UReport2FileServiceImpl#saveFile`/`deleteFile` 无外层事务（自动提交），先写数据库，再通过 `UReport2FileVersionRedisDAO#refresh` 发布随机版本号；数据库与 Redis 不在同一事务，需容忍发布失败时各实例短暂使用旧缓存。
3. **本地缓存 key = tenantId + ":" + 规范化模板名**：`UReport2ReportDefinitionCache#buildKey`，避免不同租户同名模板互相覆盖；Redis 只保存版本号，不序列化 `ReportDefinition` 对象图。
4. **不要给 `UReport2DatabaseReportProvider` 增加 getter**：设计器会把 Provider 序列化成 JSON 加载存储列表。
5. **`reportDefinitionCache` 可能不存在**：`UReport2FileServiceImpl` 使用 `@Autowired(required = false)`，`ureport.enabled=false` 时无该 Bean，扩展代码不要假设它一定存在。
6. **新增 UReport2 请求 Action 时同步白名单**：若该 Action 应允许查看权限访问，必须加入 `UReport2SecurityFilter#QUERY_ACTIONS`，否则只持 `report:ureport:query` 的用户会 403。

### 最佳实践

- 数据查询时考虑性能，大数据量场景建议使用 ClickHouse 等列式数据库
- 报表内容使用 JSON 格式存储，前端负责解析渲染
- 项目创建时默认状态为未发布（status=1），需手动发布
- 「我的项目」列表按 `creator` 过滤；但详情、更新、删除接口只校验存在性、未校验归属，存在水平越权（见 [pitfalls.md](pitfalls.md) 2.2）
- 积木报表集成时需注意 Token 传递，通过 customApiHeader 方法处理
- 单测断言错误码与提示：提示带运行时信息（数据库驱动、脚本引擎报错）的场景用框架 test starter 的 `AssertUtils.assertServiceExceptionCode(executable, errorCode)` 只校验错误码，返回的 `ServiceException` 可继续断言提示片段；固定文案场景仍用 `assertServiceException`（码 + 提示全量比对）。AJ 数据源执行器、数据集服务测试已按此拆分

## 模块依赖

内部依赖（其他模块）：

| 模块 | API | 用途 |
|------|-----|------|
| system | OAuth2TokenCommonApi | 积木报表 Token 验证 |
| system | PermissionCommonApi | 积木报表权限校验 |

外部依赖（第三方库）：

| 依赖 | 版本 | 用途 |
|------|------|------|
| jimureport-spring-boot-starter | 管理在父 POM | 积木报表核心依赖，提供报表设计器 |
| jimubi-spring-boot-starter | 管理在父 POM | 积木仪表盘/大屏设计器 |
| ureport2-spring-boot-starter（cn.iocoder.ureport2） | 2.0.1（yudao-dependencies 管理） | UReport2 中国式报表设计器、预览、导出；JDK8 适配分支 |
| groovy | 管理在父 POM | AJ 数据集的 Groovy（javaBean）数据转换（本进程执行） |
| fastjson2 | 管理在父 POM（模块 pom 引入） | Univer 快照与 AJ 报表内部对象序列化 |
| pdfbox | 管理在父 POM | Excel/Word 报表导出 PDF、Word 打印与 PDF 套打输出 |
| mongodb-driver-sync | Spring Boot 管理（optional） | AJ MongoDB 数据源只读文档查询；需要时在 yudao-server 引入 |
| com.sap.cloud.db.jdbc:ngdbc | 管理在父 POM（optional） | AJ SAP HANA 数据源驱动（SAP Developer License） |
| yudao-spring-boot-starter-redis | 框架管理 | UReport2 模板版本号缓存（StringRedisTemplate）、AJ 分享码输错计数 |
| spring-boot-starter-jdbc | Spring Boot 管理 | JdbcTemplate 数据源查询 |
| mapstruct | 管理在父 POM | 对象转换 |

> UReport2 额外依赖 `yudao-spring-boot-starter-biz-tenant` 的 `TenantBaseDO` 与租户插件，以及 Spring Security 过滤器链（`UReport2SecurityFilter` 在 `TENANT_SECURITY_FILTER` 顺序执行，晚于 token 认证）。模块无消息队列依赖。

## 关键文件

| 文件路径 | 说明 |
|---------|------|
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/dal/dataobject/goview/GoViewProjectDO.java | GoView 项目实体类，对应 report_go_view_project 表 |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/service/goview/GoViewProjectService.java | 项目管理服务接口 |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/service/goview/GoViewDataServiceImpl.java | 数据查询服务实现，核心 SQL 查询逻辑 |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/controller/admin/goview/GoViewProjectController.java | 项目管理 HTTP 接口 |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/controller/admin/goview/GoViewDataController.java | 数据查询 HTTP 接口 |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/framework/jmreport/config/JmReportConfiguration.java | 积木报表配置类 |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/framework/jmreport/core/service/JmReportTokenServiceImpl.java | 积木报表 Token 认证适配器 |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/enums/ErrorCodeConstants.java | 错误码定义（GoView + UReport2 + AJ-Report） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/enums/LogRecordConstants.java | 操作日志常量（AJ 域约 20 处 @LogRecord） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/enums/PermissionConstants.java | 权限标识常量（report:ureport:* 与 report:aj:* 动态校验用） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/dal/mysql/goview/GoViewProjectMapper.java | 项目数据访问 Mapper |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/controller/admin/ureport2/UReport2FileController.java | UReport2 模板列表/删除接口 |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/service/ureport2/UReport2FileServiceImpl.java | UReport2 模板保存/删除与版本号发布 |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/dal/dataobject/ureport2/UReport2FileDO.java | UReport2 模板实体（TenantBaseDO） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/dal/mysql/ureport2/UReport2FileMapper.java | UReport2 模板 Mapper（查询不含 content） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/dal/redis/ureport2/UReport2FileVersionRedisDAO.java | UReport2 模板版本号 Redis DAO |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/framework/ureport2/config/UReport2Configuration.java | UReport2 配置类与 ureport.enabled 开关 |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/framework/ureport2/core/provider/UReport2DatabaseReportProvider.java | 数据库 ReportProvider（db: 前缀） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/framework/ureport2/core/cache/UReport2ReportDefinitionCache.java | 多实例模板缓存 |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/framework/ureport2/core/web/UReport2SecurityFilter.java | /ureport/** 登录、租户、权限分级校验 |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/framework/ureport2/core/util/UReport2FileNameUtils.java | 模板名称规范化与 db: 前缀处理 |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/controller/admin/ajreport/report/AjReportController.java | AJ 报表看表入口 HTTP 接口（get-by-code） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/controller/admin/ajreport/dashboard/AjDashboardController.java | AJ 大屏 HTTP 接口（CRUD/设计/取数/导出/导入，13 个端点） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/controller/admin/ajreport/dataset/AjDataSetController.java | AJ 数据集 HTTP 接口（CRUD/测试预览/导入导出/脚本校验） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/controller/admin/ajreport/datasource/AjDataSourceController.java | AJ 数据源 HTTP 接口（CRUD/连接测试/类型表单） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/controller/admin/ajreport/document/AjDocumentController.java | AJ 数据报表 HTTP 接口（CRUD/设计/预览/导入/导出/打印，13 个端点） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/controller/admin/ajreport/print/AjPrintController.java | AJ 打印模板 HTTP 接口（CRUD/设计/关联数据集取数，10 个端点） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/controller/admin/ajreport/share/AjShareAccessController.java | AJ 匿名分享访问 HTTP 接口（@PermitAll + @TenantIgnore，11 个端点） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/dal/mysql/ajreport/report/AjReportMapper.java | AJ 统一报表 Mapper（元数据/带内容查询、updateByIdAndVersion 显式条件更新） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/framework/ajreport/core/excel/AjUniverSnapshotUtil.java | Univer 快照与内部模型互转入口（Excel 引擎） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/framework/ajreport/core/word/AjWordPdfWriter.java | Word 报表服务端排版 PDF（打印载体，POI XWPF + PDFBox） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/framework/ajreport/core/pdf/AjPdfWriter.java | PDF 套打服务端出 PDF |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/framework/ajreport/core/print/AjPrintContentValidator.java | HiPrint 打印模板内容最低安全校验 |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/service/ajreport/document/handler/AjDocumentHandler.java | 数据报表按类型分派的策略接口（Excel/Word/Pdf 三实现） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/framework/ajreport/config/AjReportProperties.java | AJ 配置类（yudao.report.ajreport.*） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/framework/ajreport/core/datasource/AjDataSourceExecutor.java | AJ 数据源取数执行器（按 Family 路由） |
| yudao-module-report/src/main/java/cn/iocoder/yudao/module/report/framework/ajreport/core/cache/AjDataSetResultCache.java | AJ 数据集结果内存缓存（不走 Redis） |

## 领域模型

聚合根与值对象：

| 对象 | 类型 | 说明 |
|------|------|------|
| GoViewProject | 聚合根 | 大屏报表项目，包含项目配置、发布状态、报表内容等；对应实体 GoViewProjectDO，关联值对象 GoViewDataRespVO |
| GoViewDataRespVO | 值对象 | 数据响应结构，包含维度（dimensions）和数据明细（source） |
| GoViewProjectCreateReqVO | 值对象 | 项目创建请求参数 |
| GoViewProjectUpdateReqVO | 值对象 | 项目更新请求参数 |
| UReport2File | 聚合根 | UReport2 中国式报表模板，按租户隔离；对应实体 UReport2FileDO，模板 XML 存于 content |
| UReport2FilePageReqVO | 值对象 | UReport2 模板分页请求参数 |
| UReport2FileSaveReqVO | 值对象 | UReport2 模板保存参数（供 Provider 调用，非管理后台接口入参） |
| UReport2FileRespVO | 值对象 | UReport2 模板列表响应（不含 content） |

领域服务：

| 服务 | 类型 | 说明 |
|------|------|------|
| GoViewProjectService | 领域服务 | 管理大屏项目的创建、更新、删除、查询 |
| GoViewDataService | 领域服务 | 提供数据查询能力，支持 SQL/HTTP 等数据源 |
| UReport2FileService | 领域服务 | UReport2 模板保存、删除、查询与版本号发布 |
| UReport2ReportDefinitionCache | 领域服务（框架） | 本地模板缓存 + Redis 版本号比对，实现多实例一致性 |
| UReport2SecurityFilter | 领域服务（框架） | `/ureport/**` 登录、租户、权限分级校验 |

## 设计与架构补充

### 分层架构

| 层 | 职责 | 组件 |
|----|------|------|
| controller | HTTP 接口层，提供 REST API | GoViewProjectController（大屏项目管理接口）、GoViewDataController（数据查询接口，SQL/HTTP）、UReport2FileController（UReport2 模板列表/删除） |
| service | 业务逻辑层 | GoViewProjectService/GoViewProjectServiceImpl（项目管理业务逻辑）、GoViewDataService/GoViewDataServiceImpl（数据查询业务逻辑）、UReport2FileService/UReport2FileServiceImpl（UReport2 模板与版本号） |
| dal | 数据访问层 | GoViewProjectMapper（项目数据访问）、GoViewProjectDO（项目实体）、UReport2FileMapper（模板数据访问）、UReport2FileDO（模板实体）、UReport2FileVersionRedisDAO（版本号 Redis） |
| convert | 对象转换层 | 统一使用 `BeanUtils.toBean` 做 DO/VO 转换（原 `convert` 包已删除：GoViewProjectConvert 删除、ajreport 占位 package-info 删除） |
| framework | 框架集成层 | JmReportConfiguration、JmReportTokenServiceImpl、JmOnlDragExternalServiceImpl、UReport2Configuration、UReport2DatabaseReportProvider、UReport2ReportDefinitionCache、UReport2SecurityFilter、UReport2SessionRequestWrapper、UReport2ErrorLogRequestWrapper、SecurityConfiguration（各桥接类职责详见 [README](README.md) 与 [api-ureport2.md](api-ureport2.md)） |

### 设计原则与设计模式补充

[README](README.md) 已记录适配器模式（JmReportTokenServiceImpl / JmOnlDragExternalServiceImpl）与薄壳集成、Token 桥接等原则，此处补充其余部分：

| 原则/模式 | 说明 |
|-----------|------|
| 单一职责原则 | GoViewProject 负责 project 管理，GoViewData 负责数据查询 |
| 开放封闭原则 | 通过 JmReportTokenServiceI 接口扩展积木报表认证机制 |
| 依赖倒置原则 | Service 层依赖接口而非实现，便于测试和扩展 |
| 策略模式 | 支持多种数据源查询策略（SQL、HTTP），可扩展新数据源 |
| 数据源抽象 | 默认使用 JdbcTemplate，支持切换至 ClickHouse 等大数据引擎 |
| 策略模式（查询入口） | 应用位置：GoViewDataController，支持 getDataBySQL、getDataByHttp 多种数据查询策略 |
| 转换器模式 | 应用位置：全部 Controller/Service 使用 `BeanUtils.toBean` 实现 DO 与 VO 之间的转换（原 GoViewProjectConvert（MapStruct）已删除） |
| 适配器模式（UReport2） | 应用位置：UReport2DatabaseReportProvider，实现 UReport2 的 `ReportProvider`，把模板读写适配到数据库 |
| 缓存一致性模式 | 应用位置：UReport2ReportDefinitionCache，本地缓存模板定义 + Redis 版本号比对，实现多实例缓存失效 |
| 请求包装器模式 | 应用位置：UReport2SessionRequestWrapper（稳定 Session 编号）、UReport2ErrorLogRequestWrapper（异常日志脱敏） |
| 过滤器模式 | 应用位置：UReport2SecurityFilter，补齐 `/ureport/**` 的登录、租户、权限校验 |

### 数据表明细

`report_go_view_project`（GoView 大屏项目表）完整字段，实体 GoViewProjectDO 继承 BaseDO（含 id、creator、create_time、updater、update_time、deleted 基础字段）：

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT | 主键ID，自增 |
| name | VARCHAR(255) | 项目名称 |
| pic_url | VARCHAR(1024) | 预览图片URL |
| content | TEXT | 报表内容，JSON格式配置（历史 optional/go-view.sql 定义为 text；H2 测试脚本为 varchar） |
| status | TINYINT | 发布状态：0-已发布，1-未发布 |
| remark | VARCHAR(255) | 项目备注 |
| creator | VARCHAR(64) | 创建人 |
| create_time | DATETIME | 创建时间 |
| updater | VARCHAR(64) | 更新人 |
| update_time | DATETIME | 更新时间 |
| deleted | BIT(1) | 是否删除 |
| tenant_id | BIGINT | 租户编号（DO 中无此字段，租户插件自动补值与过滤；建表必须包含，见 pitfalls 1.1） |

索引：

| 索引名 | 字段 |
|--------|------|
| PRIMARY KEY | id |

> 除主键外无其它索引。该表建表语句不在当前仓库 `sql/` 中（历史 `sql/mysql/optional/go-view.sql` 已删除），历史脚本与 H2 测试脚本均只声明主键；`creator` 未单独建索引。

表关系（ER）：

| 来源表 | 关联表 | 关系 | 外键 | 说明 |
|--------|--------|------|------|------|
| report_go_view_project | system_users | N:1 | creator | 项目创建人关联用户表 |
| report_ureport_file | system_tenant | N:1 | tenant_id | UReport2 模板按租户隔离（逻辑关联） |

`report_ureport_file`（UReport2 报表模板表）完整字段，实体 UReport2FileDO 继承 TenantBaseDO（含 BaseDO 的审计字段与 tenant_id）：

| 字段 | 类型 | 说明 |
|------|------|------|
| id | BIGINT | 主键ID，自增 |
| name | VARCHAR(128) | 模板名称，不含存储前缀，如 demo.ureport.xml |
| content | VARCHAR | UReport2 XML 模板内容，可能含数据源账号密码（测试 DDL 为 varchar NOT NULL，正式库可酌情改为 LONGTEXT） |
| creator | VARCHAR(64) | 创建人 |
| create_time | DATETIME | 创建时间 |
| updater | VARCHAR(64) | 更新人 |
| update_time | DATETIME | 更新时间 |
| deleted | BIT | 是否删除（逻辑删除，删除后可重建同名模板） |
| tenant_id | BIGINT | 租户编号，NOT NULL DEFAULT 0 |

索引：仅主键 `id`，无唯一索引（同名模板的并发新增没有数据库兜底）。

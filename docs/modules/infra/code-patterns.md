# 基础设施代码模式与扩展指南 (infra)

> 本文档移植自模块 Skill 知识库（skill-infra.yaml），提供该模块的代码模式、扩展指南与关键文件索引。

## 代码模式

### Controller 层规范

标准注解组合：

- `@Tag(name = "管理后台 - xxx")` — Swagger 文档标签
- `@RestController` — REST 控制器
- `@RequestMapping("/infra/xxx")` — 请求路径前缀
- `@Validated` — 参数校验
- `@PreAuthorize("@ss.hasPermission('infra:xxx:action')")` — 权限控制

示例（FileController，文件上传）：

```java
@Tag(name = "管理后台 - 文件存储")
@RestController
@RequestMapping("/infra/file")
@Validated
public class FileController {
    @Resource
    private FileService fileService;

    @PostMapping("/upload")
    @Operation(summary = "上传文件")
    public CommonResult<String> uploadFile(@Valid FileUploadReqVO uploadReqVO) throws Exception {
        MultipartFile file = uploadReqVO.getFile();
        // 边读边写到文件存储器，不把整个文件读入内存
        try (InputStream content = file.getInputStream()) {
            return success(fileService.createFile(content, file.getSize(), file.getOriginalFilename(),
                    uploadReqVO.getDirectory(), file.getContentType()));
        }
    }
}
```

### Service 层规范

- 接口模式：`XxxService` 接口定义业务方法，`XxxServiceImpl` 实现类
- 实现模式：

```java
@Service
@Validated
public class XxxServiceImpl implements XxxService {
    @Resource
    private XxxMapper xxxMapper;

    // 使用 static final 定义常量
    // 使用 @Transactional 注解控制事务
    // 使用 validateXxxExists 方法校验存在性
    // 使用 exception(ErrorCode) 抛出业务异常
}
```

示例（FileServiceImpl，流式上传的核心流程：处理参数 → 探测类型 → 生成路径 → 流式上传存储 → 落库）：

```java
@Service
public class FileServiceImpl implements FileService {
    @Resource
    private FileConfigService fileConfigService;
    @Resource
    private FileMapper fileMapper;

    @Override
    public String createFile(InputStream content, long size, String name, String directory, String type) {
        // 1. 处理参数：name 为空时先写临时文件计算 SHA-256，再从临时文件上传
        // 2. 只读文件头部探测真实 MIME 类型（mark/reset 后流不丢失头部）
        // 3. 生成上传路径
        String path = generateUploadPath(name, directory);
        // 4. 边读边写到文件存储器
        FileClient client = fileConfigService.getMasterFileClient();
        String url = client.upload(content, size, path, type);
        // 5. 保存到数据库
        fileMapper.insert(new FileDO()...);
        return url;
    }
}
```

### DAL 层规范

Mapper 继承 `BaseMapperX<XxxDO>`：

```java
public interface XxxMapper extends BaseMapperX<XxxDO> {
    // 继承 BaseMapperX 获得通用 CRUD 方法
    // 自定义查询方法使用 @Select 注解或 XML
    // 分页查询返回 PageResult<XxxDO>
}
```

示例（FileMapper，使用 `LambdaQueryWrapperX` 的条件拼接与分页）：

```java
public interface FileMapper extends BaseMapperX<FileDO> {
    default PageResult<FileDO> selectPage(FilePageReqVO reqVO) {
        return selectPage(reqVO, new LambdaQueryWrapperX<FileDO>()
                .likeIfPresent(FileDO::getPath, reqVO.getPath())
                .likeIfPresent(FileDO::getType, reqVO.getType())
                .betweenIfPresent(FileDO::getCreateTime, reqVO.getCreateTime())
                .orderByDesc(FileDO::getId));
    }
}
```

### 异常处理

错误码前缀：`1_001_XXX_XXX`（即 1-001-xxx-xxx 段）。

| 错误码 | 消息 |
|--------|------|
| 1_001_000_001 | 参数配置不存在 |
| 1_001_001_000 | 定时任务不存在 |
| 1_001_002_002 | API 错误日志的处理状态只能是已处理或已忽略 |
| 1_001_003_001 | 文件不存在 |
| 1_001_003_004 | 不支持的文件类型（白名单外；图片、`.bin` 的内容类型与后缀不一致也复用此码） |
| 1_001_004_002 | 表定义已经存在 |
| 1_001_004_015 | 树表的字段(id={})不存在，请检查（树表配置引用了不属于本表的字段） |
| 1_001_004_016 | 同步失败，数据库已删除的字段({})仍被树表或子表的关联配置引用，请先修改生成配置 |
| 1_001_006_000 | 文件配置不存在 |
| 1_001_006_002 | 文件配置的存储器({})不合法，存储器不允许修改，请删除后重新创建 |

### 统一响应

- 成功：`CommonResult.success(data)`
- 失败：`throw exception(ErrorCode)`

### SSE 推送（框架 yudao.sse 能力）

框架在 `yudao-spring-boot-starter-websocket` 中新增 `framework/sse` 包（v2026.11 同步到 JDK8），提供 SSE 长连接推送，与 WebSocket 推送并存。infra 是该能力的演示域与对外 API 提供方。

**框架侧行为**（`cn.iocoder.yudao.framework.sse.*`）：

- 连接建立/关闭：starter 的 `SseController` 提供裸路径 `{yudao.sse.path:/infra/sse}/connect`、`/close`（不带 `/admin-api` 前缀，管理端与用户端共用，走 `TokenAuthenticationFilter` 认证）；`yudao.sse.enable` 默认 `false`，开启后才装配。
- 消息发送：业务模块通过 infra 的 `SseSenderApi`（封装 framework `SseMessageSender`）发送，支持三种定位方式：`connectionId`（`sse:` 开头）、`userType + userId`、`userType` 广播；`messageType` 即 SSE 的 `event` 名，`messageContent` 为 JSON 字符串。
- 集群广播：`yudao.sse.sender-type` 可选 `local`（默认，仅本节点）/`redis`/`rocketmq`/`kafka`/`rabbitmq`，配置结构与 WebSocket 的 sender 对应（`yudao.sse.sender-xxx.*`）。
- 运维参数：心跳 `heartbeatInterval`（默认 25s，需小于 Nginx 等代理空闲超时）、连接超时 `emitterTimeout`（默认 30min，到期由客户端按 `retry` 重连）、发送锁超时 `sendTimeout`（默认 3s，慢客户端跳过本条）、连续失败 `maxSendFailures`（默认 3 次断开）。
- 租户隔离：消息按发送时的 `TenantContextHolder.getTenantId()` 随事件下发，投递时只投给同租户连接；租户为空表示系统级广播。userType/tenantId 取自登录用户，不接受请求参数，防止跨租户订阅。

```java
// 其它模块消费 SseSenderApi 的标准写法（参考 system 的 NoticeController）
@Resource
private SseSenderApi sseSenderApi;

// 通知公告保存后向管理端在线用户推送（messageType 与前端监听的 event 名一致）
sseSenderApi.sendObject(UserTypeEnum.ADMIN.getValue(), "notice-push", notice);
```

```java
// infra 模块内的演示域：SseController（get-config / send-demo），与 starter 的 SseController 是两个类
// 发送前先判断功能开关：yudao.sse.enable=false 时 SseMessageSender 未装配（字段判空），SseSenderApi 静默 no-op（详见 pitfalls 8.1）
if (sseMessageSender == null) {
    throw exception0(NOT_IMPLEMENTED.getCode(), "SSE 未开启，请配置 yudao.sse.enable=true");
}
// 未指定接收人时（toUserId 为 null），发送给所有管理员
return success(sseMessageSender.send(null, UserTypeEnum.ADMIN.getValue(), reqVO.getToUserId(),
        DEMO_MESSAGE_TYPE, JsonUtils.toJsonString(content)));
```

**WebSocket 推送的同步变更**：`WebSocketSenderApi` 底层的 `AbstractWebSocketMessageSender` 改用 `WebSocketPushMessage` 载体，发送时补全 `eventId`、`tenantId`、`timestamp`；本节点投递时按消息租户过滤（指定 `sessionId` 的跨租户投递会被拒绝，广播按消息租户切换上下文后匹配），WebSocket 连接握手也支持可选 `&clientId=` 参数（同一客户端重连替换旧连接，格式同 SSE：1-64 位字母数字下划线中划线）。

### SSE / 流式接口的异常响应（GlobalExceptionContentTypeResolver）

框架 web starter 新增异常 Content-Type 预处理器：SSE 流式接口（`Accept: text/event-stream` 且不接受任何 JSON 类型）抛异常时，若未提交响应则预设 `application/json`，保证 `GlobalExceptionHandler` 能正常返回 `CommonResult`，而不是因内容协商失败转发到 `/error` 被 Spring Security 误判为 401。业务模块自建 SSE/流式接口（如 AI 会话流）遇到「异常返回 401 而非错误 JSON」时，先检查是否属于该场景，无需自行处理 Content-Type。

## 扩展指南

### 新增文件存储类型

1. **创建配置类**：在 `framework/file/core/client/` 下创建 `XxxFileClientConfig` 实现 `FileClientConfig`，**并显式注册进 `FileClientConfig` 的 `@JsonSubTypes` 白名单**——否则配置 JSON 无法反序列化（`infra_file_config.config` 解析时抛「未知的 FileClientConfig 类型」）

```java
@Data
public class XxxFileClientConfig implements FileClientConfig {
    private String endpoint;
    private String accessKey;
    private String secretKey;
}

// 同步在 FileClientConfig 的 @JsonSubTypes 中注册：
@JsonSubTypes.Type(value = XxxFileClientConfig.class, name = "cn.iocoder.yudao.module.infra.framework.file.core.client.xxx.XxxFileClientConfig")
```

2. **创建客户端类**：创建 `XxxFileClient` 继承 `AbstractFileClient<XxxFileClientConfig>`

```java
public class XxxFileClient extends AbstractFileClient<XxxFileClientConfig> {
    public XxxFileClient(Long id, XxxFileClientConfig config) {
        super(id, config);
    }

    @Override
    protected void doInit() {
        // 初始化客户端
    }

    @Override
    public String upload(byte[] content, String path, String type) {
        // 实现上传逻辑
    }

    @Override
    public String upload(InputStream content, long size, String path, String type) {
        // 实现流式上传逻辑（边读边写；DB 等无法流式的存储器可退化为整体读入）
    }

    @Override
    public void delete(String path) {
        // 实现删除逻辑
    }

    @Override
    public byte[] getContent(String path) {
        // 实现获取内容逻辑
    }

    @Override
    public InputStream getStream(String path) {
        // 实现打开文件流逻辑，由调用方关闭；文件不存在时部分客户端返回 null
    }
}
```

3. **注册枚举**：在 `FileStorageEnum` 中添加新存储类型

```java
XXX(30, XxxFileClientConfig.class, XxxFileClient.class);
```

4. **测试验证**：编写单元测试验证功能正确性

### 放开新的二进制文件后缀（如 .hex / .ota）

1. 在 `FileServiceImpl.ALLOWED_BINARY_EXTENSIONS`（当前仅含 `bin`）中加入新后缀（小写）。
2. 保留「内容嗅探类型必须为 `application/octet-stream`」的约束，不要直接放行 `application/octet-stream` 类型，否则所有未知后缀、未知内容都会被放行。
3. 后端上传（`createFile(byte[])`）还会校验「内容嗅探类型 == 后缀推断类型」；`presignPutUrl` / `createFile(FileCreateReqVO)` 拿不到内容，只能按后缀推断类型校验，内容安全需在存储端或业务侧补齐。
4. 补充单元测试（参考 `FileServiceImplTest#testCreateFile_success_bin`、`testCreateFile_typeNotAllowed_binContent`、`testCreateFileByPresignedPath_success_bin`）。

### 自定义代码生成模板

1. **创建模板文件**：在 `resources/codegen/` 下创建 `.vm` 模板文件
2. **注册模板路径**：在 `CodegenEngine` 的 `SERVER_TEMPLATES` 或 `FRONT_TEMPLATES` 中添加映射

```java
.put(javaTemplatePath("custom/template"), javaModuleImplMainFilePath("custom/${table.className}Custom"))
```

3. **添加模板变量**：在 `initBindingMap()` 方法中添加模板需要的全局变量
4. **测试生成结果**：使用预览接口验证生成代码

### 最佳实践

- **文件上传路径规范**：使用 `generateUploadPath()` 方法生成唯一路径；默认启用日期前缀（yyyyMMdd），时间戳后缀默认关闭（`PATH_SUFFIX_TIMESTAMP_ENABLE` 静态开关可调整），避免文件名冲突
- **文件类型白名单**：图片、文档、音视频等按内容嗅探类型命中 `ALLOWED_FILE_TYPES`；`.bin` 等固件走 `ALLOWED_BINARY_EXTENSIONS` 双条件校验（后缀 + 内容为 `application/octet-stream`）
- **多数据库方言 SQL**：手写 Mapper SQL 涉及行数限制、日期格式化、分批限量删除时，复用框架的 `SqlDialectUtils`（如 `deleteBatchByLessThan`），不要硬编码 `LIMIT` 等 MySQL 语法；日志清理 SQL 已按此方式改造
- **数据库类型识别归类**：`JdbcUtils.getDbType(url)` 已把 PostgreSQL 兼容的原生驱动统一归为 PostgreSQL 处理（瀚高 `jdbc:highgo:`、openGauss/MogDB `jdbc:opengauss:`、华为 GaussDB `jdbc:gaussdb:`，需 PG 兼容模式建库），复用其序列主键、Quartz、代码生成等适配；神通 OSCAR 已纳入支持（主键策略同 PostgreSQL，用 `nextval('序列名')`）。代码生成等按 `DbType` 分支的逻辑不要自行解析 URL 判断库型，统一走 `JdbcUtils`；MariaDB（`jdbc:mariadb:`）现已单独识别为 `DbType.MARIADB`（`DbTypeEnum.MARIA_DB` 的 find_in_set 方言与 MySQL 一致，SQL 方言保持原样的库型清单也已纳入），使用 MySQL 驱动连接时仍按 MySQL 处理
- **代码生成方言**：菜单 SQL 模板按数据源 URL 解析的 `DbType` 分支输出（MySQL/OceanBase、Oracle/DM/OSCAR、PostgreSQL/KingbaseES、SQL Server），新增数据库支持时同步扩展 `sql.vm`
- **文件配置缓存**：使用 Guava LoadingCache 缓存 FileClient，避免频繁查询数据库，支持异步刷新
- **代码生成同步**：使用 `syncCodegenFromDB()` 同步数据库表结构变更，保持代码生成定义与数据库一致
- **定时任务幂等**：`JobHandler.execute()` 应实现幂等性，避免重复执行产生副作用
- **错误日志追踪**：通过 `traceId` 关联 API 访问日志和错误日志，便于问题排查
- **访问日志脱敏**：框架 `ApiAccessLogFilter` 的默认敏感字段已扩充（新增 `refresh_token`、`oldPassword/newPassword`、`secret/clientSecret`、`apiKey/apiSecret`、`accessKey/accessSecret`、`privateKey(privatePassphrase)` 等），访问日志入库、控制台打印、错误日志 requestParams 三个出口统一脱敏；`@ApiAccessLog.sanitizeKeys` 可追加业务敏感字段（注解现已支持标在 Controller 类上，方法级优先）；脱敏失败丢弃原文而非回传，避免敏感值进日志

## 模块依赖

内部依赖（框架组件）：

| 模块 | 用途 |
|------|------|
| yudao-framework-common | 通用工具类、CommonResult、PageResult 等 |
| yudao-framework-mybatis | MyBatis-Plus 封装、BaseMapperX、BaseDO |
| yudao-framework-quartz | Quartz 封装、JobHandler、SchedulerManager |
| yudao-framework-tenant | 租户支持、@TenantIgnore |

外部依赖（第三方库）：

| 依赖 | 用途 |
|------|------|
| MyBatis-Plus | ORM 框架，提供 CRUD 封装 |
| Quartz | 定时任务调度框架 |
| Velocity | 模板引擎，用于代码生成 |
| Hutool | Java 工具类库 |
| Guava | Google 工具库，使用 Cache、Table 等 |
| MinIO/S3 SDK | 对象存储客户端 |
| Swagger/OpenAPI | API 文档注解 |

> 本模块不依赖任何业务模块；完整的 framework starter 清单与下游依赖模块列表见 [README](README.md) 的「依赖关系」一节，模块间依赖图见 [docs/README.md](../../README.md)。

## 关键文件

| 文件路径 | 说明 |
|---------|------|
| yudao-module-infra/src/main/java/cn/iocoder/yudao/module/infra/service/file/FileServiceImpl.java | 文件服务实现，核心上传下载逻辑 |
| yudao-module-infra/src/main/java/cn/iocoder/yudao/module/infra/service/file/FileConfigServiceImpl.java | 文件配置服务，FileClient 缓存管理 |
| yudao-module-infra/src/main/java/cn/iocoder/yudao/module/infra/framework/file/core/client/FileClient.java | 文件客户端接口定义 |
| yudao-module-infra/src/main/java/cn/iocoder/yudao/module/infra/framework/file/core/client/AbstractFileClient.java | 文件客户端抽象类，模板方法模式 |
| yudao-module-infra/src/main/java/cn/iocoder/yudao/module/infra/framework/file/core/enums/FileStorageEnum.java | 文件存储类型枚举，配置类与客户端类映射 |
| yudao-module-infra/src/main/java/cn/iocoder/yudao/module/infra/service/codegen/CodegenServiceImpl.java | 代码生成服务实现 |
| yudao-module-infra/src/main/java/cn/iocoder/yudao/module/infra/service/codegen/inner/CodegenEngine.java | 代码生成引擎，模板渲染核心 |
| yudao-module-infra/src/main/java/cn/iocoder/yudao/module/infra/service/codegen/inner/CodegenBuilder.java | 代码生成对象构建器 |
| yudao-module-infra/src/main/java/cn/iocoder/yudao/module/infra/service/codegen/inner/CodegenHelper.java | 代码生成模板 Helper，绑定到 vm 模板的 codegenHelper 变量（集合字段判断、组件按需导入等通用逻辑） |
| yudao-module-infra/src/main/java/cn/iocoder/yudao/module/infra/service/db/DatabaseTableServiceImpl.java | 数据库表结构解析（MyBatis-Plus Generator），含神通 OSCAR TEXT 类型转换 |
| yudao-module-infra/src/main/java/cn/iocoder/yudao/module/infra/service/job/JobServiceImpl.java | 定时任务服务实现，Quartz 集成 |
| yudao-module-infra/src/main/java/cn/iocoder/yudao/module/infra/api/file/FileApi.java | 文件 API 接口，供其他模块调用 |
| yudao-module-infra/src/main/java/cn/iocoder/yudao/module/infra/api/sse/SseSenderApi.java | SSE 发送 API 接口，封装 framework SseMessageSender（关闭时静默 no-op） |
| yudao-module-infra/src/main/java/cn/iocoder/yudao/module/infra/enums/ErrorCodeConstants.java | 错误码常量定义 |

## 领域模型

聚合根：

| 聚合 | 包含实体 | 说明 |
|------|----------|------|
| 文件存储聚合 | FileDO、FileConfigDO、FileContentDO | FileConfigDO 是配置聚合根，FileDO 是文件记录，FileContentDO 是数据库存储的文件内容 |
| 代码生成聚合 | CodegenTableDO、CodegenColumnDO | CodegenTableDO 是表定义聚合根，CodegenColumnDO 是列定义，两者是一对多关系 |
| 定时任务聚合 | JobDO、JobLogDO | JobDO 是任务定义聚合根，JobLogDO 是执行日志，两者是一对多关系 |
| API 日志聚合 | ApiAccessLogDO、ApiErrorLogDO | 独立的日志实体，无关联关系 |

值对象：

| 对象 | 说明 |
|------|------|
| FileClientConfig | 文件客户端配置接口，有多种实现（LocalFileClientConfig、S3FileClientConfig 等） |
| FileStorageEnum | 文件存储类型枚举，定义存储类型与配置类、客户端类的映射关系 |

> 领域服务（FileService、FileConfigService、CodegenService、JobService、ConfigService）的职责划分见 [README](README.md) 的「核心功能点」。

## 设计与架构补充

### 分层架构

| 层 | 职责 | 组件 |
|----|------|------|
| api | 模块间 API 接口，供其他模块调用 | FileApi（文件上传、预签名读取）、ConfigApi（配置获取）、WebSocketSenderApi（WebSocket 消息发送）、SseSenderApi（SSE 消息发送） |
| controller | HTTP 接口层，提供 RESTful API | admin/codegen、admin/file、admin/job、admin/logger、admin/config、admin/db、admin/redis、admin/demo（代码生成示例 Demo01/Demo02/Demo03）、app/file（App 端文件上传） |
| service | 业务逻辑层 | codegen（CodegenService、CodegenBuilder、CodegenEngine）、file（FileService、FileConfigService）、job（JobService、JobLogService）、logger（ApiAccessLogService、ApiErrorLogService）、config（ConfigService）、db（DataSourceConfigService、DatabaseTableService） |
| dal | 数据访问层 | dataobject（DO 实体类定义）、mysql（MyBatis Mapper 接口） |
| framework | 框架层，模块内部基础设施 | file/core/client（文件客户端抽象和实现）、file/core/enums（文件存储枚举）、codegen/config（代码生成配置） |

> controller/service 各接口明细见 [README](README.md) 的「API 接口索引」；本表补充 README 未展开的 framework 层结构与 App 端接口（app/file）。

### 设计原则补充

[README](README.md) 的「设计原则」「设计模式」已覆盖策略 + 工厂模式、模板方法模式、模板驱动生成、租户隔离忽略等，此处补充其余两点：

| 原则 | 说明 |
|------|------|
| 多态配置 | FileClientConfig 使用 Jackson `@JsonTypeInfo(Id.NAME)` + `@JsonSubTypes` 显式注册 5 种配置类实现多态反序列化（不按输入加载任意类，`@class` 值仍为完整类名以兼容存量数据），配置类与存储类型一一对应，`infra_file_config.config` 字段以 JSON 反序列化为具体配置实现 |
| 缓存优化 | FileClient 使用 Guava LoadingCache 实现 10 秒异步刷新，避免频繁查询数据库（应用位置：FileConfigServiceImpl） |

### 表关系（ER）

| 来源表 | 关联表 | 关系 | 外键 | 说明 |
|--------|--------|------|------|------|
| infra_file | infra_file_config | N:1 | config_id | 文件记录关联存储配置 |
| infra_codegen_column | infra_codegen_table | N:1 | table_id | 列定义关联表定义 |
| infra_job_log | infra_job | N:1 | job_id | 任务日志关联任务定义 |
| infra_codegen_table | infra_codegen_table | N:1 | master_table_id | 主子表关联 |
| infra_codegen_table | infra_data_source_config | N:1 | data_source_config_id | 代码生成表定义关联数据源配置 |

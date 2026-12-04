# IoT 物联网代码模式与扩展指南 (iot)

> 本文档移植自模块 Skill 知识库（skill-iot.yaml），提供该模块的代码模式、扩展指南与关键文件索引。模块总体概述、API 索引与依赖关系见 [README.md](README.md)。

## 代码模式

### Controller 层规范

管理后台 Controller 使用 Swagger v3（`@Tag` / `@Operation`）+ Spring Security 权限注解（`@PreAuthorize`），权限标识遵循 `iot:{功能}:{操作}` 格式，典型注解组合：

- `@Tag(name = "管理后台 - IoT 设备")`
- `@RestController`
- `@RequestMapping("/iot/device")`
- `@PreAuthorize("@ss.hasPermission('iot:device:create')")`

示例（`IotDeviceController`）：

```java
@Tag(name = "管理后台 - IoT 设备")
@RestController
@RequestMapping("/iot/device")
@Validated
public class IotDeviceController {
    @Resource
    private IotDeviceService deviceService;

    @PostMapping("/create")
    @Operation(summary = "创建设备")
    @PreAuthorize("@ss.hasPermission('iot:device:create')")
    public CommonResult<Long> createDevice(@Valid @RequestBody IotDeviceSaveReqVO createReqVO) {
        return success(deviceService.createDevice(createReqVO));
    }

    @GetMapping("/page")
    @Operation(summary = "获得设备分页")
    @PreAuthorize("@ss.hasPermission('iot:device:query')")
    public CommonResult<PageResult<IotDeviceRespVO>> getDevicePage(@Valid IotDevicePageReqVO pageReqVO) {
        PageResult<IotDeviceDO> pageResult = deviceService.getDevicePage(pageReqVO);
        return success(BeanUtils.toBean(pageResult, IotDeviceRespVO.class));
    }
}
```

### Service 层规范

Service 接口按「CRUD 操作 / 业务操作 / 缓存操作」三段组织方法，设备服务同时面向管理后台（VO）与网关进程（DTO）提供能力：

```java
public interface IotDeviceService {
    // CRUD 操作
    Long createDevice(@Valid IotDeviceSaveReqVO createReqVO);
    void updateDevice(@Valid IotDeviceSaveReqVO updateReqVO);
    void deleteDevice(Long id);
    IotDeviceDO getDevice(Long id);
    PageResult<IotDeviceDO> getDevicePage(IotDevicePageReqVO pageReqVO);

    // 业务操作
    boolean authDevice(@Valid IotDeviceAuthReqDTO authReqDTO);
    void updateDeviceState(Long id, Integer state);
    IotDeviceRegisterRespDTO registerDevice(@Valid IotDeviceRegisterReqDTO reqDTO);

    // 缓存操作
    IotDeviceDO getDeviceFromCache(Long id);
    IotDeviceDO getDeviceFromCache(String productKey, String deviceName);
}
```

实现类的写法要点：`@Service + @Validated`，写操作加 `@Transactional(rollbackFor = Exception.class)`，方法内按「校验 → 生成业务数据 → 落库」的编号步骤组织。创建设备时校验产品存在、生成设备密钥，并从产品冗余 `productKey`、`deviceType` 到设备记录：

```java
@Service
@Validated
public class IotDeviceServiceImpl implements IotDeviceService {
    @Resource
    private IotDeviceMapper deviceMapper;

    @Override
    @Transactional(rollbackFor = Exception.class)
    public Long createDevice(IotDeviceSaveReqVO createReqVO) {
        // 1. 校验产品存在
        IotProductDO product = productService.validateProductExists(createReqVO.getProductId());
        // 2. 生成设备密钥
        String deviceSecret = generateDeviceSecret();
        // 3. 插入设备
        IotDeviceDO device = BeanUtils.toBean(createReqVO, IotDeviceDO.class)
                .setProductKey(product.getProductKey())
                .setDeviceType(product.getDeviceType())
                .setDeviceSecret(deviceSecret)
                .setState(IotDeviceStateEnum.INACTIVE.getState());
        deviceMapper.insert(device);
        return device.getId();
    }
}
```

设备认证示例：优先从缓存取设备（网关高频调用），依次校验设备存在性与密钥，认证通过后更新设备状态为在线：

```java
// 设备认证示例
@Override
public boolean authDevice(IotDeviceAuthReqDTO authReqDTO) {
    // 1. 获取设备信息
    IotDeviceDO device = getDeviceFromCache(authReqDTO.getProductKey(), authReqDTO.getDeviceName());
    if (device == null) {
        return false;
    }
    // 2. 校验设备密钥
    if (!StrUtil.equals(device.getDeviceSecret(), authReqDTO.getDeviceSecret())) {
        return false;
    }
    // 3. 更新设备状态为在线
    updateDeviceState(device, IotDeviceStateEnum.ONLINE.getState());
    return true;
}
```

### 数据访问层（DAL）规范

Mapper 继承 `BaseMapperX`，分页查询用 `LambdaQueryWrapperX` 的 `xxxIfPresent` 系列方法拼接动态条件，固定按 `id` 倒序：

```java
@Mapper
public interface IotDeviceMapper extends BaseMapperX<IotDeviceDO> {
    default PageResult<IotDeviceDO> selectPage(IotDevicePageReqVO reqVO) {
        return selectPage(reqVO, new LambdaQueryWrapperX<IotDeviceDO>()
                .likeIfPresent(IotDeviceDO::getDeviceName, reqVO.getDeviceName())
                .eqIfPresent(IotDeviceDO::getProductId, reqVO.getProductId())
                .eqIfPresent(IotDeviceDO::getState, reqVO.getState())
                .orderByDesc(IotDeviceDO::getId));
    }
}
```

设备属性读写走 Redis DAO（属性最新值缓存），按 `productKey + deviceName + identifier` 组装 key 后写入属性值与更新时间：

```java
// 设备属性存储在 Redis 中
@Resource
private DevicePropertyRedisDAO devicePropertyRedisDAO;

public void updateDeviceProperty(String productKey, String deviceName, String identifier, Object value) {
    String key = formatDevicePropertyKey(productKey, deviceName, identifier);
    IotDevicePropertyDO property = IotDevicePropertyDO.builder()
            .value(value)
            .updateTime(LocalDateTime.now())
            .build();
    devicePropertyRedisDAO.set(key, property);
}
```

#### 框架能力：事务内数据访问异常重抛（`JdbcUtils.throwIfDataAccessExceptionInTransaction`）

数据流转/场景联动的规则执行是「逐条规则 try-catch、失败记日志继续」的模式，但当规则执行发生在设备状态更新的事务内（见 `IotDeviceMessageServiceImpl#handleStateUpdateMessage`）时，数据访问异常不能被吞掉，否则事务不会回滚、状态与落库不一致。框架新增 `JdbcUtils.throwIfDataAccessExceptionInTransaction(Throwable)`：当异常是 Spring 的 `DataAccessException` 且当前存在实际事务时重新抛出，交给事务回滚；不在事务中或不是数据访问异常时不做处理，由调用方按原逻辑记日志。

```java
// IotDataRuleServiceImpl#executeDataRule —— 状态事务内的规则执行入口
} catch (Exception e) {
    // 状态事务内，数据访问异常不吞掉，交给事务回滚
    JdbcUtils.throwIfDataAccessExceptionInTransaction(e);
    log.error("[executeDataRule][消息({}) 执行数据流转规则异常]", message, e);
}
```

适用场景与注意：
- 所有「catch 后记日志继续」的规则/动作执行代码（`IotDataRuleServiceImpl`、`IotSceneRuleServiceImpl`、`IotAlertTriggerSceneRuleAction` 等场景联动动作实现）都要在 catch 块**第一行**调用该方法，再做日志兜底
- 只针对 `DataAccessException`（JDBC 等数据访问失败）；业务异常仍按原逻辑处理，不要用它替代业务异常传播
- 非事务上下文调用它是空操作，不会误抛

### 协议扩展模式

网关所有协议实现统一实现 `IotProtocol` 接口，接口定义协议实例 ID、服务器 ID、协议类型与生命周期：

```java
public interface IotProtocol {
    String getId();                    // 协议实例 ID
    String getServerId();              // 服务器 ID（消息追踪）
    IotProtocolTypeEnum getType();     // 协议类型
    void start();                      // 启动协议服务
    void stop();                       // 停止协议服务
    boolean isRunning();               // 检查运行状态
}
```

MQTT 协议实现示例：`start()` 中创建并监听服务器、置运行标记、启动下行消息订阅者；连接建立时先做设备认证，认证失败拒绝连接，成功后挂载消息处理器并接受连接：

```java
// MQTT 协议实现示例
public class IotMqttProtocol implements IotProtocol {
    private MqttServer mqttServer;
    private IotMqttConnectionManager connectionManager;

    @Override
    public void start() {
        // 1. 创建 MQTT 服务器
        mqttServer = MqttServer.create(vertx, options);
        mqttServer.endpointHandler(this::handleEndpoint);

        // 2. 启动服务器
        mqttServer.listen();
        running = true;

        // 3. 启动下行消息订阅者
        downstreamSubscriber.start();
    }

    private void handleEndpoint(MqttEndpoint endpoint) {
        // 1. 处理认证
        if (!authHandler.handleAuthenticationRequest(endpoint)) {
            endpoint.reject(MqttConnectReturnCode.CONNECTION_REFUSED_BAD_USER_NAME_OR_PASSWORD);
            return;
        }
        // 2. 设置消息处理器
        endpoint.publishHandler(message -> processMessage(endpoint, message));
        // 3. 接受连接
        endpoint.accept(false);
    }
}
```

### 异常处理与错误码

IoT 模块错误码使用 `1_050_XXX_XXX` 前缀（[yudao-module-iot-biz/.../ErrorCodeConstants.java](../../../yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/enums/ErrorCodeConstants.java)），按子域分段，常用错误码：

| 错误码 | 说明 |
|-------|------|
| `1_050_001_000` | 产品不存在 |
| `1_050_001_001` | 产品标识已存在 |
| `1_050_002_000` | 产品物模型不存在 |
| `1_050_003_000` | 设备不存在 |
| `1_050_003_001` | 同一产品下设备名称已存在 |
| `1_050_003_003` | 设备标识已存在 |
| `1_050_003_100` | 拓扑管理参数无效 |
| `1_050_003_201` | 产品不是网关子设备类型 |
| `1_050_003_400` | 透传载荷不合法（Base64 非法、长度越界、Modbus PDU 不合法） |
| `1_050_003_401` | 协议（HTTP / CoAP / OPC UA Client）不支持透传下发 |
| `1_050_003_402` | 透传上报只能由网关创建 |
| `1_050_003_410` | 属性设置参数需要是非空的属性 Map（属性标识符 → 属性值） |
| `1_050_003_411` | 属性不存在或不可写（物模型读写类型需要为读写） |
| `1_050_004_000` | 产品分类不存在 |
| `1_050_005_000` | 设备分组不存在 |
| `1_050_006_000` | 设备 Modbus 连接配置不存在 |
| `1_050_007_002` | 位索引仅支持功能码 03/04、数据类型 BOOLEAN、寄存器数量为 1 的点位 |
| `1_050_015_100` | OPC UA 设备只支持属性设置下发，不支持服务调用、透传、配置推送、OTA 等下行消息 |
| `1_050_015_101` | 属性没有启用且可写的 OPC UA 点位 |
| `1_050_016_000` | 设备 OPC UA 点位配置不存在 |
| `1_050_016_005` | 物模型属性为只读，点位不能设为可写 |
| `1_050_017_000` | OPC UA Server 配置不存在 |
| `1_050_018_000` | OPC UA Server 节点不存在 |
| `1_050_007_100` | 设备影子未启用 |
| `1_050_007_101` | 设备影子版本冲突 |
| `1_050_007_102` | 设备影子属性数超过限制 |
| `1_050_008_000` | OTA 固件信息不存在 |
| `1_050_009_000` | 数据解析脚本不能超过 32KB |
| `1_050_009_001` | 数据解析脚本语法错误 |
| `1_050_009_002` | 启用数据解析脚本时，脚本内容不能为空 |
| `1_050_009_003` | 脚本调试繁忙或已熔断 |
| `1_050_010_000` | IoT 数据流转规则不存在 |
| `1_050_011_000` | IoT 数据流转目的不存在 |
| `1_050_012_000` | 场景联动不存在 |
| `1_050_013_000` | IoT 告警配置不存在 |
| `1_050_014_000` | IoT 告警记录不存在 |

网关侧错误码位于 `1_051_XXX_XXX` 段（`yudao-module-iot-gateway/.../enums/ErrorCodeConstants.java`），主要分段：`1_051_003_XXX` 为下行写设备（`000` 透传方法只能由网关 raw 入口使用、`100`~`103` 脚本执行失败/超时/繁忙/输出不合法、`105`/`106` 透传与设备写入、`110`~`116` Modbus 超时/异常/PDU 不合法/队列已满/响应不合法/连接断开/寄存器位写入不支持、`200`~`207` 属性设置逐项失败原因）、`1_051_004_XXX` 为离线暂存（`000` 消息总线不可用且暂存失败、`001` 消息被总线永久拒绝）、`1_051_005_XXX` 为 OPC UA Client（`000`~`003` 下行不支持/配置与端点不可用/证书初始化、`100`~`110` 会话未激活/过期/写队列满/超时/NodeId 无法解析/节点不可写/数据类型不支持等）、`1_051_006_000` 为 OPC UA Server 证书初始化失败。

> 设备影子协议（`thing.shadow.update`）回复中使用的业务 code 另见 core 的 `IotDeviceShadowErrorCodeEnum`（400/401/402/404/405/406/408/409/500），与管理后台接口的系统错误码不是同一套。

### 统一响应

- 成功：`CommonResult.success(data)`
- 失败：`CommonResult.error(ErrorCodeConstants.DEVICE_NOT_EXISTS)`

## 扩展指南

### 新增协议类型

1. **添加协议类型枚举** — 文件：`yudao-module-iot-core/src/main/java/cn/iocoder/yudao/module/iot/core/enums/IotProtocolTypeEnum.java`
   在枚举中添加新的协议类型，如 `GOPHER("gopher")`。
2. **创建协议配置类** — 文件：`yudao-module-iot-gateway/src/main/java/cn/iocoder/yudao/module/iot/gateway/protocol/{protocol}/Iot{Protocol}Config.java`
   定义协议特有的配置参数，如端口、超时时间、SSL 配置等。
3. **实现协议接口** — 文件：`yudao-module-iot-gateway/src/main/java/cn/iocoder/yudao/module/iot/gateway/protocol/{protocol}/Iot{Protocol}Protocol.java`
   实现 `IotProtocol` 接口：
   - `start()`：启动协议服务，创建服务器/客户端
   - `stop()`：停止协议服务，释放资源
   - `handleUpstream()`：处理上行消息
   - `handleDownstream()`：处理下行消息
4. **实现上行消息处理器** — 文件：`yudao-module-iot-gateway/src/main/java/cn/iocoder/yudao/module/iot/gateway/protocol/{protocol}/handler/upstream/Iot{Protocol}UpstreamHandler.java`
   处理设备上报的消息，解析后发送到消息总线。
5. **实现下行消息订阅者** — 文件：`yudao-module-iot-gateway/src/main/java/cn/iocoder/yudao/module/iot/gateway/protocol/{protocol}/handler/downstream/Iot{Protocol}DownstreamSubscriber.java`
   订阅下行消息，下发给设备。
6. **注册协议到管理器** — 文件：`yudao-module-iot-gateway/src/main/java/cn/iocoder/yudao/module/iot/gateway/protocol/IotProtocolManager.java`
   在配置中添加新协议的实例化逻辑。

### 新增设备类型

1. **添加设备类型枚举** — 文件：`yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/enums/product/IotProductDeviceTypeEnum.java`
   在枚举中添加新的设备类型。
2. **定义物模型** — 操作入口：管理后台配置
   为新产品定义物模型（属性、事件、服务）。
3. **配置协议** — 操作入口：产品管理页面
   设置产品使用的协议类型和序列化方式。

### 新增场景联动动作类型

1. **添加动作类型枚举** — 文件：`yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/enums/rule/IotSceneRuleActionTypeEnum.java`
   添加新的动作类型枚举值。
2. **实现动作执行器** — 文件：`yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/service/rule/scene/action/Iot{Action}SceneRuleAction.java`
   实现 `IotSceneRuleAction` 接口，定义动作执行逻辑。
3. **注册动作执行器** — 在 Spring 容器中注册为 Bean，自动被规则引擎发现和调用。

### 扩展时序存储后端

设备消息与设备属性历史统一通过 `dal/storage` 下的 DAO 接口访问，TDengine、IoTDB 与 QuestDB 是同一接口的三套实现：

1. **实现 DAO 接口** — 文件：`yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/dal/storage/IotDeviceMessageDAO.java`、`IotDevicePropertyDAO.java`
2. **编写后端实现** — 目录：`dal/tdengine`（`IotDeviceMessageTDengineDAO`、`IotDevicePropertyTDengineDAO`）、`dal/iotdb`（`IotDeviceMessageIoTDBDAO`、`IotDevicePropertyIoTDBDAO`）或 `dal/questdb`（`IotDeviceMessageQuestDBDAO`、`IotDevicePropertyQuestDBDAO`），并用 `@ConditionalOnProperty(prefix = "yudao.iot.storage", name = "type", havingValue = "tdengine" | "iotdb" | "questdb")` 装配
3. **实现初始化** — `initialize()` 由 `framework/storage/config/IotStorageInitRunner` 在启动时调用；初始化失败直接终止进程，避免带着半成品表结构运行
4. **复用字段校验** — `framework/storage/core/util/IotStorageFieldUtils`（属性标识符归一化、保留字段冲突与重复校验），保证各后端的列名语义一致
5. **注意消息身份语义** — `IotDeviceMessageDAO` 接口注释明确三种实现的消息身份：TDengine 与 QuestDB 为 `(deviceId, ts, id)`（DEDUP UPSERT），IoTDB 为 `(deviceId, ts)` 整行替换；新后端必须按此语义对齐分页与去重行为

### 扩展设备影子

设备影子是内置能力，扩展点集中在四处：

1. **影子记录** — 文件：`dal/dataobject/device/IotDeviceShadowDO.java`（JSON 字段用 `JacksonTypeHandler`，`@KeySequence("iot_device_shadow_seq")`）
2. **影子读写** — 文件：`service/device/shadow/IotDeviceShadowServiceImpl.java`：DB 为准、Redis 仅读缓存（TTL 60s）、乐观锁重试 3 次、desired/reported 各上限 128 属性、version=-1 表示清空
3. **管理后台接口** — 文件：`controller/admin/device/IotDeviceShadowController.java`，权限标识 `iot:device:shadow-query` / `iot:device:shadow-update`
4. **设备端协议** — core 的 `topic/shadow/IotDeviceShadowUpdateReqDTO.java` 与 `IotDeviceMessageMethodEnum.SHADOW_UPDATE`，回复 Topic 为 `thing/shadow/update_reply`

### 产品数据解析脚本（decode / encode）

1. **脚本约定** — 文件：`yudao-module-iot-core/.../core/script/IotScriptUtils.java`：上下文构建（decode/encode）与输出校验（与网关同一份规则，biz 调试与网关行为一致）
2. **脚本引擎** — 文件：`core/script/IotScriptExecutor.java`（接口）、`core/script/rhino/IotRhinoScriptExecutor.java`（Rhino 实现）、`core/script/rhino/IotScriptBudget.java`（指令与时间预算）、`core/script/rhino/IotScriptRuntime.java`（超时与熔断）
3. **产品配置** — `iot_product.script_content` / `iot_product.script_enabled`（`IotProductDO`），脚本 UTF-8 不超过 32KB，启用时内容不能为空
4. **管理后台接口** — `/iot/product/update-script`（只编译校验，不执行用户代码）、`/iot/product/debug-script`（`debug-device` 假设备上下文，同步等待，截止 2000ms）
5. **网关运行时开关** — `yudao.iot.gateway.script.*`：`enabled`（默认关闭）、`deadline`（2000ms）、`execBudget`（500ms）、`maxInstructions`（1,000,000）、`maxPendingCommandsPerDevice`（256）

### OPC UA 接入（Client 采集 / 北向 Server）

1. **协议实现** — 网关 `protocol/opcua/client`（会话管理、轮询调度、订阅管理、上下行处理器、PKI 安全工厂、NodeId 解析与值转换）与 `protocol/opcua/server`（地址空间命名空间、证书管理、身份校验），基于 Eclipse Milo JDK8 移植版 `yudao-milo-jdk8-sdk-client/server`
2. **biz 配置** — `service/device/IotDeviceOpcUaConfigService(Impl)`、`IotDeviceOpcUaPointService(Impl)`、`service/opcuaserver/IotOpcUaServerConfigService(Impl)`、`IotOpcUaServerNodeService(Impl)`；Controller 位于 `controller/admin/device/vo/opcua` 与 `controller/admin/opcuaserver`
3. **网关配置拉取** — `IotDeviceCommonApi#getOpcUaDeviceConfigList` / `getOpcUaServerConfigList`（实现 `api/device/IoTDeviceApiImpl`，@PermitAll + @TenantIgnore）：口令不入库只回凭据别名，网关按别名匹配本地 credentials；下发时做去重与失效过滤（同设备/同物模型/同凭据别名多条只留编号最小一条，物模型失效或改只读时点位可写标记自动关闭）
4. **凭据安全约定** — DB 只存 `credentialAlias`，账号口令与 keystore 口令全部写在网关 `application.yaml` / 环境变量（`IOT_OPC_UA_KEYSTORE_PASSWORD` / `IOT_OPC_UA_SERVER_KEYSTORE_PASSWORD`）；新接口不得把口令写入 DB 或回显
5. **协议限制** — `IotProtocolTypeEnum.OPC_UA_CLIENT` 为设备接入协议，`OPC_UA_SERVER` 仅为北向数据服务（产品保存时拒绝选择）；OPC UA 设备下行只支持 `thing.property.set`（biz `validateDownstreamMessage` 与网关各校验一层）

### 最佳实践

- 设备密钥安全性：设备密钥应使用强随机数生成，避免硬编码或简单规则
- 协议扩展：新协议应继承 `AbstractIotProtocolDownstreamSubscriber`，复用下行消息处理逻辑
- 消息存储：设备消息与属性历史使用时序库（`yudao.iot.storage.type` 选择 TDengine、IoTDB 或 QuestDB），支持高效查询和聚合
- 设备缓存：频繁访问的设备信息使用 Redis 缓存，减少数据库压力；设备影子的 Redis 只作读缓存，写操作以 DB 为准
- 设备影子：影子状态变更走乐观锁并保留版本号，重置只清空状态不删除记录，便于设备重新同步
- 数据解析脚本：脚本视为不可信代码，仅在受控线程池中执行，配合指令预算、超时与熔断；不要把脚本当成安全沙箱
- 透传下发：透传可直接驱动 Modbus 写操作，必须使用独立权限（`iot:device:message-raw-send`）并在服务端二次校验字节格式
- 规则引擎：场景规则应设置合理的触发条件，避免频繁触发导致性能问题
- OTA 升级：大规模升级应分批进行，避免网络拥塞和服务器压力
- 租户隔离：所有设备操作都应考虑租户隔离，防止越权访问

## 模块依赖

内部依赖（其他业务模块）：

| 模块 | API | 用途 |
|-----|-----|------|
| yudao-module-system | AdminUserApi | 获取告警接收用户信息（告警配置校验、接收人昵称翻译） |
| yudao-module-system | SmsSendApi | 告警短信通知 |
| yudao-module-system | MailSendApi | 告警邮件通知 |
| yudao-module-system | NotifyMessageSendApi | 告警站内信通知 |

外部依赖（第三方库，版本以 `yudao-dependencies/pom.xml` 的版本属性为准）：

| 依赖 | 版本 | 用途 |
|-----|------|------|
| vertx-web / vertx-mqtt | 4.5.36 | Vert.x 网络框架（网关 TCP/UDP/WebSocket/HTTP 服务端）与 MQTT 服务器实现（底层基于 Netty） |
| californium-core | 3.14.0 | Eclipse Californium，CoAP 服务器实现 |
| j2mod | 3.4.0 | Modbus 协议实现（`com.ghgande:j2mod`） |
| yudao-milo-jdk8-sdk-client / server | 1.2.0-RC3-preview-20261123-jdk8 | Eclipse Milo JDK8 移植版，OPC UA Client 采集与北向 Server 数据服务（gateway 引入，BOM 为 yudao-milo-jdk8-bom） |
| org.postgresql:postgresql | - | QuestDB 时序数据库驱动（经 PGWire 访问，`yudao.iot.storage.type=questdb`） |
| taos-jdbcdriver | 3.10.0 | TDengine 时序数据库驱动 |
| iotdb-jdbc | 2.0.8 | Apache IoTDB 时序数据库驱动（`yudao.iot.storage.type=iotdb`） |
| org.mozilla:rhino | 1.7.15.1 | Mozilla Rhino，产品数据解析脚本 JS 引擎 |

> 完整依赖关系（framework starter、消息总线可选实现、下游 yudao-server / yudao-module-iot-gateway 的关系）见 [README.md](README.md) 的「依赖关系」一节。

## 关键文件

| 文件路径 | 说明 |
|---------|------|
| yudao-module-iot/yudao-module-iot-core/src/main/java/cn/iocoder/yudao/module/iot/core/enums/IotProtocolTypeEnum.java | 协议类型枚举定义 |
| yudao-module-iot/yudao-module-iot-gateway/src/main/java/cn/iocoder/yudao/module/iot/gateway/protocol/IotProtocol.java | 协议接口定义，所有协议必须实现此接口 |
| yudao-module-iot/yudao-module-iot-gateway/src/main/java/cn/iocoder/yudao/module/iot/gateway/protocol/mqtt/IotMqttProtocol.java | MQTT 协议实现，最常用的设备接入协议 |
| yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/service/device/IotDeviceService.java | 设备管理服务接口 |
| yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/service/device/message/IotDeviceMessageService.java | 设备消息服务接口 |
| yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/service/device/shadow/IotDeviceShadowServiceImpl.java | 设备影子服务实现（DB 为准 + Redis 读缓存 + 乐观锁） |
| yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/controller/admin/device/IotDeviceShadowController.java | 设备影子管理后台 Controller |
| yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/service/rule/scene/IotSceneRuleService.java | 场景联动规则服务 |
| yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/dal/dataobject/device/IotDeviceDO.java | 设备实体类定义 |
| yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/dal/dataobject/device/IotDeviceShadowDO.java | 设备影子实体类定义 |
| yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/dal/dataobject/product/IotProductDO.java | 产品实体类定义（含数据解析脚本字段） |
| yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/dal/dataobject/thingmodel/IotThingModelDO.java | 物模型实体类定义 |
| yudao-module-iot/yudao-module-iot-core/src/main/java/cn/iocoder/yudao/module/iot/core/script/IotScriptUtils.java | 数据解析脚本的上下文构建与输出校验 |
| yudao-module-iot/yudao-module-iot-core/src/main/java/cn/iocoder/yudao/module/iot/core/script/rhino/IotRhinoScriptExecutor.java | 基于 Rhino 的脚本执行器 |
| yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/dal/storage/IotDeviceMessageDAO.java | 设备消息存储 DAO 接口（TDengine / IoTDB / QuestDB 三实现） |
| yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/framework/storage/config/IotStorageConfiguration.java | 时序存储后端配置（`yudao.iot.storage.type`） |
| yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/controller/admin/device/IotDeviceController.java | 设备管理 Controller |
| yudao-module-iot/yudao-module-iot-core/src/main/java/cn/iocoder/yudao/module/iot/core/biz/IotDeviceCommonApi.java | 设备通用 API 接口（含 keepAliveGatewayServers、OPC UA 配置拉取） |
| yudao-module-iot/yudao-module-iot-gateway/src/main/java/cn/iocoder/yudao/module/iot/gateway/protocol/opcua/client/IotOpcUaClientProtocol.java | OPC UA Client 协议实现（只读采集，Milo） |
| yudao-module-iot/yudao-module-iot-gateway/src/main/java/cn/iocoder/yudao/module/iot/gateway/protocol/opcua/server/IotOpcUaServerProtocol.java | OPC UA Server 协议实现（北向只读数据服务，Milo） |
| yudao-module-iot/yudao-module-iot-biz/src/main/java/cn/iocoder/yudao/module/iot/dal/questdb/IotDeviceMessageQuestDBDAO.java | QuestDB 消息存储 DAO（`yudao.iot.storage.type=questdb`） |

## 领域模型

### 聚合根

| 聚合根 | 包含实体 | 说明 |
|-------|---------|------|
| 设备聚合 | IotDeviceDO、IotDeviceGroupDO、IotDeviceShadowDO、IotDevicePropertyDO、IotDeviceMessageDO、IotDeviceModbusConfigDO、IotDeviceModbusPointDO、IotDeviceOpcUaConfigDO、IotDeviceOpcUaPointDO | 设备是 IoT 平台的核心实体，包含设备基本信息、状态、影子、属性、消息、Modbus/OPC UA 采集配置等 |
| 产品聚合 | IotProductDO、IotProductCategoryDO、IotThingModelDO | 产品是设备的模板，定义物模型（属性、事件、服务）和协议配置 |
| 规则引擎聚合 | IotSceneRuleDO、IotDataRuleDO、IotDataSinkDO、IotAlertConfigDO、IotAlertRecordDO | 规则引擎处理设备数据流转、场景联动、告警触发 |
| OTA 升级聚合 | IotOtaFirmwareDO、IotOtaTaskDO、IotOtaTaskRecordDO | OTA 升级管理固件版本、升级任务和升级记录 |

### 值对象

| 值对象 | 说明 |
|-------|------|
| ThingModelProperty | 物模型属性定义，包含数据类型、单位、范围等 |
| ThingModelEvent | 物模型事件定义，包含事件类型、参数等 |
| ThingModelService | 物模型服务定义，包含输入输出参数 |
| IotDeviceIdentity | 设备身份标识，包含 productKey、deviceName |

### 领域服务

| 领域服务 | 说明 |
|---------|------|
| IotDeviceService | 设备管理服务，处理设备 CRUD、认证、状态更新 |
| IotDeviceShadowService | 设备影子服务，处理影子读取/期望状态更新/开关/重置 |
| IotDeviceMessageService | 设备消息服务，处理消息收发、记录存储、透传校验 |
| IotProductService | 产品管理服务，含数据解析脚本的保存与调试 |
| IotSceneRuleService | 场景联动服务，执行场景联动逻辑 |
| IotProtocol | 协议接口，定义协议生命周期（启动、停止、运行状态） |

## 设计与架构补充

以下为模块 Skill 知识库中未被 README.md 覆盖的补充内容。

### 产品-设备模板模型

产品定义设备模板（物模型、协议类型、序列化方式等），设备继承产品配置（如 `productKey`、`deviceType` 在创建设备时从产品冗余写入），并支持一型一密动态注册（由 `iot_product.register_enabled` 控制开关，见上文 `registerDevice` 业务操作）。

### 补充的设计模式

README「设计模式」一节已覆盖策略、模板方法、观察者/发布订阅等模式，此处补充其余两类：

| 模式 | 应用位置 | 用途 |
|-----|---------|------|
| 责任链模式 | yudao-module-iot-biz 的 `service/rule/scene/matcher/` | 规则匹配器链，依次判断触发条件、执行条件是否满足 |
| 工厂模式 | yudao-module-iot-gateway 的 `serialize/IotMessageSerializerManager` | 消息序列化器工厂，根据序列化类型获取对应的序列化器 |

### 分层组件细节

三子模块（biz/core/gateway）的职责划分见 README「模块概述」，各层内部组件补充如下：

- **gateway 网关层**：协议实现按 `protocol/{协议}` 包组织（MQTT/CoAP/HTTP/TCP/UDP/WebSocket/Modbus TCP 客户端与服务端/EMQX 桥接/OPC UA client 与 server）；上行消息处理器统一放在 `handler/upstream`，下行消息处理器统一放在 `handler/downstream`。
- **core 核心层**：`enums`（协议类型、设备状态、消息方法、设备影子错误码等枚举，含 `enums/opcua` 认证/采集方式/安全策略/安全模式枚举）、`mq/message`（设备消息模型，含 raw 原始字节与补传 spoolTime）、`biz/dto`（业务 DTO）、`topic`（Topic 定义和工具，含 `topic/shadow` 影子协议与 `topic/property/IotDevicePropertySetResultDTO` 逐属性设置结果）、`script`（JS 数据解析脚本引擎：接口、Rhino 实现、预算与熔断）、`util`（`IotDeviceMessageUtils` 透传校验等）。

### 内部消息总线

gateway 与 biz 之间通过内部消息总线 IotMessageBus 传递设备消息，使用两类主题：

- `iot_device_message` — 设备上行消息（core 的 `IotDeviceMessageProducer` 发布，biz 的三个订阅者消费）
- `iot_device_message_{serverId}` — 设备下行消息（biz 发布，按网关节点 serverId 路由到对应网关的下行订阅者）

### 表关系（ER 关系）

| 表 | 关联表 | 关系 | 外键 | 说明 |
|---|-------|------|------|------|
| iot_device | iot_product | N:1 | product_id | 设备属于某个产品 |
| iot_device | iot_device | N:1 | gateway_id | 子设备关联网关设备 |
| iot_device_shadow | iot_device | N:1 | device_id | 设备影子归属于设备（每设备一条） |
| iot_product | iot_product_category | N:1 | category_id | 产品属于某个分类 |
| iot_thing_model | iot_product | N:1 | product_id | 物模型属于某个产品 |
| iot_ota_firmware | iot_product | N:1 | product_id | 固件属于某个产品 |
| iot_ota_task | iot_ota_firmware | N:1 | firmware_id | 升级任务使用某个固件 |

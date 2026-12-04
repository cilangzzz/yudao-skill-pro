# OPC UA 接入接口

> IoT 模块的 OPC UA 双端接入：设备侧 OPC UA Client（网关作为客户端，只读采集 PLC 等服务端数据）与北向 OPC UA Server（网关作为服务端，把设备属性以只读节点暴露给 SCADA 等上位机）。网关协议实现见文末「网关协议实现」，下行校验链路见 [api-device.md](api-device.md) 6.3。

## 接口路径前缀

- /iot/device-opc-ua-config (Controller: IotDeviceOpcUaConfigController)
- /iot/device-opc-ua-point (Controller: IotDeviceOpcUaPointController)
- /iot/opc-ua-server-config (Controller: IotOpcUaServerConfigController)
- /iot/opc-ua-server-node (Controller: IotOpcUaServerNodeController)
- /rpc-api/iot/opc-ua、/rpc-api/iot/opc-ua-server（RPC: IoTDeviceApiImpl，@PermitAll + @TenantIgnore，供 gateway 进程调用）

## 接口索引

| 接口路径 | HTTP方法 | 说明 | 权限标识 |
|---------|---------|------|---------|
| /iot/device-opc-ua-config/save | POST | 保存设备 OPC UA 连接配置 | iot:device:update |
| /iot/device-opc-ua-config/get | GET | 获得设备 OPC UA 连接配置 | iot:device:query |
| /iot/device-opc-ua-point/create | POST | 创建设备 OPC UA 点位配置 | iot:device:update |
| /iot/device-opc-ua-point/update | PUT | 更新设备 OPC UA 点位配置 | iot:device:update |
| /iot/device-opc-ua-point/delete | DELETE | 删除设备 OPC UA 点位配置 | iot:device:update |
| /iot/device-opc-ua-point/get | GET | 获得设备 OPC UA 点位配置 | iot:device:query |
| /iot/device-opc-ua-point/page | GET | 获得设备 OPC UA 点位配置分页 | iot:device:query |
| /iot/opc-ua-server-config/create | POST | 创建 OPC UA Server 配置 | iot:opc-ua-server:create |
| /iot/opc-ua-server-config/update | PUT | 更新 OPC UA Server 配置 | iot:opc-ua-server:update |
| /iot/opc-ua-server-config/delete | DELETE | 删除 OPC UA Server 配置 | iot:opc-ua-server:delete |
| /iot/opc-ua-server-config/get | GET | 获得 OPC UA Server 配置 | iot:opc-ua-server:query |
| /iot/opc-ua-server-config/page | GET | 获得 OPC UA Server 配置分页 | iot:opc-ua-server:query |
| /iot/opc-ua-server-node/create | POST | 创建 OPC UA Server 节点 | iot:opc-ua-server:update |
| /iot/opc-ua-server-node/update | PUT | 更新 OPC UA Server 节点 | iot:opc-ua-server:update |
| /iot/opc-ua-server-node/delete | DELETE | 删除 OPC UA Server 节点 | iot:opc-ua-server:update |
| /iot/opc-ua-server-node/get | GET | 获得 OPC UA Server 节点 | iot:opc-ua-server:query |
| /iot/opc-ua-server-node/page | GET | 获得 OPC UA Server 节点分页 | iot:opc-ua-server:query |
| /rpc-api/iot/opc-ua/config-list | POST | 获取 OPC UA 设备配置列表（网关 RPC） | 内部 RPC（PermitAll） |
| /rpc-api/iot/opc-ua-server/config-list | POST | 获取 OPC UA Server 配置列表（网关 RPC） | 内部 RPC（PermitAll） |

---

## 1. 设备 OPC UA 连接配置（IotDeviceOpcUaConfigController）

按设备维度保存网关连接上游 OPC UA 服务端的连接参数。**不保存口令**：用户名认证只保存凭据别名，账号口令写在网关本地配置 `yudao.iot.gateway.protocols[].opc-ua-client.credentials` 下。

### 1.1 保存设备 OPC UA 连接配置
- **路径**: POST /iot/device-opc-ua-config/save
- **权限**: iot:device:update
- **说明**: 按设备维度保存（新增或更新）OPC UA 连接配置，单设备一份。

**请求参数 (IotDeviceOpcUaConfigSaveReqVO)**:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| deviceId | Long | 是 | @NotNull | 设备编号 |
| endpointUrl | String | 是 | @NotEmpty、@Size(max=255)、@AssertTrue 格式校验 | 端点地址，必须以 opc.tcp:// 开头、含主机与端口，不带用户信息/查询参数/片段 |
| securityPolicy | String | 是 | @NotEmpty、@InEnum(IotOpcUaSecurityPolicyEnum)、@AssertTrue | 安全策略（OPC UA 规范策略名，如 Basic256Sha256）；不能为 None |
| securityMode | String | 是 | @NotEmpty、@InEnum(IotOpcUaSecurityModeEnum)、@AssertTrue | 安全模式（None/Sign/SignAndEncrypt）；只能为 SignAndEncrypt（用户名口令必须加密传输） |
| authType | Integer | 是 | @NotNull、@InEnum(IotOpcUaAuthTypeEnum)、@AssertTrue | 认证方式（1 匿名 / 2 用户名）；只支持用户名认证（2） |
| credentialAlias | String | 是(业务校验) | @Size(max=64)、@Pattern([A-Za-z0-9_.-]*) | 凭据别名，对应网关本地 credentials 配置；用户名认证必填 |
| timeout | Integer | 是 | @NotNull、@Min(1000)、@Max(600000) | 请求超时时间（毫秒） |
| retryInterval | Integer | 是 | @NotNull、@Min(1000)、@Max(600000) | 重试间隔（毫秒） |
| status | Integer | 是 | @NotNull、@InEnum(CommonStatusEnum) | 状态（0 开启 / 1 禁用） |

**响应**: CommonResult&lt;Boolean&gt;

**业务逻辑**:
1. 校验设备存在。
2. 校验设备所属产品的 protocolType 必须为 opc_ua_client，否则抛 DEVICE_OPC_UA_CONFIG_PROTOCOL_INVALID。
3. 按设备编号查询已有配置：不存在则插入，存在则更新。

**错误码**:

| 错误码 | 说明 |
|-------|------|
| 1_050_003_000 | 设备不存在 |
| 1_050_015_001 | 产品协议不是 OPC UA Client，不能配置 OPC UA 连接和点位 |

### 1.2 获得设备 OPC UA 连接配置
- **路径**: GET /iot/device-opc-ua-config/get
- **权限**: iot:device:query
- **说明**: 按主键 id 或设备编号查询连接配置（二者传其一）。

**请求参数**: 无（Query 参数 id：编号，可选；deviceId：设备编号，可选）

**响应**: CommonResult&lt;IotDeviceOpcUaConfigRespVO&gt;

| 字段 | 类型 | 说明 |
|------|------|------|
| id | Long | 主键 |
| deviceId | Long | 设备编号 |
| endpointUrl | String | 端点地址（opc.tcp://） |
| securityPolicy | String | 安全策略 |
| securityMode | String | 安全模式 |
| authType | Integer | 认证方式 |
| credentialAlias | String | 凭据别名 |
| timeout | Integer | 请求超时时间（毫秒） |
| retryInterval | Integer | 重试间隔（毫秒） |
| status | Integer | 状态 |
| createTime | LocalDateTime | 创建时间 |

---

## 2. 设备 OPC UA 点位配置（IotDeviceOpcUaPointController）

物模型属性与上游 OPC UA 服务端节点的映射。点位**不冗余属性标识符/名称**，查询时关联物模型动态拼接；同一设备下每个物模型属性只允许一个点位。

### 2.1 创建设备 OPC UA 点位配置
- **路径**: POST /iot/device-opc-ua-point/create
- **权限**: iot:device:update
- **说明**: 为设备创建一个 OPC UA 点位。

**请求参数 (IotDeviceOpcUaPointSaveReqVO)**:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| deviceId | Long | 是 | @NotNull | 设备编号 |
| thingModelId | Long | 是 | @NotNull | 物模型属性编号 |
| nodeId | String | 是 | @NotEmpty、@Size(max=512)、业务校验格式 | 节点 ID（推荐 nsu= 写法，如 nsu=urn:example;s=Temperature） |
| collectMode | Integer | 是 | @NotNull、@InEnum(IotOpcUaCollectModeEnum) | 采集方式（1 轮询 / 2 订阅） |
| collectInterval | Integer | 是 | @NotNull、@Min(100)、@Max(86400000) | 采集间隔（毫秒；轮询周期，或订阅的发布/采样间隔） |
| writable | Boolean | 否 | - | 是否可写，默认 false；为 true 且物模型属性为读写时才允许 thing.property.set 写入节点 Value |
| status | Integer | 是 | @NotNull、@InEnum(CommonStatusEnum) | 状态 |

**响应**: CommonResult&lt;Long&gt; — 点位编号

**业务逻辑**:
1. 校验设备存在，产品协议必须为 opc_ua_client。
2. 校验物模型存在，且必须是设备所属产品的属性。
3. 校验物模型属性为只读时点位不能设为可写（writable=true 抛 DEVICE_OPC_UA_POINT_WRITABLE_INVALID）。
4. 校验 NodeId 格式（IotOpcUaNodeIdResolver 规则）。
5. 校验同一设备下该物模型属性的点位唯一。
6. 插入点位。

**错误码**:

| 错误码 | 说明 |
|-------|------|
| 1_050_003_000 | 设备不存在 |
| 1_050_002_000 | 产品物模型不存在 |
| 1_050_015_001 | 产品协议不是 OPC UA Client |
| 1_050_016_001 | 该物模型属性已配置 OPC UA 点位 |
| 1_050_016_002 | 物模型不是该设备所属产品的属性 |
| 1_050_016_003 | NodeId 格式不正确 |
| 1_050_016_005 | 物模型属性为只读，点位不能设为可写 |

### 2.2 更新设备 OPC UA 点位配置
- **路径**: PUT /iot/device-opc-ua-point/update
- **权限**: iot:device:update
- **说明**: 更新 OPC UA 点位配置。

**请求参数**: 同 2.1（id 必传）

**响应**: CommonResult&lt;Boolean&gt;

**业务逻辑**: 同 2.1，另校验点位存在、点位属于该设备（否则抛 1_050_016_004）。

**错误码**: 同 2.1，另加：

| 错误码 | 说明 |
|-------|------|
| 1_050_016_000 | 设备 OPC UA 点位配置不存在 |
| 1_050_016_004 | 点位不属于该设备，不能修改 |

### 2.3 删除设备 OPC UA 点位配置
- **路径**: DELETE /iot/device-opc-ua-point/delete
- **权限**: iot:device:update
- **说明**: 删除指定点位配置。

**请求参数**: 无（Query 参数 id：编号，必填）

**响应**: CommonResult&lt;Boolean&gt;

**错误码**:

| 错误码 | 说明 |
|-------|------|
| 1_050_016_000 | 设备 OPC UA 点位配置不存在 |

### 2.4 获得设备 OPC UA 点位配置
- **路径**: GET /iot/device-opc-ua-point/get
- **权限**: iot:device:query
- **说明**: 按编号获取点位详情，拼接物模型属性标识符/名称。

**请求参数**: 无（Query 参数 id：编号，必填）

**响应**: CommonResult&lt;IotDeviceOpcUaPointRespVO&gt;

| 字段 | 类型 | 说明 |
|------|------|------|
| id | Long | 主键 |
| deviceId | Long | 设备编号 |
| thingModelId | Long | 物模型属性编号 |
| identifier | String | 属性标识符（关联物模型；物模型失效时为空） |
| name | String | 属性名称（关联物模型；物模型失效时为空） |
| thingModelValid | Boolean | 物模型属性是否有效（已删除或不再是属性时为 false，网关跳过该点位） |
| nodeId | String | 节点 ID |
| collectMode | Integer | 采集方式（1 轮询 / 2 订阅） |
| collectInterval | Integer | 采集间隔（毫秒） |
| writable | Boolean | 是否可写 |
| status | Integer | 状态 |
| createTime | LocalDateTime | 创建时间 |

### 2.5 获得设备 OPC UA 点位配置分页
- **路径**: GET /iot/device-opc-ua-point/page
- **权限**: iot:device:query
- **说明**: 按条件分页查询点位配置，同样拼接物模型属性。

**请求参数 (IotDeviceOpcUaPointPageReqVO)**:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| pageNo | Integer | 否 | - | 页码（继承 PageParam） |
| pageSize | Integer | 否 | - | 每页条数（继承 PageParam） |
| deviceId | Long | 否 | - | 设备编号 |
| nodeId | String | 否 | - | NodeId（模糊匹配） |
| collectMode | Integer | 否 | - | 采集方式 |
| status | Integer | 否 | - | 状态 |

**响应**: CommonResult&lt;PageResult&lt;IotDeviceOpcUaPointRespVO&gt;&gt; — 字段同 2.4

---

## 3. OPC UA Server 配置（IotOpcUaServerConfigController）

网关作为 OPC UA Server（北向只读数据服务）的租户级配置：上位机使用凭据别名对应的账号登录后，只能看到该配置下的节点。凭据别名跨租户全局唯一；**口令不保存**，写在网关本地 `yudao.iot.gateway.protocols[].opc-ua-server.credentials` 下。

### 3.1 创建 OPC UA Server 配置
- **路径**: POST /iot/opc-ua-server-config/create
- **权限**: iot:opc-ua-server:create
- **说明**: 创建一份 Server 配置（name 同时作为地址空间中的文件夹名称）。

**请求参数 (IotOpcUaServerConfigSaveReqVO)**:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| name | String | 是 | @NotEmpty、@Size(max=64) | 配置名称，也作为 OPC UA 地址空间文件夹名 |
| credentialAlias | String | 是 | @NotEmpty、@Size(max=64)、@Pattern([A-Za-z0-9_.-]+) | 凭据别名，对应网关本地 credentials；跨租户全局唯一 |
| maxSessions | Integer | 是 | @NotNull、@Min(1)、@Max(100) | 最大会话数（该凭据同时建立的会话上限） |
| maxSubscriptionsPerSession | Integer | 是 | @NotNull、@Min(1)、@Max(100) | 每个会话的最大订阅数 |
| maxMonitoredItemsPerSession | Integer | 是 | @NotNull、@Min(1)、@Max(10000) | 每个会话的最大 MonitoredItem 数 |
| status | Integer | 是 | @NotNull、@InEnum(CommonStatusEnum) | 状态 |

**响应**: CommonResult&lt;Long&gt; — 配置编号

**业务逻辑**:
1. 校验凭据别名全局唯一（跨租户，排除自身后校验）。
2. 插入配置。

**错误码**:

| 错误码 | 说明 |
|-------|------|
| 1_050_017_001 | 凭据别名已被其它 OPC UA Server 配置使用 |

### 3.2 更新 OPC UA Server 配置
- **路径**: PUT /iot/opc-ua-server-config/update
- **权限**: iot:opc-ua-server:update
- **说明**: 更新 Server 配置。

**请求参数**: 同 3.1（id 必传）

**响应**: CommonResult&lt;Boolean&gt;

**业务逻辑**: 校验配置存在、凭据别名唯一（排除自身），更新。

**错误码**:

| 错误码 | 说明 |
|-------|------|
| 1_050_017_000 | OPC UA Server 配置不存在 |
| 1_050_017_001 | 凭据别名已被其它配置使用 |

### 3.3 删除 OPC UA Server 配置
- **路径**: DELETE /iot/opc-ua-server-config/delete
- **权限**: iot:opc-ua-server:delete
- **说明**: 删除配置，配置下还有节点时拒绝。

**请求参数**: 无（Query 参数 id：编号，必填）

**响应**: CommonResult&lt;Boolean&gt;

**错误码**:

| 错误码 | 说明 |
|-------|------|
| 1_050_017_000 | OPC UA Server 配置不存在 |
| 1_050_017_002 | 配置下还有节点，不能删除 |

### 3.4 获得 OPC UA Server 配置
- **路径**: GET /iot/opc-ua-server-config/get
- **权限**: iot:opc-ua-server:query
- **说明**: 按编号获取配置详情。

**请求参数**: 无（Query 参数 id：编号，必填）

**响应**: CommonResult&lt;IotOpcUaServerConfigRespVO&gt; — 字段同 3.1 请求参数 + id、createTime

### 3.5 获得 OPC UA Server 配置分页
- **路径**: GET /iot/opc-ua-server-config/page
- **权限**: iot:opc-ua-server:query
- **说明**: 按名称（模糊）/状态分页查询配置。

**请求参数 (IotOpcUaServerConfigPageReqVO)**: pageNo / pageSize（继承 PageParam）、name（模糊）、status

**响应**: CommonResult&lt;PageResult&lt;IotOpcUaServerConfigRespVO&gt;&gt; — 字段同 3.4

---

## 4. OPC UA Server 节点（IotOpcUaServerNodeController）

一个节点对应一个设备的一个物模型属性，**只读**：上位机可以 Read、订阅 MonitoredItem，写入一律拒绝。节点不冗余标识符，NodeId 由网关生成（`ns=服务端命名空间;s=cfg-配置编号/浏览名称`）。

### 4.1 创建 OPC UA Server 节点
- **路径**: POST /iot/opc-ua-server-node/create
- **权限**: iot:opc-ua-server:update
- **说明**: 在指定配置下创建节点。

**请求参数 (IotOpcUaServerNodeSaveReqVO)**:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| configId | Long | 是 | @NotNull | 配置编号，关联 OPC UA Server 配置 |
| deviceId | Long | 是 | @NotNull | 设备编号 |
| thingModelId | Long | 是 | @NotNull | 物模型编号（设备所属产品的属性） |
| browseName | String | 是 | @NotEmpty、@Size(max=128)、@Pattern([A-Za-z0-9_.-]+) | 浏览名称，同一配置下唯一 |
| status | Integer | 是 | @NotNull、@InEnum(CommonStatusEnum) | 状态 |

**响应**: CommonResult&lt;Long&gt; — 节点编号

**业务逻辑**:
1. 校验配置存在、设备存在。
2. 校验物模型存在，且必须是设备所属产品的属性。
3. 校验浏览名称在同一配置下唯一、该设备属性未在此配置下暴露过。

**错误码**:

| 错误码 | 说明 |
|-------|------|
| 1_050_017_000 | OPC UA Server 配置不存在 |
| 1_050_003_000 | 设备不存在 |
| 1_050_002_000 | 产品物模型不存在 |
| 1_050_018_001 | 该配置下已存在相同浏览名称的节点 |
| 1_050_018_002 | 该设备属性已在此配置下暴露为节点 |
| 1_050_018_003 | 物模型不是该设备所属产品的属性 |

### 4.2 更新 OPC UA Server 节点
- **路径**: PUT /iot/opc-ua-server-node/update
- **权限**: iot:opc-ua-server:update
- **说明**: 更新节点。

**请求参数**: 同 4.1（id 必传）

**响应**: CommonResult&lt;Boolean&gt;

**业务逻辑**: 同 4.1，另校验节点存在、节点属于该配置（否则抛 1_050_018_004）。

**错误码**: 同 4.1，另加：

| 错误码 | 说明 |
|-------|------|
| 1_050_018_000 | OPC UA Server 节点不存在 |
| 1_050_018_004 | 节点不属于该配置，不能修改 |

### 4.3 删除 OPC UA Server 节点
- **路径**: DELETE /iot/opc-ua-server-node/delete
- **权限**: iot:opc-ua-server:update
- **说明**: 删除指定节点。

**请求参数**: 无（Query 参数 id：编号，必填）

**响应**: CommonResult&lt;Boolean&gt;

**错误码**:

| 错误码 | 说明 |
|-------|------|
| 1_050_018_000 | OPC UA Server 节点不存在 |

### 4.4 获得 OPC UA Server 节点
- **路径**: GET /iot/opc-ua-server-node/get
- **权限**: iot:opc-ua-server:query
- **说明**: 按编号获取节点详情，拼接设备名称与物模型属性。

**请求参数**: 无（Query 参数 id：编号，必填）

**响应**: CommonResult&lt;IotOpcUaServerNodeRespVO&gt;

| 字段 | 类型 | 说明 |
|------|------|------|
| id | Long | 主键 |
| configId | Long | 配置编号 |
| deviceId | Long | 设备编号 |
| deviceName | String | 设备名称 |
| thingModelId | Long | 物模型编号 |
| identifier | String | 物模型属性标识符（物模型失效时为空） |
| name | String | 物模型属性名称 |
| thingModelValid | Boolean | 物模型属性是否有效（已删除、不再是属性或不属于设备所属产品时为 false） |
| browseName | String | 浏览名称 |
| status | Integer | 状态 |
| createTime | LocalDateTime | 创建时间 |

### 4.5 获得 OPC UA Server 节点分页
- **路径**: GET /iot/opc-ua-server-node/page
- **权限**: iot:opc-ua-server:query
- **说明**: 按条件分页查询节点（configId 必填），同样拼接设备名称与物模型属性。

**请求参数 (IotOpcUaServerNodePageReqVO)**:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|------|---------|------|
| pageNo | Integer | 否 | - | 页码（继承 PageParam） |
| pageSize | Integer | 否 | - | 每页条数（继承 PageParam） |
| configId | Long | 是 | @NotNull | 配置编号 |
| deviceId | Long | 否 | - | 设备编号 |
| browseName | String | 否 | - | 浏览名称（模糊匹配） |
| status | Integer | 否 | - | 状态 |

**响应**: CommonResult&lt;PageResult&lt;IotOpcUaServerNodeRespVO&gt;&gt; — 字段同 4.4

---

## 5. 网关 RPC 配置接口（IoTDeviceApiImpl）

biz 侧实现 `IotDeviceCommonApi` 供 gateway 进程拉取 OPC UA 配置，均为 `@PermitAll + @TenantIgnore` 内部 HTTP 接口，**不含口令，只回凭据别名**（网关按凭据别名匹配本地 credentials 配置）。

### 5.1 获取 OPC UA 设备配置列表
- **路径**: POST /rpc-api/iot/opc-ua/config-list
- **权限**: 内部 RPC（@PermitAll + @TenantIgnore）
- **说明**: 按启用状态 + 协议类型返回设备 OPC UA 连接配置、启用点位与物模型标识符，网关据此建立采集会话。

**请求参数 (IotOpcUaDeviceConfigListReqDTO)**:

| 字段 | 类型 | 说明 |
|-----|------|------|
| status | Integer | 状态过滤（网关传启用） |
| protocolType | String | 协议类型过滤（按产品 protocolType 筛选设备） |
| deviceIds | Set&lt;Long&gt; | 设备编号集合过滤 |

**响应**: CommonResult&lt;List&lt;IotOpcUaDeviceConfigRespDTO&gt;&gt;（每项含连接配置、设备标识、点位列表）

**业务逻辑（去重与失效规则）**:
1. 单网关部署：按启用状态和协议类型返回全部配置，不做网关归属过滤；同一设备多条配置时只返回**编号最小的一条**。
2. 点位关联物模型属性：物模型已删除、不再是属性或不属于设备所属产品时跳过该点位；同一物模型属性多个点位时只返回**编号最小的一个**。
3. 可写标记 = 点位 writable=true **且** 物模型属性当前仍为读写（物模型改只读后，不下发点位上残留的 writable=true）。
4. 点位为空也返回配置：会话与上下线照常维护，只是不采集。

### 5.2 获取 OPC UA Server 配置列表
- **路径**: POST /rpc-api/iot/opc-ua-server/config-list
- **权限**: 内部 RPC（@PermitAll + @TenantIgnore）
- **说明**: 返回全部租户启用的 Server 配置及其启用节点，网关据此生成地址空间。

**请求参数**: 无（请求体为空）

**响应**: CommonResult&lt;List&lt;IotOpcUaServerConfigRespDTO&gt;&gt;（每项含配置、凭据别名与节点列表）

**业务逻辑（去重与失效规则）**:
1. 同一凭据别名多条配置时只返回**编号最小的一条**。
2. 节点要求：设备、物模型属性与配置**同租户**，且物模型仍是设备所属产品的属性；浏览名称重复时只保留编号最小的一个。
3. 网关按配置编号隔离会话可见的节点，按凭据的 tenant-ids 校验配置的租户。

---

## 6. 网关协议实现（gateway/protocol/opcua）

基于 Eclipse Milo 的 JDK8 移植版（`yudao-milo-jdk8-sdk-client` / `yudao-milo-jdk8-sdk-server`，BOM 版本 `yudao-milo-jdk8-bom`），实现位于 `yudao-module-iot-gateway` 的 `protocol/opcua/client`（Client 采集：会话管理、轮询调度、订阅管理、上下行处理器、PKI 安全工厂、NodeId 解析与值转换）与 `protocol/opcua/server`（Server 数据服务：地址空间命名空间、证书管理、身份校验）。关键约束：

- **凭据安全**：DB 不存口令，只存 credentialAlias；账号口令写在网关 `application.yaml` 的 `protocols[].opc-ua-client/opc-ua-server.credentials` 下（含 tenant-ids 租户白名单与 endpoints 端点白名单）；keystore 口令走环境变量 `IOT_OPC_UA_KEYSTORE_PASSWORD` / `IOT_OPC_UA_SERVER_KEYSTORE_PASSWORD`。
- **单网关实例**：OPC UA Client 只读采集长连接、OPC UA Server 北向数据服务，两者都要求单网关实例部署（只部署一个启用该协议的网关实例）。
- **协议实例默认关闭**：`opc-ua-client-1` / `opc-ua-server-1` 两个协议实例 `enabled: false`，按需开启；Server 端 `security-none-allowed: false`（None 安全策略仅开发联调，且仍只允许用户名登录）。
- **产品协议限制**：产品不能选择 `opc_ua_server` 协议（保存产品时校验，OPC UA Server 是北向数据服务，不作为设备接入协议）；OPC UA 设备下行只支持 `thing.property.set`（见 [api-device.md](api-device.md) 6.3）。
- **错误码段**：网关侧 OPC UA Client 为 `1_051_005_000~110`、OPC UA Server 为 `1_051_006_000`（见 [code-patterns.md](code-patterns.md) 错误码一节）。

## 错误码汇总（biz 侧）

| 错误码 | 说明 |
|-------|------|
| 1_050_015_000 | 设备 OPC UA 连接配置不存在 |
| 1_050_015_001 | 产品协议不是 OPC UA Client，不能配置 OPC UA 连接和点位 |
| 1_050_015_100 | OPC UA 设备只支持属性设置下发，不支持服务调用、透传、配置推送、OTA 等下行消息 |
| 1_050_015_101 | 属性没有启用且可写的 OPC UA 点位 |
| 1_050_016_000 | 设备 OPC UA 点位配置不存在 |
| 1_050_016_001 | 该物模型属性已配置 OPC UA 点位 |
| 1_050_016_002 | 物模型不是该设备所属产品的属性 |
| 1_050_016_003 | NodeId 格式不正确 |
| 1_050_016_004 | 点位不属于该设备，不能修改 |
| 1_050_016_005 | 物模型属性为只读，点位不能设为可写 |
| 1_050_017_000 | OPC UA Server 配置不存在 |
| 1_050_017_001 | 凭据别名已被其它 OPC UA Server 配置使用 |
| 1_050_017_002 | OPC UA Server 配置下还有节点，不能删除 |
| 1_050_018_000 | OPC UA Server 节点不存在 |
| 1_050_018_001 | 该配置下已存在相同浏览名称的节点 |
| 1_050_018_002 | 该设备属性已在此配置下暴露为节点 |
| 1_050_018_003 | 物模型不是该设备所属产品的属性 |
| 1_050_018_004 | 节点不属于该配置，不能修改 |

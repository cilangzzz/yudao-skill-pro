# SSE 推送接口 (SseController)

> 提供 infra 模块的 SSE（Server-Sent Events）配置查询与演示消息发送能力：前端通过 get-config 获取 SSE/WebSocket 开关与连接参数后建立 SSE 连接，通过 send-demo 发布测试事件。SSE 连接的建立与关闭接口由 framework 的 sse 包提供（见文末边界说明），本模块只承载面向管理后台的业务接口。

## 接口路径前缀

/infra/sse  (Controller: SseController，Bean 名 `infraSseController`，与 starter 中同名的 framework SseController 区分)

## 1. 获得 SSE 配置

- **路径**: GET /infra/sse/get-config
- **权限**: 已认证（未配置 @PreAuthorize）
- **说明**: 获得 SSE 配置，SSE 页面建立连接使用；通知推送弹窗也通过 websocketEnabled、sseEnabled 判断可选的推送方式。

**请求参数**: 无

**响应**: CommonResult&lt;SseConfigRespVO&gt;

| 字段 | 类型 | 说明 |
|-----|------|------|
| sseEnabled | Boolean | SSE 是否开启（yudao.sse.enable；实际按 SseMessageSender 是否装配判断） |
| ssePath | String | SSE 接口路径前缀（如 /infra/sse），SSE 未开启时为 null |
| sseHeartbeatInterval | Long | SSE 心跳间隔，单位毫秒，SSE 未开启时为 null |
| sseRetryInterval | Long | SSE 重连间隔，单位毫秒（通过 retry 字段下发给客户端），SSE 未开启时为 null |
| websocketEnabled | Boolean | WebSocket 是否开启（yudao.websocket.enable） |

**业务逻辑**:
1. `WebSocketProperties` 与 `SseProperties` 均为 `@Autowired(required = false)` 注入：对应 starter 未装配（功能关闭）时为 null。
2. websocketEnabled = webSocketProperties != null；sseEnabled = sseMessageSender != null（与 SseSenderApiImpl 的判空口径一致，SSE 关闭时发送 API 静默 no-op）。
3. sseProperties 非 null 时，回填 ssePath、sseHeartbeatInterval、sseRetryInterval（Duration 转毫秒）；否则这三个字段为 null。

## 2. 发送 SSE 演示消息

- **路径**: POST /infra/sse/send-demo
- **权限**: infra:sse:send
- **说明**: 发送 SSE 演示消息。SSE 没有上行通道，通过该接口发布测试事件；未指定接收人时发送给所有管理员。

**请求参数 (SseDemoSendReqVO)**（JSON body）:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|-----|---------|------|
| toUserId | Long | 否 | 无 | 接收人编号，为空时发送给所有管理员 |
| text | String | 是 | @NotEmpty + @Size(max = 500) | 消息内容，不能超过 500 个字符 |

**响应**: CommonResult&lt;String&gt; —— 发送结果

**业务逻辑**:
1. SSE 未开启（SseMessageSender 未装配）时抛全局错误 NOT_IMPLEMENTED（exception0，错误信息「SSE 未开启，请配置 yudao.sse.enable=true」），即 HTTP 层表现为 501，而非 infra 模块业务错误码。
2. 构造 `DemoReceiveMessage`（infra websocket/message 包复用）：fromUserId 取当前登录用户，text 取请求内容，single 按 toUserId 是否传入设置。
3. 调用 `SseMessageSender.send(null, UserTypeEnum.ADMIN, toUserId, DEMO_MESSAGE_TYPE, JsonUtils.toJsonString(content))`：event 名为常量 `DEMO_MESSAGE_TYPE = "demo-sse-test"`，消息内容为 DemoReceiveMessage 的 JSON。

**错误码**: 无模块业务错误码（SSE 未开启复用全局 NOT_IMPLEMENTED）

## 3. 相关配置与菜单

- 配置项（SseProperties，`yudao.sse.*`）：`enable`（默认 false）、`path`（默认 /infra/sse，提供 {path}/connect、{path}/close 两个接口）、`sender-type`（local/redis/rocketmq/kafka/rabbitmq）、`heartbeat-interval`（默认 25s）、`emitter-timeout`（默认 30m）、`retry-interval`（默认 5s）、`send-timeout`（默认 3s）、`max-send-failures`（默认 3）及对应 MQ 配置。
- 初始化 SQL 已内置菜单「SSE 推送」页面（id=25447，component `infra/sse/index`）与按钮「推送演示消息」（id=25448，权限 `infra:sse:send`），见 `sql/mysql/ruoyi-vue-pro.sql`。

## 4. 对外 API：SseSenderApi

`api/sse/SseSenderApi`（实现 `SseSenderApiImpl`）对 framework 的 `SseMessageSender` 做封装，供其它模块发送 SSE 消息：

| 方法 | 说明 |
|------|------|
| send(Integer userType, Long userId, String messageType, String messageContent) | 发送给指定用户，messageType 作为 SSE 的 event 名 |
| send(Integer userType, String messageType, String messageContent) | 发送给指定用户类型的全部用户 |
| send(String connectionId, String messageType, String messageContent) | 发送给指定 SSE 连接（connectionId 以 `sse:` 开头） |
| sendObject(...) ×3 | default 方法，任意对象经 JsonUtils 序列化后调用对应 send |

> SSE 关闭（starter 未装配 SseMessageSender）时三个 send 重载静默返回（no-op），不再抛错；首个消费方为 system 模块的通知公告（NoticeController）。

## 5. 与 framework SSE 能力的边界

- 连接建立/关闭接口（`{path}/connect`、`{path}/close`，默认 `/infra/sse/connect`、`/infra/sse/close`）由 `yudao-spring-boot-starter-websocket` 新增的 framework sse 包提供（`cn.iocoder.yudao.framework.sse.core.controller.SseController`），管理端与用户端共用，属框架能力，不在本模块 API 范围内。
- 本模块的 `get-config` 返回的 `ssePath` 即该连接前缀；`yudao.sse.enable=false`（默认）时 get-config 返回 sseEnabled=false 且连接参数为 null，send-demo 返回 501。

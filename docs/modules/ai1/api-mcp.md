# MCP 工具接口 (AiMcpController)

> 管理 AI1 模块接入的 MCP（Model Context Protocol）服务：维护「远程 Streamable HTTP（`http`）/ 本地 stdio 进程（`stdio`）」两种传输方式的连接配置（平铺列 + config JSON 双写存储），提供「按表单连接配置」的连通测试（initialize + tools/list）、允许工具清单与工具快照、市场公开机制与控制台查询。Agent 通过 `mcpIds` 绑定 MCP 服务，会话生成时由 `tool/mcp` 包的 `AiMcpToolProvider`（`AiToolProvider` SPI 实现）把允许的 MCP 工具桥接为 Spring AI `ToolCallback`，工具数量超过阈值（`yudao.ai1.tool.mcp-tool-search-threshold`，默认 10）时自动降级为 `mcp_tool_search + mcp_tool_call` 两个代理工具。
>
> 共 1 个 Controller、11 个端点。「我的」类接口按所有者归属校验（`MCP_NOT_OWNER`，1_040_021_007）；控制台只保留查询与公开/不公开。

## 控制器索引

| Controller | 路径前缀 | 说明 | 端点数 |
|-----------|---------|------|-------|
| AiMcpController | /ai1/mcp | MCP：我的 / 连通测试 / 市场 / 控制台 | 11 |

---

## 接口表

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/mcp/my-page | GET | 获得【我的】MCP 分页（服务端强制 userId=登录用户；不返回请求头、完整配置，地址去除用户信息与查询参数） | 已认证 | AiMcpPageReqVO（Query） | PageResult\<AiMcpRespVO\>（含 agentNames） |
| /ai1/mcp/create-my | POST | 创建【我的】MCP（STDIO 需额外 `ai1:mcp:stdio` 权限；至少勾选一个允许的工具，按当前连接配置实时校验并保存工具快照） | ai1:mcp:create | AiMcpSaveReqVO（Body，CreateGroup 校验） | Long |
| /ai1/mcp/update-my | PUT | 更新【我的】MCP（只传编号与允许的工具时仅更新工具；完整编辑时按当前连接配置实时校验并刷新工具快照） | ai1:mcp:update | AiMcpSaveReqVO（Body） | Boolean |
| /ai1/mcp/delete-my | DELETE | 删除【我的】MCP（被 Agent 使用时不能删除） | ai1:mcp:delete | Query：id（必填） | Boolean |
| /ai1/mcp/get-my | GET | 获得【我的】MCP（只有所有者能回显请求头、完整配置；非本人或不存在返回 null） | 已认证 | Query：id（必填） | AiMcpRespVO |
| /ai1/mcp/test-connect | POST | 按表单连接配置测试 MCP 连通（initialize + tools/list；只使用提交的连接配置，不读取已保存的 MCP、不保存、不刷新工具快照） | ai1:mcp:update | AiMcpTestReqVO（Body） | AiMcpConnectRespVO |
| /ai1/mcp/simple-list | GET | 可用 MCP 精简列表（启用，且已公开或属于自己；用于 Agent 绑定下拉） | 已认证 | 无 | List\<AiMcpRespVO\>（仅 id/name/description/transport/publicStatus/userId） |
| /ai1/mcp/market-page | GET | MCP 市场分页（已公开且启用；只返回摘要与允许的工具，不返回地址、请求头、环境变量等连接配置） | 已认证 | AiMcpPageReqVO（Query） | PageResult\<AiMcpRespVO\>（摘要字段） |
| /ai1/mcp/update-public-status | PUT | 公开、不公开 MCP 到市场（公开条件：启用，且所有者已勾选允许的工具） | ai1:mcp:public | Query：id、publicStatus（均必填） | Boolean |
| /ai1/mcp/get | GET | 获得 MCP（控制台查询：不返回请求头、环境变量等连接配置，地址去除查询参数） | ai1:mcp:query | Query：id（必填） | AiMcpRespVO（headers/config 置 null、url 脱敏） |
| /ai1/mcp/page | GET | 获得 MCP 分页（控制台：同样不返回连接配置、地址脱敏，回填 agentNames） | ai1:mcp:query | AiMcpPageReqVO（Query） | PageResult\<AiMcpRespVO\> |

---

## 1. 关键请求参数

**AiMcpSaveReqVO**（create-my / update-my 共用；`allowedTools` 为 null 表示不变、空列表表示清空，新建时 `@NotEmpty(CreateGroup)`）:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|-----|---------|------|
| id | Long | 更新时必填 | - | 编号 |
| name | String | 表单模式必填 | @Size(max = 100)、@AssertTrue | 名称；只更新允许的工具时不传 |
| transport | String | 表单模式必填 | @InEnum(AiMcpTransportEnum) | 传输方式：`http` 远程（Streamable HTTP）/ `stdio` 本地进程 |
| url | String | 远程必填 | @Size(max = 200) | 服务地址；为空时取 config 中的 url |
| headers | Map\<String,String\> | 否 | @AssertTrue：JSON 序列化后 ≤ 500 字符 | 请求头，远程配置以此字段为准；为空时清空请求头 |
| config | String | 否（本地必填 command） | 非空时必须为合法 JSON 对象 | 完整 MCP 配置，JSON 对象 |
| status | Integer | 表单模式必填 | @InEnum(CommonStatusEnum) | 状态（0 开启 / 1 禁用） |
| description | String | 否 | @Size(max = 500) | 描述 |
| requestTimeoutMs | Long | 否 | @Min(1000)、@Max(600000) | 单次请求超时毫秒；为空时默认 60000 |
| allowedTools | List\<String\> | 新建时至少一个 | @NotEmpty(CreateGroup) | 允许 Agent 使用的工具名列表；编辑时须来自已保存的工具快照 |

`@AssertTrue` 组合校验：`isFormValid` 要求「只更新工具」或「名称、传输方式、状态齐全」；`isCreateFormValid` 禁止新建时走「只更新工具」模式。

**AiMcpTestReqVO**（test-connect）: transport（@NotEmpty + @InEnum）、url（≤200）、headers、config、requestTimeoutMs（1000~600000，测试时不超过 30000）。只使用提交的连接配置，与已保存的 MCP 无关。

**AiMcpPageReqVO**（继承 PageParam）: name（模糊）、status、publicStatus、userId（hidden：【我的】分页由服务端写入）。Mapper 条件拼接后按 id 升序。

**AiMcpRespVO**: id/name/transport/url/headers/config/status/description/requestTimeoutMs/allowedTools/snapshotTools（工具快照：最近一次连通测试列出的工具）/userId/publicStatus/agentNames/createTime/updateTime。列表类接口（my-page/page）一律 headers、config 置 null 并对 url 脱敏（去除用户信息与查询参数，`AiMcpUtils#maskUrl`）；get-my 唯一回显完整连接配置，但仅限所有者本人；控制台 get 同样脱敏。

**AiMcpConnectRespVO**: connectable、serverName、serverVersion、instructions、toolCount、elapsedMs、message、tools[]（name/title/description）。

## 2. config 与平铺列双写结构

MCP 配置采用「平铺列 + config JSON」双写存储（`AiMcpDO`，表 `ai1_mcp`）：

| 传输方式 | config JSON 内容 | 平铺列 | 说明 |
|---------|-----------------|-------|------|
| http（远程） | `{transport, url, headers}` | transport / url / headers | url、headers 便于查询与校验 |
| stdio（本地） | `{transport, command, args, env, cwd}` | transport（url 置空） | 客户端构建本地进程时消费 command / args / env |

一致性约定：**保存时**（`AiMcpServiceImpl#buildMcp`）以平铺列为准归一化写回 config；**读取时** url、headers 为 config 优先、平铺列兜底，transport 以平铺列为准。url、command、headers、env、args 中的 `${MCP_*}` 占位符在库中保存原文，仅发起调用前解析（占位符白名单校验，非 `MCP_` 开头的占位符抛 1_040_021_011；未定义的环境变量抛 1_040_021_012），接口响应仍返回占位符原文。

## 3. 关键业务逻辑

1. **创建（createMcpMy）**：① stdio 类型需额外持有 `ai1:mcp:stdio` 权限（否则 1_040_021_008）；② config 归一化校验（非法 JSON 抛 1_040_021_001；stdio 缺 command 抛 1_040_021_002；http 缺 url 抛 1_040_021_003）；③ 允许的工具至少一个，且按当前连接配置**实时建连校验**工具真实存在（initialize + tools/list），同时保存工具快照 snapshotTools；④ 固定归属登录用户、默认不公开。
2. **更新（updateMcpMy）**：先校验所有者（1_040_021_007）。只传编号与 allowedTools 时仅更新允许的工具（须来自工具快照，超出快照或连接配置变化时按当前连接配置实时校验并刷新快照）；完整编辑时连接配置变化且未勾选工具会清空工具快照与允许的工具。
3. **删除（deleteMcpMy）**：校验所有者 + **被 Agent 使用时禁止删除**（1_040_021_006，`agentService.getAgentListByMcpIds`），与旧版「删除不校验绑定」不同。
4. **连通测试（testMcpConnect）**：按表单配置构建临时客户端执行 initialize + tools/list，不进正式客户端缓存；成功返回工具明细与耗时，失败不抛业务异常（connectable=false + message）。工具实时校验复用同一链路。
5. **市场（market-page / update-public-status）**：市场分页固定 `publicStatus=true + status=ENABLE`，返回白名单字段（id/name/description/transport/createTime/snapshotTools 中被 allowedTools 包含的工具）；公开条件为启用且所有者已勾选允许的工具（1_040_021_010），下架不受限；被 Agent 引用的市场下架与删除均被防护（删除前校验）。
6. **控制台（get / page）**：需要 `ai1:query` 权限；不返回请求头与环境变量等连接配置，地址经 `AiMcpUtils#maskUrl` 去除用户信息、查询参数；page 回填 agentNames（引用本 MCP 的 Agent 名称）。
7. **会话装配（非端点）**：`AiMcpToolProvider` 按 Agent 绑定的启用且可用的 MCP 列出允许的工具，桥接为 Spring AI `ToolCallback`；工具数超过 `yudao.ai1.mcp.tool-search-threshold`（默认 10）时改提供 `mcp_tool_search`（按关键词搜索工具清单）与 `mcp_tool_call`（按名称调用）两个代理工具，避免工具清单挤占上下文。单个服务连接失败自动降级跳过，不阻断会话。

## 4. 错误码（ErrorCodeConstants，1_040_021_xxx 段）

| 错误码 | 常量 | 说明 |
|-------|------|------|
| 1_040_021_000 | MCP_NOT_EXISTS | MCP 不存在 |
| 1_040_021_001 | MCP_CONFIG_INVALID | config 配置需为合法的 JSON 对象 |
| 1_040_021_002 | MCP_COMMAND_REQUIRED | 本地（stdio）类型必须在 config 中配置 command 命令 |
| 1_040_021_003 | MCP_URL_REQUIRED | 远程（http）类型必须配置服务地址 |
| 1_040_021_004 | MCP_STDIO_DISABLED | 本地进程（stdio）MCP 未开启，请联系平台管理员 |
| 1_040_021_006 | MCP_USED_BY_AGENT | MCP 已被 Agent 使用，禁止删除 |
| 1_040_021_007 | MCP_NOT_OWNER | 只能操作自己创建的 MCP |
| 1_040_021_008 | MCP_STDIO_FORBIDDEN | 没有登记本地进程（stdio）MCP 的权限，请联系平台管理员 |
| 1_040_021_009 | MCP_ALLOWED_TOOL_INVALID | 允许的工具({})不在最近一次测试连接发现的工具清单中，请先测试连接 |
| 1_040_021_010 | MCP_PUBLIC_CONDITION_NOT_MET | MCP 需处于启用状态，且所有者已勾选允许的工具，才能公开 |
| 1_040_021_011 | MCP_PLACEHOLDER_NOT_ALLOWED | MCP 配置的占位符({})不允许使用，只能引用以 MCP_ 开头的环境变量 |
| 1_040_021_012 | MCP_PLACEHOLDER_NOT_RESOLVED | MCP 配置的占位符({})未定义，请联系平台管理员配置对应的环境变量 |
| 1_040_021_013 | MCP_URL_NOT_ALLOWED | MCP 服务地址不允许：{} |
| 1_040_021_014 | MCP_TOOL_NOT_CALLABLE | MCP 工具({})当前不可调用：{} |
| 1_040_021_016 | MCP_CONNECT_FAILED | MCP 连接失败，无法校验允许的工具：{} |

## 相关文档

- [api-agent.md](api-agent.md) — Agent 管理（`mcpIds` 绑定 MCP 服务）
- [api-session.md](api-session.md) — 会话与消息发送（MCP 工具装配与调用链上游）
- [data-model.md](data-model.md) — `ai1_mcp` 表结构与 ER 关系
- [code-patterns.md](code-patterns.md) — ToolProvider SPI、Tool Search 降级等代码模式

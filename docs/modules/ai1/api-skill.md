# AI1 SKILL 技能接口 (AiSkillController / AiSkillFileController)

> 管理 AI1 模块的「技能 SKILL」：Claude Agent Skills 风格的能力包。以「管理信息表 `ai1_skill` + 内容文件树表 `ai1_skill_file`」存储，约定根级 `SKILL.md` 为技能入口、`scripts/` 存可执行脚本、`reference/` 存参考文档。提供「我的」管理（创建、ZIP 导入、更新、删除、AI 生成/优化 SKILL.md 草稿）、市场与控制台查询，以及文件树级的创建/重命名/移动/改内容/删除（含固定节点保护）。Agent 对话生成时由 `tool/skill` 包的 `AiSkillToolProvider`（`AiToolProvider` SPI 实现）提供 `read_skill` 工具并在系统指令末尾追加可用技能清单——技能不再物化到本地沙箱目录，模型按需经 `read_skill` 读取文件内容。
>
> 共 2 个 Controller、19 个端点。所有者校验抛 `SKILL_NOT_OWNER`（1_040_023_001）；名称允许重复（无唯一校验）。

## 控制器索引

| Controller | 路径前缀 | 说明 | 端点数 |
|-----------|---------|------|-------|
| AiSkillController | /ai1/skill | 技能管理：我的 / AI 草稿 / 市场 / 控制台 | 12 |
| AiSkillFileController | /ai1/skill/file | 技能文件树：查询与维护（含固定节点保护） | 7 |

---

## 1. 技能管理（AiSkillController，/ai1/skill）

### 1.1 接口表

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/skill/my-page | GET | 获得【我的】技能分页（服务端强制 userId=登录用户；回填 fileCount、agentNames） | 已认证 | AiSkillPageReqVO（Query） | PageResult\<AiSkillRespVO\> |
| /ai1/skill/create-my | POST | 创建【我的】技能（自动生成固定文件 SKILL.md、scripts/、reference/；默认私有） | ai1:skill:create | AiSkillSaveReqVO（Body） | Long |
| /ai1/skill/import-my | POST | ZIP 导入【我的】技能（单个 ZIP 对应一个技能，根级必须有 SKILL.md；名称、简介取自 SKILL.md 头信息；默认私有、启用） | ai1:skill:create | Form：file（MultipartFile） | Long |
| /ai1/skill/update-my | PUT | 更新【我的】技能（名称创建后不可修改，只更新简介、版本、状态；公开后本人仍可更新） | ai1:skill:update | AiSkillSaveReqVO（Body，id 必填） | Boolean |
| /ai1/skill/delete-my | DELETE | 删除【我的】技能（被 Agent 使用时不能删除；级联删除文件树） | ai1:skill:delete | Query：id（必填） | Boolean |
| /ai1/skill/generate-draft | POST | AI 生成 SKILL.md 草稿（按需求说明生成整篇，不参考当前内容；只返回草稿文本，不落库） | ai1:skill:update | AiSkillDraftReqVO（Body） | String |
| /ai1/skill/optimize-draft | POST | AI 优化 / 改写 SKILL.md 草稿（基于编辑器中的当前内容；只返回草稿文本，不落库） | ai1:skill:update | AiSkillDraftOptimizeReqVO（Body） | String |
| /ai1/skill/market-page | GET | 技能市场分页（本租户已公开且启用；回填 fileCount、agentNames） | 已认证 | AiSkillPageReqVO（Query） | PageResult\<AiSkillRespVO\> |
| /ai1/skill/simple-list | GET | 可用技能精简列表（启用，且已公开或属于自己；用于 Agent 绑定下拉，不返回文件内容） | 已认证 | 无 | List\<AiSkillRespVO\>（仅 id/name/description/publicStatus/userId） |
| /ai1/skill/get | GET | 获得技能（本人的、同租户已公开且启用的可读；拥有 `ai1:skill:publish` 的管理员可读全部） | 已认证 | Query：id（必填） | AiSkillRespVO |
| /ai1/skill/page | GET | 获得技能分页（控制台） | ai1:skill:query | AiSkillPageReqVO（Query） | PageResult\<AiSkillRespVO\> |
| /ai1/skill/update-public-status | PUT | 上架、下架技能市场（允许与已公开的技能重名；下架保留 Agent 引用） | ai1:skill:publish | Query：id、publicStatus（均必填） | Boolean |

### 1.2 关键请求参数

**AiSkillSaveReqVO**（create-my / update-my 共用）:

| 字段 | 类型 | 必填 | 校验规则 | 说明 |
|-----|------|-----|---------|------|
| id | Long | 更新时必填 | - | 编号 |
| name | String | 是 | @NotEmpty、@Size(max=100)、@Pattern(`^[A-Za-z0-9]+(-[A-Za-z0-9]+)*$`) | 名称，创建后不可修改；仅英文字母、数字、中划线，不能以中划线开头或结尾 |
| description | String | 是 | @NotBlank、@Size(max=1024) | 技能简介；创建时同时作为 SKILL.md 头信息 description 的初始值，之后互不联动 |
| version | String | 是 | @NotEmpty、@Size(max=32) | 版本 |
| status | Integer | 是 | @NotNull、@InEnum(CommonStatusEnum) | 状态（0 开启 / 1 禁用） |

**AiSkillDraftReqVO**: skillId（@NotNull，必须是自己的技能）、requirement（≤2000）。**AiSkillDraftOptimizeReqVO**: skillId（@NotNull）、requirement（≤2000，可选）、content（@NotBlank、≤262144，编辑器中的当前 SKILL.md 内容）。草稿生成 / 优化使用默认对话模型，失败抛 `SKILL_DRAFT_FAIL`（1_040_015_114）。

**AiSkillPageReqVO**（继承 PageParam）: name（模糊）、status、publicStatus、userId（hidden，【我的】分页由服务端写入）。

**AiSkillRespVO**: id/name/description/version/status/userId/publicStatus/createTime/updateTime + fileCount（文件数量）+ agentNames（引用的 Agent 名称列表）。

### 1.3 关键业务逻辑

1. **创建（createSkillMy）**：一次事务写入技能与固定文件（任一失败整体回滚）；固定节点 SKILL.md、scripts/、reference/ 播种为 `locked=true`，SKILL.md 内容按模板生成、frontmatter 的 name/description 取自管理信息（description 压成单行防破坏 YAML）。名称允许重复。
2. **ZIP 导入（importSkillMy）**：事务外解析整包（`AiSkillUtils#parseZip`，根级无 SKILL.md 抛 1_040_015_113），名称、简介取自 SKILL.md 头信息，版本固定 `DEFAULT_VERSION`，事务内写入技能与全部文件。
3. **更新 / 删除（updateSkillMy / deleteSkillMy）**：均校验所有者（1_040_023_001）；更新只写 description/version/status（名称不可改）；删除前校验未被 Agent 绑定（1_040_023_004，`agentService.getAgentListBySkillIds`），同事务级联删除全部文件。
4. **可读性（validateSkillReadable）**：本人的技能、同租户「已公开且启用」可读；持有 `ai1:skill:publish` 权限的管理员可读全部，否则 1_040_023_001。
5. **控制台（page / update-public-status）**：page 需 `ai1:skill:query`；上架/下架需 `ai1:skill:publish`，允许重名、下架保留 Agent 引用。

## 2. 技能文件（AiSkillFileController，/ai1/skill/file）

### 2.1 接口表

| 接口路径 | HTTP方法 | 说明 | 权限标识 | 请求参数 | 响应 |
|---------|---------|------|---------|---------|------|
| /ai1/skill/file/list | GET | 获得技能文件列表（平铺返回全部节点，**包含文件内容**） | 已认证（可读性校验） | Query：skillId（必填） | List\<AiSkillFileRespVO\> |
| /ai1/skill/file/get | GET | 获得技能文件（包含文件内容；不存在返回 null） | 已认证（可读性校验） | Query：id（必填） | AiSkillFileRespVO |
| /ai1/skill/file/create | POST | 创建技能目录或文件 | ai1:skill:update | AiSkillFileCreateReqVO（Body） | Long |
| /ai1/skill/file/rename | PUT | 重命名技能目录或文件（固定节点禁止） | ai1:skill:update | AiSkillFileRenameReqVO（Body） | Boolean |
| /ai1/skill/file/move | PUT | 移动技能目录或文件（不能移入自身或其后代） | ai1:skill:update | AiSkillFileMoveReqVO（Body） | Boolean |
| /ai1/skill/file/update-content | PUT | 保存技能文件内容（保存 SKILL.md 时校验头信息；头信息 description 不回写技能简介） | ai1:skill:update | AiSkillFileContentReqVO（Body） | Boolean |
| /ai1/skill/file/delete | DELETE | 删除技能目录或文件（目录递归删除后代） | ai1:skill:update | Query：id（必填） | Boolean |

### 2.2 关键请求参数

- **AiSkillFileCreateReqVO**: skillId（@NotNull）、parentId（@NotNull，0 为根级）、name（@NotEmpty）、type（@NotNull、@InEnum(AiSkillFileTypeEnum)：1 目录、2 文件）。
- **AiSkillFileRenameReqVO**: id（@NotNull）、name（@NotEmpty）。
- **AiSkillFileMoveReqVO**: id（@NotNull）、parentId（@NotNull，0 为根级）。
- **AiSkillFileContentReqVO**: id（@NotNull）、content（@NotNull，允许空字符串；大小由服务端按 UTF-8 字节校验）。
- **AiSkillFileRespVO**: id/skillId/parentId/name/type（1 目录、2 文件）/fileType（扩展名小写，目录为空）/content/fileSize（字节）/locked/sort/createTime/updateTime。

### 2.3 关键业务逻辑

1. **写操作权限**：先按文件（或入参 skillId）反查技能，校验所有者（`validateSkillOwner`，1_040_023_001）——公开后所有者仍可编辑，管理员不能编辑他人的技能；再校验 `ai1:skill:update` 权限。
2. **名称与树合法性**（应用层保证，文件树以 parentId 邻接表存储不做 DB 递归）：名称去除首尾空白后非空、不能为 `.` 或 `..`、不能包含 `/` `\` 与控制字符（1_040_015_101）；同级唯一（1_040_015_102）；父目录必须存在（1_040_015_104）且为同一技能下的目录（1_040_015_105）；移动不能到自身（1_040_015_106）或自身后代（1_040_015_107，沿父链向上检测成环）。
3. **固定节点保护**：SKILL.md、scripts/、reference/ 三条 `locked=true` 节点在 rename/move/delete 三个入口统一拦截（1_040_015_103）；SKILL.md 锁定仅指节点本身，内容仍可通过 update-content 编辑。
4. **内容保存（updateSkillFileContent）**：目录不支持（1_040_015_108）；文件类型按扩展名白名单校验（1_040_015_109）；单文件、技能合计大小上限校验（1_040_015_110 / 1_040_015_111）；保存 SKILL.md 时校验 frontmatter 头信息（1_040_015_112），头信息 description 不回写技能简介（两套数据互相独立）。
5. **删除**：按 parentId 邻接表 BFS 收集自身与全部后代批量逻辑删除。

## 3. 与会话的协作：read_skill 工具（非端点）

1. **装配**：`AiSkillToolProvider` 在 Agent 开启 Skills 且绑定了可用技能时，提供 `read_skill` 工具（`AiSkillToolCallback`），并在系统指令末尾追加「可用技能」清单（技能名 + 简介，简介来自 `getSkillDescriptionMap`——优先 SKILL.md 头信息 description）。
2. **读取（`AiSkillServiceImpl#readSkillFile`）**：每次调用都按会话发起用户复核技能可用性（Agent 仍开启并绑定、技能启用且已公开或属于自己，下架、停用后自动跳过）；未指定 path 时读取 SKILL.md 并在正文前附「技能内其它文件路径」清单，需要时按 path 再读；内容超长截断并明确提示。
3. **无本地物化**：技能文件不再落盘到沙箱目录，模型经 `read_skill` 按需读取数据库中的文件内容；Agent 删除无沙箱清理动作。

## 4. 错误码（ErrorCodeConstants，1_040_015_xxx / 1_040_023_xxx 段）

| 错误码 | 常量 | 说明 |
|-------|------|------|
| 1_040_015_000 | SKILL_NOT_EXISTS | 技能不存在 |
| 1_040_015_002 | SKILL_DISABLE | 技能({})已停用，不能绑定 |
| 1_040_015_100 | SKILL_FILE_NOT_EXISTS | 技能文件不存在 |
| 1_040_015_101 | SKILL_FILE_NAME_INVALID | 名称不合法：不能为空、不能为 . 或 ..，不能包含 / \\ 和控制字符，长度不超过 {} 个字符 |
| 1_040_015_102 | SKILL_FILE_NAME_DUPLICATE | 同一目录下已存在名称({}) |
| 1_040_015_103 | SKILL_FILE_LOCKED | 固定文件或目录不能{} |
| 1_040_015_104 | SKILL_FILE_PARENT_NOT_EXISTS | 父目录不存在 |
| 1_040_015_105 | SKILL_FILE_PARENT_INVALID | 父目录必须是同一技能下的目录 |
| 1_040_015_106 | SKILL_FILE_MOVE_TO_SELF | 不能移动到自身 |
| 1_040_015_107 | SKILL_FILE_MOVE_TO_DESCENDANT | 不能移动到自身的子目录 |
| 1_040_015_108 | SKILL_FILE_NOT_FILE | 目录不能保存内容 |
| 1_040_015_109 | SKILL_FILE_TYPE_NOT_SUPPORTED | 文件({})类型不支持，只允许 {} 文本文件 |
| 1_040_015_110 | SKILL_FILE_SIZE_EXCEED | 单个文件不能超过 {} KB，当前 {} KB |
| 1_040_015_111 | SKILL_FILE_TOTAL_SIZE_EXCEED | 技能文件合计不能超过 {} MB，保存后为 {} KB |
| 1_040_015_112 | SKILL_FILE_SKILL_MD_INVALID | SKILL.md 头信息不正确：{} |
| 1_040_015_113 | SKILL_IMPORT_INVALID | ZIP 导入失败：{} |
| 1_040_015_114 | SKILL_DRAFT_FAIL | AI 生成 SKILL.md 失败，请稍后重试 |
| 1_040_023_001 | SKILL_NOT_OWNER | 只能操作自己创建的技能 |
| 1_040_023_004 | SKILL_USED_BY_AGENT | 技能已被 Agent 使用，禁止删除 |

## 相关文档

- [api-agent.md](api-agent.md) — Agent 管理（`skillIds` 绑定技能）
- [api-session.md](api-session.md) — 会话与消息发送（`read_skill` 工具装配与调用链上游）
- [data-model.md](data-model.md) — `ai1_skill` / `ai1_skill_file` 表结构与 ER 关系
- [code-patterns.md](code-patterns.md) — ToolProvider SPI、树结构环防御等代码模式

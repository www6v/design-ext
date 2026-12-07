# 用开源多租户框架 / 自研替换 Vela 的可行性评估

> 分析对象：`/home/wangwei/wei/workspacePy/design/open-design-main`
> 关联文档：`multi-tenancy.md`（同目录，描述 Vela workspace 多租户在 OpenDesign 中的落地方式）
> 结论日期：2026-12-07
> 方法说明：Vela 服务端未开源，本文只依据 **OpenDesign 客户端实际调用的契约** 反推替换范围；未做运行时验证。

---

## 0. 结论先行

**技术上可行，但“换一个开源多租户框架”并不是一个可执行的方案——因为 Vela 不是多租户框架，而是 OpenDesign 的整个云后端。**

更准确的判断分三层：

1. **多租户框架只覆盖约 1/3**：身份、组织、成员、角色、邀请、会话。Keycloak / Zitadel / OpenFGA 都能提供其中一部分，但不提供 OpenDesign 的 `WorkspaceCollabContext` 形状、生命周期门禁、席位语义。
2. **真正的成本在资源平面与语义**：版本化资源中心（`push/head/pull` + manifest digest）、团队项目目录、拉取回执、单写者、成员移除读回、占位符防覆盖。这些没有任何框架能直接给。
3. **架构上是可替换的，但生产路径只实现了 Vela 一套**：OpenDesign 有 provider 接口与 transport 开关，但没有第三方 provider；要么少量改代码新增 provider，要么完整模拟 Vela 的 HTTP + CLI 契约。

一句话：**替换的难点不是“有没有开源框架”，而是“谁来保证租户语义与 id/回执契约”。**

---

## 1. Vela 在 OpenDesign 中承担了什么

按客户端调用点盘点（而不是按 Vela 的产品介绍）：

| # | 能力 | OpenDesign 依赖点 | 替换难度 | 是否建议替换 |
|---|---|---|---|---|
| 1 | 登录 / 会话 | `~/.amr/config.json` 的 `controlKey` / `apiUrl` / `controlKeyId` / `user.id`；`vela login --completion-receipt=stdin-v1`（`apps/daemon/src/integrations/vela.ts:1473`） | 中 | 可换 OIDC，但要改会话读取或生成兼容配置 |
| 2 | Workspace / 成员目录 | `GET /api/v1/workspaces`（`vela-workspace-context.ts:914`）、`GET /api/v1/workspaces/current`（`:366`） | 中 | 必须替换，这是租户权威 |
| 3 | 实时失效 SSE | `GET /api/v1/collab/events`（`:529`），另有 ~15s 轮询兜底 | 中 | 必须替换 |
| 4 | 资源中心（版本化文件） | `vela resource push/head/pull/pull-batch/remove/shared` | **高** | 若需要团队共享，必须替换 |
| 5 | 团队项目目录 | `vela team-projects` + `team-projects-changed` | 中高 | 若需要共享项目，必须替换 |
| 6 | 共享发布 / 公网文件 | `vela share`、`public-file stop`（发布别名、停止公网文件；从客户端字面量与测试名推断） | 高 | 仅在需要“对外发布”时替换 |
| 7 | 计费 / 余额 / 席位 | control-plane balance、billing entrance URL、`billing_past_due` 生命周期 | 高 | 内部自托管可跳过 |
| 8 | 模型 / 媒体网关 | `vela models`、`vela media`、`vela image gen` | 高 | **不建议替换**：走 BYOK 或独立网关 |

**范围建议：替换 1–5；跳过 6–8。** 这样既保留了 OpenDesign 的协作能力，又避开了计费与模型网关这两个完全独立的产品。

---

## 2. 耦合面：两个硬契约

### 2.1 HTTP control API（直连，不是 CLI）

Provider 直接用 `fetch` 访问 `session.apiUrl`：

```
GET {apiUrl}/api/v1/workspaces
    Authorization: Bearer {controlKey}
    → { items: WorkspaceDirectoryItem[] }

GET {apiUrl}/api/v1/workspaces/current
    Authorization: Bearer {controlKey}
    x-vela-workspace-id: {workspaceId}

GET {apiUrl}/api/v1/collab/events
    Authorization: Bearer {controlKey}
    x-vela-workspace-id: {workspaceId}
    → text/event-stream
```

`fetchVelaWorkspaceDirectory` 的失败语义是契约的一部分（`vela-workspace-context.ts:897-960`）：

- **无本地会话** → 返回 `{ ok: true, items: [] }`，视为“权威的未登录空目录”，而不是故障；这样客户端能清掉过期的 Team 选择。
- **401 / 403** → `ok:false, reason:'unauthorized'`，可能触发会话过期标记。
- **其他非 2xx / 网络错误 / 超时** → `ok:false, reason:'upstream' | 'network'`。
- **响应里有任何一条畸形行** → 整份目录判为 `ok:false, 502`，而不是丢弃坏行。注释写得很清楚：目录是**权威快照**，丢掉坏行会误判“成员已被移除”。

这四条是替换服务必须原样实现的，否则上层会把“故障”当成“空列表/成员被移除”。

### 2.2 `vela` CLI 子进程

所有云侧字节传输与目录操作都走 CLI，二进制经 `VELA_BIN` 可覆盖（`apps/daemon/src/integrations/vela-command.ts:241`；`runtimes/executables.ts:17` 也登记了 `amr → VELA_BIN`）。

使用的子命令族：

```
vela login --completion-receipt=stdin-v1
vela resource push|head|pull|pull-batch|remove|shared ...
vela team-projects ...
vela share ...            # 发布别名
vela public-file stop ... # 停止公网文件
vela models / media ...   # 模型与媒体
```

resource 命令的关键参数（从 adapter 读取）：`--ref published`、`--json`、`--exclude`、`--exclude-prefix`。输出是 JSON；daemon 解析版本、版本 id、manifest digest、资源 id 等字段。

**这条缝已经被验证过**：本机把 `vela media models` / `vela image gen` 用外部 shim 转成 MiniMax `image-01`，daemon 零改动即可工作。说明“CLI 兼容层”是可行的工程路线，但要注意它只覆盖 CLI 面，覆盖不到 2.1 的 HTTP 面。

### 2.3 已有的替换接缝

OpenDesign 已经预留了分层开关：

```
OD_WORKSPACE_CONTEXT_SOURCE   dev | vela
OD_TEAM_PROJECTS_TRANSPORT    vela-cli | ...
OD_COLLAB_TRANSPORT           vela-cli | ...
OD_RESOURCE_TRANSPORT         vela-cli | ...
```

代码里的接口（`WorkspaceContextProvider`、`ResourcePublishAdapter`、`TeamResourceShareService`、team-projects client）就是替换点。**但生产实现目前只有 vela 一套**；新增后端需要：

- 要么新增 provider / transport 实现（少量改代码，推荐）；
- 要么让新服务完全兼容上面的 HTTP + CLI 契约（零改代码，但维护成本高）。

打包版还有一道门：`apps/packaged/src/workspace-team.ts` 要求 AMR profile ∈ `{feature-test, test, prod}` 且注入 `OD_VELA_WEB_URL`，才会写出那四个 transport 环境变量。自建后端若走打包版，需要处理这道门（改代码或提供兼容的 profile/env）。

---

## 3. 四条替换路线

| 路线 | 做法 | 改 OpenDesign | 工作量（粗估） | 适用场景 |
|---|---|---|---|---|
| **A. 不替换** | 关闭团队面，只用本地 Agent / BYOK；自托管维持单 token | 无 | ≈0 | 只想去掉云依赖 |
| **B. 按平面替换**（推荐） | 保留 Vela 身份，或新增 provider；逐层替换 resource hub / catalog / collab | 少量 | 3–6 人月 | 自建团队协作，可接受 fork |
| **C. 完整兼容后端** | 自研服务 + `vela` 兼容 CLI + 兼容 `~/.amr` 会话 | 无 | 5–10 人月 | 不能改 OpenDesign 源码 |
| **D. 全量替换 Vela** | 连模型网关、计费、发布一起自研 | 大 | 12 人月+ 且长期运维 | 想做完整商业产品 |

### 路线 A：不替换

适用性最高、成本最低。OpenDesign 已经保证“未登录也能用本地 Agent 与 BYOK”，团队功能在无 AMR 时退化为单机。自托管 Docker 本来就是单 token、单租户。

**如果目标只是“不依赖 Vela 云”，这条路已经存在，不需要写任何后端。**

### 路线 B：按平面替换（推荐）

利用现有 transport 接缝逐层替换，风险被限制在单层：

1. **先换 resource hub**（最痛、最有价值）：实现 `ResourcePublishAdapter` 的 push/head/pull/remove 语义，后端用 S3/MinIO + Postgres 版本表。
2. **再换 team-projects catalog**：实现 catalog 列表、access 字段、`team-projects-changed` 事件。
3. **最后决定身份**：继续用 Vela（最省事），或换 Zitadel/Keycloak 并新增 `WorkspaceContextProvider`。

好处：每一层都能单独回滚；不必一次性模拟登录、计费、发布。
代价：需要 fork 或向上游提交 provider；升级 OpenDesign 时要跟住接口变化。

### 路线 C：完整兼容后端（零改代码）

做一套“vela-compatible”服务：

- HTTP：实现 2.1 的三个端点与失败语义；
- CLI：提供 `vela` 兼容二进制（或 shim），实现 resource / team-projects 子命令；
- 会话：预生成兼容 `~/.amr/config.json` 的配置（可跳过 `vela login` 回执流程）；
- 环境：设置 `OD_WORKSPACE_CONTEXT_SOURCE=vela` 等四个变量。

可行，但契约是“隐式”的：字段、错误码、JSON 形状、超时行为都靠客户端代码反推。OpenDesign 一升级就可能漂移，需要 conformance 测试兜底。

### 路线 D：全量替换（不建议）

模型网关、计费、公网发布是三个独立产品。它们与多租户正交，替换它们不会让协作更简单，只会把团队变成云服务商。除非目标就是做商业 SaaS，否则不要纳入范围。

---

## 4. 开源框架拼装的现实

“开源多租户框架”这个说法容易误导：市面上的框架大多只解决身份/授权，不解决资源与目录。

| 需求 | 候选 | 许可证 | 能提供 | 缺口 |
|---|---|---|---|---|
| 身份 / 组织 / 角色 / 邀请 | **Zitadel** | Apache-2.0 | 原生 org、成员、角色、OIDC、审计 | 没有 `WorkspaceCollabContext` 形状、生命周期、席位 |
| 身份（更通用） | **Keycloak** | Apache-2.0 | realm/client/role、OIDC/SAML | realm-per-tenant 运维重；无席位/计费语义 |
| 授权（ReBAC） | **OpenFGA** / **SpiceDB** | Apache-2.0 | workspace/member/resource 关系模型 | OpenDesign 权限只是 role+lifecycle+creator，ReBAC 很可能过度设计 |
| 策略引擎 | **Casbin** | Apache-2.0 | 策略表达 | 只管“能不能”，不管目录与资源 |
| 文件 / 版本 | **S3 / MinIO** | MinIO 为 AGPL（注意分发） | 对象存储、版本、预签名 | 没有 `push/head/pull` 的 manifest / 回执语义 |
| 元数据 / 目录 | **PostgreSQL** | PostgreSQL | 事务、唯一约束、LISTEN/NOTIFY | catalog、SSE、对账逻辑要自己写 |
| 一体化 | **Supabase** | Apache-2.0 核心 | Auth + Storage + RLS | 仍要写 resource hub 语义与 CLI/HTTP 契约 |

**现实分工**：框架负责“谁是成员、什么角色”；你负责“这个 workspace 现在能不能写、这个版本能不能拉、这个成员被移除后本地怎么收敛”。后者才是 OpenDesign 多租户的实现主体（见 `multi-tenancy.md` 第 4、6、7、8 节）。

一个务实的组合：

```
Zitadel（或 Keycloak）      → 登录、org、成员、邀请、角色
PostgreSQL                  → workspace_projects / catalog / versions / receipts
S3 或 MinIO                 → 内容寻址 blob + manifest
自研 workspace 服务          → /api/v1/workspaces、/current、/collab/events
自研 CLI（或 provider）      → resource / team-projects 兼容层
```

---

## 5. 真正的工作量在语义：必须对齐的清单

以下每一条都来自现有实现，漏掉任意一条都会出现跨租户泄露、数据覆盖或错误只读：

1. **生命周期门禁**
   `active / billing_past_due / locked / deleting / deleted` 对读写的矩阵；`canWriteSyncedFiles`、`canShareProjects`、`canManageSharedResources` 等权限位必须与 B 的 `buildWorkspacePermissions` 逐位一致。

2. **权限位只消费不重推**
   客户端契约明确要求 C 侧不要从 role/lifecycle 重新推导权限，否则两条 lane 会漂移。替换服务必须直接给权限位。

3. **单写者模型**
   team 项目只有 `created_by_workspace_member_id` 可写；owner/admin 的治理权**不**转化为编辑权。评论单独放宽（`visibility='team'` 且未冻结时所有 active 成员可评论）。

4. **所有权证据**
   只认 creator。`updated_by_workspace_member_id` 在只读镜像上是“最后物化/对账的人”（viewer），绝不能当 owner。

5. **拉取回执**
   `schemaVersion:1`、绑定 project/workspace/member/version、`manifestDigest = sha256:<64hex>`、`expiresAt - authorizedAt ≤ 2000ms`、staging + 原子 rename。

6. **占位符防覆盖**
   未物化的“共享项目”占位行带 `sharedProjectPlaceholderAt`，**绝不可发布**；否则空目录会覆盖云端版本（2026-07-27 真实事故）。

7. **成员移除读回**
   SSE 只是脏信号；最终以 owner-only 的 durable readback 为准。目录“完整成功”才能判定移除；失败或迟到的其他账号结果不得撤销成员关系。移除只取消该 workspace/member 的 Run。

8. **目录失败语义**
   无会话 = 权威空；401/403 = 未授权；5xx/网络 = 可重试故障；畸形行 = 整份快照失败（502）。不能把故障当空列表。

9. **id 作用域稳定**
   项目资源 id = `base64url([teamId, memberId, projectId])`；团队资源 id 带 workspace 前缀；workspace id 还进入 `.team-workspaces/<sha256(wsid)>` 目录、`.od-team-resource.json`、`team_project_materializations` 回执。**换后端时 id 变了，本地物化目录与回执全部失配。**

10. **实时健康与缓存**
    5 分钟 exact authority cache 只能在严格实时流健康时复用；显示缓存 15s；失败退避 15–120s。替换服务必须提供可判断“健康”的实时流，否则上层会退回逐请求验证。

---

## 6. 迁移与运维风险

| 风险 | 说明 | 缓解 |
|---|---|---|
| 账号迁移 | 现有 `~/.amr` 登录、Vela 上的资源与版本历史 | 保留 id 体系；或写迁移映射并清理本地物化目录/回执 |
| 本地布局失配 | `.team-workspaces/<sha256(wsid)>`、`.od-team-resource.json`、receipt 表 | workspace id 不变，或提供重写工具 |
| 契约漂移 | OpenDesign 升级新增 header/字段/错误码 | 固定支持的版本 + conformance 测试 |
| 安全责任转移 | 租户隔离、存储前缀/IAM、预签名、路径穿越、token 作用域、审计 | 每租户独立前缀 + 最小权限 + 审计日志 |
| 高可用 | daemon 的失败语义假设“权威可短暂不可用” | 多副本、健康检查、503 可重试、备份 |
| 计费缺口 | 跳过计费后 `billing_past_due` 不出现；billing entrance 仍要被指向/隐藏 | 固定 `active`；提供设置页或隐藏入口 |
| 设置页 404 | `workspaceSettingsUrl` 深链到 Vela Web | 替换服务提供等价设置页，或改写 URL |
| 许可证 | MinIO AGPL、部分组件 AGPL | 内部用通常没问题；对外分发需法务确认 |
| 双写/迁移期 | 新旧后端并存时资源 id 可能冲突 | 迁移期只读旧端、新端生成新 id，或加命名空间前缀 |

---

## 7. 工作量粗估

假设 1–2 名熟悉 OpenDesign 代码库的工程师；数量级估算，不是承诺。

| 阶段 | 内容 | 估算 |
|---|---|---|
| P0 | 定义 provider 接口 + 契约 conformance 测试（目录/CLI/错误码/SSE） | 2–3 周 |
| P1 | 单组织 MVP：OIDC 登录、workspace 目录、S3 资源 hub、catalog、SSE | 2–3 人月 |
| P2 | 多租户完整：邀请、生命周期、审计、配额、成员移除读回、单写者/回执对齐 | 再 2–4 人月 |
| P3 | 可选：计费、共享发布、模型网关 | 再 4 人月+ |

对照：

- **路线 A**：0 人月。
- **路线 B（只换 resource hub + catalog，身份继续用 Vela）**：约 2–4 人月，风险最低。
- **路线 C（零改代码完整兼容）**：约 5–10 人月，且长期跟随客户端升级。
- **路线 D（含模型/计费/发布）**：12 人月+，并需要长期 SRE。

---

## 8. 建议的决策路径

```
目标是什么？
├─ 只是不想依赖 Vela 云
│   └─ 路线 A：关闭团队面，保留本地 Agent/BYOK
├─ 自建给一个组织用，可以小改 OpenDesign
│   └─ 路线 B：先换 resource hub，再换 catalog，身份最后再决定
├─ 完全不能改 OpenDesign 源码
│   └─ 路线 C：兼容后端 + vela CLI shim，范围压到目录/资源/catalog
└─ 想做成对外商业多租户 SaaS
    └─ 路线 D 的架构，但作为独立控制面产品立项；框架只当零件
```

**不推荐的做法**：一开始就追求“完整替换 Vela”。正确顺序是先把最痛、最有产品价值的 resource hub 换掉，用真实团队跑通“共享—拉取—对账—移除”，再决定身份与计费。

**最容易被低估的三件事**：

1. 目录的失败语义（空 vs 故障 vs 未授权）——错了会导致成员被误移除或团队无限只读。
2. 资源 id 与本地物化布局的耦合——换 id 等于让所有本地镜像失效。
3. 单写者与占位符规则——错了会丢数据，而且很难在测试里复现。

---

## 9. 替换服务的 conformance 测试清单

无论走 B 还是 C，建议先把下面这些写成可重复的契约测试，再开始实现：

### 9.1 目录与身份

- [ ] 未登录：目录返回 `{ok:true, items:[]}`，客户端清空 Team 选择。
- [ ] 401/403：标记未授权，不把成员判为移除。
- [ ] 5xx/超时：返回可重试故障，不返回空列表。
- [ ] 响应含畸形行：整份快照失败（502），不丢行。
- [ ] 同一账号两个 workspace 并发请求：互不串数据。
- [ ] 成员 `removed`：项目列表为空；对应 Run 被取消；其他 workspace 的 Run 继续。

### 9.2 权限与写入

- [ ] `billing_past_due` / `locked` / `deleting`：可读不可写；`deleted`：不可读。
- [ ] team 项目：非 creator 写入 403；owner/admin 也不能写别人的项目。
- [ ] personal 项目：同 workspace 其他成员不可见（即使 owner 查询）。
- [ ] 评论：team 可见且未冻结时，普通成员可写。
- [ ] 复制：frozen/deleted 团队资源复制到 personal 返回 403。

### 9.3 资源中心

- [ ] push 幂等；版本号单调；manifest digest 为 `sha256:<64hex>`。
- [ ] pull 回执过期（>2s）被拒；绑定不匹配被拒。
- [ ] pull 过程中断：正式目录不被污染（staging + 原子 rename）。
- [ ] 排除清单生效：`.env`、`.ssh`、`.aws`、`node_modules` 等不进入镜像。
- [ ] 资源 id 在 (workspace, member, project) 维度唯一；不同成员共享同一项目不串版本。

### 9.4 目录与同步

- [ ] `team-projects` catalog 的 `access.canView/canComment/canEdit/frozen` 与权限位一致。
- [ ] `team-projects-changed` SSE 触发对账；断线后轮询能收敛。
- [ ] 取消共享后，member 本地镜像不可再读。
- [ ] 未物化占位项目：publish watcher 不挂载、scheduler 不发布。
- [ ] 成员移除后 owner 读回能关闭漏事件缺口。

### 9.5 兼容与迁移

- [ ] `~/.amr/config.json` 兼容读取（apiUrl/controlKey/controlKeyId）。
- [ ] `vela` CLI 退出码、stderr、超时行为与现有 adapter 预期一致。
- [ ] workspace id / resource id 迁移前后，本地物化目录与 receipt 仍能命中（或提供重写工具）。
- [ ] OpenDesign 升级后，新增字段/错误码不会让旧替换服务误判。

---

## 10. 附：最小兼容契约速查

### HTTP

| 端点 | 方法 | 关键头 | 成功响应 | 失败语义 |
|---|---|---|---|---|
| `/api/v1/workspaces` | GET | `Authorization: Bearer <controlKey>` | `{ items: [...] }` | 401/403 未授权；5xx/网络可重试；畸形行 502 |
| `/api/v1/workspaces/current` | GET | 同上 + `x-vela-workspace-id` | workspace 上下文（客户端只采纳 `memberCount`，不替换目录权限） | 同上 |
| `/api/v1/collab/events` | GET (SSE) | 同上 + `x-vela-workspace-id` | event stream | 断线重连；健康状态参与缓存判定 |

### CLI

```
vela login --completion-receipt=stdin-v1
vela resource push   <kind> <id> <dir> --ref published --json [--exclude ...] [--exclude-prefix ...]
vela resource head   <id> --ref published --json
vela resource pull   <kind> <id> <dir> --ref published --json
vela resource pull-batch ...
vela resource remove <id> --json
vela resource shared --json
vela team-projects ...
```

### 会话文件

`~/.amr/config.json`（客户端读取的关键字段）：

```
apiUrl
controlKey
controlKeyId
user.id
profile
```

环境覆盖：`VELA_CONTROL_KEY`、`VELA_API_URL`、`VELA_BIN`、`VELA_RUNTIME_KEY`、`VELA_LINK_URL`。

### 客户端 transport 开关

```
OD_WORKSPACE_CONTEXT_SOURCE=vela
OD_TEAM_PROJECTS_TRANSPORT=vela-cli
OD_COLLAB_TRANSPORT=vela-cli
OD_RESOURCE_TRANSPORT=vela-cli
OD_VELA_WEB_URL=<origin>
```

打包版还要求 AMR profile ∈ `{feature-test, test, prod}`（`apps/packaged/src/workspace-team.ts`）。

---

## 11. 关键文件索引（替换相关）

| 文件 | 用途 |
|---|---|
| `apps/daemon/src/collab/vela-workspace-context.ts` | 目录/当前 workspace/SSE 的 HTTP 契约与失败语义 |
| `apps/daemon/src/integrations/vela.ts` | 会话读取、登录回执、control key 兼容 |
| `apps/daemon/src/integrations/vela-command.ts` | `VELA_BIN` 解析与子进程启动 |
| `apps/daemon/src/integrations/vela-team-projects.ts` | 资源 id 作用域、catalog 记录 |
| `apps/daemon/src/collab/vela-cli-resource-adapter.ts` | push/head/pull/remove、排除清单、超时 |
| `apps/daemon/src/collab/team-resource-share.ts` | 团队资源共享 id、权限门禁、live 列表 |
| `apps/daemon/src/collab/authorized-team-project-pull.ts` | 回执校验、原子落盘 |
| `apps/daemon/src/collab/team-resource-materialization.ts` | `.team-workspaces` 布局与标记 |
| `apps/daemon/src/collab/shared-project-placeholder.ts` | 占位符防覆盖 |
| `apps/daemon/src/db.ts` | 三张租户表与回执表 |
| `apps/packaged/src/workspace-team.ts` | 打包 profile 与 transport env 门禁 |

---

## 12. 最终判断

| 问题 | 回答 |
|---|---|
| 用开源多租户框架替换 Vela，可行吗？ | **部分可行**：框架只能替换身份/组织/角色；资源中心、目录、回执、生命周期要自研。 |
| 自研替换 Vela，可行吗？ | **可行**，但应分平面替换，而不是一次克隆整个云后端。 |
| 最小可行范围是什么？ | 目录（`/api/v1/workspaces`）+ 资源 hub（`resource push/head/pull/remove`）+ catalog（`team-projects`）。 |
| 最不该替换的是什么？ | 模型/媒体网关、计费、公网发布——独立产品，与多租户正交。 |
| 最大风险是什么？ | 语义与 id 契约，而不是代码量。 |

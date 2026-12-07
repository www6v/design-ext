# OpenDesign 多租户实现分析

> 分析对象：`/home/wangwei/wei/workspacePy/design/open-design-main`（源码级阅读，未做运行时验证）
> 关注问题：OpenDesign 的“多租户”是怎么做的、边界在哪里、代价是什么
> 结论日期：2026-12-07

---

## 0. 一句话结论

**OpenDesign 本地 daemon 本身不是传统意义上的多租户服务端；它是一个“租户感知的单身份客户端”。**

多租户的真正载体是云端 Vela 的 **Workspace**：身份、成员关系、角色、生命周期、计费、共享目录都在 Vela（B lane）；OpenDesign daemon 只保存“每个 Workspace 在本机的一份投影”，并且**每一个请求都必须显式携带 Workspace 坐标（workspace id + member id），由 daemon 拿这份声明去成员目录做一次新鲜校验**。本地无网读路径可以用本地绑定先渲染，但一旦跨到云端边界（发布、共享、同步、计费），就必须重新验证。

一句话拆成三条设计原则：

1. **Workspace = 租户**，`workspaceId` 是租户 id，`workspaceMemberId` 是租户内主体 id，`role` 是该主体在租户内的授权角色。
2. **云端是权威，本地是带租户标签的投影**：`workspace_projects` / `workspace_resources` 给本地资源打上租户标签；团队共享内容以内容寻址的资源中心（resource hub）为准。
3. **声明不等于授权**：`x-od-workspace-*` 请求头只是 claim，不是 authority；每次写操作与云端边界读操作都要拿它去成员目录复核，失败就 fail-closed，绝不静默回退到 personal。

---

## 1. 先厘清：这里的“多租户”不是 SaaS 多租户

| 维度 | 传统 SaaS 多租户 | OpenDesign 的做法 |
|---|---|---|
| 进程模型 | 一个服务端进程服务很多租户 | 每台机器一个本地 daemon，daemon 只持有一个 Vela 登录身份 |
| 租户隔离点 | 数据库行级/库级隔离，服务端鉴权 | 云端 Vela 做租户与成员权威；本地按 workspace 给数据打标签并逐请求校验 |
| 身份来源 | 服务端 session | 复用本机 Vela CLI 登录会话（`~/.amr/config.json`） |
| 多客户端 | 服务端天然多用户 | 一个 daemon 可同时服务多个浏览器 tab / 多个 Workspace，但**没有 daemon 全局“当前租户”作为数据面权威** |
| 自托管 | 通常支持多用户 | Docker/K8s 部署只有一个共享 `OD_API_TOKEN`，**不是多用户系统** |

因此更准确的说法是：

> **OpenDesign 把多租户“外包”给了 Vela，自己在本地做“租户坐标的携带、验证与投影”。**

这也解释了代码里反复出现的两条硬约束：

- 未登录也必须能用本地 Coding Agent 和 BYOK（不能因为 AMR 不可用就阻断本地能力）；
- 显式指定的 Workspace 失败时必须报错，**不能静默回退 Personal**（rollout 文档把它列为验收红线）。

---

## 2. 分层：B lane / C lane / D lane

代码和文档把系统拆成三条 lane：

```
┌──────────────────────────── 云端（权威） ────────────────────────────┐
│ B lane：Vela 身份 / 成员目录 / Workspace 生命周期 / 角色 / 计费        │
│ D lane：team-project catalog、resource hub(S3)、评论中继               │
└───────────────▲──────────────────────────────▲───────────────────────┘
                │ 同一 Vela 登录会话             │ vela CLI（登录态复用）
┌───────────────┴──────────────────────────────┴───────────────────────┐
│ C lane：OpenDesign 本地 daemon（单身份、多 Workspace 投影）            │
│  - WorkspaceContextProvider：目录读取 + 15s 显示缓存 + 失败退避         │
│  - 每请求 x-od-workspace-* 声明 → 目录复核 → 本地访问门禁               │
│  - workspace_projects / workspace_resources：租户标签                  │
│  - .team-workspaces/<sha256(workspaceId)>/：团队资源物化目录            │
└───────────────────────────────────────────────────────────────────────┘
```

关键点：**daemon 不保存 Vela 后端凭据**。团队文件传输、项目目录、评论同步都通过 `vela` CLI 子进程完成，CLI 复用同一个登录会话。OpenDesign 负责权限门禁与调度，不负责字节传输和云凭据。

---

## 3. 租户模型

### 3.1 Workspace 是租户

`packages/contracts/src/api/collab.ts:317`：

```ts
export type WorkspaceType = 'personal' | 'team';
```

两种类型都是租户，只是能力范围不同：

- **personal workspace**：默认单人，但**不是“只能一个人”**——它可以邀请成员，并向被邀请成员共享项目（`workspaceContextHasWorkspaceIdentity` 的注释明确说明这一点）。
- **team workspace**：完整团队面，包括 team-only 资源（插件 / 技能 / 设计系统）与团队治理。

`teamId` 这个字段名是历史遗留：在资源中心里它表示“workspace 作用域的资源 id”。对 team 而言 `teamId === workspaceId` 或同义；对 personal 而言，principal 的 `teamId` 直接取 `workspaceId`。见 `apps/daemon/src/collab/resource-principal.ts:19-34`：

```ts
teamId: context.workspaceType === 'team'
  ? context.teamId?.trim() || context.workspaceId
  : context.workspaceId,
```

也就是说：**资源中心按 workspace id 分区，personal 也是一个“一人分区”**。

### 3.2 身份链

```
Vela 登录（~/.amr/config.json 的 control key）
  → B 的账号级 Workspace 成员目录 /api/v1/workspaces
  → 目录项：{ workspaceId, workspaceMemberId, workspaceType, role,
              memberStatus, lifecycleState, ... }
  → WorkspaceCollabContext（C lane 的唯一上下文形状）
```

`apps/daemon/src/collab/vela-workspace-context.ts:25-33` 明确写了这个约束：

- 复用 AMR / vela CLI 的同一个登录会话；
- 本地持久化的 selection 决定“本客户端当前看哪个目录项”；
- **B 的账号级 “current workspace” 不在这个路径里**；
- 任何失败（无会话、登出、B 不可达）都退化为 `null` → collab 保持单机模式，不抛异常。

### 3.3 WorkspaceCollabContext

`packages/contracts/src/api/collab.ts:399` 起：

| 字段 | 含义 |
|---|---|
| `workspaceId` | 租户 id |
| `workspaceType` | `personal` / `team` |
| `workspaceMemberId` | 当前主体在租户内的成员 id（不是账号 id） |
| `role` | `owner` / `admin` / `member` |
| `memberStatus` | `active` / `removed` |
| `lifecycleState` | `active` / `billing_past_due` / `locked` / `deleting` / `deleted` |
| `billingState` | 计费状态（仅计费 UI 使用） |
| `providerMode` | `platform_credits` / `personal_byok`，**与是否启用团队协作正交** |
| `seatSummary` | 席位统计 |
| `permissions` | 权限位 |
| `teamId` | team 的团队 id；personal 为空 |
| `workspaceName` / `teamName` | 展示名，两者语义不同 |
| `workspaceSettingsUrl` | 云端管理控制台深链（本地只外链，不内嵌管理页） |

注意 `providerMode` 的正交性：**`personal_byok` 的 Workspace 依然有完整团队功能**。判断能否协作只能看 `lifecycleState` / `role`，不能看“是不是平台代付”。

### 3.4 权限位由 B 派生，C 只消费

`packages/contracts/src/api/collab.ts:504-520`：

```ts
export function isWorkspaceLifecycleReadable(state) { return state !== 'deleted'; }
export function isWorkspaceLifecycleWritable(state) { return state === 'active'; }

export function buildWorkspacePermissions({ role, lifecycleState, memberStatus }) {
  const readable = memberStatus === 'active' && isWorkspaceLifecycleReadable(lifecycleState);
  const writable = memberStatus === 'active' && isWorkspaceLifecycleWritable(lifecycleState);
  const isOwner = role === 'owner';
  const isAdmin = role === 'admin';
  return {
    canManageMembers: writable && (isOwner || isAdmin),
    canManageBilling: readable && isOwner,
    canInviteMembers: writable,
    canManageAutoRecharge: writable && isOwner,
    canShareProjects: writable,
    canWriteSyncedFiles: writable,
    canViewWorkspaceSettings: readable,
    canManageSharedResources: writable && (isOwner || isAdmin),
  };
}
```

契约注释明确要求：**C 侧只消费这些位，不要从 role/lifecycle 重新推导**，否则两条 lane 会漂移。`canWriteSyncedFiles` 是协作的只读闸门；`canShareProjects` / `canManageSharedResources` 管共享入口。

### 3.5 生命周期对写入的影响

| lifecycleState | 可读 | 可写 | 效果 |
|---|---|---|---|
| `active` | 是 | 是 | 正常 |
| `billing_past_due` | 是 | 否 | 可看，不能改；`canWriteSyncedFiles=false` |
| `locked` | 是 | 否 | 资源门禁额外把资源视为 frozen |
| `deleting` | 是 | 否 | 同上 |
| `deleted` | 否 | 否 | 资源不可见/不可读，读列表过滤 |

`workspaceResourceAccess` 里还有一层资源自身的 `resourceState`：`active | frozen | deleted`。**workspace 生命周期与资源状态是两个维度，任一为冻结态都导致不可写**。

---

## 4. 身份如何被取得、选择与验证（核心）

这是 OpenDesign 多租户实现里最值得看的部分。

### 4.1 Provider seam

`apps/daemon/src/collab/workspace-context.ts` 定义了唯一接缝：

```ts
export interface WorkspaceContextProvider {
  current(req): Promise<WorkspaceCollabContext | null>;
  resolveExact?(req & { workspaceId: string }): Promise<WorkspaceCollabContext | null>;
  set?(context): void;              // 仅 dev/demo
  lastKnown?(): WorkspaceCollabContext | null;
  lastKnownSnapshot?(): { context; generation: number };
}
```

其中两段注释是设计要点：

- `resolveExact` 是给客户端路由用的：**必须显式指定 Workspace，不能从 daemon 全局状态推断**，因为一个 daemon 会同时服务多个浏览器 tab。
- `lastKnown()` 只用于“观察”，**不是授权依据**——它不分 Workspace、也不保证新鲜。

`withLastKnownWorkspaceContext` 还处理了一个细节：Vela 把“网络超时”和“真的登出”都映射成 `null`，所以 generation 只在**非空身份发生变化**时递增，避免 A → 瞬时 null → A 被误判成切换租户。

### 4.2 真实 Provider：Vela 成员目录

`apps/daemon/src/collab/vela-workspace-context.ts`：

- 默认超时 8s；
- 成功目录缓存 **15s**（显示用途；开放共享项目的 5s 轮询不会把 lease 刚用完就过期）；
- 失败退避 **15s 起，指数增长到 120s 上限 + 抖动**（进程内 circuit）；
- 成功读取或权威失效会立即重置 circuit；
- 目录项经过严格枚举校验后映射为 `WorkspaceCollabContext`；
- `memberCount` 缺失时保留 `undefined`，不伪造。

另有一个 **5 分钟 TTL 的 exact authority cache**（`workspace-exact-authority-cache.ts`），但它只在“该 Workspace 的严格实时流健康”时才能复用某一行，并且完整目录读会淘汰不再出现的行。它不是“随便缓存 5 分钟”，而是“实时流健康 + 完整快照”条件下的有界复用。

### 4.3 本地 selection：每个客户端自己记

`apps/daemon/src/collab/active-workspace-selection.ts`：

- 持久化在数据目录的 `workspace-selection.json`；
- 只是“下次启动的默认值”，不是数据面权威；
- `resolveAuthorizedActiveTeamWorkspaceSnapshot` 要求同时满足：`workspaceType === 'team'`、`memberStatus === 'active'`、`lifecycleState === 'active'`、`teamId` 非空、`workspaceMemberId` 非空；否则返回 `null`。

`PUT /api/workspace/active`（`apps/daemon/src/routes/collab-context.ts:614`）的行为很关键：

1. 先读成员目录；
2. 目录里必须存在 `workspaceId + workspaceMemberId` 且 `memberStatus=active`、`lifecycleState!=deleted` 的项；
3. 再 `resolveExact` 确认身份；
4. 最后才写本地 `workspace-selection.json`。

注释明确说：**不再 PUT Vela 的账号级 active workspace**。原因是那一行按 app user 存，一个账号只能指向一个 workspace，会把其他客户端的作用域一起拽走。改成“Workspace 随请求走”之后，一个账号的 N 个 tab / N 台客户端才能各自独立。

### 4.4 请求头合约：声明租户坐标

`workspaceResourceContextFromRequest`（`apps/daemon/src/collab/workspace-resource-mutation.ts:419`）读取：

| Header | 作用 | 备注 |
|---|---|---|
| `x-od-workspace-id` | 租户 id | 与 member id 必须同时出现 |
| `x-od-workspace-member-id` | 租户内主体 | 缺一即 `missing` |
| `x-od-workspace-type` | `personal`/`team` 声明 | 仅作展示/断言，不是权威 |
| `x-od-workspace-role` | 角色声明 | 非法值降级为 `member` |
| `x-od-workspace-lifecycle-state` | 生命周期声明 | 未知值降级为 `active` |
| `x-od-workspace-member-status` | 成员状态声明 | 只有 `removed` 被识别 |
| `x-od-workspace-can-write-synced-files` | 写权限声明 | 旧字段 `x-od-workspace-write-enabled` 兼容 |
| `x-od-workspace-can-share-projects` | 共享权限声明 | 缺省跟随写权限 |

解析结果只有三种：`null`（两个头都没有）、`'missing'`（只有一个）、或完整 context。**这三种情况在授权路径上含义完全不同**，不能混为一谈。

EventSource / iframe / 直接资源导航无法设置 header，因此有 `requestWithWorkspaceNavigationScope` 把导航 query 提升成 header 形状；同时出现 header 与 query 且不一致时返回 `WORKSPACE_CONTEXT_CONFLICT`。

### 4.5 逐请求验证：声明 → 目录 → 绑定的三方对齐

`apps/daemon/src/collab/project-request-authority.ts:30` 的 `createVerifiedProjectRequestAuthority` 是项目请求的核心：

```
1. 取本地 project 的 workspace binding
   ├─ 没有 binding → 走 legacy 本地授权（真正的未绑定老项目）
   └─ 有 binding → 继续
2. 解析请求头 claim
   ├─ null（无头）→ 只有“新鲜正向账号目录证明这是 personal”才允许本地路径
   ├─ 'missing'   → 400 WORKSPACE_CONTEXT_REQUIRED
   └─ 完整 claim → 继续
3. 拿 claim 去 verifyWorkspaceRequestAuthority（新鲜目录校验）
   ├─ 失败 → 401/403/503 原样返回（不可重试/可重试）
   └─ 成功 → 继续
4. 三方对齐：
   verified.workspaceId     === binding.workspaceId
   verified.workspaceMemberId === claim.workspaceMemberId
   verified.memberStatus    === 'active'
   任一不符 → 403 WORKSPACE_PROJECT_PERMISSION_DENIED
5. legacy 私有项目额外规则：
   personal + 无 creator + 非 owner → 403
6. 通过后才调用本地授权（本地 binding 再判一次）
```

这里最重要的是第 2 步的注释：

> **Headerless Personal project retains its local path only with a fresh positive account-directory witness; Team and outages fail closed.**

也就是：**“没有头”不等于“信任所有人”**。只有能证明“这个 workspace 确实是当前账号的 personal workspace”时，才允许无头访问；team 或无网一律关闭。

验证失败码（`request-workspace-context.ts`）：

| code | HTTP | 含义 |
|---|---|---|
| `WORKSPACE_CONTEXT_REQUIRED` | 400 | 需要显式 workspace 身份 |
| `WORKSPACE_CONTEXT_INCOMPLETE` | 400 | 只给了 id 或 member 之一 |
| `AMR_AUTH_REQUIRED` | 401 | Vela 登录失效 |
| `WORKSPACE_AUTHORITY_UNAVAILABLE` | 503 | 目录暂不可达，可重试 |
| `WORKSPACE_ACCESS_DENIED` | 403 | 成员目录拒绝 |
| `WORKSPACE_PROJECT_PERMISSION_DENIED` | 403 | 三方对齐失败或本地策略拒绝 |
| `WORKSPACE_CONTEXT_CONFLICT` | 400 | header 与导航 query 不一致 |

### 4.6 Workspace 作用域优先级

`apps/daemon/src/collab/workspace-scope.ts:41`：

```
explicit（本次调用显式指定）
  > project（项目自己的绑定）
  > local-selection（本客户端本地选择）
  > environment（部署环境变量）
  > unresolved
```

这个顺序表达了两条业务规则：

- 项目一旦绑定 workspace，**项目绑定优先于本地切换**——在另一台设备切 workspace 不会把已共享项目的协作目标改掉；
- 显式指定优先于一切，因为客户端路由必须能精确表达“我现在操作的是哪个租户”。

### 4.7 本地快路径 vs 云端边界：不是所有读都联网

这是性能与正确性的分界：

- **本地无网读**：`resolveLocalProjectWorkspaceScope`（`project-workspace-scope.ts`）**故意不查成员目录**。它用持久化 binding 给出 workspace id，用请求类型/已学到的类型给出 personal/team 提示，并**把 `role` 钉死为 `'member'`**。
- **云端边界操作**（发布、共享、同步、计费、拉取团队项目、成员目录相关）：必须新鲜验证。

`role: 'member'` 不是“还没接上真实角色”的占位，而是承重设计：

```ts
privileged = role === 'owner' || role === 'admin'
canMutate  = !frozen && canWriteSyncedFiles && memberStatus === 'active'
             && (privileged || selfCreated)
```

role 停在 `'member'` ⇒ `privileged = false` ⇒ `canMutate` 退化为 `selfCreated`。**“创建者可写 / 非创建者只读”就是靠这个实现的。** 代码里有大段中文警告：不要“修好”这个硬编码，也不要把这条路径改成等待 `/api/workspace/context` 或任何网络请求；首屏只读态不允许等半天错误身份模型再纠正。

需要真实角色的场合（例如付款入口该不该给）必须另取权威身份——`workspaceBillingAuthorityContext` 只采纳“同一 workspace + 同一 member”的权威目录里的 `role` 和 `memberCount`，并且权限位仍用**项目 scope 自己的** lifecycle/memberStatus 重新派生，避免冻结项目因为目录角色而被解锁。

### 4.8 写操作：验证是强制的

`enforceVerifiedWorkspaceResourceMutation`（`workspace-resource-mutation.ts:708`）：

- 没有持久化 binding → 视为真正的 legacy/本地资源，保留路径；
- 有 binding 但没有 verifier → 400 `WORKSPACE_CONTEXT_REQUIRED`；
- 有 binding → 必须 `verifyWorkspaceRequestAuthority` 成功，再用**验证后的 context**（不是请求头）查 row、算权限；
- 权限不足 → 403 `WORKSPACE_<TYPE>_PERMISSION_DENIED`；workspace 锁定 → `WORKSPACE_LOCKED`。

旧同步门禁 `enforceWorkspaceResourceMutation` 已标注为 deprecated，仅保留给旧测试；新代码必须走 verified 版本。

### 4.9 Tool token / Agent Run 的租户绑定

Agent 工具调用（tool token）与浏览器身份不是一回事：token 命名的是一个 Run，而项目 binding 命名的是 creator。`projectToolActorMember` 的逻辑是：

- 只在 token 所属的**精确 Workspace** 里找一个 `active` 成员；
- AMR Run 还带 pinned launch member，`requirePinnedMember` 时缺失就拒绝；
- `authorizeProjectToolRequest` 再校验 pinned actor 与持久化 creator/workspace 的关系。

这防止“某个 Run 的 token 被拿到另一个租户/另一个成员的项目上使用”。

### 4.10 一个 daemon 服务多个 tab：没有全局“当前租户”

这是整个设计反复强调的点：

- `WorkspaceContextProvider.current` 存在，但客户端路由**必须用 `resolveExact`**；
- `lastKnown()` 明确不是 authority；
- `/api/workspace/active` 只写本地 selection，不写云端；
- 每个请求带 header / 导航 query；
- 后台任务（评论中继、发布 watcher、拉取）各自携带持久化的 exact scope，不读 ambient active workspace。

`collab-cloud-service.ts` 的注释甚至直接写：

> Project operations never read ambient active-workspace state: ambient active-workspace state is not data-plane authority.

---

## 5. 本地数据模型：租户标签怎么落库

### 5.1 `workspace_projects`：一个项目只属于一个 workspace

`apps/daemon/src/db.ts:120`：

```sql
CREATE TABLE workspace_projects (
  project_id TEXT PRIMARY KEY,
  workspace_id TEXT NOT NULL,
  visibility TEXT NOT NULL CHECK (visibility IN ('personal','team')),
  resource_state TEXT NOT NULL CHECK (resource_state IN ('active','frozen','deleted')),
  created_by_workspace_member_id TEXT,
  updated_by_workspace_member_id TEXT,
  transferred_from_workspace_member_id TEXT,
  resource_hub_resource_id TEXT,
  cloud_tombstoned_at INTEGER,
  sync_state TEXT,
  metadata_refresh_pending INTEGER NOT NULL DEFAULT 0,
  version INTEGER NOT NULL DEFAULT 1,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  FOREIGN KEY(project_id) REFERENCES projects(id) ON DELETE CASCADE
);
```

**`project_id` 是主键**，这是不变量：一个项目只能属于一个 workspace。`workspace-project-home.ts` 的模块注释记录了产品裁决（2026-07-21）：

> 「草稿和分享的方案都是和 workspace 绑定的」——项目在哪个 workspace 创建就住在哪里；分享只是翻转该 workspace 内的 `visibility`，**不会把项目投影到第二个 workspace**。

历史数据违反过这个不变量：dogfood 库 31 个项目里 23 个在 2–4 个 workspace 有行。原因是 `seedPersonalWorkspaceProjects` 在每次 personal 读时给**每个本地项目**补一行。迁移时用 `collapseWorkspaceProjectHomes` 收敛：

- 证据等级：team 共享行（2）> 有 creator/pull 记录的行（1）> 无主 personal 回填行（0）；
- 平局依次看：是否团队 workspace、该 workspace 的真实活动量、最早创建时间、workspace id；
- 唯一允许“一行都不留”的情况：所有候选都是团队 workspace 里的无主猜测行——保留哪一行都渲染不出来，不如留空，下次 personal 读再认领；
- **不会丢项目**：只删 `workspace_projects` 行，从不碰 `projects`。

### 5.2 未绑定项目与列表语义

`GET /api/projects`（`routes/project/index.ts:3361`）是**无作用域目录**，它完全不读 `x-od-workspace-*`：

- 只返回 `listUnboundProjects(db)`——从未被任何 workspace 认领的项目；
- 已被认领的项目即使请求方无身份也**不能泄露**；
- 已绑定项目走 `GET /api/workspaces/:workspaceId/projects`，该路由有自己的 ctx 门槛。

注释原话：

> "no scope" must not mean "trust everything"

在 workspace 列表里（`routes/project/index.ts:3009` 附近），还有两层过滤：

- `workspaceProjectRowBelongsToCurrentWorkspace`：`deleted` 行不显示；team 视图里隐藏“personal 且无 creator”的 legacy 行（它们实际属于用户的 personal workspace，只是老版本错误投影进来的）；
- 列表过滤对 `visibility=personal` 的项目强制 `createdByCurrentMember`，且**在 view/owner 过滤之前执行**，防止 `recent` / `all` / `owner=others` 变成隐私绕过。

`bindUnboundProjectsToPersonalWorkspace` 只认领“完全没有 binding”的孤儿项目，目标是用户的 **personal workspace**；team workspace 被刻意排除，避免把用户升级前的私有草稿暴露给团队。

### 5.3 `workspace_resources`：通用资源绑定

`apps/daemon/src/db.ts:174`：

```sql
CREATE TABLE workspace_resources (
  resource_type TEXT NOT NULL,
  resource_id TEXT NOT NULL,
  workspace_id TEXT NOT NULL,
  visibility TEXT NOT NULL CHECK (visibility IN ('personal','team')),
  resource_state TEXT,
  created_by_workspace_member_id TEXT,
  ...
  PRIMARY KEY (resource_type, resource_id)
);
```

这是插件 / 技能 / 设计系统等**没有自己专用表**的资源类型的通用绑定表。`resource_id` 没有外键，因为指向哪张表取决于 `resource_type`；删除底层资源时必须显式删绑定行，否则会留下孤儿。

### 5.4 `team_project_materializations`：拉取回执

`apps/daemon/src/db.ts:141`：

```sql
CREATE TABLE team_project_materializations (
  workspace_id TEXT NOT NULL,
  resource_team_id TEXT NOT NULL,
  viewer_member_id TEXT NOT NULL,
  owner_member_id TEXT NOT NULL,
  project_id TEXT NOT NULL,
  resource_id TEXT NOT NULL,
  ref TEXT NOT NULL CHECK (ref = 'published'),
  version INTEGER NOT NULL,
  version_id TEXT NOT NULL,
  manifest_digest TEXT NOT NULL,
  lifecycle_state TEXT NOT NULL CHECK (lifecycle_state = 'active'),
  authorized_at TEXT NOT NULL,
  expires_at TEXT NOT NULL,
  updated_at INTEGER NOT NULL,
  PRIMARY KEY (workspace_id, project_id)
);
```

主键 `(workspace_id, project_id)`：**同一个 project id 在不同租户下可以各有一份物化回执**，这正是多租户投影的落点。

---

## 6. 可见性与权限：租户内的第二层边界

Workspace 解决“跨租户隔离”，`visibility` + `created_by` 解决“租户内可见性”。

### 6.1 `visibility` 不是成员关系

- `visibility='team'`：对**该 workspace 的所有 active 成员**可见（这是“共享给团队”的动作）；
- `visibility='personal'`：只对 **creator** 可见，即使同一个 workspace 有多个成员。

`workspaceProjectRowBelongsToCurrentWorkspace` 和列表过滤共同保证 personal 项目不会被同 workspace 的其他成员看到。`workspace_projects` 注释也说明：personal 与 team workspace 都可以承载共享项目；持久化的 workspace id 在本地 selection 变化时保持不变。

### 6.2 核心访问计算

`workspaceResourceAccess`（`workspace-resource-mutation.ts:457`）：

```ts
frozen     = resourceState ∈ {frozen, deleted} || lifecycle ∈ {locked, deleted}
selfCreated = createdByWorkspaceMemberId === ctx.workspaceMemberId
privileged  = role ∈ {owner, admin}
canMutate   = !frozen && canWriteSyncedFiles && memberStatus === 'active'
              && (privileged || selfCreated)
unattributed = createdByWorkspaceMemberId == null
canShareLocal = !frozen && canWriteSyncedFiles && memberStatus === 'active'
                && (privileged || selfCreated || unattributed)
```

`canShareLocal` 额外允许“无主本地项目”（lazy projection 不会给读的人写 owner，但项目确实只在这台机器磁盘上；分享动作会把分享者记为 owner）。

### 6.3 写权限按资源类型收紧

`workspaceResourceMutationAllowed`（同文件 519）：

| 资源类型 / 场景 | 规则 |
|---|---|
| 普通资源 | `canMutate` |
| plugin / skill / design_system 的 personal 行 | `canMutate && selfCreated`（同 workspace 的 owner/admin 不能改别人的 personal 资源） |
| team 可见的 project | `canMutate && selfCreated`（**单写者**：治理角色不继承作者身份） |
| comment | 更宽：`canMutate || (!frozen && active && visibility === 'team')` |

单写者的产品含义很重要：

> Owner/Admin 可以管理团队，但**不因此获得他人共享项目的编辑权**。共享项目的内容写入只能来自共享行上记录的成员。评论是唯一被刻意放宽的能力（成员面对共享项目的只读提示本来就承诺“可查看和评论”）。

### 6.4 评论为什么单独放宽

注释记录了一次真实问题（2026-07-28 dogfood）：把评论也套 `canMutate`，导致普通成员在别人共享的项目上评论被 workspace 层 403，错误信息是“评论保存失败，请重试”，甚至在 `routes/project/comments.ts` 的按评论作者规则之前就失败了。因此评论与 `canWriteSyncedFiles` 解耦：共享行为（`visibility='team'`）明确赋予所有 active 成员评论资格，但冻结资源与未共享 personal 绑定仍然关闭。

### 6.5 复制红线（AC-9）

`packages/contracts/src/api/team-resources.ts`：

- `TeamResourceState = active | frozen | deleted`；
- `evaluateTeamResourceCopy` / `assertTeamResourceCopyAllowed`：**frozen / deleted 的团队资源不允许复制到 personal**；
- 路由 `POST /api/workspace/resources/:kind/:id/copy-check` 直接把这个守卫暴露给复制入口；
- 真实 hub 支持的 provider 不提供 `set`，dev/demo 的 `set` 在 production 会 404，避免伪造状态。

注意：`active` 的团队资源是**允许复制**的——这被当作“fork 到个人”的正常能力，而不是越权。

---

## 7. 跨租户共享：Team plane 怎么运

### 7.1 传输层：vela CLI + content-addressed resource hub

`vela-cli-resource-adapter.ts` 用子进程执行：

```
vela resource push <kind> <resourceId> <dir> --ref published --json
vela resource head <resourceId> --ref published --json
vela resource pull <kind> <resourceId> <dir> --ref published --json
vela resource pull-batch ...
vela resource remove <resourceId> --json
```

设计动机（文件头注释）：

- 复用登录会话；
- **后端凭据不进入 OpenDesign daemon**；
- 超时按命令区分：push 慢（完整镜像）、head/remove 是元数据往返、pull-batch 批量；
- 不同子命令有独立 wall-clock 预算，避免慢上行拖死整个 daemon。

### 7.2 资源 id 按 (workspace, member, project) 作用域

`projectResourceIdFor`（`integrations/vela-team-projects.ts:57`）：

```ts
const scoped = Buffer.from(
  JSON.stringify([principal.teamId, principal.memberId, projectId]),
).toString('base64url');
return `project-${scoped}`;
```

这不是“一个项目一个全局 id”，而是**每个 (workspace, member, project) 三元组一个资源 id**。这样同一项目被不同成员/不同 workspace 共享时不会串资源；principal 缺省时才退回 `project-<projectId>` 的旧形式。

### 7.3 成员镜像的排除清单

push 的成员镜像会跳过两类条目（`vela-cli-resource-adapter.ts:57-95`）：

- **机密/工具状态**：`.git`、`node_modules`、`.npmrc`、`.yarnrc*`、`.aws`、`.ssh`、`.azure`、`.docker`、`.gnupg`、`.kube`、`.pulumi`、`.terraform`、`.git-credentials`、`.netrc`、`.pypirc`、`terraform.tfstate*`、`.file-versions`、`.live-artifacts`、`.od-skills`、`.od-frames`；
- **前缀类**：`.env`（裸名，文件/目录都匹配）、`deriveddata-/`（目录专用）。

匹配语义分两族：机密条目“无论文件、目录还是符号链接都跳过”；目录专用条目用尾斜杠，避免误伤普通文件。这套规则在旧版 Vela CLI 上会安全降级（不认识的 flag 直接不传）。

### 7.4 团队项目目录：Vela 是唯一权威

`collab/team-projects.ts` 只有一句话原则：

> The Vela CLI is the only production transport: it reuses the login session and keeps backend credentials out of the OpenDesign daemon.

`vela-cli-team-projects.ts` 的 catalog 记录包含 `access: { canView, canComment, canEdit, frozen }`，以及 `publishedVersionId`、`syncState` 等。

本地 `workspace_projects` 与远端 catalog 的偏差由 `workspace-projects-reconciler.ts` 在两个既有触发点上修复：

- `team-projects-changed` 的 hub SSE 推送；
- workspace invalidation poller 的 ~15s diff。

它不新增轮询循环，而是让既有触发点顺带做一次“读-改-写”对账。典型场景：owner 取消共享后，member 本地残留的 team 镜像必须不可再直接读。

另外还有两个点修复，职责不同、都保留：

- `reconcileUnboundProjectBeforeMove`：`/move` 到 personal 时的同步正确性闸门，不能等 15s；
- `reconcileLocalRowWithRemoteTeamAccess`：每次 `GET /api/workspaces/:id/projects` 时用更丰富的 `VelaTeamProjectRecord` 做逐请求补全。

### 7.5 拉取：短期回执 + 原子落盘

`authorized-team-project-pull.ts` 定义回执：

```ts
interface AuthorizedTeamProjectPullReceipt {
  schemaVersion: 1;
  workspaceId; resourceTeamId; viewerMemberId; ownerMemberId;
  projectId; resourceId; ref: 'published';
  version; versionId; manifestDigest;
  lifecycleState: 'active';
  authorizedAt; expiresAt;
}
```

约束：

- `expiresAt - authorizedAt <= 2000ms`（回执最多 2 秒有效）；
- `versionId` 非空，`manifestDigest` 必须是 `sha256:<64 hex>`；
- 回执绑定必须与本次 pull 完全匹配（project/scope/version/workspace/resource）；
- 过期回执抛 `AUTHORIZED_TEAM_PROJECT_PULL_RECEIPT_EXPIRED`；
- stage 目录必须为空、必须是真实目录，rename 前台身份（dev/ino）校验；
- 先 staging，再原子 rename；失败不会污染正式目录。

这解决的是“授权与内容可能不一致”的 TOCTOU：先拿到“这个版本被允许”的短期回执，再在 2 秒内完成拉取与落盘。

### 7.6 团队资源的本地物化

`team-resource-materialization.ts`：

```
<kindRoot>/.team-workspaces/<sha256(workspaceId)>/<resource storage name>/
  .od-team-resource.json   ← 物化标记（kind/workspaceId/resourceId/hubResourceId/sourceKey）
```

- workspace id 用 sha256 做目录段，避免路径注入与大小写/特殊字符问题；
- resource 目录名取可读名 + 短摘要，非法字符替换、长度截断；
- `sourceKey = team:<kind>:<workspaceId>:<resourceId>`；
- 结果只有 `committed` 或 `revoked` 两种。

### 7.7 共享项目占位符：防止“空目录覆盖云端”

`shared-project-placeholder.ts` 记录了一个真实事故（2026-07-27 feature-test hub）：

- 用户卸载重装、数据根被清空后，打开一个 hub 共享项目时，本地只注册了一个“共享项目”占位行；
- collab publish watcher 把这个占位行当成普通的“自有 + 共享 + 本地项目”，首次 watch 就把**空目录**推成新版本，`manifestDigest` 变成空树的 `sha256:e3b0c442…`，连续多个项目被清空。

不变量：

> 只要项目 metadata 还带 `sharedProjectPlaceholderAt` 时间戳，本地副本就**不可发布**——publish watcher 不得挂载，scheduler 不得发布。只有一次真实 pull 物化完成后才清除标记。

标记放在项目行 metadata 里（和 `teamMirrorRevokedAt` 同模式），重启后仍然生效。

### 7.8 评论中继与在线状态

`collab-cloud-service.ts`：

- 只有设置 `OD_COLLAB_CLOUD_URL` 才构造 client；
- 团队身份缺失时注册 / push / poll 全部短路为 no-op；
- outbox/inbox + cursor；
- 每个项目解析**精确的持久化 + 目录校验 scope**，不读 ambient active workspace；
- 每条评论有作者权威（per-comment author authority）；
- 成员移除 / 项目回滚 / 文件退役都有各自的校验与重试语义：未知状态重试，只有“证明已退役”才取消。

这部分是“团队协作面”的租户隔离：评论不是按 daemon 全局分区，而是按项目绑定的 workspace + member 分区。

---

### 7.9 团队资源（插件 / 技能 / 设计系统）的共享 id 与权限

项目之外的三种资源走 `TeamResourceShareService`（`apps/daemon/src/collab/team-resource-share.ts`），有几条多租户细节与项目不同：

- **共享 id 带 workspace 作用域**：`${idPrefix}-${sanitize(teamId)}-${sanitize(localId)}`。hub 把资源 id 当路径参数，冒号等字符会被清洗；不同租户的同名资源因此不会互相覆盖。只有 team principal 才会额外把旧的无前缀资源并入列表，personal 不读 legacy 命名空间。
- **权限来自已验证 scope**：`teamResourceRequestScopeFromContext` 要求 `memberStatus === 'active'`，`canShare = canManageSharedResources || canShareProjects`；路由从权威目录构造这个 scope，service 内部刻意不再读 daemon 的 ambient workspace。
- **谁能取消共享**：`canUnshare` 只由 live 列表项判定——owner/admin，或 `ownerMemberId === 当前 member`。
- **取消共享必须基于 live 列表**：`unshareIfCurrentlyShared` 先以 `authoritative: true` 拉 `vela resource shared --json`，拉不到就抛 503 `WORKSPACE_RESOURCE_AUTHORITY_UNAVAILABLE`。原因写在注释里：不能让"传输失败"退化成"它没被共享过"，否则 hub 上会留下一个不断重新同步给所有队友的悬空条目。

---

## 8. 成员生命周期：加入、移除、转移

### 8.1 移除的发现路径

三条互补：

1. **实时 SSE**：`workspace-context-changed` / `members-changed` 等失效信号；
2. **轮询**：workspace invalidation poller ~15s diff；
3. **读回补偿**：`GET /api/workspaces/:id/projects` 时，如果 ctx 是 owner，会调用 `reconcileMemberRemovalProjects` 做一次 durable readback，关闭“漏事件 / daemon 重启”的缺口；上游故障不会隐藏 owner 已有项目。

`member-removal-transfer.ts` 从 AMR 读取 owner-only 的移除记录（`workspaceId / removedMemberId / ownerMemberId / removedAt`），实时事件只是 dirty signal，最终以 durable readback 为准。

### 8.2 移除后的行为

- `memberStatus === 'removed'` 的 ctx 在项目列表直接返回空数组；
- `cancel-revoked-workspace-runs`：只取消“daemon 钉住的 workspace + 该 member”的 active Run；账号本地 / 未绑定 / 其他 workspace 的 Run 不受影响；
- 目录完整性观察器：只有**完整成功**的目录快照才能判定“成员已不在”；失败或迟到的其他账号结果不撤销任何成员关系。

### 8.3 所有权转移

`transferred_from_workspace_member_id` 记录转移来源；`created_by_workspace_member_id` 仍是当前权威 creator。恢复共享所有权时（`persisted-team-share.ts`）只认 creator：

> `updatedByWorkspaceMemberId` 记录的是“谁最后物化/对账了本地行”，在只读团队镜像上那是当前 viewer，不是远端项目的唯一写者，**绝不能当作所有权证据**。

---

## 9. 部署形态与开关

### 9.1 功能开关：两道门

`apps/packaged/src/workspace-team.ts`：

```ts
const WORKSPACE_TEAM_AMR_PROFILES = new Set(["feature-test", "prod", "test"]);

export function workspaceTeamTransportEnv(amrProfile, velaWebUrl) {
  if (!WORKSPACE_TEAM_AMR_PROFILES.has(amrProfile)) return {};
  if (!velaWebUrl?.trim()) return {};
  return {
    OD_WORKSPACE_CONTEXT_SOURCE: "vela",
    OD_TEAM_PROJECTS_TRANSPORT: "vela-cli",
    OD_COLLAB_TRANSPORT: "vela-cli",
    OD_RESOURCE_TRANSPORT: "vela-cli",
    OD_VELA_WEB_URL: webOrigin,
  };
}
```

- 第一道：打包 profile 必须在允许列表内；
- 第二道：必须注入合法的 Vela Web origin，否则 transport 保持休眠；
- 不完整构包会退化为 local-only，而不是指向未知后端。

服务端还有 `WORKSPACE_TEAM_ENABLED` 总开关和计费 flag 依赖链（`docs/deployment/workspace-team-rollout.md`）：

```
WORKSPACE_BILLING_DEFAULT_SCOPE
  → 需要 WORKSPACE_BILLING_LINK_SCOPE_V2=true
  → 需要 WORKSPACE_BILLING_SCOPED_SETTLEMENT=true
```

### 9.2 文档与代码的一处漂移

`docs/deployment/workspace-team-rollout.md` §2.2 仍写着“OpenDesign production 目前显式关闭，只允许 feature-test / test”。但 `apps/packaged/src/workspace-team.ts` 的注释和允许列表已经把 `prod` 纳入（注释说明 production 的 Vela 后端已经能服务该功能）。

分析时以**代码为准**：当前代码允许 prod，但仍要求注入 Vela Web origin；rollout 文档该节属于历史状态，阅读时应交叉验证。

### 9.3 自托管 Docker/K8s：单租户，不是多用户

`docs/deployment/docker.md`：

- 推荐：生成一个 `OD_API_TOKEN`，浏览器 basic-auth 用户名 `open-design`、密码为该 token；
- 受信任反向代理后面：可以留空 token + `OPEN_DESIGN_DISABLE_API_AUTH=1`，但要求代理已经对每个请求鉴权且 daemon 不直接暴露；
- **没有每用户账号体系**。

本地 daemon 的 CSRF/来源边界是 `isLocalSameOrigin`（`apps/daemon/src/http/origin-validation.ts`）：校验 Origin/Host/`OD_BIND_HOST`/`Sec-Fetch-Site`/`OD_ALLOWED_ORIGINS`。它保护的是“本地浏览器里的恶意页面不能驱动本机 daemon”，不是多租户鉴权。

结论：**如果你要自建一个多用户 SaaS，OpenDesign 的 self-host 形态不是答案；它的多租户能力依赖 Vela 云端。**

### 9.4 离线 / BYOK 红线

rollout 文档的验收条件明确要求：

- 未登录 OpenDesign 仍能使用本地 Coding Agent 和 BYOK；
- 不能因为 AMR 不可用被余额弹窗阻断；
- 显式 Workspace 请求不得静默回退 Personal；
- Vela API 对旧 CLI 请求保持向后兼容。

这解释了 provider 为什么“失败退化为 null 而不是抛异常”：协作面可以停，本地创作不能停。

---

## 10. 设计评价

### 10.1 做得好的地方

1. **权威分离清晰**：云端 B/D lane 拥有身份、成员、资源目录；本地只做投影与门禁。没有在两个地方各自维护一套“谁是 owner”。
2. **逐请求租户坐标**：解决了“一个 daemon 多个 tab / 多台客户端”的根本问题。没有全局 active workspace 作为数据面权威，是一个非常正确的取舍。
3. **fail-closed 语义完整**：无头 team 请求、目录不可达、成员被移除、跨 workspace 身份，全部拒绝而不是猜测；同时保留“真正未绑定的 legacy 本地项目”的兼容路径。
4. **单写者模型**：团队治理不自动获得作者权，避免了“admin 改坏别人项目”的常见事故；评论单独放宽也符合共享产品的承诺。
5. **内容寻址 + 短期回执 + 原子落盘**：共享传输的 TOCTOU、部分写入、空目录覆盖都有针对性防护（占位符事故就是最好的反例）。
6. **数据模型把不变量写进 schema**：`workspace_projects.project_id` 主键让“一个项目属于多个 workspace”在 SQLite 层不可表示，而不是靠注释约束。

### 10.2 代价与风险

1. **复杂度高**：header 合约、导航 query 提升、三方对齐、显示缓存、权威缓存、失败退避、SSE + 轮询 + 读回，多层叠加。任何一个环节的“优化”都可能破坏只读态或隐私过滤。
2. **承重占位符是地雷**：`role: 'member'` 的本地快路径是刻意设计，但看起来像 bug。代码里已经用大段注释警告；后来者仍可能“顺手修好”。
3. **缓存语义微妙**：15s 显示缓存、5min exact authority cache、15–120s 失败退避，各自有不同的健康条件。成员被移除后的最坏可见窗口取决于这些缓存的组合。
4. **本地声明仍影响非云端读**：`x-od-workspace-lifecycle-state` 未知值降级为 `active`，意味着客户端声明可以影响本地只读 UI；真正的强制点在 verified mutation 与云端操作。这不是漏洞（写操作仍验证），但要求所有“重要判断”都走 verified 路径。
5. **个人 workspace 的共享语义容易被误解**：personal 可以邀请成员、可以共享项目；“personal”是 workspace 类型，不是“单用户”的同义词。
6. **自托管不是多租户**：共享 token 的部署方式无法给不同用户不同租户；这是产品定位，不是缺陷，但选型时必须知道。
7. **多机一致性依赖云端**：同一用户两台机器各有一个 daemon、各自本地镜像；团队 hub 是同步点。单写者 + 回执 + 对账能保证最终一致，但离线编辑的冲突不在本地解决。
8. **文档漂移**：rollout runbook 的 prod 状态已落后于 packaged 代码；这类“安全相关文档”一旦过期，容易误导发布判断。

### 10.3 它到底算不算“多租户”

- 从**云端产品**看：是。Vela 的 Workspace 是标准租户边界，成员、角色、计费、资源分区都按 workspace 隔离。
- 从**本地 daemon** 看：不是“多租户服务端”，而是“多租户客户端”。它同时持有多个租户的投影，但每个请求都必须声明并验证自己属于哪个租户。
- 从**自托管**看：不是。单 token，无用户体系。

用一句话概括这套架构：

> **租户权威在云、租户坐标在请求、租户投影在本地、租户边界在每次验证。**

---

## 11. 如果要新增一种“租户内资源”，需要动哪些地方

按现有模式，新增资源类型（例如“模板市场条目”）至少要覆盖：

1. **绑定存储**：优先复用 `workspace_resources`（`resource_type` 区分），或建专用表；必须能回答“这个资源属于哪个 workspace、谁创建、visibility、resource_state”。
2. **请求门禁**：写操作接 `enforceVerifiedWorkspaceResourceMutation`；读操作接 `enforceVerifiedWorkspaceResourceRead`（如果它跨云端边界）。
3. **权限语义**：决定它属于“普通 canMutate”“strict personal creator”“team 单写者”还是“评论式放宽”；不要绕过 `workspaceResourceAccess` 另写一套。
4. **列表过滤**：personal 资源必须按 creator 过滤；team 视图要处理 legacy 无主行；未绑定资源只出现在无作用域目录。
5. **共享传输**：如果进团队 hub，定义 kind、resource id 作用域、push/pull 的排除清单、catalog 记录与 access 字段。
6. **物化路径**：团队资源落到 `<kindRoot>/.team-workspaces/<sha256(ws)>/`，并写 `.od-team-resource.json` 标记。
7. **复制红线**：如果支持“复制到 personal”，接 `assertTeamResourceCopyAllowed`。
8. **生命周期**：成员移除、workspace 锁定、资源冻结、删除，都要有对应的列表/写入行为。
9. **UI 与 CLI 双轨**：仓库的 `AGENTS.md` 要求每个能力同时有 web UI 和 `od` CLI，且都走同一 `/api/*`。

---

## 12. 关键文件索引

### 契约与模型

| 文件 | 内容 |
|---|---|
| `packages/contracts/src/api/collab.ts` | Workspace 类型、Context、权限派生、principal 比较、billing 权威 |
| `packages/contracts/src/api/team-resources.ts` | 团队资源状态与复制红线 |
| `apps/daemon/src/db.ts` | `workspace_projects` / `workspace_resources` / `team_project_materializations` |

### 身份与请求授权

| 文件 | 内容 |
|---|---|
| `apps/daemon/src/collab/workspace-context.ts` | Provider 接缝、dev provider、lastKnown 语义 |
| `apps/daemon/src/collab/vela-workspace-context.ts` | 真实 Vela provider、缓存/退避、目录映射 |
| `apps/daemon/src/collab/active-workspace-selection.ts` | 本地 selection、team snapshot 条件 |
| `apps/daemon/src/collab/workspace-scope.ts` | 作用域优先级 |
| `apps/daemon/src/collab/workspace-resource-mutation.ts` | header 合约、访问计算、写门禁 |
| `apps/daemon/src/collab/project-request-authority.ts` | 项目请求三方对齐、tool actor |
| `apps/daemon/src/collab/request-workspace-context.ts` | 校验错误码与 HTTP 状态 |
| `apps/daemon/src/collab/project-workspace-scope.ts` | 本地快路径、`role:'member'` 承重说明 |

### 数据归属与对账

| 文件 | 内容 |
|---|---|
| `apps/daemon/src/collab/workspace-project-home.ts` | 单 workspace 不变量、证据排序、迁移收敛 |
| `apps/daemon/src/collab/workspace-projects-reconciler.ts` | 本地行与远端 catalog 对账 |
| `apps/daemon/src/collab/member-removal-transfer.ts` | 成员移除 durable readback |
| `apps/daemon/src/collab/cancel-revoked-workspace-runs.ts` | 移除后停止对应 Run |

### 共享与同步

| 文件 | 内容 |
|---|---|
| `apps/daemon/src/collab/vela-cli-resource-adapter.ts` | push/head/pull/remove、排除清单 |
| `apps/daemon/src/collab/team-projects.ts` | 团队项目目录（CLI 唯一传输） |
| `apps/daemon/src/integrations/vela-team-projects.ts` | 资源 id 作用域、catalog 记录 |
| `apps/daemon/src/collab/authorized-team-project-pull.ts` | 短期回执、原子 staging |
| `apps/daemon/src/collab/team-mirror-materializer.ts` | 拉取物化、回执比较/取代 |
| `apps/daemon/src/collab/team-resource-materialization.ts` | 团队资源目录与标记 |
| `apps/daemon/src/collab/shared-project-placeholder.ts` | 空目录覆盖防护 |
| `apps/daemon/src/collab/collab-cloud-service.ts` | 评论中继、成员注册、poll |

### 路由与部署

| 文件 | 内容 |
|---|---|
| `apps/daemon/src/routes/project/index.ts` | 项目列表、workspace-scope、绑定时过滤 |
| `apps/daemon/src/routes/collab-context.ts` | context / directory / active / team projects / billing |
| `apps/daemon/src/routes/team-resources.ts` | 资源状态与复制检查 |
| `apps/packaged/src/workspace-team.ts` | 打包 profile 与 transport env 门禁 |
| `docs/deployment/workspace-team-rollout.md` | Vela + OpenDesign 上线 runbook（注意 prod 状态可能过期） |
| `docs/deployment/docker.md` | 自托管单 token 鉴权 |

---

## 13. 附：一个典型请求的完整路径

以“成员在团队项目里重命名一个文件”为例：

```
Web tab（携带本 tab 的 workspace id + member id 头）
  → daemon 解析 claim
  → 查 project 的 workspace binding
  → 调 Vela 成员目录（或健康缓存）复核 workspace/member/role/lifecycle
  → 对齐 verified vs claimed vs binding
  → workspaceResourceAccess：
       frozen? lifecycle locked/deleted? canWriteSyncedFiles? memberStatus active?
       privileged(owner/admin) 或 selfCreated?
  → team 可见项目：必须是 creator（单写者）
  → 通过后写本地文件，并触发 publish scheduler
  → publish 走 vela CLI push 到 resource hub（排除 .env/.ssh 等）
  → hub 产生新 version；其他成员通过 SSE/poll 收到变更
  → 其他成员的本地镜像按 catalog 对账；打开时走短期回执 pull + 原子落盘
```

对应地，一个“非成员”的同一请求会在第 3 步或第 4 步失败：

- 目录里没有这个 member → 403 / 401；
- member 已 removed → 403；
- workspace 已锁定 → `canWriteSyncedFiles=false` → 403 `WORKSPACE_LOCKED`；
- team 项目但不是 creator → 403 `WORKSPACE_PROJECT_PERMISSION_DENIED`。

这就是 OpenDesign 多租户在代码里的实际形态：**不是把租户 id 放进全局变量，而是把租户坐标放进每一个请求，并在每一个边界重新证明它。**

# 九夏集成 MCP 方案 v2：页面配置驱动的成员化安装

| 项 | 内容 |
| --- | --- |
| 文档状态 | 方案 v2（D1–D8 已决策；实施细节见契约） |
| 归档版 | 2026-11-24 生成 HTML 归档，内嵌可交互前端 Demo；实现补记见 §15 |
| 校准基线 | `ghrah-monorepo` 工作树，2026-11-23；`ghrah-core` 0.2.0a0 |
| 实现补记 | 2026-11-24：创建 Agent 时模板 MCP 成员类型错误（`spec=operation, definition=mcp`）的根因与修复，见 §15 |
| 实施契约 | [MCP 集成实施契约 v1](./2026-11-23-mcp-implementation-contract.md)：草稿探测、生成/安装 API、版本算法、执行接口、迁移与验收 |
| 取代 | 本文件 v1（2026-11-23 早先草案）：v1 的"包内 `mcp.tools` 白名单 + `install_mcp` 探测安装"被页面配置驱动流程取代，本文为准 |
| 已确认事实 | ① 一个 MCP 工具 = 一个 member，不再向下派生；② MCP 通过页面配置 + 自动安装；③ 安装时机是页面验证/选择之后，不是启动或 Agent 创建时；④ `ability.yaml` 里一个 member 对应一个具体 MCP tool |
| 读者 | 实现 MCP 接入的后端/前端/运行时工程师；评审本方案的架构负责人 |

---

## 1. 与 v1 草案的差异（先看这一节）

| 主题 | v1 草案 | v2（本文） |
| --- | --- | --- |
| 谁来声明装哪些工具 | 作者在 `ability.yaml` 的 `mcp.tools` 里写白名单 | **页面选择**：探测 → 勾选工具 → 构建 ability |
| 安装入口 | `install_mcp(声明目录)`，作者先写声明 | **页面/API 自动生成 ability 并安装**；作者不手写 MCP 声明 |
| 成员粒度 | 每个远端工具一个成员 | 不变，但明确为**唯一粒度**：不允许服务器→工具再派生 |
| 工具选择的位置 | 包级配置 | **安装动作的输入**（请求体），落成显式成员列表 |
| 执行入口 | 建议删除 `mcp_call`，用独立适配器 | **删除模型可见的 `mcp_call` member；保留同名的内部执行函数**，由工具包装器统一调用 |
| 刷新 | 复用 `refresh_mcp` 重新探测 | 页面重新探测 → 重新选择 → 构建新版本；`refresh_mcp` 退为兼容/CLI |
| 工具类型 | 由包 origin 隐含 | **显式类型映射**：Agent/执行器区分 `operation` / `mcp` |

**一句话**：MCP 的"配置"不再是 YAML 文件，而是一次页面操作（server + tool 选择 + ability 身份）；YAML 是这次操作的**产物**，不是输入。

---

## 2. 总体结构

```text
【安装链】页面
  agentconf：MCP 端点（URL/认证/传输）
    → 验证：连接 + 握手 + tools/list（只读，不落包）
    → 勾选 member（一个工具一个 member）
    → 构建 ability（生成 v2 ability.yaml）
    → 实时安装（安装根 + lock + 版本）

【加载链】能力目录
  扫描 ability.yaml → 解析 v2 members → 识别 type=mcp → 管理页展示

【装配链】Agent
  模板选 member（只存身份） → 创建时补 data（server/tool/schema）→ 实例快照冻结

【注入链】工具面
  已绑定成员 → 与 operation 同一条 surface 投影 → tools 数组 + 类型映射

【执行链】模型调用
  tool name → 查表 → 类型映射判 mcp → 内部 mcp_call 函数 → ghrah.mcp 连接/会话/调用
```

---

## 3. 已确认的约束（设计必须满足）

1. **一个 MCP tool 就是一个 member。** member 的 `data.server` / `data.tool` 指向唯一远端工具；不存在"服务器 member → 工具子成员"的派生结构，也不在运行期根据服务器清单生成成员。
2. **成员集合只能由安装动作产生。** 运行期与启动期不联网、不发现、不扩成员；工具集的权威是"某次安装提交的版本"。
3. **安装时机 = 页面完成验证与选择之后。** agentconf 里配端点不算安装；探测不算安装；只有"构建 ability + 安装"这一步产生版本与成员。
4. **MCP 成员与 operation 在工具面完全同构。** 同一个 `Member` 实体、同一套授权/绑定轴/预算/投影；唯一差别是执行 inner。
5. **模型不再看到通用 MCP 入口。** 旧的 `ghrah.mcp.mcp_call` 不进入任何工具面、不做成员、不可授予；`mcp_call` 只作为执行层函数存在。

---

## 4. 安装链

### 4.1 页面流程

```text
① 向导内填写连接配置（不落 agentconf）
   名称 / 厂商 / transport / URL / 认证方式 / 密钥 / 超时
   ——此时只是页面状态；不创建 Provider、不创建 Server

② 点击“验证”（草稿探测）
   调草稿探测接口：直接提交 URL/认证/密钥（不要求已保存的 agentconf 记录）
   连接 → 握手 → tools/list
   返回：ok / server_info / tools[]（name、title、description、input_schema、
        output_schema、readOnlyHint）/ error（已脱敏）
   不做的事：不写 agentconf、不安装、不建成员、不写 ability

③ 勾选 member
   从 tools[] 里勾选；一个勾选项 = 未来 ability.yaml 里的一个 mcp member
   ——勾选结果只是页面状态，提交前不是任何运行时事实

④ 生成 Ability（此时才写 agentconf）
   后端用同一份草稿配置重新探测（防 TOCTOU），校验勾选工具仍存在
   → 保存 MCP Provider + Server 到 agentconf
   → 生成 v2 ability.yaml（显式 members）
   → 安装到安装根：新版本目录 + lock
   → 更新能力目录；Ability 页面与 Agent 模板立即可选
```

> 关键变化：**验证发生在保存之前**。草稿探测不落 agentconf、不复用密钥；只有用户确认生成 Ability 时才保存连接配置。安装失败时，本次**新建**的 Provider/Server 回滚（复用的既有 Provider 不回滚）。

### 4.2 “实时安装”的边界

“安装后立即可见”指两件事，且两件都已确认要做：

1. **Ability 页面立即能看到**新包/版本与成员；
2. **创建 Agent 模板时立即能选到**这些成员。

实现方式：安装写安装根 + lock 并**立即发布能力目录更新**；Ability 页面与模板成员选择都读能力目录。**不**自动改写项目关系库的 `ability_versions` / `ability_instances` / `ability_grants`——新 Agent 创建时由启动核定提交与选择；已有 Agent 继续用创建时冻结的成员，不热加。

### 4.3 版本规则（冲突即叠加版本）

- 首次安装：`version = 0.0.1`（页面可指定，必须 SemVer 三段）。
- **同名冲突就叠加版本**：同一 `mcp.<name>` 下，如果请求的版本已存在：
  - 内容摘要相同 → 幂等返回既有版本；
  - 内容不同 → 自动升到当前最高版本的 patch + 1（`0.0.1` → `0.0.2`），返回实际安装版本，并在响应/页面提示“已叠加版本”。
- 页面在预览阶段显示“将安装为 x.y.z”；安装响应以实际版本为准，不假设页面提交的版本一定被采用。
- 只改标题/描述/read_only：也产生新版本（成员 data 变化 → 摘要变化），保证审计可回答“当时批准的是哪一版”。
- 同名能力必须属于同一台服务器（`mcp.server` 一致）；不同服务器复用同名 → 报 `server_mismatch`，不叠加版本。

### 4.4 安装失败场景（页面必须能显示）

| 场景 | 处理 |
| --- | --- |
| 草稿配置无效（URL/认证/超时） | 表单就地报错；不发探测请求 |
| 连接失败 / 握手失败 / 超时 | 草稿探测返回 closed-set reason（401/404/超时/协议错误），不泄露密钥；可重试 |
| 没有工具 | 探测 ok 但 tools 为空 → 页面禁止构建 |
| 勾选工具已消失（TOCTOU） | 安装返回 409 + diff（新增/删除/变更），要求重新预览 |
| 工具名非法/重复/保留名 | 构建期失败并列出冲突项 |
| schema 不是对象/超过大小 | 构建期失败 |
| 传输为 stdio | 当前明确拒绝（只支持 streamable HTTP） |
| 保存 agentconf 失败 | 停在“写入 agentconf”阶段；本次新建记录回滚；可重试 |
| 安装/lock 失败 | 回滚本次新建的 agentconf 记录；已存在的记录不动；可重试 |
| 同名不同服务器 | 返回 `server_mismatch`，提示换能力名 |

### 4.5 页面交互状态（与 demo 对齐）

交互 demo：`plans/demo/mcp-ability-install-demo.html`（纯前端 mock，可交互；右上角「交互说明」含五链/接口/状态机）；页面结构、截图与状态规则见 §14。

```text
列表页
  └ 添加 MCP → 抽屉 step=1
        ├ 填名称/厂商/URL/认证/密钥/超时
        ├ 测试连接 → probe=testing → ok | error(auth/timeout/empty)
        │    ├ ok 且 tools>0 → 下一步可用
        │    └ error / 无工具 → 下一步禁用，就地显示原因与重试
        ├ step=2：tools 列表（名称/标题/描述/只读/可展开 schema）
        │    ├ 勾选 member（一个工具一个 member）
        │    ├ 重新探测 → 清空选择，重新拉 tools
        │    └ 已选=0 → 下一步禁用
        ├ step=3：Ability 身份 + 安装摘要 + Member 实体 / ability.yaml 预览
        └ 生成 Ability → installing（agentconf → member → ability → lock → 目录）→ success
```

验收要点：每一步的「可否继续」由一个明确条件决定；失败态不靠 toast，而是就地显示；安装成功后列表新增行并可展开查看 members。

---

## 5. 配置格式（安装产物）

### 5.1 生成的 `ability.yaml`

页面选择的结果被固化成如下 v2 定义。**一个 member 对应一个工具，显式列出，不派生。**

```yaml
format: ghrah.ability-definition
schema_version: '2'
origin: mcp
identity:
  namespace: mcp
  name: github
  version: '0.0.1'
title: GitHub MCP
description: 页面选择生成的 GitHub MCP 能力

mcp:
  server: github            # agentconf mcp_servers.name；只做包级分组与一致性校验
                            # 成员各自仍有 data.server，成员表不从它派生

members:
  - namespace: mcp
    name: github
    member: mcp.github.search_issues
    type: mcp
    version: '0.0.1'
    ability_type: external
    axes: {visible: true, bind: true}
    data:
      title: Search Issues
      description: 按关键字搜索 Issue；只读。
      server: github
      tool: search_issues
      input_schema: {type: object, properties: {...}, additionalProperties: false}
      output_schema: {type: object, ...}
      read_only: true
      tags: [mcp, github]
      effects: [net:request]
      permissions: {net_access: true}
      resources: {}
      execution:
        mode: request
        timeout_ms: 30000
        cancellation: supported
        on_revoke: drain
        retry: never
      expose: true

  - namespace: mcp
    name: github
    member: mcp.github.create_issue
    type: mcp
    version: '0.0.1'
    ability_type: external
    axes: {visible: true, bind: true}
    data:
      title: Create Issue
      description: 创建一个 GitHub Issue（写操作）。
      server: github
      tool: create_issue
      input_schema: {type: object, ...}
      output_schema: {type: object, ...}
      read_only: false
      tags: [mcp, github]
      effects: [net:request]
      permissions: {net_access: true}
      execution: {mode: request, timeout_ms: 30000, cancellation: supported, on_revoke: drain, retry: never}
      expose: true
```

### 5.2 字段口径

| 字段 | 来源 | 说明 |
| --- | --- | --- |
| `member` | 生成 | `mcp.<server>.<key>`；`key` 默认 `<server>_<normalized_tool>`，避免跨服务器同名改名 |
| `type` | 固定 | `mcp`；决定执行路由，不决定授权语义 |
| `data.server` | 页面选择 | agentconf 名；**每个成员都带**，不是从包头推断 |
| `data.tool` | 探测结果 | 远端原名，原样保存；调用只发这个名字，不反推 |
| `data.input_schema` / `output_schema` | 探测结果 | 原样透传；缺省 `{}`；必须对象形状 |
| `data.read_only` | 页面 + 探测 hint | 决定会话终止后能否重放一次；默认 `false`；不是权限 |
| `data.execution` | 页面默认 + 单工具覆盖 | `timeout_ms` / `cancellation` / `on_revoke` / `retry`；`retry` 当前只允许 `never` |
| `data.permissions` / `effects` | 固定 | `net_access: true` / `[net:request]`；与 operation 同口径 |
| `data.expose` | 默认 true | 是否可被授予；页面可关（例如临时下线某工具） |
| `mcp.server`（包头） | 页面选择 | 只做包级分组/审计与一致性校验；**不派生成员**；v1 一包一服务器 |
| `mcp.tools` / `prefix` / `overrides`（包头） | **不再存在** | 选择与覆盖是安装请求体，不是 ability.yaml 的手写字段 |

### 5.3 为什么包头保留 `origin: mcp` + `mcp.server`

- 现行校验要求 mcp 成员只能出现在 `origin: mcp` 包里（`ability_schema.py:767`–`:785`），安装通道、lock 的 `source.kind=mcp`、可用性判定、执行 inner 也都认这个标志；v1 保留可以最小改动。
- 包头与成员的关系是**一致性校验**：所有成员 `data.server` 必须等于 `mcp.server`，不是"由 server 生成成员"。
- 如果以后要一个 ability 混装多台服务器的工具（或多台服务器的工具 + operation），就必须去掉包头 server、改成成员级唯一事实；这是 v2 的选项，不在本轮。

---

## 6. 页面/API 契约

### 6.1 草稿探测（只读，不落 agentconf）

```http
POST /api/v1/agentconf/mcp/probe
Content-Type: application/json

{
  "name": "阿里云 MCP",
  "transport": "streamable_http",
  "url": "https://dashscope.aliyuncs.com/api/v1/mcps/WebSearch/mcp",
  "auth": {"mode": "bearer", "key": "sk-..."},
  "timeout_ms": 5000,
  "include_resources": false
}
```

- **不要求已保存的 agentconf 记录**：按请求体直接构造 `McpServerSpec`，走短会话 → 握手 → `tools/list`。实现上需要把现有 `probe_server(name, ...)` 拆出一个 `probe_spec(spec, ...)`（`ghrah-core/src/ghrah/mcp/probe.py:305` 现在只按名字解析）。
- 返回：`ok`、`server_info`、`tools[]`（复用 `AbilityMcpToolView` 字段：`name/title/description/input_schema/output_schema/read_only_hint`）、`error`（closed-set reason + 已脱敏 message）。
- **不持久化**：不创建 Provider、不创建 Server、不写安装根；请求体中的密钥只在本进程内存中活一次。
- 安全：非回环请求要求 Bearer；日志与错误信息不得包含密钥/URL；探测并发/单飞沿用现有 gate；URL 的 SSRF 策略（是否允许回环/私网）需在实现时按部署配置明确。
- 认证方式与 agentconf 的映射：`bearer` → `Authorization: Bearer {{auth}}`；`api_key` → 指定 header 名；真实保存时转成 agentconf MCP Provider 的 `default_binding`。

> 已保存服务器的重新探测仍保留 `POST /agentconf/mcp-servers/{id}/probe`（复用 `probe_server(name)`），用于列表页/健康检查；添加向导不用它。

### 6.2 预览（可选但推荐）

```http
POST /api/v1/ability-packages/mcp/preview
{
  "connection": {
    "name": "阿里云 MCP", "transport": "streamable_http",
    "url": "https://...", "auth": {"mode": "bearer", "key": "sk-..."},
    "timeout_ms": 5000
  },
  "server": {"ref": "aliyun_mcp", "display_name": "阿里云 MCP", "vendor": "阿里云"},
  "tools": ["web_search", "web_fetch", "image_generate"],
  "identity": {"namespace": "mcp", "name": "aliyun", "title": "阿里云 MCP",
               "description": "...", "prefix": "aliyun_"}
}
```

- 返回：生成的 v2 `ability.yaml` 文本 + 成员清单 + 每个工具的 schema 摘要 + **实际将安装的包名/版本** + 冲突/非法项。
- 不写盘、不安装；`version` 可省略：省略时预览按“首次 0.0.1 / 冲突 patch+1”计算并显示。
- `read_only` 默认取探测到的 `readOnlyHint`（当前页面只展示、不逐工具编辑）；逐工具覆盖字段后置，见 §13 第 5 条。

### 6.3 安装（写）

```http
POST /api/v1/ability-packages/mcp/install
（同 §6.2 请求体）
```

流程固定为：

```text
1. 用 connection 重新做一次草稿探测（防 TOCTOU）
2. 校验勾选工具仍存在；schema 变化 → 409 + diff，要求重新预览
3. 生成 v2 ability.yaml（显式 members）
4. 计算版本：同名冲突则 patch+1（见 §4.3）
5. 保存 MCP Provider + Server 到 agentconf（此时才落库）
6. 安装定义：<root>/mcp/<name>/<version>/ability.yaml + lock（复用 lock/摘要/verify）
7. 发布能力目录更新（Ability 页与模板选择立即可见）
```

- 返回：**实际安装的** `package/version/digest/member_count/members` + agentconf 的 provider/server id。
- 失败回滚：第 5 步新建的 Provider/Server，若第 6 步失败则删除本次新建记录（复用的既有 Provider 不动）；第 6 步失败不保留半成品版本。
- 幂等：同名同版本同摘要 → 返回既有版本；同版本内容不同 → 版本叠加，不覆盖。
- 授权：非回环 Bearer；`config.ability_packages_install` 与 MCP SDK 可用性检查；请求体大小/工具数量上限。
- 事件：复用 `_publish_package` 发布能力目录变更，管理页无需轮询；**不**自动 select 项目版本、不改已有 Agent。

### 6.4 展示（加载链）

- 现有 `GET /ability-packages/{namespace}/{name}/versions/{version}` 版本画像已能返回 `mcp: {server, tool}`（`ghrah-protocol/.../ability_control.py:390`、`:411`）；补 `read_only` 与成员 `type` 即可让页面显示"这是 mcp 成员"。
- 包详情/目录列表需要把 mcp 成员与 operation/skill 并列展示；扫描侧已支持 v2 成员，不需要网络。

---

## 7. 加载链与装配链

### 7.1 加载链

```text
扫描 ability.yaml（v2 members）
  → 解析 Member(type=mcp, data.server/tool/schema/...)
  → 页面展示：包 / 版本 / 成员类型 / 服务器 / 远端工具 / schema / read_only
```

- 扫描/解析沿用 `ability_schema.py` 的 v2 路径（`members` 列表；mcp 在 `:314`–`:315` 映射成运行时 operation 形状 + `mcp` 字段）。
- 页面展示不需要连接服务器：所有事实来自已安装版本。
- 若包来自页面安装，`origin=mcp`、`mcp.server` 仅用于分组；成员列表是唯一可授予单位。

### 7.2 装配链

```text
Agent 模板 available_members（只存身份六字段）
  → 创建装配时按已提交版本补齐 data
  → agent_instances.members 冻结（含 axes）
```

- 模板层不需要知道 mcp 与 operation 的差异；类型来自成员身份（`type`）。
- 不再使用 `mcp_refs` 作为 MCP 声明（保留读取兼容，停止写入）。
- 装配期不扫描服务器、不补工具：成员已经完整。

---

## 8. 注入链

```text
启动核定 → bind 轴选中的成员 → ToolSurfaceRuntime.refresh()
  → 每个成员一条 function 定义（name/description/parameters）
  → tools 数组 / search_tools 索引
```

- **与 operation 完全同一条路径**：不需要 MCP 专用注入、不需要 mcp_catalog 文本、不需要 load 门。
- **类型映射**：启动物化时把 `Member.type` 记到工具包装器上（`ProjectedAbility.member_type`），Agent 侧维护 `tool_name → "operation" | "mcp"` 的派生理映射（与 `_bound_tools` 同步重建）。映射是同一权威的派生索引，不允许独立写。
- 绑定轴：默认 `axes: {visible: true, bind: true}`；`bind=false` 时仍可被 `search_tools` 发现、经 `execute_tool` / `bind_member` 使用，行为与 operation 相同。
- 预算：MCP 成员与 operation 一起参与静态/渐进装配，不单独计算。

---

## 9. 执行链

### 9.1 路由

```text
模型 function call（工具名）
  → 查 _abilities / 类型映射
  → 接纳（run、成员、版本、参数范围）
  → 分派：
       operation → 目标 Ability.execute（既有路径）
       mcp       → 内部 mcp_call(...)（下文）
  → 结果投影 → tool result
```

- 分派依据是**成员类型**，不是名字前缀、不是包 origin；类型在启动物化时冻结。
- `mcp_call` 不是 member、不注册到能力树、不进 tools 数组、不可授予；它只是执行层函数。

### 9.2 内部 `mcp_call`

```python
async def mcp_call(
    call: OperationCall,
    *,
    server: str,          # 来自成员 data，启动时冻结
    tool: str,            # 远端原名
    read_only: bool,
    timeout_ms: int,
    services: ExecutionServices,
) -> ActionResult:
    """执行一个 MCP 工具；模型参数只是远端 payload，不能改 server/tool。"""
```

职责边界：

1. 取 `ExecutionServices[MCP_RUNTIME]`（未接线 → 明确失败，不静默）。
2. 部署开关/allowlist 校验（见 §9.3）。
3. 解析 agentconf 连接（`AgentconfMcpSource`，固定 server/provider revision）。
4. 取/建 `McpSession`（惰性连接、凭据延迟读取）。
5. `tools/call`（`McpToolSpec(tool, ..., read_only)`）。
6. 结果投影：`is_error` → `FAILURE`；写失败 `uncertain`；只读工具会话终止最多重放一次；凭据脱敏。
7. 失败文案固定，不回灌配置源/传输异常原文。

### 9.3 执行层的部署配置（简化）

旧 `McpDeploymentConfig(bindings, source, connector)` 的逐工具绑定不再需要：

```python
@dataclass(frozen=True)
class McpRuntimeConfig:
    enabled: bool = False
    allowed_servers: tuple[str, ...] | None = None   # None=不额外限制；()=全拒
    source: Any = None                                # AgentconfMcpSource
    connector: Any = None                             # 测试注入
```

- `CoreUnitConfig.mcp` 显式注入（零隐式）；默认关闭。
- 一个 Agent/run 一个 `AgentMcpService`，按服务器持有连接/会话；调用时直接用成员冻结的 server/tool。
- 授权仍由通用接纳层完成；不需要 `McpPackageBinding` / `McpSkillBinding` 的二次复核。
- 需要把"连接 spec"与"工具白名单"拆开：`spec.tools` 不再参与连接相等判断，白名单由成员本身承担。

### 9.4 执行失败语义（保持既有）

| 情况 | 模型看到 |
| --- | --- |
| 服务器 `is_error=true` | FAILURE，含服务器错误文本 |
| 凭据缺失/配置错误/传输失败 | FAILURE，固定文案，不含密钥/URL |
| 超时/取消 | FAILURE；连接丢弃；写操作标 `uncertain` + 核验提示 |
| 会话被服务端丢弃 | 只读工具重建后最多重放一次；写工具报 `uncertain` |
| 撤销/版本变化/run 换代 | 接纳层拒绝，不产生网络调用 |

---

## 10. 代码触点（实现时按此清单）

| 区域 | 改动 |
| --- | --- |
| `ability/member.py` | `mcp` 的 `_ALLOWED_DATA` 增加 `read_only`（`:108`–`:123`） |
| `ability/loading/ability_schema.py` | v2 适配透传 `read_only`；页面生成的 `origin: mcp` 定义继续走既有校验（`:767`–`:785`） |
| `ability/package/sources/mcp.py` | 保留 `_header`/`_snapshot` 作为构建内核；新增"按选择生成定义"的入口，页面安装不再需要作者声明 |
| `ability/package/installer.py` | 复用 `install_mcp`/`_publish` 的落盘、lock、verify；新增从生成定义安装的薄入口 |
| `ability/package/provider.py` | `create_operation` 对 mcp 成员构造 `McpToolAbility(server, tool, read_only, timeout)`（现为 `McpSnapshotOperation(member)`，`:283`–`:302`） |
| `ability/execution/mcp.py`（新） | `McpToolAbility` + `mcp_call`；从 `ghrah/mcp/` 取连接能力 |
| `ability/mcp_wiring.py` | 删除 `McpSkillBinding`/`McpMemberBinding`/`McpPackageBinding` 与 `_members` 复核；`AgentMcpService` 改为按 server 的连接服务；`McpRuntimeConfig` |
| `ability/access/startup.py` | `_instantiate` 把 `Member.type` 传给包装器；`_admission` 保持通用（`:998`、`:1124`） |
| `agents/base.py` / `ability/execution/executor.py` | 维护 `tool_name → type` 派生映射；分派 mcp 到 `mcp_call` |
| `ability/builtin/mcp/` | 删除（模型可见的 `mcp_call` member 退场） |
| `ghrah-subject/units/agentconf_control.py` | 新增 `mcp-servers/{id}/probe` 端点，复用 `probe_server` |
| `ghrah-subject/units/ability_control.py` | 新增 `ability-packages/mcp/preview` 与 `/install`；复用 `_publish_package` |
| `ghrah-protocol/ability_control.py` | 探测 view 复用 `AbilityMcpProbeView`/`AbilityMcpToolView`；成员 view 增加 `type`、`read_only` |
| 页面 | MCP 配置页（增删改 + 验证 + 工具列表）、选择/构建页、能力/成员展示 |

---

## 11. 迁移与兼容

| 对象 | 处理（破坏性更新，不做双轨兼容） |
| --- | --- |
| v1 草案的包内 `mcp.tools/prefix/overrides` | 不实现；已有草稿按 v2 改 |
| 现行 `origin: mcp` 快照包（`install_mcp` 生成） | 视为旧数据：升级脚本列出并删除其安装槽、项目实例/授权与模板成员；新页面安装的包使用新的生成定义路径 |
| `install_mcp` / `refresh_mcp` | 页面主路径不再使用；保留与否由实现阶段决定，建议先标记 deprecated、下一版删除 |
| `mcp_call` member | 删除 `ability/builtin/mcp/`；升级脚本从模板 `available_members`、实例快照 `members`、`ability_grants` / `ability_tools` 中清理 `ghrah.mcp.mcp_call`，并写审计日志 |
| `mcp_refs` | 破坏性清理：模板/装配输入不再读取或写入；协议字段若仍需兼容，标 deprecated 并只忽略 |
| `McpDeploymentConfig` / `McpSkillBinding` / `McpMemberBinding` / `McpPackageBinding` | 直接删除，由 `McpRuntimeConfig` + 成员驱动替换；不保留旧构造兼容层 |
| 运行中 Agent | 升级需要重启/重建；旧 MCP 成员与旧 `mcp_call` 不再保证可恢复 |

> 升级脚本必须先备份项目库，再执行清理；清理完成后启动核定遇到残留旧成员直接失败并提示重跑脚本，不静默跳过。

---

## 12. 分期与验收

### P0 探测 + 生成 + 安装（约 1–2 周）

- agentconf probe 端点；`mcp/preview`；`mcp/install`；生成 v2 定义；安装落盘。
- 验收：可验证连通性并拿到 tools；勾选 2 个工具生成 2 个 mcp member；版本/lock/摘要正确；无密钥回传；TOCTOU 返回 409。

### P1 加载/展示/装配（约 1 周）

- 版本画像/包详情展示 mcp 成员与 `server/tool/schema/read_only`；模板可加入成员；创建 Agent 冻结 data。
- 验收：扫描不需要网络；页面能看到类型；模板选择后实例快照含完整 data。

### P2 注入 + 执行 + 退役（约 1–2 周）

- 工具面同构注入；类型映射；内部 `mcp_call`；`McpRuntimeConfig`；删除 `mcp_call` member。
- 验收：模型直接调用 MCP 工具；分派到正确 server/tool；撤销/版本变化被拒；错误/超时/重放语义与规范一致；`tools` 里不存在 `mcp_call`。

### P3 重建/刷新（可选，约 1 周）

- 页面重新探测 → 重新选择 → 新版本；diff 展示；旧版本保留。
- 验收：重建不破坏运行中 Agent；新版本需重新授权。

---

## 13. 已决策与剩余项

### 13.1 已决策（2026-11-23）

| # | 决策 | 落点 |
| --- | --- | --- |
| D1 | **先验证再配置**：草稿探测不写 agentconf；确认可用后，在生成 Ability 时才保存 Provider/Server | §4.1、§6.1–§6.3 |
| D2 | **预生成定义的安装链路需要新开发**：不复用 `install_mcp` 的全量发现路径 | §6.3、就绪评估 P0-2 |
| D3 | **冲突就叠加版本**：同名同版本内容不同 → 自动 patch+1；同名必须同服务器，否则 `server_mismatch` | §4.3 |
| D4 | **“自动 select” = Ability 页立即可见 + 创建模板立即可选**；不自动 select 项目版本、不改运行中 Agent | §4.2 |
| D5 | **破坏性更新**：直接清理旧 `mcp_call` 数据与旧 MCP 兼容数据，不做双轨兼容 | §11、就绪评估 P0-5 |
| D6 | **Member.type = `mcp`**：与现有 `operation` / `skill` 同构 | §8、§9 |
| D7 | **执行层按新接口架构重构**：该拆的拆（连接 spec / 工具白名单 / 绑定层） | §9.3、就绪评估 P0-7 |
| D8 | **前端按现有页面规范构建**：以 §14 的 demo 与 token/交互规则为准 | §14 |

### 13.2 剩余小决策（不阻塞开工）

1. 包头 `origin: mcp` + `mcp.server` 保留（推荐 v1）还是改为成员级唯一事实（支持一包多服务器）。
2. `read_only` 默认取探测 `readOnlyHint` 还是只信页面（推荐 hint 预填、页面最终提交）。
3. 服务器引用用 agentconf 名（推荐 v1）还是同时存 UUID 防改名漂移。
4. 工具键前缀默认 `<server>_`（推荐）还是裸工具名。
5. 草稿探测的 SSRF 策略：是否允许回环/私网（本地 mock 需要回环）、是否要求 https。
6. 部署级 `allowed_servers` 默认：不限制还是显式列表（推荐显式）。
7. UI 容器：右侧抽屉（当前）还是居中弹窗。

> 实施前的缺口清单与顺序见 [MCP 集成实施就绪评估](./2026-11-23-mcp-implementation-readiness.md)；D1–D8 已把它列出的产品/契约决策收口，剩余是实现与迁移工作。

---

## 14. 前端 UI 设计（demo 对照）

**层：设计**

本节把交互 demo 的页面结构、状态与规则写进方案。截图来自本地 demo（Playwright，1667×956，dark token，100% 字号）；demo 文件：[mcp-ability-install-demo.html](../demo/mcp-ability-install-demo.html)，可交互，浅色主题在 URL 后加 `#light`，生成脚本在 `plans/demo/_shot/mcp-shot.mjs`。

demo 是纯前端 mock：不连接真实 agentconf/MCP；真实实现应调用本文 §6 的探测/预览/安装接口。

### 14.1 页面结构

![图 14-1 模型与 MCP · MCP 服务列表](./assets/mcp-ui/ui-01-list.png)

页面沿用实例设置的三段结构：左侧分区导航、顶部当前实例标题、页内容区。

| 区域 | 内容 | 设计说明 |
| --- | --- | --- |
| 左侧导航 | 通用 / Agent 模板 / Ability 配置 / 模型与 MCP（当前）/ 插件 / 任务归因 / 已归档资源 | 与现有设置页一致，不新增一级入口 |
| 页头 | “这些设置写在本机的 agentconf 数据库里，所有项目共用。” | 明确凭据与配置的作用域；右侧标注演示数据 |
| 一级页签 | 模型 / MCP | 模型页保留端点/供应商；MCP 页是本次新增 |
| 二级页签 | MCP 提供商 / MCP 服务 | 提供商是账号级凭据，服务是具体端点；默认落在服务页 |
| 工具条 | 新建、刷新、搜索、添加 MCP（主按钮） | “添加 MCP”是唯一能生成 Ability 的入口 |
| 列表 | 名称（含 slug）、厂商、密钥、Ability | 新增 Ability 列，展示 `mcp.<name>@<version>` 与成员数 |
| 行展开 | 服务 URL、提供商、密钥状态；Ability 包、摘要、member chips | 详情不展开 schema，避免列表变成调试页 |

设计取舍：

- **“新建”与“添加 MCP”分开**：前者只建服务配置（当前 demo 复用同一抽屉的默认态，真实实现可只写 agentconf），后者走完整“验证 → 选择 → 生成 Ability”。
- **列表不提供“刷新工具”按钮**：工具集是安装产物，不是运行期可刷新的远端状态；重建应走“添加/重新生成”产生新版本。
- **密钥列只显示状态**：`已有密钥` / `未配置`，不显示明文，也不提供查看。

### 14.2 添加 MCP：三步向导

向导放在右侧抽屉（宽度 `min(48rem, 96vw)`），顶部三步进度：连接配置 → 选择工具 → 生成 Ability。抽屉而不是居中弹窗，是为了让左侧列表保持可见，并能承载工具 schema 这种长内容。

#### 步骤 1：连接配置

![图 14-2 连接配置：名称、厂商、传输、认证、URL、密钥、超时](./assets/mcp-ui/ui-02-connect.png)

字段与规则：

| 字段 | 必填 | 规则 |
| --- | --- | --- |
| 服务名称 | 是 | 页面显示名，用于列表与默认 Ability 标题 |
| 厂商 | 否 | 显示用；也用于生成提供商显示名 |
| 传输 | 是 | 仅 Streamable HTTP；stdio 置灰并注明“当前不支持” |
| 认证方式 | 是 | Bearer Token / API Key Header；真实实现按 agentconf 认证模型保存 |
| 端点 URL | 是 | http(s)，不允许内嵌账号密码或空白 |
| 密钥 | 是 | 写入 agentconf 的 MCP Provider；不回显、不进入 Ability/快照/上下文 |
| 连接超时 | 否 | 毫秒，探测被夹到 1–10 秒 |

按钮只有“测试连接并获取 tools”。它对应真实后端的 `POST /agentconf/mcp-servers/{id}/probe`：建立一次短会话、握手、`tools/list`；这一步不安装、不建成员、不写 Ability。

![图 14-3 连接成功：server info、耗时、工具数；下一步解锁](./assets/mcp-ui/ui-03-probed.png)

成功态就在表单下方显示 `server`、耗时、工具数，并把“下一步”解锁；失败态见 §14.4。demo 的“演示状态”下拉可切换正常/401/超时/无工具，只用于评审错误态。

#### 步骤 2：选择工具

![图 14-4 工具列表：一个工具一个 member，可过滤/全选/重新探测](./assets/mcp-ui/ui-04-tools.png)

- 每个工具一行：勾选框、标题、远端名、`只读` / `写操作` 徽章、描述、字段数、`查看 schema`。
- 顶部显示来自哪台服务器、工具数与“重新探测”；支持按工具名/标题过滤、全选。
- 已选数量同时出现在工具条与底部选中栏；`已选 0` 时“下一步”禁用。
- 勾选状态只存在于页面状态，提交前不是运行时事实。

![图 14-5 展开 schema：input_schema / output_schema 原文](./assets/mcp-ui/ui-05-schema.png)

schema 展开按原文展示（JSON），不渲染成表单；评审重点是“模型将看到什么参数结构”。真实实现需要给 schema 加大小上限与对象形状校验，非法 schema 在构建期拒绝。

#### 步骤 3：生成 Ability

![图 14-6 Ability 身份 + 安装摘要 + Member 实体预览](./assets/mcp-ui/ui-06-ability.png)

左侧是 Ability 身份：命名空间固定 `mcp`，能力名默认取服务器 slug，版本默认 `0.0.1`，标题/描述可改；工具键前缀默认 `<slug>_`，用于让公开名稳定。右侧是安装摘要（服务器、Provider、成员数、包名）。

下方两个预览页签：

| 页签 | 内容 | 用途 |
| --- | --- | --- |
| Member 实体（N） | `Member(type=mcp, data={server,tool,schema,...})` 列表 | 先整理成 member 数据实体，再统一安装 |
| ability.yaml | 生成的 v2 定义 | 确认包头、成员键、schema、execution |

两个页签都提供复制。这一步是“所见即所装”：页面上的 member 预览就是安装后提交的定义，不再有第二份手写配置。

### 14.3 安装过程与完成

![图 14-7 安装中：agentconf → member 实体 → Ability 包 → lock → 目录](./assets/mcp-ui/ui-07-installing.png)

五个阶段顺序固定，并且与真实写路径一一对应：

1. **写入 agentconf**：MCP Provider（密钥）+ Server（URL/认证/超时）。
2. **生成 member 数据实体**：N 个 `type=mcp` 成员，`server/tool/schema/execution` 来自本次探测。
3. **组装 Ability 包**：`mcp.<name>@<version>`，成员显式列出，不从服务器派生。
4. **安装并写 lock**：写安装根、`<version>.lock.yaml`、摘要；失败保留旧版本。
5. **更新能力目录**：列表与管理页立即可见。

安装期间应隐藏或禁用关闭入口（demo 仅提示“不要关闭”，真实实现需禁用）；失败时停在对应阶段并给出重试入口（demo 未模拟安装失败，真实实现需补）。

![图 14-8 安装成功：包、版本、成员数、摘要、agentconf 与可见性边界](./assets/mcp-ui/ui-08-success.png)

成功页明确两件事：

- **已写入 agentconf**（Provider/Server），并安装为新 Ability 版本；
- **运行中的 Agent 不会热加工具**，新成员要新 Agent / 重新物化才进入工具面。

完成后列表新增一行，可展开查看成员；提供商页的关联服务计数同步 +1。

![图 14-9 列表行展开：服务信息 + Ability 包/摘要/member chips](./assets/mcp-ui/ui-09-detail.png)

![图 14-10 提供商页：安装后关联服务计数更新](./assets/mcp-ui/ui-10-providers.png)

### 14.4 错误态

错误不靠 toast，而是就地显示在触发它的步骤里；同时禁用“下一步”，避免用户在失败状态继续。

![图 14-11 认证失败（401）：原因 + 排查提示；下一步禁用](./assets/mcp-ui/ui-11-auth-error.png)

![图 14-12 连接成功但无工具：禁止进入选择步骤](./assets/mcp-ui/ui-12-empty-tools.png)

| 错误 | 页面位置 | 处理 |
| --- | --- | --- |
| 认证失败 401/403 | 步骤 1 状态条 | 显示原因与“检查密钥”提示；不显示密钥原文；可重试 |
| 连接超时 | 步骤 1 状态条 | 提示检查 URL/网络；不自动重试 |
| 连接成功但无工具 | 步骤 1 状态条 | 显示 0 工具；下一步禁用 |
| 探测后工具变化（TOCTOU） | 安装阶段 | 真实实现由后端返回 409 + diff，页面要求重新预览（demo 未模拟） |
| schema/工具名非法 | 构建阶段 | 列出冲突或非法项，要求回到工具选择 |
| 安装失败 | 对应阶段 | 停在失败阶段，保留已选状态，提供重试；agentconf 是否保留见 §14.7 |

### 14.5 交互说明面板

![图 14-13 交互说明：五条链、接口顺序、状态机、member 实体、约束](./assets/mcp-ui/ui-13-notes.png)

面板是可交付给实现/评审的速查页，不是产品功能；内容与本文 §2–§9 对齐：

- 五条链与页面动作；
- 接口顺序（probe → preview → install）；
- 状态机（dialog step / probe / selection / install）；
- member 实体样例；
- 约束与失败面。

真实产品的帮助入口可以复用同一份内容（放在设置页的帮助抽屉或文档站），不需要单独维护两套。

### 14.6 状态与校验规则

**状态机**

```text
dialog.step:  1 → 2 → 3 → installing → success
probe:        idle → testing → ok | error(auth | timeout | empty)
selection:    0 个（下一步禁用）→ n 个（下一步启用）
install:      5 个阶段串行；完成 → success；失败 → 停在失败阶段
```

**能否继续的判据**

| 动作 | 允许条件 | 不满足时 |
| --- | --- | --- |
| 测试连接 | 名称/URL/密钥非空，URL 合法 | 表单就地报错，不发请求 |
| 下一步（step 1 → 2） | `probe=ok` 且 `tools.length > 0` | 按钮禁用；状态条说明原因 |
| 下一步（step 2 → 3） | `selected.size > 0` | 按钮禁用；底部显示已选 0 |
| 生成 Ability | 能力名合法、版本 SemVer、至少 1 个成员 | 就地提示，不进入安装 |

**前端校验（后端仍须复核）**

- 能力名：`^[a-z][a-z0-9_-]*$`；版本：`^\d+\.\d+\.\d+$`；
- 工具键前缀：生成后必须匹配成员键规则；冲突时提示换前缀；
- 端点：http(s)，不允许 userinfo；
- 密钥：只做非空校验，不在前端保存/回显；
- 超时：1000–10000ms。

**响应式与可访问性**

- 抽屉 `min(48rem, 96vw)`，`< 46rem` 全屏；步骤条横向滚动；
- `<= 60rem` 隐藏列表的 Ability 列，详情里仍可看；
- 支持 ESC 关闭抽屉/说明面板；焦点初始落在抽屉关闭按钮；
- demo 提供 aria 属性，但未实现完整焦点陷阱；真实实现需补 focus trap 与焦点归还。

### 14.7 与真实实现的边界

| demo 行为 | 真实实现 |
| --- | --- |
| 测试连接在前端 setTimeout 模拟 | 调 `POST /agentconf/mcp/probe`（草稿探测，不写 agentconf），真实连 MCP、返回 tools |
| 工具列表/成员实体在前端生成 | 后端按探测结果生成 member data 与 ability.yaml；前端只展示与勾选 |
| 安装进度按时序动画 | 后端逐步执行：重新探测 → 保存 agentconf → 生成 member → 安装 → 发布目录；返回真实阶段/结果 |
| 提供商计数本地 +1 | 安装完成后由能力目录/agentconf 接口返回真实计数 |
| 无安装失败模拟 | 后端失败码映射到阶段：探测/校验/保存 agentconf/定义/安装 lock/目录；保存后安装失败回滚本次新建记录 |
| 密钥显示为 `sk-demo••••` | 前端只提交一次，之后列表只显示“已有密钥”；后端不回传明文 |

**待确认的 UI 决策**

1. 抽屉 vs 居中弹窗：当前用右侧抽屉，适合长 schema 与列表对照；若产品统一用居中弹窗，可替换容器。
2. 测试连接 + 获取 tools 是否合并：当前一个按钮完成；若要“先验证连通、再显式拉 tools”，拆成两步。
3. ~~agentconf 写入与 Ability 安装的原子性~~：已定——安装阶段先保存 agentconf，安装失败回滚本次新建记录（§6.3）。
4. ~~Ability 身份与重建版本~~：已定——namespace 固定 `mcp`，name 可改，同名冲突自动 patch+1（§4.3）。
5. Member 预览是否必须：当前 step 3 强制展示；若认为门槛过高，可折叠为“高级预览”。

---

## 15. 实现补记（2026-11-24）：创建 Agent 时模板的 MCP 成员类型

联调 `POST /api/v1/projects/{project_id}/agents` 时发现：模板里已有的 MCP 成员能通过模板校验，但创建 Agent 会失败：

```text
invalid_change
FAILED_PRECONDITION: member type mismatch for mcp.aliyun_mcp.mcp_search_pro:
spec=operation, definition=mcp
```

### 15.1 根因

MCP 成员本身是合法的 `type=mcp`，问题出在**模板编辑器写入了错误的类型**：

- `AgentTemplateMember` 和模板接口本来支持 `operation` / `skill` / `mcp`；
- 模板编辑器构建 `available_members` 时，把所有非 skill 成员都写成了 `operation`；
- 它没有读取版本画像里的 `operation.mcp`，因此 MCP 成员落库成了 `operation`；
- 创建 Agent 时 Core 按安装定义校验，`spec=operation` 与 `definition=mcp` 冲突，在装配前拒绝。

`initial_bindings` 只是成员全名列表，不携带类型；类型来自模板成员，不能靠请求参数补。

### 15.2 修复

1. **模板编辑器按真实类型落库**：读取能力版本画像，`operation.mcp !== null` 的成员写入 `type=mcp`；普通成员仍写 `operation`，技能写 `skill`。
2. **渲染层兼容旧模板**：`render_assembly` 对 `package == "mcp"` 或成员全名以 `mcp.` 开头的成员，一律按 `type=mcp` 下发。这样已经存在的模板 revision 不必重建也能创建 Agent。
3. **存量数据修复**：`scripts/fix_mcp_template_member_types.py` 就地修正 `available_members[].type`，写库前自动备份 `subject.db`；只改类型，不新增 revision，不改版本号和时间戳。

### 15.3 验证

- 使用原始失败请求复测，`POST /projects/.../agents` 返回 `200`，新 Agent 的 `runtime_status=running`；
- 能力树中出现 `mcp.aliyun_mcp.mcp_search_pro`，类型为 `mcp`；
- 存量模板两个 revision 修复后 `bad MCP member types: 0`。

> 这是实现期补充的适配点，不改变 §3 的约束：MCP 成员仍由安装动作产生，模板只存成员身份，运行时不在线发现新成员。

---

## 16. 附：相关现状锚点

- 成员模型：`ghrah-core/src/ghrah/ability/member.py:54`、`:73`–`:124`、`:133`–`:178`
- v2 解析/mcp 映射：`ghrah-core/src/ghrah/ability/loading/ability_schema.py:235`–`:319`（mcp 在 `:314`–`:315`）；`origin: mcp` 校验 `:767`–`:785`
- 现行 MCP 安装/探测：`ghrah-core/src/ghrah/ability/package/sources/mcp.py:67`、`:190`、`:235`、`:299`；`ghrah-core/src/ghrah/mcp/probe.py:305`
- build 拒绝 mcp：`ghrah-core/src/ghrah/ability/package/generate.py:156`–`:161`
- 执行适配器：`ghrah-core/src/ghrah/ability/package/provider.py:230`–`:247`、`:283`–`:302`
- 绑定驱动服务：`ghrah-core/src/ghrah/ability/mcp_wiring.py:36`、`:47`、`:71`、`:99`、`:199`、`:408`、`:462`
- 启动物化/接纳：`ghrah-core/src/ghrah/ability/access/startup.py:998`、`:1124`、`:1167`
- 工具面/绑定轴：`ghrah-core/src/ghrah/ability/surface/runtime.py:201`、`:302`、`:406`–`:457`
- 部署开关：`ghrah-core/src/ghrah/core/unit.py:240`–`:241`、`:661`–`:668`；`ghrah-subject/src/ghrah/subject/config.py:410`
- 可用性判定：`ghrah-core/src/ghrah/ability/access/store.py:1212`–`:1227`
- 页面/协议现状：`ghrah-subject/src/ghrah/subject/units/ability_control.py:497`（包探测）、`:572`（导入）、`:623`（路由）；`ghrah-subject/src/ghrah/subject/units/agentconf_control.py:1189`、`:1224`（MCP server 列表/解析）；`ghrah-protocol/src/ghrah/protocol/ability_control.py:390`、`:411`、`:511`、`:542`

---

## 自检

- 已确认的四条事实在 §3/§4/§5/§9 有对应落点；没有把"派生成员"或"运行期发现"重新引入。
- 安装链、加载链、装配链、注入链、执行链逐条对应，且每步指出"何时发生、谁写、写什么"。
- 配置格式只保留一种产物形态（v2 显式 members），并说明包头 `mcp.server` 只是分组/校验，不是派生源。
- 执行层明确区分"模型可见工具"与"内部 `mcp_call` 函数"，没有把退役理解成删除执行能力。
- UI 设计（§14）与 demo 对齐：截图覆盖列表、三步向导、安装中/成功、错误态、详情与说明面板；状态与校验规则可逐条对照实现。
- 未决问题集中在 §13；UI 决策集中在 §14.7。

### 附：UI 截图清单

截图位于 `plans/planning/assets/mcp-ui/`，由 `plans/demo/_shot/mcp-shot.mjs` 生成：

| 文件 | 内容 |
| --- | --- |
| `ui-01-list.png` | MCP 服务列表（初始） |
| `ui-02-connect.png` | 步骤 1 连接配置 |
| `ui-03-probed.png` | 连接成功、工具数、下一步解锁 |
| `ui-04-tools.png` | 步骤 2 工具选择 |
| `ui-05-schema.png` | schema 展开 |
| `ui-06-ability.png` | 步骤 3 Ability 身份 + member 预览 |
| `ui-07-installing.png` | 安装五阶段进行中 |
| `ui-08-success.png` | 安装成功 |
| `ui-09-detail.png` | 列表行展开（服务 + Ability + members） |
| `ui-10-providers.png` | 提供商页计数同步 |
| `ui-11-auth-error.png` | 认证失败态 |
| `ui-12-empty-tools.png` | 无工具态 |
| `ui-13-notes.png` | 交互说明面板 |

# HTML demo演示
[mcp-integration-design.html](https://github.com/user-attachments/files/35319918/mcp-integration-design.html)

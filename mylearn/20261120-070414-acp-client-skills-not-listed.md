# 为什么 VS Code 的 ACP Client 输入 `/` 看不到 `.agents/skills` 里的 skill

> **问题**：在 VS Code 的 **ACP Client**（`formulahendry.acp-client` 0.2.0）里，agent 用的是
> `pi-acp.cmd → magpi-acp → pi --mode rpc`，但输入 `/` 拿不到仓库 `.agents/skills/` 下的 skill。
> **结论先说**：链路本身没问题（`get_commands` 无条件带 `skill:*`），断点在 **Pi 的项目信任**：
> 项目级 `.agents/skills` 属于「受信任保护的资源」，agent 进程在 RPC 模式下无法弹窗询问，若判定为不可信就直接跳过 → 只剩用户级 `~/.agents/skills`。
> **排查时间**：2026-11-20 07:04　**源码改动**：无（只读排查；结论已用三种方式实测复现）

---

## 0. Summary

**原始问话**（逐字引用）：

> 为什么在ACPclient这个vscode插件输入 /, 看不到当前.agent目录下的skill？为什么在ACPclient这个vscode插件输入 /, 看不到当前.agent目录下的skill？

**答案总结**：

① 链路本身没问题：magpi 把 Pi 的 `get_commands` 原样广告给客户端，`skill:*` 无条件包含在内（实测 `session/new` 后能收到全部 11 个 skill）。② 断点在 Pi 的项目信任：项目级 `.agents/skills` 属于「需信任保护」的资源，而 ACP 走 `pi --mode rpc` 无法弹窗询问，判定不可信时直接跳过，只剩用户级 `~/.agents/skills`。③ 用 `--no-approve` 实测可精确复现（`skill:codelearn` 消失、其余 8 个仍在）。④ 排查顺位：项目信任 → `cwd` 是否为 `e:\duckdb`（ACP Client 取 `workspaceFolders[0]`）→ 客户端 `available-commands` 缓存竞态 → 目录名 `.agent`（少个 s）/ `SKILL.md` 缺 `description`。

## 1. 样例数据（全文主线）

```text
工作区（ACP Client 传的 cwd）：e:\duckdb
项目 skill ：e:\duckdb\.agents\skills\codelearn\SKILL.md   → 期望命令 /skill:codelearn
用户 skill ：C:\Users\Administrator\.agents\skills\*\SKILL.md → 期望命令 /skill:find-skills 等 8 个
用户操作    ：在 ACP Client 聊天框输入 "/"
期望         ：弹出列表含 skill:codelearn + 8 个用户 skill + compact/export/...
实际         ：只看到（或完全看不到）skill 命令，至少缺 skill:codelearn
```

| 变量 | 本例取值 | 影响哪一步 |
|------|---------|-----------|
| `cwd` | `e:\duckdb` | 决定扫描哪些 `.agents/skills`（自身 + 祖先，止于 git 根） |
| `projectTrusted` | `true` / `false` | `false` 时项目 skill 目录整段被丢弃 |
| `skill.description` | `"Code-learning / code-reverse-engineering mode. ..."` | 为空则整个 skill 不加载 |
| 命令名 | `skill:codelearn`（注意带 `skill:` 前缀） | 客户端按 `startsWith` 过滤，输入 `/code` 搜不到 |

---

## 2. 端到端链路与断点位置

```mermaid
sequenceDiagram
    autonumber
    participant VS as ACP Client 扩展(webview)
    participant SM as SessionManager (扩展侧)
    participant MG as magpi-acp
    participant PI as pi --mode rpc
    participant RL as SkillsResourceLoader

    VS->>SM: connect 按钮
    SM->>SM: getWorkspaceCwd() = e:\duckdb
    SM->>MG: spawn(pi-acp.cmd, cwd=e:\duckdb)
    SM->>MG: initialize + session/new{cwd:"e:\duckdb"}
    MG->>PI: spawn(node, cli.js --mode rpc, cwd=e:\duckdb)
    PI->>RL: 解析 skill 目录
    Note over RL: cwd 祖先链扫描 .agents/skills<br/>projectTrusted=false → 跳过 e:\duckdb\.agents\skills<br/>只剩 C:\Users\Administrator\.agents\skills
    RL-->>PI: skills = [codelearn?, find-skills, ...]
    MG->>PI: {"type":"get_commands","id":..}
    PI-->>MG: commands = [{name:"skill:codelearn",source:"skill"}, ...]
    MG-->>SM: session/update{available_commands_update, availableCommands:[...]}
    SM->>VS: postMessage{sessionUpdate}
    VS->>VS: availableCommands = [...]；输入 "/" 走 startWith 过滤
```

实测三种跑法（同一份环境，唯一差异是信任/入口）：

| 跑法 | 命令 | `get_commands` 结果 | 说明 |
|------|------|--------------------|------|
| A. 直接 pi rpc（可信） | `node dist/cli.js --mode rpc` @ `e:\duckdb` | `[llama, mcp, skill:codelearn, skill:find-skills, …, skill:specstory-yak]` | 正常，含项目 skill |
| B. 显式不可信 | 同上 + `--no-approve` | `[llama, mcp, skill:find-skills, …, skill:specstory-yak]`（**没有 skill:codelearn**） | 精确复现用户症状 |
| C. 走 ACP（magpi） | `initialize` + `session/new{cwd:"e:/duckdb"}` | 11 个 skill + `compact/autocompact/export/session/name/steering/follow-up/changelog` | 说明 magpi 与客户端协议无问题 |

所以：**不是 ACP 协议丢字段，也不是 magpi 过滤，而是 Pi 这一层根本没把项目 skill 加载进来**（跑法 B）。

---

## 3. 核心数据结构

| 对象 | 职责 | 关键字段 | 定义位置 |
|------|------|----------|----------|
| `SkillsResourceLoader` | 扫描并加载 skill | `cwd`、`settingsManager.isProjectTrusted()`、`getSkills().skills` | pi `dist/bundle/chunks/chunk-TJXZSVTD.js:2374611` |
| `SkillMetadata` | 单个 skill | `name`、`description`、`filePath`、`sourceInfo{source,scope}` | 同上（`collectAutoSkillEntries`） |
| `PiRpcCommand` | `get_commands` 的返回项 | `name`（`skill:<name>`）、`description`、`source`、`sourceInfo` | pi `chunk-TJXZSVTD.js:3367769`（rpc `case "get_commands"`） |
| `AvailableCommand`（ACP） | 客户端下拉项 | `name`、`description`、`input.hint`、`_meta.magpi/source` | magpi `dist/index.js:689` |
| `Session`（扩展侧） | 一个 agent 会话缓存 | `availableCommands`、`cwd`、`configOptions` | 扩展 `dist/extension.js` `SessionManager` |
| `TrustStore` | 目录信任决策 | `~/.pi/agent/trust.json`、`defaultProjectTrust` | pi `chunk-GDR5JFDJ.js`（`hasTrustRequiringProjectResources`） |

```mermaid
classDiagram
    class SkillsResourceLoader {
        +string cwd = "e:\\duckdb"
        +bool projectTrusted
        +collectAncestorAgentsSkillDirs(cwd) string[]
        +getSkills() SkillsResult
    }
    class SkillMetadata {
        +string name = "codelearn"
        +string description
        +string filePath = "e:\\duckdb\\.agents\\skills\\codelearn\\SKILL.md"
        +SourceInfo sourceInfo
    }
    class PiRpcCommand {
        +string name = "skill:codelearn"
        +string source = "skill"
        +string description
    }
    class AvailableCommand {
        +string name = "skill:codelearn"
        +string description
        +_meta
    }
    class Session {
        +string cwd = "e:\\duckdb"
        +AvailableCommand[] availableCommands
    }
    class TrustStore {
        +json trust.json
        +string defaultProjectTrust = "always"
        +isProjectTrusted() bool
    }
    TrustStore --> SkillsResourceLoader : projectTrusted
    SkillsResourceLoader "1" o-- "*" SkillMetadata : skills[]
    SkillMetadata --> PiRpcCommand : rpc 序列化
    PiRpcCommand --> AvailableCommand : magpi 换名
    AvailableCommand --> Session : session/update
```

---

## 4. 代码走读（断点为什么在这一层）

### 4.1 客户端传给 agent 的 cwd（第一嫌疑）

`dist/extension.js` 的 `SessionManager.getWorkspaceCwd()`：

```js
getWorkspaceCwd(){
  const e = vscode.workspace.workspaceFolders?.[0]?.uri.fsPath;
  return e || process.cwd();
}
```

`connectToAgent()` → `spawnAgent(e, r, n)` 用它做进程 cwd，`createAcpSession()` 再作为
`session/new{cwd}` 发给 magpi。**多根工作区取第一个、只开单个文件时退化成扩展宿主 cwd**，
这两种情况下 `e:\duckdb` 不在祖先链里，`.agents/skills` 自然找不到。

### 4.2 Pi 只在「项目可信」时才扫项目 `.agents/skills`（真正的断点）

`chunk-TJXZSVTD.js` 中 `addAutoDiscoveredResources()`：

```js
const userAgentsSkillsDir = join(home, ".agents", "skills");
const projectTrusted = this.settingsManager.isProjectTrusted();
const projectAgentsSkillDirs = projectTrusted
  ? collectAncestorAgentsSkillDirs(this.cwd)
      .filter(dir => resolve(dir) !== resolve(userAgentsSkillsDir))
  : [];
```

- `collectAncestorAgentsSkillDirs()`（`chunk-TJXZSVTD.js:2330242`）从 `cwd` 一路向父目录塞 `<dir>/.agents/skills`，
  遇到 **git 仓库根** 就停 —— 所以 `e:\duckdb\.agents\skills` 只在 cwd 位于 `e:\duckdb` 子树内时才会被看到。
- `projectTrusted === false` 时这个数组直接是空 → `codelearn` 不加载。
- 用户级 `~/.agents/skills`（`C:\Users\Administrator\.agents\skills`）**不受信任影响**，这就是为什么其它 8 个 skill 还在。

### 4.3 为什么 RPC 模式容易踩到

`docs/security.md`（Project trust）写明：`.pi/settings.json`、`.pi/extensions|skills|prompts|themes`、
以及 **项目 `.agents/skills`（当前目录或祖先目录）** 都属于「需要信任决策」的资源；而
「Print, JSON, and RPC modes cannot show the built-in trust prompt」——
`defaultProjectTrust` 为 `ask`（默认）或 `never`、又没有 `~/.pi/agent/trust.json` 记录时，**静默跳过**。
ACP Client 走的就是 RPC 模式，所以不会有任何弹窗提示。

判定信任的入口：`chunk-GDR5JFDJ.js` 的 `hasTrustRequiringProjectResources(cwd)`（只看是否存在受保护资源），
决策顺序：`--approve/--no-approve` → 扩展的 `project_trust` 事件 → `trust.json`（就近父目录生效）→ `defaultProjectTrust`。

### 4.4 命令是怎么被广告的（这条链路没问题）

- pi rpc `case "get_commands"`（`chunk-TJXZSVTD.js:3367769`）：
  `for (const skill of session.resourceLoader.getSkills().skills) commands.push({name: 'skill:'+skill.name, source:'skill', ...})`
  —— **没有读 `enableSkillCommands`**，所以「设置里关掉 skill 命令」不可能是 ACP 下的原因
  （`enableSkillCommands` 只影响 TUI 自动补全，见 `docs/settings.md:158`）。
- magpi `toAvailableCommandsFromPiGetCommands()`（`dist/index.js:689`）只丢弃空名与内部 `navigate_tree`，不动 `skill:*`；
  `mergeCommands()`（`dist/index.js:2871`）把内置 `/compact` 等拼在后面，重名取先到者。
- `newSession` 的 `setTimeout(0)`（`dist/index.js:3920` 起）里发 `session/update{available_commands_update}`。

### 4.5 客户端侧还有一个次生隐患（第 3 顺位原因）

`dist/extension.js` `handleSessionUpdate()`：

```js
"available_commands_update" === n?.sessionUpdate
  && this.sessionManager.applyAvailableCommands(e.sessionId, n.availableCommands || []);
...
e.sessionId === this.sessionManager.getActiveSessionId()
  && this.postMessage({type:"sessionUpdate", update:e.update, sessionId:e.sessionId});
```

`SessionManager.applyAvailableCommands()` 会 `emit("available-commands-changed")`，
但**扩展里没有任何监听者**；唯一能把命令送进 webview 的就是上面那个「必须是当前活动 session」的 `postMessage`。
因此以下两种情形会让列表**永远为空**（直到重新 connect）：

1. 通知先于 `activeSessionId` 建立到达（同一次 stdout chunk 内连发 response + notification）；
2. webview 被隐藏后重建，`restoreState()` 用的是早先缓存的 `sessionState`（那时 `availableCommands` 还是 `[]`）。

排查时可用「断开/重连 agent 后立刻输入 `/`」来区分。

---

## 5. 按可能性排序的结论 + 处理办法

| # | 原因 | 判别方法 | 修复 |
|---|------|---------|------|
| 1 | **项目未可信**（RPC 无提示，静默跳过 `.agents/skills`） | 用 `pi --mode rpc --no-approve` 跑 `get_commands`，`skill:codelearn` 消失即命中 | `~/.pi/agent/settings.json` 设 `"defaultProjectTrust": "always"`；或对 `e:\duckdb` 写 `~/.pi/agent/trust.json`；或给 agent 启动加 `--approve` |
| 2 | **cwd 不是 `e:\duckdb`**（无文件夹 / 多根取第一个 / 只开单文件） | 扩展日志里 spawn 的 cwd；或看会话 banner 的 cwd | 把 `e:\duckdb` 作为**第一个**工作区文件夹打开；或 `pi-acp.cmd` 里 `cd /d e:\duckdb` |
| 3 | **客户端缓存竞态**：命令通知没进 webview | 重连 agent 后再输入 `/` 是否出现 | 升级 ACP Client；或每次先 disconnect/connect |
| 4 | 目录名写成 `.agent`（少个 s） | `ls .agent` | 必须是 `.agents/skills` |
| 5 | `SKILL.md` 无 `description` / frontmatter 非法 | 启动诊断里的 warning | 补 `name`/`description` |
| 6 | 找命令名不对 | 列表里是 `skill:codelearn`，`/code` 搜不到 | 输入 `/skill:code` 或直接 `/` |

顺带澄清一个常见误解：文档里 `enableSkillCommands` 常被当成开关，但它**只影响 TUI 的 `/` 自动补全**，
RPC/ACP 的 `get_commands` 无论如何都会返回 `skill:*`（`chunk-TJXZSVTD.js:3367769`）。

### 复现/验证命令（只读，不改仓库）

```bash
# A. 可信（应含 skill:codelearn）
node "<...>/pi-coding-agent/dist/cli.js" --mode rpc   # 发 {"type":"get_commands","id":"1"}

# B. 强制不可信（预演故障：codelearn 消失）
node "<...>/pi-coding-agent/dist/cli.js" --mode rpc --no-approve

# C. 走 magpi，模拟 ACP Client（initialize → session/new{cwd:"e:/duckdb"}）
node "<...>/magpi-acp/dist/index.js"                   # 观察 session/update 的 availableCommands
```

---

## 6. 一句话总结

`/` 里没有项目 skill，**不是客户端不支持、也不是 magpi 丢字段**，而是 Pi 在 RPC 模式下把项目 `.agents/skills`
当成「需要信任」的资源：cwd 不对或未可信时直接不加载，于是 `get_commands` 里就没有 `skill:codelearn`，
客户端自然无从显示；排查顺位是 **信任 → cwd → 客户端缓存 → 目录名/frontmatter**。

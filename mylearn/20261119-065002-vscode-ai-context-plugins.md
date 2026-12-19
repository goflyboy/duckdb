# VS Code「选中代码 + 拿文件路径」插件选型笔记

> **问题**：VS Code 里有哪些最好/最流行的插件，核心是两点能力：
> 1. 看代码时快速选中一段代码并放进对话框；
> 2. 能把文件路径取到，方便粘到 chat 里。
> **生成时间**：2026-11-19 06:50
> **涉及代码**：无（本仓库只读，未改任何源码）；示例选区取自 `src/main/client_context.cpp:120-140`

## 0. Summary

**原始问话**（逐字引用）：

> VS Code 里有哪些最好、最流行的插件？核心是两点能力：看代码时能快速选中一段代码并放进对话框；能把文件路径取到，方便粘到 chat 里。

**答案总结**：

① 这两件事可以拆开：选中进对话框靠 AI Chat 插件，拿路径靠 VS Code 内置命令即可。② 只解决「选中 + 路径」选 Cline / Roo Code（右键自动生成 `@path:line` 纯文本，免费自带 key），还要补全与内联编辑就上 GitHub Copilot Chat。③ 想接本地模型或内网用 Continue（开源，可配 Ollama）；国内直连可先装通义灵码。④ 不要同时装多个 AI Chat 插件，右键菜单和快捷键会打架。

## 1. 一句话结论

**能力 1（选中 → 进对话框）** 现在基本被「AI Chat 插件」垄断，装一个就够：**GitHub Copilot Chat**（生态最主流）、**Cline** / **Roo Code**（免费、可自带 key、右键即带路径）、**Continue**（开源、可本地模型）。
**能力 2（拿路径）** 不需要插件：VS Code 内置 `Copy Path of Active File` / `Copy Relative Path`，AI Chat 的右键菜单本身也会带 `path:line`。

## 2. 样例数据（贯穿全文的主线）

> 后面所有图都用这一份数据，不再换。

```text
场景：在读 DuckDB 的 ClientContext::Query 入口
选区：src/main/client_context.cpp 第 120-140 行（函数体前 20 行）
目标：把「这段代码 + src/main/client_context.cpp:120-140」一起塞进对话框
```

| 输入 | 期望输出 / 关键中间态 |
|------|----------------------|
| 鼠标选中 `client_context.cpp` 120-140 行 | 编辑器选区 `selection = (line 120..140)` |
| 右键 → `Add Selection to Chat` | 对话框出现一条 attachment：代码块 + `src/main/client_context.cpp:120-140` |
| 再补一句提问「这个函数在 pipeline 里谁调用」 | 消息体 = attachment + 自然语言 |

用到的具体值：`file = src/main/client_context.cpp`、`range = 120-140`、`symbol = ClientContext::Query`。

## 3. 核心数据结构 / 核心数据对象

| 对象 | 职责 | 关键字段 | 定义位置 |
|------|------|----------|----------|
| `Extension` | VS Code 插件本身，注册命令与右键菜单 | `id`、`contributes.menus`、`activationEvents` | VS Code 扩展模型 |
| `ChatView` | 侧边栏对话框（Copilot Chat / Cline / Continue 各自实现） | `messages[]`、`attachments[]` | 各插件 webview |
| `ContextAttachment` | 一条「代码 + 位置」引用，路径复用的关键 | `uri`（绝对/相对路径）、`range`、`text` | 各插件内部 |
| `EditorSelection` | 编辑器当前选区，能力 1 的输入源 | `anchor`、`active`、起始/结束行 | VS Code 核心 API |

```mermaid
classDiagram
    class Extension {
        +string id
        +registerCommand()
        +contributes menus
    }
    class ChatView {
        +Message[] messages
        +Attachment[] attachments
        +addContext(uri, range)
    }
    class ContextAttachment {
        +string uri
        +Range range
        +string text
        +string pathLabel  // 如 src/main/client_context.cpp:120-140
    }
    class EditorSelection {
        +Position anchor
        +Position active
        +lineStart: 120
        +lineEnd: 140
    }
    Extension --> ChatView : 提供 UI
    ChatView o-- ContextAttachment : 持有
    ContextAttachment ..> EditorSelection : 由选区生成
```

## 4. 执行流程（时序图）

对应样例：在 `client_context.cpp` 选 120-140 行，右键送进 Copilot Chat。

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant E as VS Code 编辑器
    participant X as AI Chat 插件(Copilot/Cline/Continue)
    participant V as ChatView
    U->>E: 拖选 client_context.cpp:120-140
    E-->>E: selection = (120,140)
    U->>X: 右键 Add Selection to Chat
    X->>E: 读取 selection + document.uri
    E-->>X: uri=.../src/main/client_context.cpp, range=120-140
    X->>V: addContext(uri, range, text)
    V-->>U: 对话框显示 attachment: src/main/client_context.cpp:120-140
    U->>V: 输入「这个函数谁调用」并回车
    V-->>U: 回答（上下文已含路径与代码）
```

只取路径（不装任何插件）时更短：

```mermaid
sequenceDiagram
    participant U as 用户
    participant E as VS Code
    U->>E: 命令面板 Copy Relative Path
    E-->>U: 剪贴板 = src/main/client_context.cpp
    U->>E: 命令面板 Copy Path of Active File
    E-->>U: 剪贴板 = e:\duckdb\src\main\client_context.cpp
```

## 5. 关键走读（选型结论）

### 推荐 1：GitHub Copilot Chat（最主流，生态最完整）

- 右键菜单 `Copilot > Add Selection to Chat`，选中的代码带 `文件:行号` 进对话框；`+` 号可以再挂 `#file`、`#selection`、`@workspace`。
- 从资源管理器**直接拖文件**到对话框即可作为上下文，路径自动带上。
- 行内 `Ctrl+I` 对选区直接对话/改写；`Ctrl+Alt+I` 起主对话框。
- 优点：与 VS Code 深度集成、自动补全 + Chat 一体；缺点：需要 Copilot 订阅。

### 推荐 2：Cline / Roo Code（免费 + 右键带路径，几乎零配置）

- 右键 `Add to Cline`（Roo Code 为 `Add to Roo Code`），会自动插入 `@/src/main/client_context.cpp:120-140`，**路径和行号一步到位**，这点比 Copilot 更「手到擒来」。
- 自带 API key（OpenAI/Anthropic/本地 vLLM 均可），无需订阅；agent 式改文件、多步任务。
- Roo Code 是 Cline 的分支，多了「模式」（Architect/Code/Debug）和更细的 diff/审批。
- 二选一即可，别同时装（两者右键菜单会重复）。

### 推荐 3：Continue（开源、可接本地模型）

- 选中代码 → 右键 `Add to Chat` / 侧栏 `@file`、`@codebase`，路径自动引用。
- 完全开源，可指向 Ollama/自建端点，适合内网或不想付费。
- 多一个 `.continue/config.yaml` 可调模型与上下文提供者，适合折腾。

### 零插件补充（能力 2 的最小解）

- 命令面板搜 `Copy Path of Active File` / `Copy Relative Path`（可自行绑快捷键，如 `Shift+Alt+C`）。
- 终端里 `git ls-files --full-name | ...` 或 `code --reuse-window` 也能拿相对路径。
- 在 Chat 里直接打 `#` 会弹出文件引用补全，本质也是「路径 + 内容」。

| 插件 | 选中进 Chat | 自动带路径/行号 | 费用 | 适合 |
|------|------------|----------------|------|------|
| GitHub Copilot Chat | ✅ 右键/`Ctrl+Alt+I` | ✅ `文件:行号` | 订阅 | 想要最省心、最主流 |
| Cline | ✅ 右键 `Add to Cline` | ✅ `@path:120-140` | 免费（自带 key） | 想要 agent + 零订阅 |
| Roo Code | ✅ 右键 | ✅ | 免费（自带 key） | Cline 的功能增强版 |
| Continue | ✅ 右键/`@file` | ✅ | 开源 | 想接本地模型 |

## 6. 小结

- 只解决「选中 + 路径」：**Cline 或 Roo Code** 的右键最贴手，路径行号自动成型。
- 还要顺带补全/内联编辑：**Copilot Chat** 一把梭。
- 拿路径这件事本身没必要装插件，内置命令 + Chat 的 `#` 补全已覆盖。
- 装了 AI Chat 插件后**不要重复装多个**，右键菜单和快捷键会互相打架。

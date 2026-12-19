# 对话原文存档 · VS Code「选中代码 + 拿文件路径」插件选型

> **类型**：对话记录（transcript）
> **对应时段**：2026-11-19 早间对话 ①
> **提及问题**：VS Code 里最好/最流行的插件，要能干两件事——① 看代码时快速选中一段代码送进对话框；② 能取到文件路径，方便粘到 chat 里
> **整理说明**：当日结论笔记见 [20261119-065002-vscode-ai-context-plugins.md](20261119-065002-vscode-ai-context-plugins.md)。本篇按轮次还原当时的问答内容，供日后回看原始表述；示例选区取 `src/main/client_context.cpp:120-140`，未改动任何源码。

---

## 第 1 轮

**用户**
> VS Code 里有哪些最好、最流行的插件？核心是两点能力：看代码时能快速选中一段代码并放进对话框；能把文件路径取到，方便粘到 chat 里。

**助手**
> 两件事要拆开看：
>
> - **能力 1（选中 → 进对话框）** 现在基本被 AI Chat 插件垄断，装一个就够：**GitHub Copilot Chat**（生态最主流）、**Cline / Roo Code**（免费、自带 key、右键即带路径）、**Continue**（开源、可本地模型）。
> - **能力 2（拿路径）** 其实不需要插件：VS Code 内置 `Copy Path of Active File` / `Copy Relative Path`，AI Chat 的右键菜单本身也会带 `path:line`。

选型速查：

| 插件 | 选中进 Chat | 自动带路径/行号 | 费用 | 适合 |
|------|------------|----------------|------|------|
| GitHub Copilot Chat | ✅ 右键 / `Ctrl+Alt+I` | ✅ `文件:行号` | 订阅 | 想要最省心、最主流 |
| Cline | ✅ 右键 `Add to Cline` | ✅ `@path:120-140` | 免费（自带 key） | 想要 agent + 零订阅 |
| Roo Code | ✅ 右键 | ✅ | 免费（自带 key） | Cline 的功能增强版 |
| Continue | ✅ 右键 / `@file` | ✅ | 开源 | 想接本地模型 |

---

## 第 2 轮

**用户**
> 那这三个（Copilot Chat / Cline·Roo / Continue）具体差在哪？我该装哪个？

**助手**
> **1）GitHub Copilot Chat（最主流，生态最完整）**
> - 右键 `Copilot > Add Selection to Chat`，选中代码带 `文件:行号` 进对话框；`+` 号还能挂 `#file`、`#selection`、`@workspace`。
> - 资源管理器里**直接把文件拖到对话框**即作为上下文，路径自动带上。
> - 行内 `Ctrl+I` 对选区直接对话/改写；`Ctrl+Alt+I` 起主对话框。
> - 优点：与 VS Code 深度集成、补全 + Chat 一体；缺点：需要 Copilot 订阅。
>
> **2）Cline / Roo Code（免费 + 右键带路径，几乎零配置）**
> - 右键 `Add to Cline`（Roo Code 为 `Add to Roo Code`），自动插入 `@/src/main/client_context.cpp:120-140`，**路径和行号一步到位**，比 Copilot 更"手到擒来"。
> - 自带 API key（OpenAI / Anthropic / 本地 vLLM 均可），无需订阅；agent 式改文件、多步任务。
> - Roo Code 是 Cline 的分支，多了「模式」（Architect / Code / Debug）和更细的 diff 审批。
> - 二选一即可，别同时装（右键菜单会重复）。
>
> **3）Continue（开源、可接本地模型）**
> - 选中 → 右键 `Add to Chat` / 侧栏 `@file`、`@codebase`，路径自动引用。
> - 完全开源，可指向 Ollama 或自建端点，适合内网或不想付费。
> - 多一个 `.continue/config.yaml` 可调模型与上下文提供者，适合折腾。
>
> **零插件补充（能力 2 的最小解）**
> - 命令面板搜 `Copy Path of Active File` / `Copy Relative Path`（可自绑快捷键，如 `Shift+Alt+C`）。
> - 终端里 `git ls-files --full-name | ...` 或 `code --reuse-window` 也能拿相对路径。
> - Chat 里直接打 `#` 会弹出文件引用补全，本质也是「路径 + 内容」。

---

## 第 3 轮

**用户**
> 画一下从「选中」到「进对话框」到底发生了什么，以及只要路径时的流程。

**助手**
> 样例：在 `client_context.cpp` 选 120-140 行，右键送进 Copilot Chat。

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
    V-->>U: 显示 attachment: src/main/client_context.cpp:120-140
    U->>V: 输入「这个函数谁调用」并回车
    V-->>U: 回答（上下文已含路径与代码）
```

只取路径（不装任何插件）更短：

```mermaid
sequenceDiagram
    participant U as 用户
    participant E as VS Code
    U->>E: 命令面板 Copy Relative Path
    E-->>U: 剪贴板 = src/main/client_context.cpp
    U->>E: 命令面板 Copy Path of Active File
    E-->>U: 剪贴板 = e:\duckdb\src\main\client_context.cpp
```

背后涉及的对象：

| 对象 | 职责 | 关键字段 | 定义位置 |
|------|------|----------|----------|
| `Extension` | VS Code 插件本体，注册命令与右键菜单 | `id`、`contributes.menus`、`activationEvents` | VS Code 扩展模型 |
| `ChatView` | 侧边栏对话框（各插件各自实现） | `messages[]`、`attachments[]` | 各插件 webview |
| `ContextAttachment` | 一条「代码 + 位置」引用，路径复用关键 | `uri`、`range`、`text` | 各插件内部 |
| `EditorSelection` | 编辑器当前选区，能力 1 的输入源 | `anchor`、`active`、起止行 | VS Code 核心 API |

---

## 第 4 轮

**用户**
> 那结论是什么？我该按什么顺序装？

**助手**
> - 只解决「选中 + 路径」：**Cline 或 Roo Code** 的右键最贴手，路径行号自动成型。
> - 还要顺带补全 / 内联编辑：**Copilot Chat** 一把梭。
> - 拿路径本身没必要装插件，内置命令 + Chat 的 `#` 补全已覆盖。
> - 装了 AI Chat 插件后**不要重复装多个**，右键菜单和快捷键会互相打架。

---

## 后续追问（引出第二段对话）

同日继续追问了两个卡点：Claude 类站点登录失败、Continue 里选中的代码复制不出来。
记录见 [20261120-065846-transcript-vscode-ai-login-and-copy-selection.md](20261120-065846-transcript-vscode-ai-login-and-copy-selection.md)。

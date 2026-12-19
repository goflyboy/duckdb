# VS Code AI 插件追问：Claude 登不上 & 选中代码复制不出来

> **前情**：[20261119-065002-vscode-ai-context-plugins.md](20261119-065002-vscode-ai-context-plugins.md)（插件选型）
> **本篇两个卡点**：
> 1. 类似 Claude 的站点，国内登录一直失败 —— 是不是内网/网络问题？
> 2. 类似 Continue 的插件，选中代码后没法复制到另一个对话框 —— 核心需求是「选中几行 → 拷走 → 粘到任意地方」
> **生成时间**：2026-11-19 08:03
> **涉及代码**：无（本仓库只读）；示例选区仍取 `src/main/client_context.cpp:120-140`

## 0. Summary

**原始问话**（逐字引用）：

> 类似 Claude 的站点，国内登录一直失败 —— 是不是内网/网络问题？另外像 Continue 这类插件，选中代码后没法复制到另一个对话框 —— 我的核心需求是「选中几行 → 拷走 → 粘到任意地方」。

**答案总结**：

① Claude 登不上不是单纯内网问题，而是出口 IP 地区/机房风控 + 邮箱域名风控 + 登录期间 IP 跳变三重叠加，能修但成本很高。② 更划算的是绕开网页端：Copilot 内切 Claude 模型，或走 Anthropic API / 国内直连模型（Kimi、DeepSeek、Qwen、GLM）。③ 复制不出来是因为 Continue 的 chip 在 webview 里不可选中，这是插件层级问题而非操作问题。④ 要「选中几行拷走」最贴需求的是 `Copy as Markdown` 类扩展（剪贴板直接出路径 + 代码块），或换用把引用做成纯文本的 Cline / Roo / Kilo。

## 1. 样例数据（沿用主线）

```text
选区：src/main/client_context.cpp 第 120-140 行
诉求：把「这 20 行 + 文件路径:行号」复制到另一处（Chat 或文档或终端）
```

| 输入 | 期望输出 |
|------|---------|
| 选中 120-140 行 + 右键 `Copy as Markdown` | 剪贴板 = `path:120-140` + ```cpp 代码块``` |
| 选中 120-140 行 + 右键 `Add to Cline` | 输入框出现**纯文本** `@/src/main/client_context.cpp:120-140` |
| 选中 120-140 行 + Continue 右键 `Add to Chat` | 面板出现 chip（**文本选不中 / 复制不了**）← 问题根源 |

## 2. 问题一：Claude 登录失败归因

| 现象 | 真实原因 |
|------|----------|
| 转圈后跳回登录页 / 403 | 出口 IP 被 Cloudflare 判定为受限地区 |
| 无限人机验证 | 机场/数据中心共享 IP 被滥用，进黑名单 |
| 验证码收不到 | QQ/163 等邮箱被判高风险或直接丢弃 |
| 登录即封号 `account disabled` | 登录期间 IP 跳变（节点频繁切换） |
| 手机号验证失败 | 大陆号码不在支持列表 |

```mermaid
flowchart TD
    A[打开 claude.ai] --> B{出口 IP 地区判定}
    B -->|受限地区| C[403 / 跳回登录页]
    B -->|数据中心共享IP| D[无限人机验证]
    B -->|通过| E[邮箱/Google 登录]
    E --> F{邮箱域名风控}
    F -->|高风险| G[验证码不下发]
    F -->|通过| H{登录期间 IP 是否稳定}
    H -->|跳变| I[封号]
    H -->|稳定| J[可用]
```

**能修，但成本高**：固定原生家宽 IP + 全局模式 + 关 DNS/WebRTC 泄漏 + 浏览器时区语言与 IP 一致 + Gmail/Outlook 注册 + 不频繁换节点。另需注意当地网络合规。

**推荐绕开网页端**：

- Copilot 订阅内已可切 **Claude Sonnet** 模型，不用登 claude.ai。
- **Anthropic API + Cline/Continue/Roo**，API 端风控远松于网页端。
- 国内直连模型：Kimi K2 / DeepSeek / Qwen3-Coder / GLM，在 Cline/Roo/Continue 里配 OpenAI 兼容端点即可。

## 3. 问题二：为什么「复制不出来」

**根因**：Continue 的 chat 是 webview，选区被包成 attachment chip，chip 内文字默认不可选中、不可 Ctrl+C。这是插件实现层级的问题，**不是用户操作问题**。

关键区别：

| 插件 | 引用形态 | 能否复制到别处 |
|------|----------|----------------|
| Continue | chip（webview 内） | ❌ 默认选不中 |
| Cline / Roo / Kilo | 输入框里的**纯文本** `@path:120-140` | ✅ 可选中、可复制 |
| Copy as Markdown 扩展 | 剪贴板 | ✅ 直接产出完整文本 |

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant E as 编辑器
    participant P as 插件
    participant C as 剪贴板/其他对话框
    U->>E: 选中 120-140 行
    alt 复制为 Markdown（推荐）
        U->>P: 右键 Copy as Markdown
        P->>C: 路径:行号 + 代码块
    else Cline/Roo/Kilo（纯文本引用）
        U->>P: 右键 Add to Cline
        P->>C: @/src/main/client_context.cpp:120-140
    else Continue（chip）
        U->>P: 右键 Add to Chat
        P--xC: 文本不可选中，复制失败
    end
```

### 三条可行方案

- **A. 零插件**：原生 `Ctrl+C`；命令面板 `Copy Relative Path` 拿路径。VS Code 还支持**分屏拖动**选区到另一个编辑器。
- **B. 装 `Copy as Markdown` 类扩展（最贴需求）**：选中 → 右键 → 剪贴板得到
  ````
  `src/main/client_context.cpp:120-140`
  ```cpp
  ...代码...
  ```
  ````
  粘到任何对话框/文档都自带路径，彻底解决「复制」而非「聊天」。
- **C. 换把引用做成纯文本的插件**：Cline / Roo Code / Kilo Code，右键后输入框插入 `@/path:line` 纯文本，可复制。

## 4. 额外推荐（补 3-5 个）

| 插件 | 推荐理由 | 网络 | 费用 |
|------|----------|------|------|
| **Kilo Code** | Cline + Roo 合并分支，纯文本 `@path:line` 引用、多模式、diff 审批，当前最活跃的 agent 插件 | 自备 key | 免费 |
| **通义灵码 Lingma** | 阿里出品，国内直连无需代理，选中代码解释/生成/单测，自带对话框 | 国内直连 | 免费 |
| **CodeGeeX** | 智谱出品，轻量，国内直连，选中即问答 | 国内直连 | 免费 |
| **Gemini Code Assist** | 免费额度大，Chat 原生集成，右键 `Add to Chat` 带 `文件:行号` | 需代理（比 claude.ai 宽松） | 免费额度 |
| **Sourcegraph Cody** | 免费版可用，`@` 引用与代码库检索强，适合 DuckDB 这种大仓库跨文件找调用 | 需代理 | 免费版够用 |

## 5. 一句话落地顺序

1. 装 **通义灵码** —— 国内直连，立刻可用。
2. 装 **Kilo Code** + 国内/API 模型 —— 满足「纯文本 `@path:line` 可复制」。
3. 装一个 **Copy as Markdown** 扩展 —— 打通「选中 → 带路径 → 复制 → 粘任意处」。
4. Claude 想要就用 **Copilot 内切 Claude 模型** 或 **API**，别硬刚 claude.ai 登录。

## 6. 小结

- Claude 登不上 = 地区风控 + IP 质量 + 邮箱风控，能修但成本高；绕开网页端最划算。
- 复制不出来 = 选错了层级：Chat 插件管对话，**复制该由编辑器/剪贴板扩展解决**。
- 核心需求「选中几行拷走」= `Copy as Markdown` 扩展 或 纯文本引用的 Cline/Kilo。
- 不要同时装多个 AI Chat 插件，右键菜单和快捷键会打架。

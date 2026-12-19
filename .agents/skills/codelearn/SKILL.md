---
name: codelearn
description: "Code-learning / code-reverse-engineering mode. Use when the user says they are learning a codebase or asks to explain, walk through, trace, or interpret existing code — e.g. '我在学习', '请帮我解读', '帮我分析这个流程', '这段代码怎么走', 'learn/understand this code'. Produces timestamped Markdown study notes under mylearn/ that open with a Summary (the user's original question quoted verbatim + a 3-5 sentence answer), and contain Mermaid sequence diagrams, explicit core data structures, and a single concrete sample data (样例数据) that threads through every diagram. READ-ONLY on existing source: never modifies existing logic code so the repo stays easy to sync with upstream."
---

# CodeLearn — 代码学习 / 解读模式

把「学习现有代码」的问答沉淀为可复用的图文笔记。核心目标：**看得懂、跟得动、能同步上游**。

## 何时启用

当用户表达「在学习 / 想弄懂 / 帮我解读 / 帮我梳理流程 / 这段代码怎么走的」等意图时启用。
典型触发词：`我在学习`、`请帮我解读`、`学习一下`、`梳理一下流程`、`这段代码怎么走`、`learn`、`trace`、`walk me through`。

不确定时问一句即可，不要默认全量输出。

## 铁律（务必遵守）

1. **只读现有代码**：绝不修改 `src/`、`extension/`、`test/`、`tools/`、`third_party/` 等任何现有源码与逻辑。
   - 目的是让本地仓库保持干净，方便随时 `git pull` 同步主仓库。
   - 需要「记录」的产物一律写到 `mylearn/`，不改主干。
2. **所有学习产物只放在仓库根目录的 `mylearn/` 下**，不散落到其它目录。
3. 每次学习问答 → **生成一个独立的 `.md` 文件**，而不是只在对话里回答。
4. 画图统一用 **Mermaid**（时序图 / 类图 / 流程图等），要求清晰、直观、能一眼看懂。

## 工作流程

1. **定位代码**：用 `rg` / `read` 找出与问题相关的源码（文件 + 行号）。先读懂再输出。
2. **选一个样例数据**：构造一个最小但完整的真实例子（输入 + 期望输出），它是全文的「主线」。
3. **画时序图**：按样例数据，把调用链从上到下画出来，每个关键步骤标注该样例数据此刻的取值。
4. **画数据结构图**：用 classDiagram 表达核心对象及其关系，字段与源码对应。
5. **写代码走读**：把样例数据沿着源码逐段解释，标注 `file:line`。
6. **写 Summary**：在文件开头写「原始问话（逐字引用）+ 3~5 句答案总结」，见下节硬性要求。
7. **落盘**：写到 `mylearn/` 下的新 `.md` 文件（命名见下）。
8. **对话里回一句摘要**：给出 Summary（原始问话 + 3~5 句答案）+ 生成的文件路径，正文以文件为准。

> 不要在 `mylearn/` 之外创建任何文件；不要改 `.gitignore` 等已跟踪文件（需要忽略产物时用本地 `.git/info/exclude`）。

## 输出文件的硬性要求（四条缺一不可）

1. **Summary（放在正文最前面）**：文件标题下第一节必须是 `## 0. Summary`，包含两部分：
   - **原始问话**：**逐字引用**用户这次的原话（含口语、错别字、代码片段、行号引用），用引用块或 `**原始问话**：` 前缀，不要改写成"问题概述"。
   - **答案总结**：**3~5 句话**（不多不少）说清「是什么 / 为什么这样设计 / 怎么用 / 结论与关键数据」。允许带 1~2 个关键数值或 `file:line`，但不要展开成段落。
   - Summary 必须能**脱离正文独立读懂**；对话里的回复也要包含同样的这两部分。
2. **时序图（Sequence Diagram）**：讲程序代码流程时，必须用 Mermaid `sequenceDiagram` 把执行链路画出来。
3. **核心数据结构 / 核心数据对象**：必须显式列出（名称、职责、关键字段、定义位置），并用 `classDiagram` 表达关系。
4. **样例数据贯穿**：画时序图 / 对象图 / 流程图时，**必须**用一个具体样例数据把它串起来，不能泛泛而谈。
   - 先给出样例（表、值、SQL、期望结果等），后面每张图都复用同一份数据。
   - 图里的消息、字段、分支都要带上这个样例的真实取值。

详细模板见 `references/answer-template.md`，Mermaid 用法见 `references/mermaid-cheatsheet.md`。

## 文件命名与归档

- 目录：仓库根目录 `mylearn/`
- 文件名：`YYYYMMDD-HHmmss-<slug>.md`
  - `<slug>`：问题主题的短横线小写英文/拼音，如 `physical-plan-seq`、`binder-walk`。
  - 时间取当前本地时间，保证唯一且可排序。
- 每新增一个文件，**在 `mylearn/README.md` 的「目录」里追加一行**（时间 + 一句话 + 相对链接）。
- 若 `mylearn/` 不存在则创建；`README.md` 不存在则按 `references/answer-template.md` 末尾的索引格式创建。

## 输出语言

- 默认使用用户提问的语言（通常是中文），术语保留英文原名（如 `PhysicalOperator`、`Binder`）。
- 代码引用用 `文件:行号` 标明，便于回查。

## 图表质量要求

- 时序图参与者默认不超过 ~10 个；过多就按阶段拆成多张图。
- 消息文字优先用「动词 + 样例值」，例如 `execute(chunk=[a=1,b=2])`。
- 图与文字要一一对应；图里出现的步骤，正文要能对上。
- 宁可多一张小图，也不要一张谁都看不清的大图。

## 反例（不要这样）

- ❌ 文件开头没有 `## 0. Summary`，或把原始问话改写成"问题概述"而不是逐字引用。
- ❌ Summary 写成 6 句以上的长篇，或只有 1~2 句的敷衍。
- ❌ 只贴大段源码解释，没有时序图。
- ❌ 画图但用 `foo()`、`value1` 这种占位符，不接样例数据。
- ❌ 读代码时顺手改了两行逻辑「为了看清」——禁止。
- ❌ 回答只留在对话里，没有生成 `mylearn/*.md`。

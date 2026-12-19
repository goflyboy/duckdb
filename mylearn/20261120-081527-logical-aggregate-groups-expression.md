# `LogicalAggregate::groups` 里到底放的是什么：`GROUP BY year` 的 `groups.size()` 与 `Expression` 结构

## 0. Summary

**原始问话**（逐字引用）：

> @src/include/duckdb/planner/operator/logical_aggregate.hpp:37-38 ，类似  "SELECT year, SUM(val), COUNT(val), COUNT(*) FROM timeseries GROUP BY year ORDER BY year" 这里的groups的size是不是1，也就是 "GROUP BY year", 那这里的Expression是怎么表达，详细说明一下

**答案总结**：

① 是，`groups.size() == 1`（一个 GROUP BY 表达式一项，不是一列一项、也不是一组 grouping set 一项）。② 里面存的是**已绑定的** `Expression`（`duckdb::Expression` 基类），对 `GROUP BY year` 具体类型是 `BoundColumnRefExpression`，内容是 `ColumnBinding(scan.table_index, year 的列号)`，即指向下方算子的输出列。③ 只有 `GROUP BY year/10` 这种才是一个函数表达式树（`year` 仍是 `BoundColumnRefExpression` 作为子节点）；`GROUP BY (year, val)` 会被 `row` 展平成 2 项。④ 边界信息在 `grouping_sets`（`GROUP BY year` → `[{0}]`；`GROUP BY ()` → `[{}]` 即无分组），而 `RequiredTypes`/`GetColumnBindings` 用 `group_index` 给每个分组分配 `(group_index, i)`。⑤ 到了物理计划，`ExtractAggregateExpressions` 先把分组表达式投影出来并**改写为 `BoundReferenceExpression`**（`plan_aggregate.cpp:333-338`），这就是 `PhysicalPerfectHashAggregate::Sink` 里断言 `BOUND_REF` 的原因。

---

## 1. 样例数据（全文主线）

```sql
CREATE TABLE timeseries(year INT, val INT);
INSERT INTO timeseries VALUES (2023,10), (2023,NULL), (2024,5), (2024,7), (2025,3);

SELECT year, SUM(val), COUNT(val), COUNT(*) FROM timeseries
GROUP BY year ORDER BY year;
```

实测（`build/reldebug/duckdb`，`SET explain_output='all'` 的**未优化逻辑计划**）：

```
╭─ Aggregate ───┴───────────────╮
│ Groups: year                  │
│ Expressions: sum(val),        │
│              count(val),      │
│              count_star()     │
╰───────────────┬───────────────╯
╭─ Seq Scan ────┴───────────────╮
│ Table: memory.main.timeseries │
```

期望结果：

| year | sum(val) | count(val) | count(*) |
|---|---|---|---|
| 2023 | 10 | 1 | 2 |
| 2024 | 12 | 2 | 2 |
| 2025 | 3 | 1 | 1 |

对象取值（本文反复用）：

| 字段 | 取值 |
|---|---|
| `groups.size()` | `1` |
| `groups[0]` 的具体类型 | `BoundColumnRefExpression` |
| `groups[0]->GetReturnType()` | `INTEGER` |
| `groups[0]->binding` | `ColumnBinding(table_index=0, column_index=0)`（指向 Seq Scan 的 `year`） |
| `expressions.size()` | `3`（`sum` / `count(val)` / `count_star()`） |
| `grouping_sets` | `[{0}]`（一个集合，内含分组索引 0） |
| `group_index` | 例如 `1`（与 `aggregate_index` 不同，见 `GetColumnBindings`） |

---

## 2. 直接回答

### 2.1 `groups.size()` 是 1 吗？

是。`groups` 是 `vector<unique_ptr<Expression>>`（`src/include/duckdb/planner/logical_aggregate.hpp:37-38`），
**一个 GROUP BY 项 = 一个元素**，与「列数」「聚合函数个数」无关：

| SQL | `groups.size()` | `expressions.size()` | `grouping_sets` |
|---|---|---|---|
| `GROUP BY year` | 1 | 3（示例） | `[{0}]` |
| `GROUP BY year, val` | 2 | — | `[{0,1}]` |
| `GROUP BY (year, val)` | **2**（`row(...)` 被展平，实测 `Groups: year, val`） | — | `[{0,1}]` |
| `GROUP BY year/10` | **1**（一个函数表达式树） | — | `[{0}]` |
| `GROUP BY ()` | 0（实测走 `Ungrouped Aggregate`） | — | `[{}]` |
| `GROUP BY GROUPING SETS ((year),(val))` | 2 | — | `[{0}]`、`[{1}]`（两个集合） |
| 无 GROUP BY 的聚合 | 0 | — | 空/`[{}]` |

同名字面量会被去重：`GROUP BY 1, year` 里 `1` 先被 `ReplaceSelectRef` 换成 select-list 中的同一表达式，再进 `group_map`，
重复的会被替换成常量 `42` 后由优化器消掉（`src/planner/expression_binder/group_binder.cpp:86-96`）。

### 2.2 Expression 是怎么表达的？

分三层看 **`year`** 这个词：

```
ParsedExpression（解析树）        ColumnRefExpression("year")
        │  binder: binder.bind_context.BindColumn(...)
        ▼
Expression（已绑定）              BoundColumnRefExpression(
                                     alias="year", type=INTEGER,
                                     binding=ColumnBinding(table_index=0, column_index=0),
                                     depth=0)
        │  physical planner: ExtractAggregateExpressions
        ▼
Projection 输出列 + 引用           BoundReferenceExpression(type=INTEGER, index=0)   // BOUND_REF
```

- **逻辑层**：`groups[0]` 是 `BoundColumnRefExpression`，`ExpressionType::BOUND_COLUMN_REF`，
  通过 `ColumnBinding(table_index, column_index)` 指向**子算子输出**的第几列（`src/planner/table_binding.cpp:320` 处创建）。
  这也解释了为什么 `GetColumnBindings()` 用 `group_index` 而不是扫描算子的 `table_index`：
  聚合输出是 `(group_index, 0..groups.size()-1)`、`(aggregate_index, 0..n-1)`、`(groupings_index, i)`（`logical_aggregate.cpp:43-58`）。
- **表达式树**：`GROUP BY year/10` 时 `groups[0]` 是函数表达式（`BoundFunctionExpression` 除法），
  它的 child 才是 `BoundColumnRefExpression(year)`；`GetName()` 命中外层别名（实测 EXPLAIN 显示 `Groups: decade`）。
- **物理层**：`ExtractAggregateExpressions` 把每个 group 表达式塞进一个 `PhysicalProjection`，
  然后把 `groups[i]` 原地换成 `BoundReferenceExpression(type, 输出列序号)`（`src/execution/physical_plan/plan_aggregate.cpp:333-338`）。
  所以 `PhysicalPerfectHashAggregate::Sink` 里可以 `D_ASSERT(group->GetExpressionType() == ExpressionType::BOUND_REF)`（`physical_perfecthash_aggregate.cpp:105`）。

---

## 3. 核心数据结构

| 对象 | 职责 | 关键字段 | 定义位置 |
|------|------|----------|----------|
| `LogicalAggregate` | 逻辑层 GROUP BY 节点 | `group_index`、`aggregate_index`、`groups`、`expressions`、`grouping_sets`、`group_stats`、`grouping_functions` | `src/include/duckdb/planner/logical_aggregate.hpp:21` |
| `Expression`（绑定态基类） | 所有已绑定表达式的共同父类 | `GetReturnType()`、`GetExpressionType()`、`GetName()` | `src/include/duckdb/planner/expression.hpp` |
| `BoundColumnRefExpression` | 指向子算子输出列 | `binding`（`ColumnBinding`）、`depth` | `src/include/duckdb/planner/expression/bound_columnref_expression.hpp` |
| `BoundReferenceExpression` | 指向**本算子输入 chunk** 的列下标 | `index` | `src/include/duckdb/planner/expression/bound_reference_expression.hpp` |
| `ColumnBinding` | `(table_index, column_index)` 全局唯一列标识 | `table_index`、`column_index` | `src/include/duckdb/planner/column_binding.hpp` |
| `GroupingSet` | 一组分组索引（`GROUPING SETS`/`CUBE`/`ROLLUP`） | `set<ProjectionIndex>` | `src/include/duckdb/parser/group_by_node.hpp:18` |
| `GroupByNode`（解析层） | 解析后的分组信息 | `group_expressions`、`grouping_sets` | 同上 `:20` |
| `BoundSelectNode::groups` | 绑定阶段载体（与 `LogicalAggregate` 同构） | `group_expressions`、`grouping_sets` | `src/include/duckdb/planner/query_node/bound_select_node.hpp` |
| `GroupedAggregateData` | 物理聚合的公共数据 | `groups`（物理表达式）、`aggregates`、`group_types` | `src/include/duckdb/execution/operator/aggregate/grouped_aggregate_data.hpp` |

```mermaid
classDiagram
    class LogicalAggregate {
        +TableIndex group_index
        +TableIndex aggregate_index
        +vector~Expression~ groups      // [year] → 1 项
        +vector~Expression~ expressions // [sum, count(val), count_star] → 3 项
        +vector~GroupingSet~ grouping_sets // [{0}]
        +vector~BaseStatistics~ group_stats // [min/max of year]
        +GetColumnBindings()
        +GetGroupExpression(idx)
    }
    class Expression {
        <<abstract>>
        +GetReturnType() LogicalType
        +GetExpressionType()
    }
    class BoundColumnRefExpression {
        +ColumnBinding binding
        +idx_t depth = 0
    }
    class BoundReferenceExpression {
        +idx_t index = 0
    }
    class BoundFunctionExpression {
        +ScalarFunction function
        +vector~Expression~ children
    }
    class ColumnBinding {
        +TableIndex table_index = 0
        +ProjectionIndex column_index = 0
    }
    class GroupingSet {
        +set~ProjectionIndex~ indexes = {0}
    }
    LogicalAggregate "1" o-- "1..*" Expression : groups
    Expression <|-- BoundColumnRefExpression
    Expression <|-- BoundReferenceExpression
    Expression <|-- BoundFunctionExpression
    BoundColumnRefExpression --> ColumnBinding
    BoundFunctionExpression --> BoundColumnRefExpression : child(year)
    LogicalAggregate "1" o-- "*" GroupingSet : grouping_sets
```

关系速记：

- `groups[i]` ↔ `ColumnBinding(group_index, i)`（聚合输出第 i 列就是第 i 个分组键）。
- `groups[i]` ↔ `group_stats[i]`（一一对应，优化器据此判断能否用 perfect hash）。
- `grouping_sets` 里的索引**指向 `groups` 的下标**，不是列号。

---

## 4. 绑定阶段的时序（`GROUP BY year` → `BoundColumnRefExpression`）

```mermaid
sequenceDiagram
    autonumber
    participant SQL as SQL 文本
    participant TR as peg transformer
    participant BS as Binder::BindSelectNode
    participant GB as GroupBinder
    participant BC as BindContext/TableBinding
    participant BN as BoundSelectNode

    SQL->>TR: SELECT year, SUM(val), COUNT(val), COUNT(*) FROM timeseries GROUP BY year
    TR->>TR: AddGroupByExpression(ColumnRef("year"))
    Note over TR: group_expressions=[ColumnRef(year)]<br/>grouping_sets=[{0}]
    TR-->>BS: SelectNode(groups)
    BS->>BS: QualifyColumnNames → timeseries.year
    BS->>BS: group_map[ColumnRef(year)] = ProjectionIndex(0)   bind_select_node.cpp:595
    BS->>GB: GroupBinder.Bind(ColumnRef(year))                 :650
    GB->>BC: bind_context.BindColumn(timeseries.year)
    BC-->>GB: BoundColumnRefExpression(INTEGER, (0,0))         table_binding.cpp:320
    GB-->>BS: bound_expr
    BS->>BN: groups.group_expressions.push_back(bound_expr)     :673
    Note over BN: groups=[BOUND_COLUMN_REF(year→(0,0))]<br/>group_stats=[year: 2023..2025]
```

要点：

- 分组表达式**先绑定成对子算子的列引用**，此时还没有任何「下标偏移」，也不关心物理执行方式。
- `group_map` 用于 SELECT / HAVING / ORDER BY 里出现同样表达式时，直接改写成对分组列的引用
  （`src/planner/expression_binder/base_select_binder.cpp:20-38`：先 `TryBindGroup` 再分派）。
- 绑定完成后，`SELECT year` 中的 `year` 已被替换成 `BoundColumnRefExpression(group_index, 0)`
  —— 这就是聚合输出用 `group_index` 而不是扫描 `table_index` 的原因。

---

## 5. 物理化阶段的时序（`groups` 变成 `BOUND_REF`）

```mermaid
sequenceDiagram
    autonumber
    participant PPG as PhysicalPlanGenerator
    participant EA as ExtractAggregateExpressions
    participant PROJ as PhysicalProjection
    participant AGG as PhysicalPerfectHashAggregate

    PPG->>EA: op(LogicalAggregate{groups=[year]})
    EA->>EA: for group in groups:
    Note over EA: ref = BoundReferenceExpression(INTEGER, expressions.size())<br/>expressions.push_back(std::move(group))<br/>group = ref        plan_aggregate.cpp:333-338
    EA->>PROJ: Make<PhysicalProjection>([year, val], child=SeqScan)
    PROJ-->>AGG: 输出 #0=year, #1=val
    AGG->>AGG: groups=[BoundReferenceExpression(INTEGER, 0)]
    Note over AGG: Sink 中 D_ASSERT(group->GetExpressionType() == BOUND_REF)<br/>physical_perfecthash_aggregate.cpp:105
    AGG->>AGG: 之后 group_chunk.data[0].Reference(chunk.data[0])
```

顺带说明：`COUNT(*)` 在 `expressions` 里是 `count_star()`（无 child），`COUNT(val)` 的 child 也被同样改写成
`BoundReferenceExpression`；三者共享的 `val` 列只会被投影一次（`extract(..., share)`，`plan_aggregate.cpp:342-364`）。

---

## 6. 边界情况：`grouping_sets` 与空分组

| SQL | `groups` | `grouping_sets` | 结果 |
|---|---|---|---|
| `GROUP BY year` | `[year]` | `[{0}]` | 每组一行 |
| `GROUP BY GROUPING SETS ((year),(val))` | `[year, val]` | `[{0}], [{1}]` | 两组结果并起来 |
| `GROUP BY ROLLUP(year, val)` | `[year, val]` | `[{0,1}], [{0}], [{}]` | 逐级小计 + 总计 |
| `GROUP BY ()` | `[]` | `[{}]` | 实测 → `Ungrouped Aggregate`，恒 1 行 |
| 无 GROUP BY | `[]` | 空 | `PhysicalUngroupedAggregate` |

`PhysicalHashAggregate` 里有一处兜底：若构造时 `grouping_sets` 为空，就补一个「包含全部分组」的集合
（`src/execution/operator/aggregate/physical_hash_aggregate.cpp:139-145`），这是给程序化构造计划用的。

---

## 7. 常见误解

| 误解 | 实际 |
|---|---|
| `groups.size()` 等于「分组列数」 | 等于「GROUP BY 表达式个数」；`GROUP BY (a,b)` 也会展平成 2 项 |
| `groups[0]` 还是解析层的 `ColumnRefExpression` | 已是绑定态 `BoundColumnRefExpression`，带 `ColumnBinding` |
| `groups[0]` 的 `ColumnBinding.table_index` 是聚合自己的 `group_index` | 是**子算子**的 `table_index`（如 Seq Scan 的 0） |
| 物理算子里的 `groups` 还是 `BOUND_COLUMN_REF` | 已被 `ExtractAggregateExpressions` 换成 `BOUND_REF`（列下标） |
| `grouping_sets` 只在 `GROUPING SETS` 语法下才有值 | 普通 `GROUP BY year` 也有 `[{0}]` |
| `groups` 与 `expressions` 混用 | `groups`=分组键，`expressions`=聚合函数（`sum/count` 等） |

---

## 8. 附：本次实测用到的命令

```bash
build/reldebug/duckdb -no-agent -c "
  CREATE TABLE timeseries(year INT, val INT);
  INSERT INTO timeseries VALUES (2023,10),(2023,NULL),(2024,5),(2024,7),(2025,3);
  SET explain_output='all';
  EXPLAIN SELECT year, SUM(val), COUNT(val), COUNT(*) FROM timeseries GROUP BY year ORDER BY year;"
```

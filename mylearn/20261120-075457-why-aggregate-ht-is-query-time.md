# 为什么聚合哈希表要到 SELECT 时才建，而不是 INSERT 时建好？

> **疑问**：`PhysicalPerfectHashAggregate::Sink()` 在**查询**时才把 chunk 喂进完美哈希表，
> 为什么不在 INSERT 时就构造好？每次查询都重建，不是很慢吗？
> **结论**：因为这张哈希表**不是索引，而是"本次查询的临时汇总状态"**——它依赖本次查询的
> `GROUP BY` 键、聚合函数、`FILTER`、以及**事务可见性快照**，这些东西在 INSERT 时根本还不存在。
> 而"插入时确实预计算"的那部分（min/max 统计、压缩编码）是有的，正是它让完美哈希能被选中。
> 至于每次查询都建表：**建表成本是 `2^bits` 个槽的一次性初始化（默认 ≤4096 槽）**，
> 而"扫完所有行"是任何 GROUP BY 都必须付的成本，完美哈希只是把每行成本从"哈希+探测"降到"位运算+散布"。

---

## 0. Summary

**原始问话**（逐字引用）：

> 在跟踪代码的时候，我发现有一个疑问：为什么我们在执行 SELECT 查询的时候，才把 chunk Sink 过去进行索引，而不是在插入数据的时候做 chunk 的构造呢？没太理解。这么做会不会导致每次查询都做这个事情，性能不就很慢吗？这是我没理解的 /n PhysicalPerfectHashAggregate::Sink() 干的就是把这批 chunk 喂进完美哈希表（physical_perfecthash_aggregate.cpp:97 → ht->AddChunk 在 :127）。

**答案总结**：

① 这张哈希表**不是索引**，而是本次查询私有的临时汇总状态，所以无法在 INSERT 时建好。② 它依赖查询才能确定的 `GROUP BY` 键、聚合函数、`FILTER`，还依赖事务可见性快照（未提交行不能被别人看到）。③ INSERT 时真正预计算的是统计信息与压缩编码（`column_data.cpp:617` 的 `MergeStats`），它们只负责让优化器能选中完美哈希。④ 每次查询建表并不慢：初始化只花 `2^bits`（默认 ≤4096 槽，与表大小无关），而「扫全表」是聚合本身的固有成本。⑤ 实测 5M 行、1024 组：完美哈希 `0.013s` vs 强制普通 hash agg `0.031s`，约 2.3×。

## 1. 样例数据（两篇笔记共用的那份）

```sql
CREATE TABLE sales(region TINYINT, yr SMALLINT, amount BIGINT);
INSERT INTO sales VALUES
  (1,    2023, 10),
  (2,    2024, 20),
  (1,    2024,  5),
  (NULL, 2023,  7);

SELECT region, yr, sum(amount) FROM sales GROUP BY region, yr;
```

- 时序：先两条 INSERT（写入期），后一条 SELECT（查询期）——**两个阶段做的完全是两件事**。
- 完美哈希参数：`required_bits=[2,2]`、`total_groups=16`、`tuple_size` 只有 `sum` 的状态宽度。

---

## 2. 关键区分：两个"像索引"的东西，其实是两类对象

| | 写入期（INSERT）建立 | 查询期（SELECT）建立 |
|---|---|---|
| 对象 | `ColumnSegment` 统计、`TableStatistics`、压缩编码、（可选）ART 索引 | `PerfectAggregateHashTable` + `GlobalSinkState` |
| 生命周期 | **持久**（跟随表/行组，checkpoint 落盘） | **仅本查询**，查询结束即析构 |
| 内容 | 每列/每段的 `min/max`、字典/位压缩、B 树/ART 键值 | 每个分组的**聚合状态**（如 sum 的累加值） |
| 由谁触发 | `ColumnData::AppendData` → `MergeStats`（`src/storage/table/column_data.cpp:617`） | `PhysicalPerfectHashAggregate::Sink()`（`physical_perfecthash_aggregate.cpp:97` → `AddChunk` `:127`） |
| 是否依赖查询 | **不依赖**（只是数据的属性） | **完全依赖**（键、函数、FILTER、快照） |

```mermaid
classDiagram
    class ColumnSegment {
        +BaseStatistics stats      // 持久 min/max
        +CompressionFunction
        +AppendData()
    }
    class TableStatistics {
        +BaseStatistics column_stats
        +MergeStats(stats)         // 写入时合并
    }
    class ART {
        +Insert(key, row_id)       // 只有 CREATE INDEX 才有
    }
    class PerfectAggregateHashTable {
        +Value[] group_minima      // [1, 2023] 来自查询计划的 stats
        +idx_t[] required_bits     // [2, 2]
        +idx_t total_groups        // 16
        +bool[] group_is_set
        +AddChunk()
        +Scan()
    }
    class PerfectHashAggregateGlobalState {
        +mutex lock
        +unique_ptr ht
    }
    class PhysicalPerfectHashAggregate {
        +Sink(chunk)
        +Combine()
        +GetDataInternal()
    }
    ColumnSegment --> TableStatistics : 上卷统计
    TableStatistics ..> PerfectAggregateHashTable : 只读"借用" min/max（不共享内存）
    PhysicalPerfectHashAggregate --> PerfectHashAggregateGlobalState : 每次查询新建
    PerfectHashAggregateGlobalState --> PerfectAggregateHashTable : owns
```

> 注意箭头性质：`TableStatistics` 只是给完美哈希**提供 min/left bound 参数**（`group_minima`），
> 两者的内存、生命周期完全无关。聚合结果**从不写回表**。

---

## 3. 写入期到底算了什么（INSERT 时序）

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant CD as ColumnData/ColumnSegment
    participant TS as TableStatistics
    participant BM as BufferManager

    U->>CD: INSERT (1, 2023, 10)
    CD->>CD: AppendData → 写进 segment（可能压缩/字典编码）
    CD->>TS: target_stats.Merge(full_append_stats)   column_data.cpp:617
    Note over TS: region: min=1, max=2<br/>yr: min=2023, max=2024<br/>amount: min=5, max=20
    CD->>BM: 必要时 flush 到行组
    U->>CD: INSERT (2, 2024, 20) ...
    CD->>TS: 继续合并 min/max（只做 O(列数) 的边界合并）
    Note over CD,TS: 这里**不**按 GROUP BY 汇总，<br/>因为此时不知道将来会怎么分组
```

写入期只做"与查询无关"的事：编码、min/max、行组划分、可选的索引维护。**没有任何分组聚合**。

---

## 4. 查询期做了什么（SELECT 时序，接上一篇）

```mermaid
sequenceDiagram
    autonumber
    participant Q as 查询
    participant PP as 计划/优化器
    participant SC as 表扫描
    participant SNK as Sink(完美哈希)
    participant HT as 临时 HT(16 槽)
    participant OUT as Scan 输出

    Q->>PP: SELECT region, yr, sum(amount) ... GROUP BY region, yr
    PP->>PP: 读 TableStatistics → group_stats=[1..2, 2023..2024]
    PP->>PP: required_bits=[2,2], total_groups=16, 选 PERFECT_HASH_GROUP_BY
    PP->>SNK: GetGlobalSinkState()（此时才 new 出 HT）  physical_...cpp:89
    SNK->>HT: 初始化 16 个空聚合状态 + group_is_set=0
    SC-->>SNK: chunk size=4（4 行原始数据）
    SNK->>HT: AddChunk → gid=[5,10,6,1] → sum 累加
    Note over HT: 槽 5=10, 10=20, 6=5, 1=7
    Q->>SNK: GetDataInternal()
    SNK->>OUT: Scan 顺序取 4 个非空槽 → 反解键
    OUT-->>Q: (1,2023,10)(1,2024,5)(2,2024,20)(NULL,2023,7)
    Note over HT: 查询结束，HT 析构，内存释放
```

对比：`GetGlobalSinkState` 是**每次查询执行**调一次（`physical_perfecthash_aggregate.cpp:89`），
`PerfectHashAggregateGlobalState` 的构造函数里 `op.CreateHT(...)`（`:64`）——**表本身不持有它**。

---

## 5. 为什么不能在 INSERT 时算：六个硬理由（带反例）

| # | 理由 | 用样例数据说明 |
|---|---|---|
| 1 | **分组键是查询时才决定的** | 同一张 `sales`，下一条查询可能是 `GROUP BY yr`、`GROUP BY region`、`GROUP BY region, amount`，甚至加入 `JOIN`；INSERT 时无法预知要维护哪几套汇总 |
| 2 | **聚合函数也是查询时才定的** | 这次 `sum(amount)`，下次 `min(amount)`、`count(*) FILTER (WHERE amount>5)`、`avg`、`stddev`；每套状态布局（`tuple_size`）都不同 |
| 3 | **MVCC / 事务可见性** | INSERT 未提交时，它只在当前事务可见；另一个事务 `SELECT` 不应看到 `(1,2024,5)`。预先汇总进共享结构就得按 事务/快照 多版本化 + 支持回滚，复杂度爆炸 |
| 4 | **UPDATE / DELETE / rollback** | 改一行 `amount` 就要把旧值从对应组里"减掉"；`sum` 可以减，但 `min/max/count(distinct)` 根本无法"减"，只能重扫 |
| 5 | **组合爆炸 + 写放大** | 若把"N 列任意组合"的汇总都预建，写入时要更新 `2^N` 套结构；OLAP 表的写入吞吐会直接归零 |
| 6 | **收益为负** | 查询通常只跑一次，而写入是持续的；把成本从"读时一次"搬到"写时永远"，等于让 **每次写入都为可能永远不会发生的查询付费** |

一句话：**聚合是"读取视角"的派生数据，除非你显式建汇总表，否则没有唯一答案可以持久化。**

---

## 6. 性能账：每次查询都建表，真的慢吗？

### 6.1 建表成本是有上界的

| 成本项 | 量级 | 样例/默认值 |
|---|---|---|
| HT 初始化 | `O(2^total_bits × tuple_size)` | 样例 `16 × tuple_size`；默认 `perfect_ht_threshold=12` → 最多 `4096` 槽 |
| 每个 chunk 的 Sink | `O(chunk 行数)`，每行几次位运算 | 4 行 → 4 次 `(v-min+1)<<shift` + `+=` |
| Scan 输出 | `O(2^total_bits)` 顺序扫 | 16 次判断 |
| 扫描原始数据 | `O(表行数)`，**任何 GROUP BY 都要付** | 5,000,000 行 |

> 关键：**"扫全表"是聚合的固有成本，不是完美哈希引入的额外成本**；
> 哈希表初始化只跟"键的取值跨度"有关（≤4096 槽，几 KB～几十 KB，一次 memset 级别），
> 与表有多大**无关**。所以"每次查询都建表"≠"每次查询都做一次全表重算两遍"。

### 6.2 实测（本仓库 `build/reldebug/duckdb`，5M 行，1024 个分组）

```sql
CREATE TABLE t AS
  SELECT (i%32)::TINYINT a, ((i//32)%32)::SMALLINT b, i::BIGINT v
  FROM range(5000000) t(i);

-- 默认：选中 PERFECT_HASH_GROUP_BY（a,b 各 6 bits，共 12 bits）
SELECT count(*) FROM (SELECT a,b,sum(v) FROM t GROUP BY a,b);

-- 对照：SET perfect_ht_threshold=0 强制退回普通 HASH_GROUP_BY
```

| 跑法 | 第 1 次 | 第 2 次 |
|---|---|---|
| Perfect Hash（默认） | 0.013 s | 0.014 s |
| 普通 Hash Agg（threshold=0） | 0.031 s | 0.032 s |

**约 2.3×**，结果完全一致（都是 1024 个分组）。差距来自：完美哈希每行只做"减法+移位+或"再写一个连续槽位，
普通哈希要做 hash 计算 + 探测 + 冲突处理 + 可能扩容。这也是为什么优化器会花力气（`compress_aggregate.cpp`
把 `BIGINT` 键压成 `UTINYINT`）让更多查询落进完美哈希。

### 6.3 "chunk 构造"这个说法要拆开

- `DataChunk` 不是"为索引新建的数据结构"，而是**扫描算子复用的列式缓冲**（`STANDARD_VECTOR_SIZE=2048` 行/批）；
  它由 `Vector` 组成，底层内存反复复用，不是每批 new 一次。
- `Sink` 做的事是"把这块已有缓冲读一遍、写进 HT 的槽"，没有额外的"索引构造"。
- 真正"构造"的是 **HT 本身**，而它是**每次查询执行**（`GetGlobalSinkState` → `CreateHT`）创建的临时对象，
  查询结束随 `GlobalSinkState` 一起析构（`~PerfectAggregateHashTable` → `Destroy()`）。

---

## 7. 那什么情况下确实"插入时预计算"？

| 机制 | 插入时做什么 | 对聚合查询的作用 |
|---|---|---|
| 段/行组统计（`TableStatistics`，`column_data.cpp:617`） | 维护每列 min/max/null 计数 | 让优化器能选出 `PERFECT_HASH_GROUP_BY`、裁剪行组 |
| 压缩编码（dictionary / bitpacking …） | 按块编码写入 | 扫描时 IO/解码量更小 |
| 行组重排（`row_group_reorderer`） | 后台按列相关度重排行组 | 后续扫描的局部性更好 |
| ART 索引（仅 `CREATE INDEX` 后） | 维护键 → row_id 的 B 树/ART | **点查/JOIN 探测**，对 `GROUP BY` 聚合几乎无用（除非做 index scan + 排序聚合） |
| 手动汇总表 / 物化结果 | `CREATE TABLE agg AS SELECT ...`（DuckDB 本版**没有** `CREATE MATERIALIZED VIEW`，实测语法报错） | 想"插入时预聚合"就只能自己建表并负责刷新 |

---

## 8. 一句话总结

`Sink` 里的完美哈希表是**查询私有的临时汇总结构**，不是表索引：
它依赖本次查询的键、函数、`FILTER` 和事务快照，INSERT 时这些都不存在，所以无法预建；
而"每次查询都建"只花 `2^bits`（默认 ≤4096 槽）的初始化钱，真正的大头"扫全表"是聚合本身的固有成本，
完美哈希反而把这部分每行成本压到几次位运算（实测 5M 行、1024 组快约 2.3×）。
插入期真正预计算的是**统计信息与压缩编码**——它们正是让完美哈希能被选中的前提。

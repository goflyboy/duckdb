# Perfect Aggregate（Perfect Hash Aggregate）深度走读

> **问题**：深入分析 `src/execution/perfect_aggregate_hashtable.cpp:132-134`（`AddChunk` 入口）相关的类与业务。
> **一句话**：当分组键全是**小范围整数**（有 min/max 统计）且聚合函数没有 DISTINCT、支持 combine 时，
> DuckDB 用「**下标即组号**」的完美哈希表：组号直接由 `(value - min + 1) << shift` 算出来，
> 一张预分配的 `2^total_bits` 大小的定长数组存放所有组的状态，无哈希冲突、无链、扫描就是顺序遍历。
> **阅读时间**：2026-11-20 07:25　**源码改动**：无（只读）

---

## 0. Summary

**原始问话**（逐字引用）：

> @src/execution/perfect_aggregate_hashtable.cpp:132-134 请深入分析一下跟 Perfect Aggregate 相关的这几个类和相关业务，谢谢

**答案总结**：

① Perfect Hash Aggregate 适用于分组键全是小范围整数且函数无 DISTINCT、有 combine 回调的场景，组号直接由 `(v - min + 1) << shift` 算出，**下标即组号**。② 因此表里不存 key、无哈希冲突，构造时一次性预初始化 `2^total_bits` 个聚合状态（`total_groups = 1 << total_required_bits`，`perfect_aggregate_hashtable.cpp:24`）。③ 写入是「位运算算 gid + 散布更新」（可走 `AddChunkClustered` 快路径），输出是「顺序扫 `group_is_set` + 反解键」，样例 4 行落到 gid `{5,10,6,1}`。④ 代价是总位数必须 ≤ `perfect_ht_threshold`（默认 12 bits，描述写 bytes 实际按 bits），所以优化器会先用 `compress_aggregate` 把大整数键压小。

## 1. 样例数据（全文主线，所有图都用它）

```sql
CREATE TABLE sales(region TINYINT, yr SMALLINT, amount BIGINT);
INSERT INTO sales VALUES
  (1,    2023, 10),
  (2,    2024, 20),
  (1,    2024,  5),
  (NULL, 2023,  7);

SELECT region, yr, sum(amount) FROM sales GROUP BY region, yr ORDER BY region, yr;
```

期望结果（已用 `build/reldebug/duckdb` 实测）：

```
region | yr   | sum
1      | 2023 | 10
1      | 2024 |  5
2      | 2024 | 20
NULL   | 2023 |  7
```

计划（`EXPLAIN`，实测）：`Perfect Hash Group By`，`Groups: #0, #1`，`Aggregates: sum_no_overflow(#2)`。

推导出的实例参数（这是后面每张图的"真实取值"）：

| 参数 | region | yr | 合计 |
|------|--------|-----|------|
| stats `min..max` | `1..2` | `2023..2024` | — |
| `range = max - min + 2`（+1 NULL，+1 一索引） | `3` | `3` | — |
| `required_bits = RequiredBitsForValue(range)` | `2` | `2` | `4` |
| 位分配 `shift` | `4-2=2` | `2-2=0` | — |
| `total_groups = 1<<4` | | | `16` |

> `4 bits ≤ perfect_ht_threshold(默认 12)` 且 group 类型为整数、`sum` 有 combine 回调 → 允许 perfect hash。

---

## 2. 核心数据结构

| 对象 | 职责 | 关键字段 | 定义位置 |
|------|------|----------|----------|
| `LogicalAggregate` | 逻辑层 GROUP BY；携带 `group_stats`（选择 perfect hash 的依据） | `groups`、`expressions`、`grouping_sets`、`group_stats` | `src/include/duckdb/planner/operator/logical_aggregate.hpp` |
| `PhysicalPerfectHashAggregate` | 物理算子（sink+source），创建 HT、切分组/负载 chunk | `group_types`、`payload_types`、`aggregate_objects`、`group_minima`、`required_bits`、`filter_columns` | `src/include/duckdb/execution/operator/aggregate/physical_perfecthash_aggregate.hpp` |
| `PerfectAggregateHashTable` | 完美哈希表本体 | `addresses`、`required_bits`、`total_required_bits`、`total_groups`、`tuple_size`、`data`/`owned_data`、`group_is_set`、`group_minima`、`aggregate_allocator`、`clustered_state` | `src/include/duckdb/execution/perfect_aggregate_hashtable.hpp` |
| `BaseAggregateHashTable` | 与普通 hash agg 共用的底座：layout + 聚合过滤 | `layout_ptr`（`TupleDataLayout`）、`payload_types`、`filter_set` | `src/include/duckdb/execution/base_aggregate_hashtable.hpp` |
| `TupleDataLayout` | 一行 tuple 的内存布局（聚合状态偏移、行宽） | `GetRowWidth()`、`GetAggrOffset()`、`GetAggregates()` | `src/include/duckdb/common/types/row/tuple_data_layout.hpp` |
| `AggregateObject` | 单个聚合函数的执行期描述 | `function`、`child_count`、`payload_size`、`filter` | `src/include/duckdb/execution/operator/aggregate/aggregate_object.hpp:23` |
| `AggregateFilterDataSet` | 同一 chunk 上所有 `FILTER (...)` 只算一次 | `filtered_payload`、`filter_data` | 同上 `:73` |
| `ClusteredAggr` / `ClusteredAggrState` | 按 group 把本 chunk 的行聚成 run，供 clustered kernel 批量更新 | `GroupRun{state, sel, gid, count}`、`arena/slots/group_runs`、`all_clustered`、`retry_backoff` | `src/include/duckdb/common/clustered_aggregate.hpp:49`、`:126` |
| `PerfectHashAggregateGlobalState` / `LocalState` | 全局 1 个 HT、每个线程 1 个本地 HT + 两个复用 chunk | `ht`、`group_chunk`、`aggregate_input_chunk` | `src/execution/operator/aggregate/physical_perfecthash_aggregate.cpp:61`、`:73` |
| `PerfectHashAggregateState` | 扫描进度（顺序扫描的游标） | `ht_scan_position`、`scanned_slots` | 同上 `:148` |
| `RowOperations` | 对 tuple 里的聚合状态做 init/update/combine/finalize/destroy | `UpdateStates`、`UpdateStatesClustered`、`CombineStates`、`FinalizeStates` | `src/include/duckdb/common/row_operations/row_operations.hpp:42` |

```mermaid
classDiagram
    class PhysicalPerfectHashAggregate {
        +vector~LogicalType~ group_types
        +vector~LogicalType~ payload_types
        +vector~AggregateObject~ aggregate_objects
        +vector~Value~ group_minima   // [1, 2023]
        +vector~idx_t~ required_bits  // [2, 2]
        +unordered_map filter_columns
        +CreateHT(allocator, context)
        +Sink(chunk) / Combine() / GetDataInternal()
    }
    class PerfectHashAggregateGlobalState {
        +mutex lock
        +unique_ptr~PerfectAggregateHashTable~ ht
    }
    class PerfectHashAggregateLocalState {
        +unique_ptr~PerfectAggregateHashTable~ ht
        +DataChunk group_chunk
        +DataChunk aggregate_input_chunk
    }
    class PerfectAggregateHashTable {
        +Vector addresses
        +vector~idx_t~ required_bits   // [2, 2]
        +idx_t total_required_bits     // 4
        +idx_t total_groups            // 16
        +idx_t tuple_size
        +data_ptr_t data
        +unsafe_unique_array~bool~ group_is_set
        +vector~Value~ group_minima
        +unique_ptr~ArenaAllocator~ aggregate_allocator
        +ClusteredAggrState clustered_state
        +AddChunk(groups, payload)
        +Combine(other)
        +Scan(scan_position, result)
    }
    class BaseAggregateHashTable {
        #shared_ptr~TupleDataLayout~ layout_ptr
        #vector~LogicalType~ payload_types
        #AggregateFilterDataSet filter_set
    }
    class TupleDataLayout {
        +GetRowWidth() idx_t
        +GetAggrOffset() idx_t
        +GetAggregates() Aggregates
    }
    class AggregateObject {
        +BoundAggregateFunction function
        +idx_t child_count
        +idx_t payload_size
        +optional_ptr filter
    }
    class ClusteredAggrState {
        +bool all_clustered
        +idx_t n_clustered
        +TryBuild(clustered, group_ids, count) bool
    }
    class ClusteredAggr {
        +GroupRun[] group_runs
        +InitializeStates(get_state)
        +AdvanceStates(payload_size)
    }
    PhysicalPerfectHashAggregate --> PerfectHashAggregateGlobalState : 1 全局
    PhysicalPerfectHashAggregate --> PerfectHashAggregateLocalState : N 线程本地
    PerfectHashAggregateGlobalState --> PerfectAggregateHashTable : owns ht
    PerfectAggregateHashTable --|> BaseAggregateHashTable
    BaseAggregateHashTable --> TupleDataLayout : layout_ptr
    BaseAggregateHashTable --> AggregateObject : layout 内 aggregates
    PerfectAggregateHashTable --> ClusteredAggrState : clustered_state
    ClusteredAggrState ..> ClusteredAggr : TryBuild 填充
```

---

## 3. 谁在什么时候选用 Perfect Hash（业务入口）

```mermaid
sequenceDiagram
    autonumber
    participant OPT as statistics propagation
    participant LG as LogicalAggregate(region, yr, sum)
    participant PPG as PhysicalPlanGenerator
    participant PPHA as PhysicalPerfectHashAggregate

    OPT->>LG: group_stats = [region:1..2, yr:2023..2024]
    PPG->>PPG: CreatePlan(LogicalAggregate)  plan_aggregate.cpp:251
    PPG->>PPG: ExtractAggregateExpressions(...)（sum 变成 BoundReference）
    alt 有可分区扫描
        PPG->>PPG: CanUsePartitionedAggregate → PhysicalPartitionedAggregate（优先级更高）
    else
        PPG->>PPG: CanUsePerfectHashAggregate  plan_aggregate.cpp:133
        Note over PPG: groups 全是 INT/UINT 且非空<br/>stats 有 min/max（小整型无 stats 也可）<br/>range < 2^31，bits 累计 ≤ perfect_ht_threshold(12)
        PPG->>PPG: bits_per_group=[2,2] 合计 4 ≤ 12 ✔
        alt 有 DISTINCT 或函数无 combine 回调
            PPG->>PPG: 退回 PhysicalHashAggregate
        else 满足
            PPG->>PPHA: Make<PhysicalPerfectHashAggregate>(..., group_minima=[1,2023], required_bits=[2,2])
        end
    end
```

判定细节（`src/execution/physical_plan/plan_aggregate.cpp`）：

- `:133` `CanUsePerfectHashAggregate()`：`grouping_sets > 1` 或有 `grouping_functions` 直接 false。
- `:142-155` 只接受 `INT8..UINT64`；字符串/浮点/decimal 一律 false。
- `:158-175` 没统计信息时：只有 8/16 位整型可以"当作全范围"处理，其它类型放弃。
- `:225` `range >= INT32_MAX` 放弃；`:230` `range += 2`（+1 给 NULL，+1 让值从 1 开始）。
- `:236` 累计 bits 超过 `perfect_ht_threshold` 放弃 —— 该 setting 名字写 "bytes"，**实际当 bits 用**，默认 `12`（即最多 4096 组），可设 0..32（`src/main/settings/custom_settings.cpp:1392`）。
- `:241-247` 聚合里有 `DISTINCT` 或没有 `HasStateCombineCallback()` → 放弃（因为完美表需要能把本地表合并到全局表）。

> 相关业务：`src/optimizer/compressed_materialization/compress_aggregate.cpp` 会把 `BIGINT` 分组列压成
> `UTINYINT/USMALLINT` 并带上压缩后的 stats —— `EXPLAIN` 里那些 `__internal_compress_integral_utinyint(#1, 2023)`
> 就是它干的，**正是为了让更多查询落进 perfect hash**（否则 int64 全范围会把 bits 撑爆）。
> 另外 `src/execution/physical_plan/plan_limit.cpp:105` 会在 `LIMIT` 下把这个算子改写成 `PhysicalLimitedDistinct`
> （仅当 `2^bits > limit` 时才值得提前停扫）。

---

## 4. 执行阶段时序图（Sink → Combine → Scan）

```mermaid
sequenceDiagram
    autonumber
    participant P as Pipeline
    participant PPHA as PhysicalPerfectHashAggregate
    participant LS as LocalState.ht
    participant HT as PerfectAggregateHashTable
    participant RO as RowOperations

    P->>PPHA: Sink(chunk=[(1,2023,10),(2,2024,20),(1,2024,5),(NULL,2023,7)], size=4)
    PPHA->>PPHA: group_chunk ← Reference(#0,#1)；aggregate_input_chunk ← Reference(#2)
    PPHA->>LS: AddChunk(group_chunk, payload)   physical_perfecthash_aggregate.cpp:127
    LS->>HT: AddChunk(groups, payload)          perfect_aggregate_hashtable.cpp:133

    HT->>HT: memset(addresses, 0, 4*8)；current_shift=4
    HT->>HT: ComputeGroupLocation(region, min=1, shift=2)
    Note over HT: rows → gid 部分：1→+4, 2→+8, 1→+4, NULL→+0
    HT->>HT: ComputeGroupLocation(yr, min=2023, shift=0)
    Note over HT: rows → gid：+1, +2, +2, +1<br/>最终 gid = [5, 10, 6, 1]
    HT->>HT: filter_set.ApplyFilters(payload)（无 FILTER，空转）
    HT->>HT: AddChunkClustered(address_data, payload)   :179
    alt 可聚类（count≥128 且 TryBuild 成功）
        HT->>HT: ClusteredAggrState.TryBuild → runs: gid 5/6/10/1 各 1 行
        HT->>RO: UpdateStatesClustered(..., skip_addresses=all_clustered)
    else 不可聚类（本样例 4 行 < 128）
        HT->>HT: group_is_set[5]=group_is_set[10]=group_is_set[6]=group_is_set[1]=true
        HT->>HT: address_data[i] = data + gid*tuple_size
        HT->>RO: UpdateStates(sum, addresses=[5,10,6,1 号槽], payload.amount)
    end
    RO-->>HT: 槽 5 += 10，槽 10 += 20，槽 6 += 5，槽 1 += 7

    P->>PPHA: Combine()  （多线程时逐线程合并本地表）
    PPHA->>HT: 全局 ht.Combine(local_ht)  :231
    HT->>RO: 仅对 other.group_is_set[i] 为真的 i 调 CombineStates
    Note over HT: 本样例单线程 / 或每个 gid 只在一个本地表出现，合并后仍为 4 个槽

    P->>PPHA: GetDataInternal(chunk)  :174
    PPHA->>HT: Scan(scan_position=0, result)  :327
    HT->>HT: 顺序遍历 0..15，命中 {1,5,6,10} → 输出顺序 1,5,6,10
    HT->>HT: ReconstructGroupVector：gid=5 → region=(5>>2)&3=1, yr=5&3=1→2023
    HT->>RO: FinalizeStates → sum 落地
    RO-->>P: chunk=[(NULL,2023,7),(1,2023,10),(1,2024,5),(2,2024,20)]（天然按 gid 有序）
```

### 组号 → 行的位布局（本样例的真实取值）

```
gid 位（4 bit）:   [ region: 2bit ][ yr: 2bit ]
                       shift=2        shift=0

region=1   → adjusted=1 → 1<<2 = 4 ┐
yr=2023    → adjusted=1 →      +1   ┴→ gid 5  → data + 5*tuple_size
region=2   → adjusted=2 → 2<<2 = 8 ┐
yr=2024    → adjusted=2 →      +2   ┴→ gid 10
region=1   → 4 ┐
yr=2024    → +2 ┴→ gid 6
region=NULL→ 0 ┐        （NULL 不加偏移：0<<shift 仍是 0）
yr=2023    → +1 ┴→ gid 1
```

扫描时反向解包（`ReconstructGroupVectorTemplated`，`:274`）：`group_index = (gid >> shift) & mask`，
`0` 还原成 `NULL`，否则 `min + (group_index - 1)`。

| gid | 命中 | region 解包 | yr 解包 | 槽内 sum |
|-----|------|-------------|---------|----------|
| 1 | ✔ | `(1>>2)&3=0` → NULL | `1&3=1` → 2023 | 7 |
| 5 | ✔ | `(5>>2)&3=1` → 1 | `5&3=1` → 2023 | 10 |
| 6 | ✔ | 1 | 2 → 2024 | 5 |
| 10 | ✔ | 2 | 2 → 2024 | 20 |
| 其它 12 个槽 | ✘ | — | — | 空（被跳过） |

---

## 5. 代码走读（按 `perfect_aggregate_hashtable.cpp` 顺序）

### 5.1 构造：一次把所有槽都建好（`:12-61`）

```cpp
total_groups = (uint64_t)1 << total_required_bits;      // :24 → 16
clustered_state.all_clustered = AllAggregatesClustered(aggregate_objects_p);  // :27
layout_ptr->Initialize(std::move(aggregate_objects_p)); // :29 只有聚合状态，没有 hash/key 列
tuple_size = layout_ptr->GetRowWidth();                 // :30
owned_data = make_unsafe_uniq_array_uninitialized<data_t>(tuple_size * total_groups);  // :35
group_is_set = ...(total_groups); memset(..., 0, ...);   // :40-42
for (i in 0..total_groups) { 每 STANDARD_VECTOR_SIZE 个槽调用一次 RowOperations::InitializeStates }  // :44-58
```

要点：
- **不需要存 group key**（`grouping_columns` 只记数量，`:26`）：位置即组号，键靠 min+bits 反推。
- 状态是**一次性全量初始化**（16 个槽全 `InitializeStates`，含 NULL 的 0 号槽），
  代价是 `2^bits * tuple_size` 字节的固定内存，好处是运行期零分配、无冲突、无 rehash。
- `InitializeStates` 一次最多 `STANDARD_VECTOR_SIZE` 个地址，所以按批推送 `addresses`。

### 5.2 `AddChunk`：算 gid → 聚类或散布 → 更新聚合（`:133-176`）

1. `:136-139` 复用 `addresses` 向量，`memset` 清零：后面用 `+=` 累加，靠清零起步。
2. `:143-147` 从高位往低位分配 shift：**第一个分组列占最高位**（本例 `region` 在 bit2-3，`yr` 在 bit0-1）。
3. `ComputeGroupLocation`（`:91`）按 `PhysicalType` 分派到模板，模板里（`:64-89`）：
   `adjusted = (value - min) + 1`，非空才 `address_data[i] += adjusted << shift`；空值直接不加。
4. `:150` `filter_set.ApplyFilters(payload)`：本 chunk 上所有 `FILTER` 只算一次，各自切好 payload 切片。
5. `:151` `AddChunkClustered(...)`：快路径，成功就 `return`。
6. 慢路径 `:157-161`：`CheckGroupInRange`（`:126`，就是问题指向的 132-134 附近的那个函数入口区）防越界，
   置 `group_is_set[gid]`，把 gid 换成真实状态指针。
7. `:163-175` 逐聚合推进：`payload_idx` 按 `child_count` 前进，`addresses` 每个聚合后 `+= payload_size` ——
   因为同一行的不同聚合状态在 tuple 里是**连续排布**的，先让所有地址指向自己聚合的槽位，再统一更新。

### 5.3 聚类快路径 `AddChunkClustered`（`:179-228`）

- 只有 `total_groups < ClusteredAggr::MAX_GID_COUNT`（`2^45`）才尝试。
- `clustered_state.TryBuild` 把本 chunk 的 gid 切成「同组连续 run」（`GroupRun{gid, sel, count}`）；
  小 chunk（`< SAMPLE_SIZE=128`）或切分失败会**跳过并指数退避**（`retry_backoff`，`src/common/clustered_aggregate.cpp:309`），
  本样例 4 行直接走慢路径。
- 成功后 `clustered.InitializeStates([&](gid){ ... })` 把 gid 映射成 `data + gid*tuple_size`，顺带置 `group_is_set`。
- `skip_addresses = clustered_state.all_clustered`：若所有聚合都能按 run 批量处理（无 FILTER 且都有 `GetStateClusterUpdateCallback`），
  连每行的地址向量都不用维护；否则仍要把 gid 换成指针，并用 `combined_groups |= group` 做一次"越界位"检查再抛 `DataCorruptionException`。

### 5.4 `Combine`：多线程本地表合并（`:231-271`）

- 两张表 `total_groups`/`tuple_size` 必须一致（`D_ASSERT`）。
- 顺序遍历 `total_groups`，只对 `other.group_is_set[i]` 为真的槽收集 `(source, target)` 地址对，攒满一个
  `STANDARD_VECTOR_SIZE` 就 `RowOperations::CombineStates`（`src/common/row_operations/row_aggregate.cpp:126`，
  内部按 `layout.GetAggrOffset()` 逐个聚合调 combine 回调，允许破坏性合并）。
- `:266-269` 把 `other.aggregate_allocator` 移进 `stored_allocators`，再给它换一个新的 ——
  因为 string/list 类聚合的状态数据还住在源表的 arena 里，不能随 `other` 析构而释放。

### 5.5 `Scan`：顺序扫全表 + 反解键（`:327-357`）

- 从 `scan_position` 往后线性扫 `total_groups`，只取 `group_is_set` 为真的槽；凑满一批即 `break`（游标 +1 保证下批不重复）。
- `:349-354` 按 `grouping_columns` 逐个 `ReconstructGroupVector` 写回键列（`WriteNull` 处理 0 值）。
- `:356` `RowOperations::FinalizeStates(..., grouping_columns)` 直接把 payload 写到 `result.data[grouping_columns]` 之后。
- 副产品：**输出天然按 gid 升序**（本例 `1,5,6,10`），这对上层 `ORDER BY` 没有帮助（`SourceOrder()` 仍返回 `NO_ORDER`），
  但也意味着 `LIMIT` 时"最前面的组"未必是业务上想要的组。

### 5.6 `Destroy`：只有存在状态析构器时才 slog（`:360-389`）

先扫一遍 `layout_ptr->GetAggregates()` 看有没有 `HasStateDestructorCallback()`；没有就直接返回（绝大多数 `sum/count/min/max` 走这条）。
有的话**遍历全部 `total_groups`**（注意：不看 `group_is_set`，因为状态可能已经初始化过），按批 `DestroyStates`。

---

## 6. 边界与坑（读这块代码时最容易踩的点）

1. **NULL 的组固定在 0**：`ComputeGroupLocationTemplated` 对空值不加偏移，所以 `(NULL, 2023)` 落到 `gid = 1` 而不是别的槽；
   反解时 `group_index==0` 才写 NULL（本例 `region=NULL, yr=2023` 是正确的，因为 year 部分仍非 0）。
2. **+1 是为了区分 NULL**：`adjusted = value - min + 1`，让"真实最小值"占 1 号位，0 号位专供 NULL；
   所以 `range += 2` 才是槽数上界。
3. **stats 决定一切**：`CanUsePerfectHashAggregate` 依赖 `group_stats`；统计过期/缺失会让大类型直接放弃（回退 `PhysicalHashAggregate`），
   而 `perfect_ht_threshold`（默认 12 bits = 4096 槽）是内存上限闸门 —— 描述里的 "bytes" 是历史措辞，实际按 bits 比较。
4. **预分配内存可能浪费**：`2^bits * tuple_size` 一次性买断；`bits` 由 min/max 的**跨度**决定，
   所以 `GROUP BY 1..100` 那种稀疏但跨度的键会白占槽位（也是为什么阈值默认只给 12 位）。
5. **`DataCorruptionException` 是护栏不是常规路径**：`CheckGroupInRange`（`:126`）在慢路径和聚类路径都调，
   一旦 `gid >= total_groups` 说明统计/压缩/类型转换有 bug，而不是用户数据问题。
6. **`Combine` 后源表被"掏空"**：`stored_allocators` 持有源 arena，源表被赋了新的空 arena，因此本地表之后**不能再用**。
7. **`SelectionVector sel`（header `:62`）目前未被使用**，是历史遗留字段（`grep sel` 只有构造）。
8. **聚类快路径与慢路径结果一致**，但 `skip_addresses=true` 时 `addresses` 内容不再有意义 —— 调试时别指望它。

---

## 7. 和其他聚合算子的关系

| 算子 | 何时用 | 与本篇的关系 |
|------|--------|-------------|
| `PhysicalUngroupedAggregate` | 无 GROUP BY | 不建表 |
| `PhysicalPartitionedAggregate` | 分区扫描 + 分组列恰好是分区键 | 判断**先于** perfect hash（`plan_aggregate.cpp:294`） |
| `PhysicalPerfectHashAggregate` | 小范围整数键（本篇） | 无哈希、定长数组 |
| `PhysicalHashAggregate` | 其它一切 | 真正的哈希表 + 链式冲突处理；共享 `BaseAggregateHashTable` 的 layout/filter 与 `ClusteredAggrState` |
| `PhysicalLimitedDistinct` | `SELECT g FROM t GROUP BY g LIMIT n` 且 `2^bits > n` | 由 perfect hash 计划改写而来（`plan_limit.cpp:105`） |

---

## 8. 一句话总结

`AddChunk` 把"分组键 → 槽位"从**哈希查找**退化成**位运算**：
`gid = Σ ((v - min + 1) << shift)`（NULL 记 0），槽位在构造时已全部初始化好聚合状态，
因此写入是"算下标 + 散布更新"，输出是"顺序扫 + 反解键"，代价是必须用统计信息把总位数压在
`perfect_ht_threshold`（默认 12 bits）以内，并且不支持 DISTINCT / 无 combine 回调的聚合。

# 02 - PostgreSQL 16 MVCC、VACUUM、表膨胀与 Visibility Map

> **实验环境**：PostgreSQL 16.15 (Docker, `block_size = 8192 B`)  
> **观测工具**：`pageinspect`、`pg_stat_user_tables`、`pgstattuple`、`pg_visibility`、`VACUUM VERBOSE`、`EXPLAIN (ANALYZE, BUFFERS)`  
> **覆盖实验**：HOT 更新与重定向、死元组堆积与页内剪枝、长事务阻塞 VACUUM、`VACUUM` vs `VACUUM FULL`、Autovacuum 触发与限速调优、膨胀估算与 `pgstattuple` 精确扫描、Visibility Map 机制

---

## 一、核心机制总览

1. **MVCC Append-Only 更新模型**：PostgreSQL 的 `UPDATE` 本质是 `DELETE + INSERT`（旧版本标 `xmax`，新版本写 `xmin`）。这让读写互不阻塞，但也带来了**死元组（Dead Tuples）堆积、索引写放大与表膨胀**三大副作用。
2. **HOT（Heap-Only Tuple）**：当 `UPDATE` **不修改任何被索引的列**且**当前页仍有足够空闲空间**时，新版本写在同页、不改任何索引；页内剪枝（On-Access Pruning）会把旧行指针改为 `LP_REDIRECT`（`lp_flags = 2`），指向新版本槽位。
3. **两级清理与回收边界**：
   - 普通 `VACUUM` 清理死元组与死索引条目，**把空间还给 FSM 供内部复用，一般不缩减磁盘文件**（不阻塞正常读写）；
   - `VACUUM FULL` 重写整张表换新物理文件，可归还磁盘给 OS，但全程持 **`AccessExclusiveLock`**，阻塞一切读写。
4. **快照水位线（`OldestXmin`）**：任何未提交的长事务（包括 `idle in transaction`）都会钉死全库/单表可回收水位线，导致死元组无法被 `VACUUM` 清除、VM 无法恢复。
5. **Visibility Map（VM）**：每页 2 bit（`all_visible` / `all_frozen`），既是 `VACUUM` 跳过干净页的加速开关，也是 **Index-Only Scan 免回表**的生命线。

---

## 二、可复现实验与实测数据

### 1. HOT 更新与高并发实测（E06 / E10）

- **单页 HOT 链（`t_chain`）**：同一行连续执行 3 次 HOT 更新并 `VACUUM` 后，`pageinspect` 显示：`lp1` 变为 `LP_REDIRECT (lp_flags=2)` 直接指向槽位 4，`lp2`/`lp3` 回收为 `LP_UNUSED`，`lp4` 为 `LP_NORMAL`。
- **`pgbench` 基准（scale=1，60s，`-c 4 -j 2`）**：共完成 **42,355 事务**（约 **706 TPS**，平均延迟 **5.66 ms**）。`pg_stat_user_tables` 显示热点余额更新几乎全走 HOT：
  - `pgbench_accounts`：40,523 / 42,355（**95.7%** HOT）
  - `pgbench_branches`：42,308 / 42,355（**99.9%** HOT）
  - `pgbench_tellers`：**100%** HOT

---

### 2. 死元组堆积、`VACUUM` 与 `VACUUM FULL` 对比（E08 / E16）

在 1,000 行测试表 `t_dead`（`autovacuum_enabled = off`）上连续执行 10 次全表更新：

| 阶段 | 堆表页数 | 总磁盘占用 | 观测现象 |
|---|---:|---:|---|
| 初始 1,000 行 | **5 页** | ~40 KB | 紧凑排布 |
| 1 次全表更新 | **9 页** | ~72 KB | 旧版本尚未回收，页数翻倍 |
| 10 次全表更新后 | **46 页** | **409,600 B** | `n_dead_tup = 9,511`（仅 627/10,000 走 HOT）；33 页全是死指针 |
| 普通 `VACUUM VERBOSE` | **46 页（不变）** | 409,600 B | 移除 1,063 死元组与 9,373 死指针，活跃槽位 10,615 → 2,186，空间交回 FSM 复用 |
| `VACUUM FULL` | **5 页** | **40,960 B** | 物理文件 `relfilenode` 从 `16517 → 16524`；并发 `SELECT` 直接导致 `VACUUM FULL` 阻塞等待 `AccessExclusiveLock` |

---

### 3. 长事务快照阻塞 `VACUUM`（E15b）

- 会话 B 开启 `BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;` 并执行一次查询（建立快照，固定 `backend_xmin`）后挂起不提交；
- 会话 A 更新 3 行后执行 `VACUUM VERBOSE`：输出显示 **3 dead row versions cannot be removed yet**，removable cutoff 精确等于会话 B 的 `backend_xmin`；
- 会话 B `COMMIT` 后再次 `VACUUM`：3 条死元组立即被清除。

---

### 4. Autovacuum 触发公式与限速调优（E18 / E19）

**触发条件实测（`t_av`，1,000 行，`threshold = 50`，`scale_factor = 0.2`，`naptime = 5s`）**：
$$\text{trigger\_threshold} = \text{threshold} + \text{scale\_factor} \times \text{reltuples} = 50 + 0.2 \times 1000 = 250$$

| 累计死元组 | 是否触发 | 关键发现 |
|---:|---|---|
| 249 | 否 | 判定为严格大于 `>`，而非 `>=` |
| 250 | 否 | `pg_stat_user_tables.n_dead_tup` 异步上报，临界点存在统计延迟 |
| 300 | **是** | 立即触发，`n_dead_tup` 归零，`last_autovacuum` 更新 |

**I/O 限速机制实测（`t_av2`，50,000 行全表更新后）**：
- `vacuum_cost_delay = 20ms`（默认限速）：`VACUUM` 耗时 **600 ms**，缓冲区命中 5,897 / 标脏 3 页，但 CPU 仅耗时 **0.01 s** —— **98% 的时间都在 `sleep`**（约 29 次休眠 × 20 ms ≈ 580 ms）。
- `vacuum_cost_delay = 0ms`（关闭限速）：后台 autovacuum 瞬间抢先清完，手动 `VACUUM` 耗时仅 **2 ms**。

---

### 5. 表膨胀估算 vs `pgstattuple` 精确扫描（E20 / E21）

在 10,000 行表 `t_bloat`（理论每行对齐后 `24 + 4 + 101 = 129 → 136 B + 4 B LP = 140 B`，每页 58 行，基线 **173 页**）上执行 5 次全表更新，膨胀至 **1,033 页（8,462,336 B）**：

```sql
-- 1. 基于 pg_class 目录的轻量估算
-- (1033 - 173) / 1033 = 83.3%

-- 2. 使用 pgstattuple 精确扫描全表
SELECT table_len, tuple_percent, dead_tuple_count, dead_tuple_percent, free_percent
FROM pgstattuple('t_bloat');
```

| 阶段 | `table_len` | `tuple_percent` | `dead_tuple_percent` | `free_percent` | 说明 |
|---|---:|---:|---:|---:|---|
| 5 次全表更新后（VACUUM 前） | 8,462,336 B | **15.24%** | **15.29%**（10,029 条） | **64.63%** | 页内剪枝已把更早的死版本转为 `free_space`；总膨胀 `dead + free ≈ 80%`，与目录估算 `83.3%` 吻合 |
| 普通 `VACUUM` 后 | **8,462,336 B** | 15.24% | **0.00%** | **83.06%** | 物理文件未缩容，死空间全部转为可复用空闲区 |
| 再 `INSERT` 10,000 行后 | **8,462,336 B** | **30.49%** | 0.00% | **66.53%** | **文件零增长！**证明 FSM 精准复用了 VACUUM 释放的页内空间 |

---

### 6. Visibility Map 与 Index-Only Scan 耦合（E22）

使用 `pg_visibility` 观察测试表 `t_vm`：
1. 新 `INSERT` 写入的页：`all_visible = f`（普通写入事务不会置位 VM）；
2. 执行 `VACUUM t_vm` 后：所有页 `all_visible = t`，堆页头 `pd_all_visible = t`；
3. 仅修改 Block 1 的 1 条元组：Block 1 的 `all_visible` 立刻清零为 `f`，其余 Block 0/2/3 仍为 `t`；
4. 查询 `EXPLAIN (ANALYZE, BUFFERS)` 走 `Index Only Scan`：
   - 全表 `all_visible = t` 时：**`Heap Fetches: 0`**（零堆页访问）；
   - 仅修改 Page 0 中的 **1 行**后，查询命中的 50 行全部退化为 **`Heap Fetches: 50`**（VM 是**页级粒度**，改 1 行废整页）。

---

## 三、生产踩坑与排障清单

1. **大表 Autovacuum 调优别去改全局 `naptime`**：默认 `scale_factor = 0.2` 在 1 亿行大表上意味着要攒够 **2,000 万死元组**才触发清理。正确做法是对热点大表做**表级覆盖**：调低 `autovacuum_vacuum_scale_factor`（如 `0.01` 或 `0.02`），同时调小 `autovacuum_vacuum_cost_delay` / 调大 `autovacuum_vacuum_cost_limit` 提高清理吞吐。
2. **线上严禁直接对活跃大表跑 `VACUUM FULL`**：全程 `AccessExclusiveLock` 会直接打挂业务。真要回收严重膨胀的磁盘空间，生产使用 **`pg_repack`**（在线重建，仅最后切表瞬间短锁）。
3. **监控长事务与 `idle in transaction`**：在 `pg_stat_activity` 盯紧 `backend_xmin` 长期不动的会话，并配置 `idle_in_transaction_session_timeout`，防止单个忘提交的连接拖垮整库 VACUUM 与表膨胀。
4. **生产慎用 `pgstattuple()`**：它会**顺序全表扫描**、逐行解包并污染 `shared_buffers`；日常巡检优先用基于目录的 SQL 估算或低开销的 `pgstattuple_approx()`。

---

## 四、高频原理问答

**Q1：为什么 MySQL InnoDB 的二级索引不需要 Visibility Map，而 PostgreSQL 需要？**  
A：InnoDB 二级索引页头存了 `PAGE_MAX_TRX_ID`，如果当前读视图比它新就直接判定整页可见，否则回聚簇索引配合 Undo Log 找历史版本。而 PostgreSQL 把 MVCC 版本信息（`xmin`/`xmax`）只存在堆表元组头里，索引条目里完全没有事务 ID，所以没有 VM 就永远无法在不回表的情况下判断索引条目是否对当前事务可见。

**Q2：为什么普通 `VACUUM` 跑完后表占用的磁盘空间没有变小？这算失败了吗？**  
A：不算失败，这是设计使然。普通 `VACUUM` 释放的是页内空间并登记到 FSM，供后续 `INSERT`/`UPDATE` 复用（实验 E21 再插 1 万行文件 0 增长已验证）。只有当表**尾部出现连续完全空页**且能拿到短暂排他锁时，普通 `VACUUM` 才会做尾部截断（truncate）归还 OS。

**Q3：为什么更新 `fillfactor` 调低也没法让某些 `UPDATE` 走 HOT？**  
A：走 HOT 必须同时满足两个硬条件：① 本页有空闲空间（`fillfactor` 管这一条）；② **被更新的列不能出现在该表的任何索引中**（包括普通索引、部分索引、表达式索引和 `INCLUDE` 非键列）。只要改了任意一个被索引的列，无论页内多空，PG 都必须插入新索引项，**绝对不可能走 HOT**。

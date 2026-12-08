# 03 - PostgreSQL 16 B-tree 索引解剖、Index-Only Scan 与特殊索引选型

> **实验环境**：PostgreSQL 16.15 (Docker, `block_size = 8192 B`)  
> **观测工具**：`pageinspect`（`bt_metap` / `bt_page_stats` / `bt_page_items`）、`pg_visibility`、`pg_stats`、`EXPLAIN (ANALYZE, BUFFERS)`  
> **覆盖实验**：E23–E24（B-tree 元页/树高/叶子页/去重）、E25–E26（Index-Only Scan 与写入期 VM 退化）、E27–E28（联合索引列顺序/高基数误区/排序消除/`BitmapAnd`）、E29–E32（部分索引/表达式索引/`INCLUDE` 覆盖索引/唯一索引与 `NULLS NOT DISTINCT`）

---

## 一、核心机制总览

1. **B-tree 物理结构与高扇出**：PG B-tree（v4）采用 Lehman-Yao Blink-tree 结构：Block 0 为元页（`bt_metap`），每个非最右页的 `itemoffset=1` 存 **High Key**（本页键上界），叶子页通过 `btpo_next` 双向链表串接。20 万行 `int` 索引仅 3 层（`level = 2`），点查固定读 **4 页**（3 索引页 + 1 堆页）。
2. **PG 13+ 叶子页去重（Deduplication）**：相同键值不再重复存多条索引项，而是合并成紧凑的 **Posting List**（1 份键 + 紧凑 TID 数组），大幅压缩低基数列索引体积。
3. **Index-Only Scan（IOS）的阿喀琉斯之踵**：IOS 的性能高度依赖 **Visibility Map（VM）**。在写密集表上，只要每页被改过哪怕 1 行，VM 就会整页失效，IOS 退化为逐行随机回表，反而比 `Bitmap Heap Scan` 慢数倍。
4. **联合索引与特殊索引的铁律**：
   - **等值列在前、范围/排序列在后**；多个等值列之间的顺序**不看高基数**，而看**单列查询复用率**；
   - **部分索引**缩体积但依赖精确谓词匹配（Generic Plan `$1` 会失效）；
   - **表达式索引**要求 `IMMUTABLE` 且建完必须 `ANALYZE` 才有 `pg_stats`；
   - **`INCLUDE` 非键列**不进非叶子页、不参与排序与唯一性、支持无 B-tree 算子类的类型，但**更新它依然会破坏 HOT**；
   - **软删除唯一性**首选部分唯一索引，而非 PG 15+ `NULLS NOT DISTINCT`。

---

## 二、可复现实验与实测数据

### 1. B-tree 树高演化、叶子页解剖与去重（E23 / E24）

**树高与页数增长（`t_btree(id int)`）**：

| 行数 | 总索引页 | `level`（0 起） | 结构构成 | 点查 `Buffers` |
|---:|---:|---:|---|---|
| 100 | 2 | 0 | 1 元页 + 1 根/叶页 | — |
| 1,000 | 5 | 1 | 1 元页 + 1 根页 + 3 叶子页（367 / 367 / 268 条） | — |
| 100,000 | 276 | 1 | 1 元页 + 1 根页 + 274 叶子页 | — |
| 200,000 | 551 | **2** | 1 元页 + 1 根页 + 2 中间页 + 547 叶子页 | **shared hit = 4**（3 索引 + 1 堆） |

**叶子页去重与懒清理（`t_leaf`）**：
- 插入 500 条相同 `id = 9999`：PG 13+ 自动压缩为 **3 个 Posting List**（222×1352 B、222×1352 B、7×64 B）+ 49 条未压缩项，大幅节省叶子页空间；
- `DELETE` 删除 1..100 行后，索引里 `dead_items` 仍为 0；执行一次 `Index Scan` 后触发 **Kill-Tuple** 标记，`dead_items` 变为 **100**（`dead = t`）；随后 `VACUUM` 物理回收，单页 `free_size` 从 808 B 增至 **2,808 B（+2,000 B）**。

---

### 2. Index-Only Scan 与写入期 VM 退化（E25 / E26）

测试表 `t_ios`（100,000 行，1,640 页，`user_id = 42` 共 200 行均匀分散在约 200 个不同堆页上），建覆盖索引 `idx_t_ios_cover (user_id, status, amount)` 后，仅更新 **2% 非索引列 `pad`**（`id % 50 = 0`，完全没碰 `user_id = 42`）：

| 阶段 | VM `all_visible` | `pg_class.relallvisible` | 执行计划 | `Heap Fetches` | `Buffers` | 耗时 |
|---|---:|---:|---|---:|---:|---:|
| `VACUUM ANALYZE` 后（干净态） | 1,640 / 1,640 | 1,640 | `Index Only Scan` | **0** | **4** | **0.054 ms** |
| 更新 2% 行后（未 `ANALYZE`） | **0 / 1,640** | **1,640（过时！）** | 被骗选 `Index Only Scan`（估算 cost=23.86） | **200** | **204** | **2.643 ms（慢 49 倍！）** |
| 执行 `ANALYZE`（未 `VACUUM`） | 0 / 1,640 | 0 | 切换 `Bitmap Heap Scan`（cost=571.26） | — | 203 | **0.348 ms（快 7.6 倍）** |
| 执行 `VACUUM` 后 | 1,673 / 1,673 | 1,673 | 恢复 `Index Only Scan` | **0** | **4** | **0.054 ms** |

> **核心结论**：随机分布的 2% 写入就能把全表 VM 全部清零（$1 - 0.98^{60} \approx 70\%$ 以上，间隔 50 行更是 100% 命中每页）。此时过时的 `relallvisible` 会骗优化器继续走 IOS，导致逐行随机回表；更新统计后切换为按物理块号顺序读的 `Bitmap Heap Scan` 反而快了 7.6 倍。

---

### 3. 联合索引列顺序、高基数误区、排序消除与 `BitmapAnd`（E27 / E28）

测试表 `t_comp`（200,000 行，`cat` 1..100 低基数，`score` 1..1000 高基数，独立分布），索引总计 497 页：

| 测试场景 | 对比方案 | 执行计划 | `Buffers` | 耗时 | 结论 |
|---|---|---|---:|---:|---|
| **最左前缀** | `cat = 42`（2,000 行） on `(cat, score)` | `Index Only Scan` | **9** | 0.242 ms | 跳前导列查 10 倍更少的行，却扫了整棵索引树（495 叶子页） |
| | `score = 42`（200 行） on `(cat, score)` | `Index Only Scan`（全叶扫） | **496** | 2.091 ms | |
| **等值 + 范围** | `cat=42 AND score<=200` on `(cat, score)` | `Index Only Scan` | **5** | 0.118 ms | **等值列必须在范围列之前**（差 20 倍页数） |
| | 同查询 on `(score, cat)` | `Index Only Scan` | **102** | 0.745 ms | |
| **破除高基数迷信** | `cat=42 AND score=500` on `(score, cat)` | `Index Only Scan` | **4** | — | 双等值点查代价与页数**完全一致（cost=4.46, 4 页）**；等值列顺序由**单列查询复用率**决定，而非高基数 |
| | 同查询 on `(cat, score)` | `Index Only Scan` | **4** | — | |
| **排序消除 & `IN`** | `cat=42 ORDER BY score DESC LIMIT 10` | `Index Scan Backward` | **13** | 0.125 ms | `IN` 破坏全局有序性，被迫扫完所有匹配行再做 Top-N 堆排序 |
| | `cat IN (42,43) ORDER BY score DESC LIMIT 10` | `Bitmap Heap Scan + Sort` | **2,016** | 3.847 ms | |
| **混合排序方向** | `ORDER BY cat ASC, score DESC LIMIT 10` on `(cat, score)` | `Incremental Sort` | **2,008** | 9.482 ms | 一升一降无法靠倒扫消除，必须建显式 `ASC/DESC` 索引（快 **125 倍**） |
| | 同查询 on `(cat ASC, score DESC)` | `Index Scan` | **13** | **0.076 ms** | |
| **双单列 vs 联合** | `cat=42 AND score<=200` on `idx_cat + idx_score` | `BitmapAnd + Bitmap Heap Scan` | **439** | — | `BitmapAnd` 无法做 IOS，页数是联合索引（5 页）的 **88 倍** |

---

### 4. 四类特殊索引的实测边界（E29–E32）

#### (1) 部分索引（Partial Index，E29）
- **体积与速度**：20 万行表（95% `'completed'` / 5% `'pending'`）：全量 `(status, created_at)` 占 **7,872 kB**，部分索引 `(created_at) WHERE status = 'pending'` 仅占 **240 kB（小 32.8 倍）**。
- **失效陷阱**：`status <> 'completed'` 和 Prepared Statement 切到 **Generic Plan（`$1`）** 时，优化器无法静态证明谓词蕴含关系，直接退化为 `Parallel Seq Scan`（1,528 页 vs 4 页，慢 **382 倍**）。
- **两阶段 HOT 机制**：更新非匹配行（`'completed'`）的 `created_at` 列时，PG 表级 `hot_blocking_attrs` 依然阻止 HOT（`n_tup_hot_upd = 0`，被迫维护主键），但写入索引阶段逐行校验谓词，部分索引本身 **0 写入、体积 0 增长**。

#### (2) 表达式索引（Expression Index，E30）
- **查询加速**：`WHERE lower(email) = ...` 走 `idx_expr_lower_email` 耗时 **0.133 ms**，对比全表扫 **66.004 ms（快 496 倍）**。
- **两大硬约束**：
  1. 表达式必须 `IMMUTABLE`：`date_trunc('day', timestamptz)` 依赖会话 `TimeZone` 是 `STABLE` 会报错，需改写为 `date_trunc('day', created_at AT TIME ZONE 'UTC')`；
  2. **建完必须 `ANALYZE`**：表达式索引不会自动生成列统计，建完前优化器盲猜 `rows = 1000` 选了 `Bitmap Heap Scan`（cost=2044）；`ANALYZE` 后 `pg_stats` 出现 `n_distinct = 139, correlation = 1`，立刻切为 `Index Scan`（cost=61）。
- **JSONB 热字段提取**：`((payload->>'tier'))` 即使命中行分散在全部 2,857 个堆页，仍因省去 19.6 万次 JSONB 解析而比全表扫快 **19 倍**（3.538 ms vs 66 ms）。

#### (3) `INCLUDE` 覆盖索引（E31）
- **唯一性解耦**：`CREATE UNIQUE INDEX ... ON t_inc (email) INCLUDE (amount, status)` 只约束 `email` 唯一，同时让 `SELECT amount, status WHERE email = ...` 走 `Index Only Scan`（`Heap Fetches: 0`，**0.044 ms**）。
- **`pageinspect` 证明非叶子页截断**：对比 `(status, note)`（24 MB，**`level = 3`**，根页 `itemlen = 104 B` 携带 80 B `note`）vs `(status) INCLUDE (note)`（23 MB，**`level = 2`**，根页 `itemlen = 24 B` 仅留 `status`）——非键列绝不进入非叶子页，提高扇出、降低树高。
- **三大限制**：① 不能用于 `WHERE` 过滤或消除 `ORDER BY` 排序；② **更新仅在 `INCLUDE` 中的列依然会破坏 HOT**（实测更新未索引列 `loc` 走 HOT，更新 `INCLUDE` 列 `amount` 为非 HOT）；③ 优势是可携带无 B-tree 算子类的类型（如 `point`、`jsonb`）。

#### (4) 唯一索引与 `NULLS NOT DISTINCT`（E32）
- **默认 `NULLS DISTINCT` 陷阱**：`UNIQUE (email, deleted_at)` 会放行多条 `('alice@example.com', NULL)`，因为 `NULL <> NULL`。
- **PG 15+ `NULLS NOT DISTINCT` vs 部分唯一索引**：在 10 万行（95% 软删除）表上实测：
  - `UNIQUE (email, deleted_at) NULLS NOT DISTINCT`：**4,872 kB**
  - `UNIQUE (email) WHERE deleted_at IS NULL`：**216 kB（小 22.5 倍！）**
  - 选型结论：**软删除唯一性选部分唯一索引**；`NULLS NOT DISTINCT` 的主场是“`NULL` 代表全局默认配置 + 非空值各自唯一”（如 `UNIQUE NULLS NOT DISTINCT (tenant_id, env)`）。
- **约束 vs 索引与 `DEFERRABLE`**：
  - 唯一约束与底层唯一索引强绑定（无法单独 `DROP INDEX`）；`ON CONFLICT` 支持部分/表达式唯一索引（需完整匹配表达式键与 `WHERE` 谓词）；外键只能引用全量、非表达式、非延迟唯一索引/约束；
  - `DEFERRABLE INITIALLY DEFERRED` 可解决 `UPDATE seq = seq + 1` 的逐行“中途撞车”，代价是**失去 `ON CONFLICT` 冲突仲裁能力与外键引用能力**。

---

## 三、生产踩坑与排障清单

1. **线上大表加唯一约束的标准零停机两步法**：
   ```sql
   -- 错误：直接 ADD CONSTRAINT UNIQUE 全程持 ACCESS EXCLUSIVE 锁，阻塞所有读写！
   -- 正确：
   CREATE UNIQUE INDEX CONCURRENTLY uidx_orders_no ON orders (order_no);
   ALTER TABLE orders ADD CONSTRAINT uq_orders_no UNIQUE USING INDEX uidx_orders_no;
   ```
2. **清理“无用索引”时严禁误删 `idx_scan = 0` 的唯一索引**：`pg_stat_user_indexes.idx_scan` 只记查询扫描次数，不记 `INSERT/UPDATE` 的唯一性校验；任何 `indisunique = true` / `indisprimary = true` 索引都是数据完整性护栏，绝对不可删除。
3. **写密集表慎建大宽覆盖索引（尤其是把高频更新列放进 `INCLUDE`）**：不仅会破坏 HOT 导致写放大和膨胀，还会让 VM 长期接近 0，IOS 退化为大量随机堆读。
4. **不要把范围过滤列放进 `SELECT` 覆盖前的 `ORDER BY` 后面**：`WHERE a = 1 AND b > 10 ORDER BY c DESC` 无法用一条 `(a, b, c)` 同时加速 `b > 10` 和消除 `ORDER BY c DESC`，必须按业务选择性二选一：`(a, b)` 或 `(a, c DESC)`。

---

## 四、高频原理问答

**Q1：联合索引的列顺序是不是应该按“高基数列（区分度高）放最前面”？**  
A：这是常见误区。第一优先级永远是**等值列在前、范围/排序列在后**；而在多个等值列之间（如 `WHERE tenant_id = ? AND user_id = ?`），无论谁在前，B-tree 点查的 I/O 页数和代价都完全相同（E28 实测均为 4 页）。决定等值列顺序的正确标准是**工作负载的单列/前缀查询复用率**（谁常被单独查就把谁放前面）。

**Q2：为什么 `CREATE INDEX ... INCLUDE (col)` 和联合索引 `(k, col)` 占用的磁盘总大小差不多，但生产依然推荐 `INCLUDE`？**  
A：因为叶子页占了 B-tree 总容量的 95% 以上，两者叶子页都要存 `col`，所以总体积相近。`INCLUDE` 的真正价值有三点：① **不把 `col` 写进非叶子页**，提升扇出、降低树高（E31 实测根页条目从 104 B 降到 24 B，树高从 3 降到 2）；② **支持 `UNIQUE (k) INCLUDE (col)`**，既保证单列唯一又能走 Index-Only Scan；③ 允许携带没有 B-tree 算子类的类型（如 `point`、`jsonb`）。

**Q3：PostgreSQL 软删除表保证未删除用户 `email` 唯一，为什么不推荐 `UNIQUE (email, deleted_at)` 或 `UNIQUE NULLS NOT DISTINCT (email, deleted_at)`？**  
A：前者默认 `NULLS DISTINCT`，两条 `deleted_at IS NULL` 的活跃记录根本拦不住；后者虽然能拦住重复 `NULL`，但会把 90%–95% 已软删除的历史数据全部编进索引（E32 实测体积大 22.5 倍），既浪费内存又增加写入开销。最佳实践是建部分唯一索引：`CREATE UNIQUE INDEX ... ON users (email) WHERE deleted_at IS NULL;`。

# 01 - PostgreSQL 16 存储引擎基础：页布局、元组对齐与 TOAST

> **实验环境**：PostgreSQL 16.15 (Docker, `block_size = 8192 B`)  
> **观测工具**：`pageinspect`、`pg_relation_size`、`pg_table_size`、`pg_total_relation_size`  
> **覆盖实验**：空间统计与多 Fork 文件、Heap Page Header 演化、元组字节对齐与列重排、TOAST 压缩/切片与 18 字节外部指针解码

---

## 一、核心机制总览

1. **Slotted Page（槽位页）**：PostgreSQL 所有堆表页固定 8 KB（8192 B）。页头 24 B 之后，**行指针（Line Pointer, 4 B/条）从前向后增长（`lower`）**，**元组数据（Tuple）从后向前增长（`upper`）**，中间为空闲区；这种间接寻址让页内碎片整理无需修改外部索引里的 `ctid`。
2. **多文件结构（Multi-Fork）**：一张堆表除了主数据文件（`main`），还伴生 **FSM**（Free Space Map，空闲空间映射）、**VM**（Visibility Map，可见性映射）以及可选的 **TOAST 表及其索引**。
3. **字节对齐（Alignment Padding）**：PostgreSQL 严格按列的 `attalign`（`d`=8B、`i`=4B、`s`=2B、`c`=1B）对齐字段，**建表时的列定义顺序直接决定每行填充字节数与总页数**。
4. **TOAST（The Oversized-Attribute Storage Technique）**：单行总长度超阈值（默认约 2 KB）时，PG **先尝试行内压缩（`pglz`/`lz4`），压缩后仍放不下再切片移出主表**（每片约 1996 B），主表原位仅留一个 **18 字节外部指针**。

---

## 二、可复现实验与实测数据

### 1. 表的空间构成与辅助 Fork（`pg_*_size` 家族）

在 10 万行测试表 `t_size` 上拆解各组成部分：

```sql
SELECT pg_relation_size('t_size', 'main')  AS heap_bytes,
       pg_relation_size('t_size', 'fsm')   AS fsm_bytes,
       pg_relation_size('t_size', 'vm')    AS vm_bytes,
       pg_table_size('t_size')             AS table_bytes,
       pg_indexes_size('t_size')           AS index_bytes,
       pg_total_relation_size('t_size')    AS total_bytes;
```

**实测结果（`t_size`，100,000 行）**：

| 组成部分 | 实测字节数 | 页数（8 KB/页） | 作用说明 |
|---|---:|---:|---|
| `main`（堆表本体） | 14,131,200 B | 1,725 | 实际存放元组的主文件 |
| `fsm`（空闲空间映射） | 24,576 B | 3 | 树状近似位图，供写入快速定位可用空页 |
| `vm`（可见性映射） | 8,192 B | 1 | 每页 2 bit（`all_visible` / `all_frozen`），支撑 `VACUUM` 跳过与 Index-Only Scan |
| TOAST 表 / TOAST 索引 | 0 B / 8,192 B | 0 / 1 | 存在可 TOAST 列时即预建结构；未外置时表为 0 B，索引占 1 个元页 |
| `pg_table_size` | 14,172,160 B | 1,730 | `main + fsm + vm + toast（含 toast 索引）` |
| `pg_indexes_size` | 2,260,992 B | 276 | 该表上所有用户索引（含主键）之和 |
| `pg_total_relation_size` | 16,433,152 B | 2,006 | `pg_table_size + pg_indexes_size`（磁盘总占用的标准口径） |

---

### 2. Heap Page Header 与页内演化

使用 `pageinspect` 观察单页测试表 `t_hdr` 在 `INSERT → UPDATE → VACUUM` 三个阶段的页头变化：

```sql
SELECT lsn, flags, lower, upper, special, pagesize, prune_xid
FROM page_header(get_raw_page('t_hdr', 0));
```

**实测演化**：

| 阶段 | `lower` | `upper` | `special` | `flags` | `prune_xid` | 底层行为 |
|---|---:|---:|---:|---:|---:|---|
| 初始插入 | 36 | 8096 | 8192 | 0 | 0 | 页头 24 B + 3 条行指针（12 B）=`lower 36`；元组从页尾 8192 往前放到 8096 |
| `UPDATE` 1 行 | 40 | 8064 | 8192 | 0 | 43203 | 新增 1 条行指针（+4 B）与新版本元组（-32 B）；`prune_xid` 记录旧元组的 **`xmax`**，提示后续读操作可触发页内剪枝 |
| `VACUUM` 后 | 40 | 8096 | 8192 | 4 | 0 | 死元组空间回收，`upper` 回到 8096；`flags=4`（`PD_ALL_VISIBLE`）置位并同步 VM；`prune_xid` 清零 |

**关键页内字段速查**：
- `lsn`（Log Sequence Number）：最后一次修改该页的 WAL 日志位置，用于崩溃恢复（保证 WAL-before-data），并非事务回滚版本号。
- `lp_flags`（行指针状态）：`0` = `LP_UNUSED`（可复用空槽），`1` = `LP_NORMAL`（正常元组），`2` = `LP_REDIRECT`（HOT 重定向，指向同页新槽位），`3` = `LP_DEAD`（死指针，待 VACUUM 清理索引后回收）。

---

### 3. 元组对齐与列顺序优化

#### 实验 A：定长列交错排列 vs 按对齐宽度降序排列（100,001 行，数据完全相同）

```sql
CREATE TABLE t_a (a boolean, b bigint, c boolean, d bigint) WITH (autovacuum_enabled = off);
CREATE TABLE t_b (b bigint, d bigint, a boolean, c boolean) WITH (autovacuum_enabled = off);
```

| 表 | 列顺序 | 实测 `lp_len` | 对齐后每行总占（含 4B 行指针） | 理论每页行数 | 100,001 行实测页数 |
|---|---|---:|---:|---:|---:|
| `t_a` | `(bool, bigint, bool, bigint)` | **56 B** | `ceil8(56) + 4 = 60 B` | `floor((8192-24)/60) = 136` | **736 页** |
| `t_b` | `(bigint, bigint, bool, bool)` | **42 B** | `ceil8(42) + 4 = 52 B` | `floor((8192-24)/52) = 157` | **637 页** |

> **结论**：仅调整建表列顺序，**零代码改动节省 13.5% 的堆表空间与扫描 I/O**（637 vs 736 页）。元组头 23 B 后会补 1 B 到 24 B（8 字节对齐），每条元组尾部也会补齐到 8 字节边界（`MAXALIGN`），填充字节均为 `0x00`。

#### 实验 B：短变长类型（1B `varlena` 头）与对齐

| 表 | 列顺序 | `lp_len` | `t_data` 十六进制（`text='a'`, `int=1`） | 字节拆解 |
|---|---|---:|---|---|
| `t_c` | `(text, int)` | 32 B | `05 61 00 00 01 00 00 00` | `05`（短头：`0x05 >> 1 = 2B`）+ `61`（`'a'`）+ **`00 00`（2B 填充）** + `01000000`（`int=1`） |
| `t_d` | `(int, text)` | 30 B | `01 00 00 00 05 61` | `01000000`（`int=1`）+ `05 61`（短 `text` 仅需 1B 对齐，零填充） |

---

### 4. TOAST 压缩、切片与 18 字节外部指针解码

向 `t_toast (id int, body text)`（`id` 为 `plain`，`body` 为 `extended`）插入 3 条不同压缩率的数据：

```sql
CREATE TABLE t_toast (id int, body text) WITH (autovacuum_enabled = off);
INSERT INTO t_toast VALUES
  (1, 'hello'),
  (2, repeat('a', 10000)),
  (3, (SELECT string_agg(md5(g::text), '') FROM generate_series(1, 300) g)); -- 9600 B 不可压缩文本
```

| 行 | 数据内容 | `pg_column_size(body)` | 主表 `lp_len` | 底层存储行为 |
|---|---|---:|---:|---|
| 1 | `'hello'`（5 B） | 6 B | 34 B | 内联存储（1B 短头 + 5B 内容） |
| 2 | `repeat('a', 10000)`（10 KB 高度可压缩） | **125 B** | 153 B | **`pglz` 压缩后仅 125 B，直接留在主表，不进入 TOAST 表** |
| 3 | 9,600 B 随机 `md5`（不可压缩） | **9,600 B** | **46 B** | 压缩收益不足 → 移入专属 TOAST 表，切成 **5 个 chunk**：`1996, 1996, 1996, 1996, 1616 B`（`9600 mod 1996 = 1616`） |

#### 逐字节解码第 3 行的主表 `t_data`（小端序）

```text
03000000  0112  84250000  80250000  6c4b0000  6a4b0000
```

| 十六进制 | 长度 | 解码结果 | 含义 |
|---|---:|---|---|
| `03000000` | 4 B | `3` | `id = 3`（4B `int`） |
| `01 12` | 2 B | `0x01`, `0x12 (18)` | 外部指针标记 + `VARTAG_ONDISK`（表示总长 **18 字节 TOAST 指针**） |
| `84250000` | 4 B | `0x2584 = 9604` | `va_rawsize`（原始数据 9600 B + 4B varlena 头） |
| `80250000` | 4 B | `0x2580 = 9600` | `va_extinfo`（实际存储长度 9600 B，未压缩） |
| `6c4b0000` | 4 B | `0x4b6c = 19308` | `va_valueid`（TOAST 表中的 `chunk_id`） |
| `6a4b0000` | 4 B | `0x4b6a = 19306` | `va_toastrelid`（专属 TOAST 表的 OID） |

> **惰性解 TOAST（Lazy Detoasting）**：执行 `SELECT id FROM t_toast;` 时，主表元组不含大字段本体，PG **完全不会读取 TOAST 表页**；只有查询或过滤真正引用 `body` 时，才按 `(chunk_id, chunk_seq)` 回 TOAST 表拼装。

---

## 三、生产踩坑与排障清单

1. **磁盘容量监控别只看 `pg_relation_size()`**：它只返回主表 `main` 文件大小，漏掉了索引、FSM、VM 以及可能占绝大部分空间的 **TOAST 表**。完整口径必须用 `pg_total_relation_size()`，排查大字段膨胀时单独核对 `pg_relation_size(reltoastrelid)`。
2. **新表按对齐宽度降序排列定长列（8B → 4B → 2B → 1B），变长列放最后**：零成本即可换取 10%–20% 的存储与缓存收益；但对**已有数十亿行的线上存量表**，列重排需要 `VACUUM FULL` 或 `pg_repack` 重写全表，需审慎权衡重写代价与空间收益。
3. **TOAST 触发遵循“先压缩，后外置”**：并非所有超过 2 KB 的列都会进 TOAST 表。高冗余 JSON/日志压缩后往往直接留在主表；只有压缩后仍超阈值的不可压缩数据才会切分外置。
4. **杜绝 `SELECT *` 拉取无用大字段**：在列表页查询中显式只选业务需要的列，可以充分利用惰性解 TOAST，彻底避免额外的随机读与解压 CPU 开销。

---

## 四、高频原理问答

**Q1：PostgreSQL 为什么采用 Slotted Page（行指针数组 + 倒序元组），而不是将元组顺序紧挨着存放？**  
A：索引条目中存储的是 `ctid = (block_number, line_pointer_offset)`。如果直接存物理字节偏移，页内碎片整理（compaction）一旦移动元组，就必须更新全表所有索引。引入 4 字节行指针间接层后，页内整理只需修改 `lp_off`，外部索引 `ctid` 完全不变；同时也为 HOT 更新的 `LP_REDIRECT` 重定向提供了结构基础。

**Q2：相同的数据，为什么调整列顺序能节省 10% 以上磁盘空间？单页可放行数如何估算？**  
A：PG 严格按 `attalign` 做边界对齐，把 1B/2B 小列夹在 8B 大列之间会产生大量填充字节。单页可放行数公式：`floor((8192 - 24) / (ceil8(24 + 列数据含对齐长度) + 4))`，其中页头 24 B、元组头对齐后 24 B、每行末尾按 8 B 对齐、行指针 4 B。

**Q3：PostgreSQL 的 TOAST 机制是如何工作的？**  
A：由于 PG 单页 8 KB 且不支持单行跨页，当单行总大小超过 `TOAST_TUPLE_THRESHOLD`（约 2 KB，保证每页至少容纳 4 行）时触发 TOAST。PG 先对最大的 `extended` 列尝试行内压缩；若压缩后整行仍超阈值，则将该列按约 1996 B 切片写入该表专属的 `pg_toast` 表，并在主表原位留下 18 B 外部指针。查询不访问该列时不触发任何 TOAST 页读取。

# pg-internals-lab

> PostgreSQL 16 内核机制可复现实验集：基于 `pageinspect`、`pg_visibility`、`pgstattuple` 与 `EXPLAIN (ANALYZE, BUFFERS)`，用一手实测数据验证存储引擎、MVCC/VACUUM、B-tree 索引与查询优化器行为。

---

## 实验环境

所有实验均在本地 Docker **PostgreSQL 16.15** 容器中完成，实验表默认关闭 `autovacuum` 以隔离后台噪声，确保每一组页数、字节布局和缓冲区统计均可复现。

```bash
# 启动实验环境
docker run -d --name my-pg \
  -e POSTGRES_USER=myuser \
  -e POSTGRES_PASSWORD=mypass \
  -e POSTGRES_DB=mydb \
  -p 5432:5432 \
  postgres:16

# 安装观测扩展
docker exec -it my-pg psql -U myuser -d mydb -c "
CREATE EXTENSION IF NOT EXISTS pageinspect;
CREATE EXTENSION IF NOT EXISTS pg_visibility;
CREATE EXTENSION IF NOT EXISTS pgstattuple;
"
```

---

## 核心实测亮点（Highlights）

| 主题 | 实测现象与量化结果 | 对应笔记 |
|---|---|---|
| **元组对齐与列顺序** | 10 万行完全相同的数据，仅将 `(bool, bigint, bool, bigint)` 调整为 `(bigint, bigint, bool, bool)`，堆表从 **736 页降至 637 页（直接省 13.5% 空间与 I/O）** | [M1: 存储、页布局与 TOAST](notes/01-storage-page-toast.md) |
| **TOAST 先压缩再外置** | 10 KB 重复文本被 `pglz` 压至 **125 B** 后直接留在主表；9.6 KB 不可压缩随机文本切片为 **5 个 chunk（4×1996 + 1616 B）**，主表仅留 **18 B 外部指针** | [M1: 存储、页布局与 TOAST](notes/01-storage-page-toast.md) |
| **Page Header 演化** | `pageinspect` 观测 `INSERT → UPDATE → VACUUM`：`lower`/`upper` 相向增长、`prune_xid` 记录旧版本 `xmax`、`VACUUM` 后 `flags=4` (`PD_ALL_VISIBLE`) 置位 | [M1: 存储、页布局与 TOAST](notes/01-storage-page-toast.md) |

---

## 目录与进度

- [x] **[01 - 存储引擎基础：页布局、元组对齐与 TOAST](notes/01-storage-page-toast.md)**（E01 / E09 / E11 / E12 / E13）
- [ ] **02 - MVCC、更新链、VACUUM 膨胀与 Visibility Map**（实验已完成 E08–E22，整理中）
- [ ] **03 - B-tree 索引解剖、Index-Only Scan 与特殊索引选型**（实验进行中 E23–E40）
- [ ] **04 - 执行计划、统计信息与优化器代价模型**（计划中 E41–E55）
- [ ] **05 - 事务隔离级别、锁机制与并发控制**（计划中 E56–E65）
- [ ] **06 - WAL、Checkpoint、内存管理与崩溃恢复**（计划中 E66–E75）

---

## 笔记结构约定

每篇模块笔记统一按以下 4 个部分组织：
1. **核心机制总览**：提炼底层原理与关键数据结构；
2. **可复现实验与实测数据**：给出最小复现 SQL 与真实运行结果；
3. **生产踩坑与排障清单**：总结常见误区与线上可落地的诊断口径；
4. **高频原理问答**：面向工程复盘与技术面试的精炼总结。

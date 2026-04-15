# 阶段 5 — 数据库与数据建模

> 周期：4 ～ 6 周（可与阶段 4 并行）
> 前置：阶段 4 部分内容
> 目标：能独立设计关系型数据库、分析与优化 SQL、选型合适的 NoSQL 方案。

---

## 子文档索引

| # | 主题 | 文档 |
|---|------|------|
| 5.1 | SQL 基础 | [01-sql-basics.md](./01-sql-basics.md) |
| 5.2 | 索引 | [02-indexes.md](./02-indexes.md) |
| 5.3 | 事务与隔离级别 | [03-transactions.md](./03-transactions.md) |
| 5.4 | 数据建模 | [04-modeling.md](./04-modeling.md) |
| 5.5 | 查询优化与 EXPLAIN | [05-query-optimization.md](./05-query-optimization.md) |
| 5.6 | 数据库迁移 | [06-migrations.md](./06-migrations.md) |
| 5.7 | NoSQL 与专用数据库 | [07-nosql.md](./07-nosql.md) |

---

## 一、学习目标

- 精通 SQL（含窗口函数、CTE、复杂 JOIN）
- 掌握索引原理与优化方法
- 能设计满足业务需求的 Schema（范式 + 反范式权衡）
- 熟练使用 Redis 解决常见场景
- 了解 NoSQL 家族适用边界

---

## 二、关系型数据库（核心，3 周）

### 2.1 选型：PostgreSQL 优先

| 维度 | PostgreSQL | MySQL |
|------|-----------|-------|
| 功能丰富 | ✅ JSONB / 窗口函数 / CTE / 物化视图 | 中等 |
| 标准合规 | ✅ 更贴近 SQL 标准 | 有差异 |
| 扩展性 | ✅ 丰富扩展（PostGIS、pgvector） | 较少 |
| 国内生态 | 近年增长快 | 传统主流 |

**建议**：新项目选 PostgreSQL，国内接手老项目大概率是 MySQL，二者都要会。

### 2.2 SQL 必学

**基础**
- DDL：`CREATE / ALTER / DROP TABLE`
- DML：`INSERT / UPDATE / DELETE`
- DQL：`SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY ... LIMIT`
- 聚合函数：`COUNT / SUM / AVG / MAX / MIN`
- JOIN：INNER / LEFT / RIGHT / FULL / CROSS / SELF

**进阶**
- 子查询（标量、相关、EXISTS）
- CTE（`WITH` 子句）与递归 CTE
- 窗口函数：`ROW_NUMBER / RANK / DENSE_RANK / LAG / LEAD / SUM() OVER (PARTITION BY ...)`
- UNION / INTERSECT / EXCEPT
- `CASE WHEN`、`COALESCE`、`NULLIF`
- 日期/时间函数（时区处理）
- JSON 操作（PostgreSQL JSONB / MySQL JSON）

**练习**
- [SQLZOO](https://sqlzoo.net/)
- [LeetCode SQL 50](https://leetcode.cn/studyplan/sql-free-50/)

### 2.3 索引原理（必须深入）

- B-Tree 索引结构与查找过程
- 聚簇索引 vs 非聚簇索引（InnoDB / PG 差异）
- 复合索引最左前缀原则
- 覆盖索引（Covering Index）
- 索引失效场景：
  - 对索引列做函数运算
  - 隐式类型转换
  - 前导模糊匹配 `LIKE '%xxx'`
  - OR 未全部走索引
- 索引的代价：写放大、空间占用
- 何时不建索引（小表、低选择性列、高频写表）

### 2.4 事务与隔离级别

- ACID 特性
- 隔离级别：
  - Read Uncommitted（脏读）
  - Read Committed（PG 默认，不可重复读）
  - Repeatable Read（MySQL 默认，幻读）
  - Serializable
- MVCC 原理（多版本并发控制）
- 锁：行锁、表锁、共享锁、排他锁、间隙锁
- 死锁检测与避免
- 乐观锁（version / ETag）vs 悲观锁（`SELECT FOR UPDATE`）

### 2.5 执行计划与优化

- `EXPLAIN` / `EXPLAIN ANALYZE`
- 读懂执行计划：Seq Scan / Index Scan / Bitmap / Hash Join / Nested Loop
- 慢查询日志配置与分析
- 统计信息与 `ANALYZE`
- 查询重写技巧
- 分页深翻页优化（keyset pagination）
- `N+1` 问题识别与解决（eager loading / DataLoader）

### 2.6 数据建模

- 三范式与反范式
- 主键策略：
  - 自增 ID（简单但易暴露业务量）
  - UUID v4 / v7（分布式友好）
  - 雪花 ID（有序 + 分布式）
- 常见字段规范：
  - `id` / `created_at` / `updated_at` / `deleted_at`
  - 时区统一 UTC
- 软删除 vs 硬删除权衡
- 多租户设计：独立库 / 独立 Schema / 共享表加 tenant_id
- 审计表与 CDC（变更数据捕获）

### 2.7 高级话题（了解即可）

- 读写分离、主从复制
- 分库分表（ShardingSphere、Vitess）
- 连接池（PgBouncer、HikariCP）
- 备份与恢复
- 全文检索：PostgreSQL tsvector / MySQL FULLTEXT

---

## 三、Redis（1 周）

### 3.1 数据结构
- String：缓存、计数器
- Hash：对象缓存
- List：消息队列、最近列表
- Set：标签、共同好友
- ZSet：排行榜、延迟队列
- Stream：轻量消息队列
- Bitmap / HyperLogLog / GEO（了解）

### 3.2 典型场景
- **缓存**：Cache-Aside 模式，TTL 设计
- **分布式锁**：`SET key value NX EX seconds`，注意锁续期（Redisson、redsync）
- **限流**：令牌桶、漏桶、滑动窗口
- **会话存储**
- **排行榜**（ZSet）

### 3.3 运维基础
- 持久化：RDB / AOF 及选择
- 主从复制、哨兵、Cluster 原理
- 内存淘汰策略：LRU / LFU / TTL
- 大 key / 热 key 问题

---

## 四、NoSQL 家族（了解，3 ～ 5 天）

| 类型 | 代表 | 适用场景 |
|------|------|----------|
| 文档型 | MongoDB | 灵活 Schema、嵌套文档 |
| 搜索引擎 | Elasticsearch / Meilisearch / Typesense | 全文检索、日志分析 |
| 列式/OLAP | ClickHouse / Doris | 分析型查询、大宽表 |
| 时序 | InfluxDB / TimescaleDB | 监控指标、IoT |
| 图 | Neo4j | 社交关系、推荐 |
| 向量 | pgvector / Milvus / Qdrant | RAG / 语义搜索 |

**原则**：关系型优先，有明确痛点再引入 NoSQL；不要为了技术炫而引入。

---

## 五、每周计划建议

| 周 | 主题 | 产出 |
|----|------|------|
| 1 | SQL 基础 + JOIN | 完成 LeetCode SQL 50 |
| 2 | 窗口函数 + CTE + 执行计划 | 3 个性能优化案例 |
| 3 | 索引原理 + 事务隔离 | 索引优化笔记 |
| 4 | 数据建模 + 迁移 | 完整业务库设计 |
| 5 | Redis 场景实战 | 分布式锁 + 限流 + 缓存 |
| 6 | NoSQL 选型 + ES 入门 | 搜索功能接入 |

---

## 六、产出清单

- [ ] 一份业务库设计文档（ER 图 + DDL + 迁移脚本）
- [ ] 3 个慢查询优化案例（含 EXPLAIN 前后对比）
- [ ] Redis 实战：缓存穿透 / 分布式锁 / 滑动窗口限流的实现
- [ ] SQL 50 题刷完
- [ ] 一份 PostgreSQL 与 MySQL 差异速查

---

## 七、自测清单

- [ ] 写出一个分组取 Top N 的 SQL（窗口函数）
- [ ] 解释 `EXPLAIN` 中 Seq Scan 变 Index Scan 如何触发
- [ ] 设计一个无限滚动分页（避免 OFFSET 大翻页）
- [ ] 说清 MVCC 与幻读解决机制
- [ ] Redis 分布式锁的 3 个坑（超时、续期、误删）

---

## 八、常见坑

1. **`SELECT *`**：返回过多列，覆盖索引失效。
2. **外键一刀切**：高并发场景下可能成为瓶颈（业界常见不建外键，业务层保证）。
3. **OFFSET 大分页**：百万数据翻页秒崩，必须用 keyset pagination。
4. **Redis 当数据库用**：没有持久化承诺前，关键数据不能只存 Redis。
5. **时区混乱**：一律 UTC 存，展示层转换。

---

上一阶段 ← [阶段 4 后端开发](../stage-4-backend/README.md)
下一阶段 → [阶段 6 工程化与 DevOps](../stage-6-devops/README.md)

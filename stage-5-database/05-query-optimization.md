# 5.5 查询优化与 EXPLAIN

> 目标：能看懂执行计划，定位慢查询并优化。

---

## 一、优化方法论

```
慢查询日志 → 定位 → EXPLAIN → 分析 → 优化 → 回归验证
```

先**测量**，再**优化**，最后**验证**。

## 二、慢查询日志

### PG
```conf
log_min_duration_statement = 200   # 超 200ms 记录
```

### MySQL
```conf
slow_query_log = ON
long_query_time = 0.2
```

### 看什么
- 频次 × 耗时 排序
- 用 `pg_stat_statements` / `pt-query-digest` 聚合

## 三、EXPLAIN ANALYZE

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders WHERE user_id = 42 AND status = 'paid';
```

输出关键字段：
- **Seq Scan**：全表扫（大表要警惕）
- **Index Scan**：索引扫描
- **Index Only Scan**：覆盖索引（最快）
- **Bitmap Index Scan**：多条件合并
- **Nested Loop / Hash Join / Merge Join**：连接方式
- **rows** 估算值 vs 实际值（差异大说明统计信息不准）
- **cost** 相对成本
- **Buffers** 缓存命中情况

### 命中索引的标志
- `Index Scan using idx_xxx`
- 不是 `Seq Scan`（或表很小）

## 四、常见优化手段

### 1. 加索引
看 WHERE / JOIN / ORDER BY 字段，按最左前缀建复合索引。

### 2. 覆盖索引
```sql
CREATE INDEX idx ON orders (user_id, status) INCLUDE (total, created_at);
```
查询只涉及索引列 → 避免回表。

### 3. 减少返回数据
```sql
SELECT id, name FROM users WHERE ...   -- 不要 SELECT *
LIMIT 20                               -- 总带上限
```

### 4. 改写查询
```sql
-- 慢：子查询反复执行
SELECT * FROM orders
WHERE user_id IN (SELECT id FROM users WHERE active = true);

-- 快：JOIN
SELECT o.* FROM orders o
JOIN users u ON u.id = o.user_id
WHERE u.active = true;
```

### 5. 避免 OFFSET 深翻页
```sql
-- 慢：扫过前 100000 行
SELECT * FROM posts ORDER BY id LIMIT 20 OFFSET 100000;

-- 快：用游标
SELECT * FROM posts WHERE id > ? ORDER BY id LIMIT 20;
```

### 6. 分析统计信息
```sql
ANALYZE orders;        -- 刷新统计
VACUUM ANALYZE orders; -- 回收 + 统计
```

大批数据变更后查询计划会错，需手动刷新。

### 7. 批量代替循环
```sql
-- ❌ N 次 INSERT
INSERT INTO logs VALUES (...);

-- ✅ 批量
INSERT INTO logs VALUES (...), (...), (...);
-- 或 COPY（PG）
```

### 8. 合适的数据类型
- VARCHAR vs TEXT（PG 无差别，MySQL 有差别）
- BIGINT vs INT
- JSONB 查询加 GIN

## 五、连接类型

| 类型 | 适合 |
|------|------|
| Nested Loop | 小表 + 索引 |
| Hash Join | 大表无序 |
| Merge Join | 两边都排序好 |

数据库自动选，不合适 → 检查索引、统计信息。

## 六、PostgreSQL 特有

### 并行查询
```sql
SET max_parallel_workers_per_gather = 4;
```
大表聚合可用。

### 表达式索引 / 部分索引
前面已述。

### CLUSTER
按索引物理重排（只做一次）：
```sql
CLUSTER orders USING idx_user_created;
```

## 七、MySQL 特有

### 覆盖索引看 `Extra: Using index`
### 不用索引看 `type: ALL`
```sql
EXPLAIN SELECT ...;
```
`type` 由好到坏：`const → eq_ref → ref → range → index → ALL`。

## 八、监控工具

- **pg_stat_statements**（PG）：聚合 SQL 统计
- **pg_stat_activity**：当前连接正在做什么
- **performance_schema**（MySQL）
- **pgHero / pganalyze**：可视化

## 九、经典优化案例

### 案例：COUNT(*) 慢
```sql
SELECT COUNT(*) FROM orders;   -- 全表扫
```
- 精确值：无解，或单独维护计数表（触发器）
- 估算值：`SELECT reltuples FROM pg_class WHERE relname = 'orders';`

### 案例：OR 低效
```sql
-- ❌ 两个不同列 OR，索引难用
WHERE email = ? OR phone = ?

-- ✅ UNION ALL
SELECT ... WHERE email = ?
UNION ALL
SELECT ... WHERE phone = ?
```

### 案例：LIKE 全模糊
```sql
WHERE name LIKE '%abc%'     -- 慢
```
→ 用全文索引（PG `tsvector` + GIN，MySQL FULLTEXT，或 Elasticsearch）。

## 十、动手

1. 造一张 100 万行表，写三条慢查询，用 EXPLAIN 各优化一次
2. 用 `pg_stat_statements` 找出 Top 10 慢查询
3. 把 OFFSET 分页改为游标分页，对比性能
4. 给 JSONB 字段建 GIN，测试查询提速

---

← 返回 [阶段 5 README](./README.md)

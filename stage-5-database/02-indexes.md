# 5.2 索引

> 目标：看得懂、建得对、调得动数据库索引。

---

## 一、索引是什么

数据库按列建立的**有序数据结构**（通常是 B+ 树），用空间换时间。

- 加速：`WHERE` / `JOIN` / `ORDER BY` / `GROUP BY`
- 代价：写变慢、占磁盘、占内存

## 二、类型

| 类型 | 场景 |
|------|------|
| B-Tree（默认） | 等值、范围、排序 |
| Hash | 等值（PG 内存 hash）|
| GIN | JSONB、全文、数组 |
| GiST | 地理、范围类型 |
| BRIN | 大表按顺序插入（时间序列） |
| 唯一 | 保证唯一性（也加速查询） |
| 部分 | 只对满足条件的行建索引 |
| 表达式 | 对函数/表达式建 |

## 三、创建

```sql
-- 普通
CREATE INDEX idx_users_email ON users (email);

-- 唯一
CREATE UNIQUE INDEX idx_users_email ON users (email);

-- 复合
CREATE INDEX idx_orders_user_status ON orders (user_id, status);

-- 部分索引
CREATE INDEX idx_users_active ON users (email) WHERE deleted_at IS NULL;

-- 表达式索引
CREATE INDEX idx_users_lower_email ON users (LOWER(email));

-- 并发创建（不锁表）
CREATE INDEX CONCURRENTLY idx_xxx ON ...;
```

## 四、复合索引最左前缀

索引 `(a, b, c)` 可服务：
- `WHERE a = ?`
- `WHERE a = ? AND b = ?`
- `WHERE a = ? AND b = ? AND c = ?`
- `WHERE a = ? ORDER BY b`

**不能**高效服务：
- `WHERE b = ?`（没 a）
- `WHERE a = ? AND c = ?`（跳了 b，c 无法利用索引有序）

### 列顺序原则
- 等值列放前
- 高选择性列靠前
- 范围列放后（范围列之后的列用不上索引有序）

## 五、什么时候索引失效

```sql
-- ❌ 函数作用在列上
WHERE LOWER(email) = 'a@b.com'
-- ✅ 用表达式索引，或改查询

-- ❌ 隐式类型转换
WHERE phone = 13800000000   -- phone 是 VARCHAR
-- ✅ WHERE phone = '13800000000'

-- ❌ 前缀模糊
WHERE name LIKE '%abc%'
-- ✅ LIKE 'abc%' 可用；全模糊用全文索引

-- ❌ NOT / <>
WHERE status <> 'paid'
-- 改为 IN 或部分索引

-- ❌ OR 不同列
WHERE a = 1 OR b = 2
-- 拆成 UNION ALL
```

## 六、EXPLAIN 入门

```sql
EXPLAIN ANALYZE
SELECT * FROM orders WHERE user_id = 42 AND status = 'paid';
```

看什么：
- **Seq Scan**（全表扫）→ 大表性能差
- **Index Scan** → 用上了索引
- **Index Only Scan** → 覆盖索引（最好）
- **Rows** 估算 vs 实际（差异大 → 统计信息过时，`ANALYZE` 刷新）
- **cost** 相对值，越小越好

### 覆盖索引
查询所需列都在索引中，无需回表：
```sql
CREATE INDEX idx ON orders (user_id, status) INCLUDE (total);
SELECT total FROM orders WHERE user_id = 42 AND status = 'paid';
```

## 七、常见场景索引设计

| 场景 | 索引 |
|------|------|
| 按邮箱登录 | `UNIQUE (email)` |
| 用户订单列表 | `(user_id, created_at DESC)` |
| 软删除过滤 | 部分索引 `WHERE deleted_at IS NULL` |
| 时间范围统计 | `(created_at)` + BRIN（超大表） |
| JSON 字段查询 | GIN on `JSONB` |
| 全文搜索 | GIN on `tsvector` |

## 八、索引维护

### 膨胀
频繁更新 → 索引页碎片化
```sql
REINDEX INDEX CONCURRENTLY idx_xxx;
```

### 统计信息
```sql
ANALYZE orders;
```
查询计划依赖它，大批数据变更后手动跑一次。

### 监控无用索引
```sql
-- PG：从没被用过的索引
SELECT schemaname, relname, indexrelname, idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0;
```

## 九、反模式

- 为**每一列**都建索引 → 写入雪崩
- 长 VARCHAR 做主键 → 所有二级索引变大
- 低选择性列单独建索引（如 `gender`）→ 几乎无效
- UUID v4 当聚簇主键 → B+ 树写入分散，碎片多（改用 UUID v7 / ULID）

## 十、动手

1. 给一张百万级表建复合索引，对比 EXPLAIN 前后
2. 故意构造索引失效 SQL（函数 / 类型转换），观察
3. 用 `pg_stat_user_indexes` 找出无用索引并删除
4. 给 JSONB 字段建 GIN 索引，测试查询性能

---

← 返回 [阶段 5 README](./README.md)

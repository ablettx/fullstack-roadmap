# 5.1 SQL 基础

> 目标：熟练使用 SQL 完成日常 CRUD 与多表查询。

---

## 一、DDL / DML / DCL

- **DDL**（结构）：`CREATE` / `ALTER` / `DROP` / `TRUNCATE`
- **DML**（数据）：`INSERT` / `UPDATE` / `DELETE` / `SELECT`
- **DCL**（权限）：`GRANT` / `REVOKE`
- **TCL**（事务）：`BEGIN` / `COMMIT` / `ROLLBACK`

## 二、建表与数据类型

```sql
CREATE TABLE users (
  id          BIGSERIAL PRIMARY KEY,
  email       VARCHAR(200) NOT NULL UNIQUE,
  name        VARCHAR(50)  NOT NULL,
  age         SMALLINT     CHECK (age >= 0),
  balance     NUMERIC(12, 2) NOT NULL DEFAULT 0,
  is_active   BOOLEAN      NOT NULL DEFAULT true,
  metadata    JSONB,
  created_at  TIMESTAMPTZ  NOT NULL DEFAULT now(),
  updated_at  TIMESTAMPTZ  NOT NULL DEFAULT now(),
  deleted_at  TIMESTAMPTZ
);
```

### 常用类型（PG）
| 场景 | 类型 |
|------|------|
| 自增主键 | `BIGSERIAL` / `IDENTITY` |
| 短字符串 | `VARCHAR(n)` |
| 长文本 | `TEXT` |
| 金额 | `NUMERIC(p, s)`（**不用** float） |
| 时间 | `TIMESTAMPTZ`（带时区） |
| JSON | `JSONB`（可索引） |
| 枚举 | `ENUM` 或 `VARCHAR + CHECK` |

### 禁用
- `FLOAT` 存金额（精度丢失）
- `TIMESTAMP` 不带时区
- `VARCHAR` 不限长度

## 三、CRUD

```sql
-- 插入
INSERT INTO users (email, name) VALUES ('a@b.com', 'Alice')
RETURNING id, created_at;

-- 查询
SELECT id, name FROM users
WHERE is_active = true AND created_at > '2026-01-01'
ORDER BY created_at DESC
LIMIT 20 OFFSET 40;

-- 更新
UPDATE users SET name = 'Bob', updated_at = now()
WHERE id = 42;

-- 软删除
UPDATE users SET deleted_at = now() WHERE id = 42;

-- 硬删除
DELETE FROM users WHERE id = 42;
```

## 四、JOIN

```sql
-- INNER：两边都有
SELECT u.name, o.total
FROM users u
JOIN orders o ON o.user_id = u.id;

-- LEFT：保留左表
SELECT u.name, o.total
FROM users u
LEFT JOIN orders o ON o.user_id = u.id;

-- 自连接
SELECT a.name, b.name
FROM employees a JOIN employees b ON a.manager_id = b.id;
```

**坑**：
- LEFT JOIN 后的 WHERE 会退化成 INNER（条件放 ON 上）
- 多表 JOIN 注意笛卡尔积

## 五、聚合与分组

```sql
SELECT
  date_trunc('day', created_at) AS day,
  COUNT(*) AS cnt,
  SUM(total) AS sum,
  AVG(total) AS avg
FROM orders
WHERE status = 'paid'
GROUP BY day
HAVING COUNT(*) > 10
ORDER BY day;
```

- `WHERE` 过滤行，`HAVING` 过滤组
- `SELECT` 中非聚合字段必须在 `GROUP BY`

## 六、子查询

```sql
-- 标量子查询
SELECT name, (SELECT COUNT(*) FROM orders o WHERE o.user_id = u.id) AS order_count
FROM users u;

-- IN
SELECT * FROM users WHERE id IN (SELECT user_id FROM orders WHERE total > 1000);

-- EXISTS（通常比 IN 快）
SELECT * FROM users u
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
```

## 七、CTE（WITH）

```sql
WITH paid_orders AS (
  SELECT user_id, SUM(total) AS total
  FROM orders
  WHERE status = 'paid'
  GROUP BY user_id
)
SELECT u.name, p.total
FROM users u
JOIN paid_orders p ON p.user_id = u.id
WHERE p.total > 1000;
```

可读性强，复杂查询首选。

## 八、窗口函数

```sql
SELECT
  id, user_id, total,
  ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC) AS rn,
  SUM(total) OVER (PARTITION BY user_id) AS user_total
FROM orders;
```

- `ROW_NUMBER` / `RANK` / `DENSE_RANK`
- `LAG` / `LEAD`：看前后行
- `SUM/AVG OVER`：累计统计

## 九、UPSERT

```sql
-- PG
INSERT INTO users (email, name)
VALUES ('a@b.com', 'Alice')
ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name;

-- MySQL
INSERT INTO users (email, name) VALUES ('a@b.com', 'Alice')
ON DUPLICATE KEY UPDATE name = VALUES(name);
```

## 十、动手

1. 建一个含 3 张表的小系统（users / orders / products）
2. 用 JOIN + GROUP BY 出每个用户订单总额
3. 用窗口函数找每个用户最近 3 笔订单
4. 写 5 条典型 UPSERT 语句

---

← 返回 [阶段 5 README](./README.md)

# 5.4 数据建模

> 目标：建出可用的表结构——既满足业务，又好查好维护。

---

## 一、范式

- **1NF**：字段原子（不可再分）
- **2NF**：非主键字段完全依赖主键（拆复合主键依赖）
- **3NF**：非主键字段只依赖主键（避免传递依赖）
- **BCNF**：更严格的 3NF

### 实操
- OLTP（交易）→ **3NF 为主**
- OLAP（分析）→ 适度**反范式**（宽表、冗余字段）

## 二、主键选择

| 方案 | 优 | 劣 |
|------|----|----|
| 自增 BIGINT | 紧凑、有序、写入快 | 暴露业务量、跨库冲突 |
| UUID v4 | 全局唯一、分布式友好 | 随机，B+ 树碎片 |
| **UUID v7** / ULID | 时间有序 + 全局唯一 | 12 字节存储 |
| 雪花 ID | 时间有序、分布式 | 依赖时钟 |

**对外展示**：避免泄露业务量（不要用自增 ID 做 URL 的一部分）。

## 三、字段设计

### 必备
```sql
id          -- 主键
created_at  -- 创建时间（UTC）
updated_at  -- 更新时间
deleted_at  -- 软删除（可选）
```

### 命名
- snake_case
- 布尔：`is_xxx` / `has_xxx`
- 时间：`xxx_at`（时刻）/ `xxx_date`（日期）
- 外键：`<表名单数>_id`

### 枚举
```sql
status VARCHAR(20) NOT NULL CHECK (status IN ('pending', 'paid', 'shipped'))
```
比原生 ENUM 灵活（方便加值）。

## 四、关系建模

### 一对多
```sql
-- 一个用户多个订单
CREATE TABLE orders (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES users(id),
  ...
);
CREATE INDEX idx_orders_user ON orders (user_id);
```

### 多对多（中间表）
```sql
CREATE TABLE user_roles (
  user_id UUID REFERENCES users(id),
  role_id UUID REFERENCES roles(id),
  PRIMARY KEY (user_id, role_id)
);
```

### 一对一
外键 + UNIQUE，或合并为同一表（字段少时）。

### 自关联（树）
```sql
CREATE TABLE categories (
  id UUID PRIMARY KEY,
  parent_id UUID REFERENCES categories(id),
  name TEXT
);
```
深树查询用 CTE 或物化路径 / 闭包表。

## 五、外键要不要

### 要
- 数据一致性保障
- 文档价值（schema 自说明）
- 小中型系统

### 不要
- 高并发大规模（分库分表）
- 外键维护有开销
- 应用层保证一致性更灵活

**建议**：单库时用，分布式时不用。

## 六、软删除

```sql
deleted_at TIMESTAMPTZ
```

- 查询默认 `WHERE deleted_at IS NULL`
- 唯一索引要带条件：`UNIQUE (email) WHERE deleted_at IS NULL`（PG）
- 定期归档 / 真删（合规要求）

**慎用**：表会越来越大，查询复杂度上升。能硬删就硬删。

## 七、时间与时区

- 存储：**UTC**（`TIMESTAMPTZ`）
- 输入：前端传 ISO 8601 带时区
- 展示：前端按用户时区转
- 绝不用 `DATETIME` 不带时区

## 八、金额

```sql
amount NUMERIC(12, 2) NOT NULL  -- 精确
-- 或用最小单位整数：amount_cents BIGINT
```
**禁止** float / double。

## 九、JSON 字段

用于：
- 扩展属性（动态字段）
- 稀疏/变化大的结构

**不用于**：
- 需要强约束的业务字段
- 频繁查询过滤（除非有 GIN 索引）

```sql
metadata JSONB
-- 查询
WHERE metadata @> '{"tag": "vip"}'
CREATE INDEX idx_meta ON users USING GIN (metadata);
```

## 十、审计字段

关键表补：
```sql
created_by UUID REFERENCES users(id),
updated_by UUID REFERENCES users(id),
```

更完整的：审计日志表（独立 append-only）。

## 十一、反范式的时机

OLTP 场景**慎反范式**，需要时：
- 冗余字段必须有更新策略（触发器 / 应用双写 / CDC）
- 接受最终一致
- 文档化原因

示例：订单冻结下单时刻的 `product_name` / `product_price`（产品后续改名不影响历史订单）——这不是反范式，是**快照**，推荐。

## 十二、分库分表（预警）

**不要过早分**。单机 PG / MySQL 可扛千万级。
真要分时：
- **垂直拆分**：按业务拆库
- **水平拆分**：按用户/时间分片
- 代价：分布式事务、跨分片查询、聚合复杂

工具：Vitess、ShardingSphere、Citus（PG）。

## 十三、动手

1. 为一个真实业务（电商 / 博客 / SaaS）设计完整 schema
2. 加全套审计字段 + 软删除 + 唯一索引条件
3. 写一次"产品改名不影响历史订单"的快照字段
4. 用 CTE 实现分类树递归查询

---

← 返回 [阶段 5 README](./README.md)

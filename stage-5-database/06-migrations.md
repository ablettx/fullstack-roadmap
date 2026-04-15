# 5.6 数据库迁移

> 目标：用迁移工具安全地演进线上 schema，避免锁表与回滚地狱。

---

## 一、为什么用迁移工具

- **版本化** schema（进 git）
- 环境一致（dev / staging / prod）
- 团队协作可追溯
- 可回滚

**禁止**：线上手动 `ALTER TABLE`、不留记录。

## 二、工具选型

| 生态 | 工具 |
|------|------|
| Node/Prisma | `prisma migrate` |
| Node/TypeORM | `typeorm migration` |
| Node 通用 | Knex、node-pg-migrate |
| Python | Alembic（SQLAlchemy）、Django migrations |
| Go | golang-migrate、Atlas、goose |
| Java | **Flyway**（推荐）、Liquibase |

## 三、命名与组织

```
migrations/
  20260101_120000_create_users.sql
  20260102_093000_add_index_email.sql
  20260103_150000_add_status_to_orders.sql
```

- 时间戳前缀保证顺序
- 名字反映意图
- 一条迁移一个聚焦变更

## 四、向前兼容演进

**原则**：旧代码 + 新 schema，新代码 + 旧 schema，都要能跑。

### 加列
```sql
-- 加可空列（安全）
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- 加非空 + 默认（大表慢）
ALTER TABLE users ADD COLUMN status VARCHAR(10) NOT NULL DEFAULT 'active';
```

### 删列
三步走：
1. 应用停写（只读这列）→ 上线
2. 应用停读这列 → 上线
3. 迁移删除列

### 改列类型
1. 加新列
2. 双写（应用同时写新旧列）
3. 回填旧数据到新列
4. 切读新列
5. 停写旧列
6. 删旧列

### 改列名
直接改名等于删+加，过程同上。简单做法：加新列 → 双写 → 切换 → 删旧。

## 五、大表 DDL 的坑

### MySQL 5.7+ / 8.0
```sql
ALTER TABLE big_table ADD COLUMN x INT, ALGORITHM=INPLACE, LOCK=NONE;
```
很多 DDL 支持 online。

### PG
- `ADD COLUMN` 带默认值（PG 11+）：元数据改，不重写表
- `ALTER TYPE`：可能重写表，大表要拆
- `CREATE INDEX CONCURRENTLY`：不锁写

### pt-online-schema-change / gh-ost（MySQL）
超大表用工具：影子表 + 增量同步 + 切换。

## 六、数据迁移（DML）

### 小数据量
```sql
UPDATE users SET status = 'active' WHERE status IS NULL;
```

### 大数据量（分批）
```sql
-- 循环，每次 10000 条
UPDATE users SET status = 'active'
WHERE id IN (SELECT id FROM users WHERE status IS NULL LIMIT 10000);
```

避免一次锁全表。

### 长时间回填
应用层后台 job：
- 游标分页扫描
- 控制速率
- 可恢复（记录 last_id）

## 七、回滚

### 可回滚
每个迁移提供 `down`：
```sql
-- up.sql
ALTER TABLE users ADD COLUMN phone TEXT;

-- down.sql
ALTER TABLE users DROP COLUMN phone;
```

### 不可回滚
```
- DROP TABLE（数据没了）
- DROP COLUMN（数据没了）
- 改数据（正向覆盖了旧值）
```

真出事了 → 从备份恢复。

**原则**：生产上**向前修复**（写一个新迁移补救），而不是执行 down。

## 八、预演流程（推荐）

```
1. 在 staging 用生产克隆数据跑一遍
2. 测时长 / 锁等待 / 磁盘占用
3. 准备回滚方案
4. 上线：选低峰窗口
5. 观察指标 30min
```

## 九、CI/CD 集成

```yaml
# 部署流程
steps:
  - migrate deploy    # 跑新迁移
  - deploy app         # 启动新版本
```

**顺序**：先迁移后发布（新代码可能依赖新 schema）。
**约束**：新代码必须兼容旧 schema（上线过程中还有老实例在跑）。

## 十、常见坑

| 坑 | 表现 | 修复 |
|----|------|------|
| 手改线上 | 各环境 schema 不一致 | 强制走迁移 |
| 迁移大表不拆 | 超长锁表 | 拆分 + 在线 DDL |
| 直接删列 | 旧代码 500 | 三步走 |
| 没测预演 | 线上才发现超时 | 全量 staging 预演 |
| 环境 Schema 漂移 | 迁移跑不通 | 定期比对 schema diff |

## 十一、动手

1. 用 Prisma / Flyway 初始化一次迁移
2. 模拟"改列类型"场景，走完双写 → 切换 → 删除
3. 写一个分批回填脚本（UPDATE 1000 行一次）
4. 在 staging 用生产 dump 预演一次大表 DDL

---

← 返回 [阶段 5 README](./README.md)

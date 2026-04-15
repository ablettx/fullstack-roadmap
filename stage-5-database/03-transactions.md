# 5.3 事务与隔离级别

> 目标：理解 ACID、隔离级别、锁机制，避免常见并发 Bug。

---

## 一、ACID

- **A**tomicity（原子性）：要么全成功，要么全失败
- **C**onsistency（一致性）：事务前后状态合法
- **I**solation（隔离性）：并发事务互不影响
- **D**urability（持久性）：提交后不丢

## 二、并发问题

| 问题 | 描述 |
|------|------|
| **脏读** | 读到别人**未提交**的数据 |
| **不可重复读** | 同一事务内两次读同一行，结果不同（被别人改了） |
| **幻读** | 同一事务内两次范围查询，行数不同（被别人插了） |
| **丢失更新** | 两事务都基于旧值改，后提交的覆盖先提交的 |

## 三、隔离级别

| 级别 | 脏读 | 不可重复读 | 幻读 |
|------|:---:|:---:|:---:|
| Read Uncommitted | ✗ | ✗ | ✗ |
| Read Committed（PG 默认） | ✓ | ✗ | ✗ |
| Repeatable Read（MySQL 默认） | ✓ | ✓ | ✗(PG) / ✓(MySQL InnoDB 近似) |
| Serializable | ✓ | ✓ | ✓ |

级别越高越安全，并发性能越低。

### 设置
```sql
BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
...
COMMIT;
```

## 四、锁

### 行锁
- **共享锁 (S)**：`SELECT ... FOR SHARE`（读锁）
- **排他锁 (X)**：`SELECT ... FOR UPDATE`（写锁）

```sql
BEGIN;
SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;  -- 加排他锁
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
COMMIT;
```

### 间隙锁（MySQL InnoDB RR）
锁住范围，防幻读。

### 死锁
两事务互相等对方的锁。

**避免**：
- 所有事务按**相同顺序**加锁
- 事务要短
- 降低隔离级别

**处理**：DB 会检测并回滚其中一个，应用层**重试**。

## 五、乐观锁 vs 悲观锁

### 悲观锁
`FOR UPDATE`：先锁再改。适合高冲突。

### 乐观锁
无锁读，提交时校验版本：
```sql
UPDATE orders SET status = 'paid', version = version + 1
WHERE id = 42 AND version = 5;
-- rowsAffected = 0 → 冲突，重试或报错
```

适合低冲突，互联网主流。

## 六、事务使用原则

### 边界在 Service
```ts
await db.transaction(async (tx) => {
  await orderRepo.create(tx, order);
  await stockRepo.decrement(tx, productId, qty);
});
```

### 事务要短
- **不要**在事务内调外部 HTTP
- **不要**在事务内做耗时计算
- 锁时间长 → 并发灾难

### 事务内不发 MQ
发出去就收不回，回滚也没用 → 用**本地消息表**。

### 跨库事务
- 不要 XA（运维复杂、性能差）
- 用 Saga / 本地消息表 / 最终一致

## 七、MySQL vs PostgreSQL

| 方面 | MySQL (InnoDB) | PostgreSQL |
|------|----------------|------------|
| 默认隔离 | RR | RC |
| MVCC | Undo log | 多版本元组 |
| 幻读 | RR 下用间隙锁阻止 | RR 不完全阻止，要 Serializable |
| DDL 事务 | 不支持（8.0 部分） | 支持（CREATE TABLE 可回滚）|

## 八、典型坑

### 1. 扣款丢失更新
```ts
// ❌
const acc = await db.accounts.find(id);
if (acc.balance >= 100) {
  await db.accounts.update(id, { balance: acc.balance - 100 });
}

// ✅ 原子更新
UPDATE accounts SET balance = balance - 100
WHERE id = ? AND balance >= 100;
// rowsAffected = 0 → 余额不足
```

### 2. 长事务阻塞
```ts
await db.transaction(async (tx) => {
  const user = await userRepo.find(tx, id);
  await sendEmail(user.email);   // ❌ 网络 IO 在事务里
  await userRepo.update(tx, ...);
});
```

### 3. 事务回滚忘了
手动 BEGIN / COMMIT 但中间抛异常没 ROLLBACK。用 ORM 的 `transaction()` 包装，让框架保证。

## 九、动手

1. 写一个转账操作，用悲观锁 + 用乐观锁各实现一版
2. 故意造死锁（两协程按不同顺序锁两行），观察 DB 回滚
3. 在 PG 的 RC 和 SERIALIZABLE 下各跑一次不可重复读 demo
4. 把扣库存改成原子 `UPDATE ... WHERE stock >= ?`

---

← 返回 [阶段 5 README](./README.md)

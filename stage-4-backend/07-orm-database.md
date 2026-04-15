# 4.7 ORM 与数据库访问

> 目标：用 ORM 安全高效地访问数据库，理解事务、迁移、N+1。

---

## 一、ORM 选型

| 语言 | 主流 ORM |
|------|----------|
| TypeScript | **Prisma**（推荐）、TypeORM、Drizzle、MikroORM |
| Python | SQLAlchemy（v2）、Django ORM、Tortoise |
| Go | GORM、Ent、sqlc（推荐：生成代码，非 ORM） |
| Java | Spring Data JPA / Hibernate、MyBatis |

### Prisma 示例
```prisma
model User {
  id        String   @id @default(cuid())
  email     String   @unique
  posts     Post[]
  createdAt DateTime @default(now())
}

model Post {
  id       String @id @default(cuid())
  title    String
  authorId String
  author   User   @relation(fields: [authorId], references: [id])
}
```

```ts
const user = await prisma.user.findUnique({
  where: { id },
  include: { posts: true },
});
```

## 二、Repository 封装

```ts
@Injectable()
export class UserRepository {
  constructor(private prisma: PrismaService) {}

  findById(id: string) {
    return this.prisma.user.findUnique({ where: { id } });
  }

  create(data: Prisma.UserCreateInput, tx?: Prisma.TransactionClient) {
    return (tx ?? this.prisma).user.create({ data });
  }
}
```

Service 调用 Repository，不直接碰 ORM。

## 三、事务

### 声明式（推荐）
```ts
await prisma.$transaction(async (tx) => {
  await userRepo.create(tx, userData);
  await walletRepo.create(tx, { userId, balance: 0 });
});
```

### 原则
- **边界在 Service 层**
- 事务要**短**（别在事务内调外部 HTTP）
- 注意**隔离级别**（默认 RC / RR）
- 读后写：考虑乐观锁（`version` 字段）

### 分布式事务（跨库/跨服务）
- **Saga**：补偿模式（每步失败触发反向操作）
- **本地消息表**：业务写 + 消息写同事务，后台推送 MQ
- **TCC**：Try-Confirm-Cancel（复杂，少用）

## 四、N+1 问题

### 症状
```ts
const users = await prisma.user.findMany();
for (const u of users) {
  const posts = await prisma.post.findMany({ where: { authorId: u.id } });  // ❌ N 次
}
```

### 解决
```ts
// 方案 1：include / join
const users = await prisma.user.findMany({ include: { posts: true } });

// 方案 2：批量查询 + 内存聚合
const userIds = users.map(u => u.id);
const posts = await prisma.post.findMany({ where: { authorId: { in: userIds } } });
const byUser = groupBy(posts, 'authorId');

// 方案 3：DataLoader（GraphQL 场景）
```

**上线前必查**：开发阶段打印 SQL，观察请求级查询数。

## 五、分页查询

```ts
// Offset（小数据集）
const items = await prisma.post.findMany({
  skip: (page - 1) * size,
  take: size,
  orderBy: { createdAt: 'desc' },
});

// Cursor（大数据集）
const items = await prisma.post.findMany({
  take: limit,
  cursor: cursor ? { id: cursor } : undefined,
  skip: cursor ? 1 : 0,
  orderBy: { id: 'desc' },
});
```

## 六、迁移（Migration）

```bash
# Prisma
npx prisma migrate dev --name add_user_table
npx prisma migrate deploy      # 生产

# TypeORM
npm run typeorm migration:generate
npm run typeorm migration:run
```

### 原则
- 迁移文件**进 git**，按时间戳命名
- **向前兼容**：先加列 → 上线读写 → 删旧列
- 大表加字段用 `NULL` + 默认值，避免锁表
- 生产迁移**预演**：先在 staging 跑全量

## 七、软删除

```prisma
model User {
  id        String    @id
  deletedAt DateTime?
}
```

- 查询默认过滤 `deletedAt IS NULL`
- 唯一索引：`@@unique([email, deletedAt])` 或只在 `deletedAt IS NULL` 时唯一（PG 支持）
- 注意外键级联

## 八、读写分离

```ts
// 写走主库
await primary.user.create({ ... });

// 读走从库（容忍延迟）
await replica.user.findMany();
```

**坑**：写后立即读，从库可能还没同步 → 写完读用主库。

## 九、连接池

- 必设 `max` / `min` / `idleTimeout`
- 监控池利用率（避免耗尽）
- Serverless：用 pgBouncer 或 Prisma Data Proxy

## 十、常见坑

| 坑 | 表现 | 修复 |
|----|------|------|
| N+1 | 接口慢、DB 高负载 | include / batch |
| 长事务 | 死锁、连接耗尽 | 拆小事务、去掉外部调用 |
| 忘记索引 | 全表扫描 | EXPLAIN + 加索引 |
| 字段类型不匹配 | 索引失效 | 统一类型（JS number vs BigInt） |
| 时区混乱 | 时间差 8h | 全链路 UTC |

## 十一、动手

1. 用 Prisma 建 User + Post 模型，实现 CRUD
2. 写一个跨表事务（用户注册 + 钱包初始化）
3. 故意造 N+1，用 include 修复
4. 写一次破坏性迁移（改字段类型），演练预演流程

---

← 返回 [阶段 4 README](./README.md)

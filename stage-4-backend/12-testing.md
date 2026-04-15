# 4.12 后端测试

> 目标：用分层测试策略保障质量，兼顾速度与信心。

---

## 一、测试金字塔

```
        /\       E2E（少）
       /  \      
      /----\     集成（中）
     /      \    
    /--------\   单元（多）
```

- **单元测试**：快、隔离、数量多
- **集成测试**：真实 DB / Redis，数量中等
- **E2E / 契约测试**：关键路径，数量少

## 二、单元测试

### 目标
纯函数 / Service 业务规则，**mock 外部依赖**。

```ts
// user.service.spec.ts
describe('UserService', () => {
  let service: UserService;
  const repo = { findByEmail: vi.fn(), create: vi.fn() };

  beforeEach(() => {
    service = new UserService(repo as any);
  });

  it('拒绝已存在邮箱', async () => {
    repo.findByEmail.mockResolvedValue({ id: '1' });
    await expect(service.register({ email: 'a@b.com' }))
      .rejects.toThrow(ConflictException);
  });
});
```

### 框架
- Node：Vitest（推荐）、Jest
- Python：pytest
- Go：内置 `testing` + testify
- Java：JUnit 5 + Mockito

### 原则
- **AAA**：Arrange / Act / Assert
- 一个测试一个断言主题
- 测试名用业务语言（"拒绝已存在邮箱"）
- 不测第三方库
- 避免过度 mock

## 三、集成测试

### Testcontainers（推荐）
真实启动 DB / Redis 容器：

```ts
import { PostgreSqlContainer } from '@testcontainers/postgresql';

beforeAll(async () => {
  container = await new PostgreSqlContainer('postgres:16').start();
  process.env.DATABASE_URL = container.getConnectionUri();
  await runMigrations();
});

afterAll(() => container.stop());

it('creates user', async () => {
  const user = await userRepo.create({ email: 'a@b.com' });
  expect(user.id).toBeDefined();
});
```

**优点**：真实行为、CI 可跑、隔离。

### 数据隔离
- 每个测试前清表（`TRUNCATE`）
- 或每个测试开事务，结束 rollback
- 避免共享状态

## 四、API 测试

### SuperTest（Node）
```ts
import request from 'supertest';

it('POST /users 返回 201', async () => {
  const res = await request(app)
    .post('/users')
    .send({ email: 'a@b.com', password: 'Passw0rd!' })
    .expect(201);
  expect(res.body.data.email).toBe('a@b.com');
});
```

### 覆盖点
- 成功路径
- 参数校验错
- 鉴权（401 / 403）
- 未找到（404）
- 幂等（同 key 再请求）

## 五、契约测试

前后端独立迭代时，保证接口不破坏。

### Pact
消费者写期望 → 生成 pact 文件 → 生产者校验。

### OpenAPI 驱动
- OpenAPI 为**单一真源**
- 前端 / 后端都生成类型
- CI 校验实际响应符合 schema

## 六、E2E 测试

覆盖关键用户流（注册 → 下单 → 支付）。

工具：Playwright（前端驱动）、Cypress。

**原则**：
- 数量少（<20 条）
- 幂等可重入
- 独立测试账号 / 数据
- 失败截图 + 视频

## 七、性能测试

### 工具
- **k6**（推荐）：JS 脚本
- wrk / hey：轻量压测
- JMeter：复杂场景

```js
// k6
import http from 'k6/http';
export const options = { vus: 50, duration: '1m' };
export default () => {
  http.get('https://api.example.com/users');
};
```

关注：p99、错误率、吞吐、CPU / 内存。

## 八、测试数据

### Factory 模式
```ts
const userFactory = (overrides = {}) => ({
  email: faker.internet.email(),
  name: faker.person.fullName(),
  ...overrides,
});
```

### 固定种子
随机数据但**种子固定**：同一 CI 跑结果可复现。

## 九、覆盖率

```bash
vitest run --coverage
```

- **不迷信数字**：80% 不代表质量好
- 更看**核心业务** Service 层覆盖
- 生成 HTML 报告找漏洞

## 十、CI 集成

```yaml
# .github/workflows/test.yml
- run: pnpm lint
- run: pnpm typecheck
- run: pnpm test:unit
- run: pnpm test:integration   # Testcontainers
- run: pnpm build
```

原则：
- PR 全绿才能合并
- 单元测试 <30s，集成 <5min
- 失败日志可查

## 十一、常见坑

| 坑 | 表现 | 修复 |
|----|------|------|
| 测试共享状态 | 偶发失败 | 每用例隔离 |
| mock 过度 | 测了个寂寞 | 转集成 |
| 依赖执行顺序 | 重排失败 | 独立、可打乱 |
| 时间相关 | 跨日失败 | 固定时钟 / 注入 clock |
| 慢测试 | CI 卡住 | 并行、Testcontainers 复用 |

## 十二、动手

1. 为 UserService 写单元测试（覆盖注册/登录分支）
2. 用 Testcontainers + Prisma 写集成测试
3. 用 SuperTest 测一组 API（含鉴权分支）
4. 用 k6 压测一个接口，画出延迟分布

---

← 返回 [阶段 4 README](./README.md)

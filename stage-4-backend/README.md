# 阶段 4 — 后端开发

> 周期：8 ～ 12 周
> 前置：阶段 1（语言基础）
> 目标：掌握一个主流后端框架，能独立设计并实现生产级 RESTful API，覆盖鉴权、事务、缓存、测试、可观测性全链路。

---

## 子文档索引

| # | 主题 | 文档 |
|---|------|------|
| 4.1 | 后端框架选型 | [01-framework-selection.md](./01-framework-selection.md) |
| 4.2 | 分层架构 | [02-layered-architecture.md](./02-layered-architecture.md) |
| 4.3 | RESTful API 设计 | [03-rest-api.md](./03-rest-api.md) |
| 4.4 | 参数校验与 DTO | [04-validation-dto.md](./04-validation-dto.md) |
| 4.5 | 认证与授权 | [05-auth.md](./05-auth.md) |
| 4.6 | 中间件与横切关注点 | [06-middleware.md](./06-middleware.md) |
| 4.7 | ORM 与数据库访问 | [07-orm-database.md](./07-orm-database.md) |
| 4.8 | 缓存与 Redis | [08-cache-redis.md](./08-cache-redis.md) |
| 4.9 | 消息队列与异步任务 | [09-message-queue.md](./09-message-queue.md) |
| 4.10 | 文件上传与对象存储 | [10-file-upload.md](./10-file-upload.md) |
| 4.11 | 可观测性 | [11-observability.md](./11-observability.md) |
| 4.12 | 后端测试 | [12-testing.md](./12-testing.md) |

---

## 一、框架选型

按主力语言选择（与阶段 1 保持一致）：

| 语言 | 主推框架 | 备选 |
|------|----------|------|
| TypeScript/Node | **NestJS** | Fastify、Express |
| Go | **Gin** | Echo、Kratos、Fiber |
| Python | **FastAPI** | Django REST Framework |
| Java | **Spring Boot 3** | Quarkus |

**选型优先级**：团队既有栈 > 生态成熟度 > 个人偏好。

---

## 二、分层架构（必须遵循）

```
┌──────────────────┐
│  Controller/API  │  HTTP 入口，参数绑定、返回模型
├──────────────────┤
│  DTO / Schema    │  请求/响应数据模型 + 校验
├──────────────────┤
│     Service      │  业务编排、事务边界、权限校验
├──────────────────┤
│   Repository     │  数据访问封装
├──────────────────┤
│  Model / Entity  │  ORM 模型 / 领域模型
└──────────────────┘
```

**红线**：
- Controller 禁止直接操作数据库
- 权限校验必须在 Service 层
- 事务边界在 Service 层控制

---

## 三、核心知识模块

### 3.1 HTTP 与 RESTful API 设计（1 周）

- 资源建模：名词复数（`/users` `/orders`），嵌套层级不超过 2 层
- HTTP 动词语义：GET / POST / PUT / PATCH / DELETE
- 状态码：2xx 成功、4xx 客户端错误、5xx 服务端错误
- 统一响应结构：
  ```json
  {
    "data": {},
    "meta": { "page": 1, "size": 20, "total": 100 },
    "requestId": "xxx"
  }
  ```
- 统一错误结构：
  ```json
  {
    "error": { "code": "USER_NOT_FOUND", "message": "...", "details": {} },
    "requestId": "xxx"
  }
  ```
- 分页：`page + size` 或 `cursor + limit`（全局一致）
- 排序：`sort=field,-field`
- 过滤：统一风格
- 幂等性：写接口支持 `Idempotency-Key`
- 版本管理：URL path (`/v1`) 或 Header，全局一致
- OpenAPI（Swagger）文档生成与维护

### 3.2 请求校验与 DTO（3 ～ 5 天）

- **Node / Nest**：class-validator + class-transformer，或 Zod
- **Go**：validator/v10，或 Zod 风格的 go-playground/validator
- **Python / FastAPI**：Pydantic v2
- **Java / Spring**：Bean Validation（Jakarta Validation）

**校验要点**：长度、范围、枚举、正则、日期边界，边界必须写明。

### 3.3 鉴权与授权（1 ～ 2 周）

**认证方式**
- JWT（access + refresh token）
- Session + Cookie（HttpOnly + SameSite + Secure）
- OAuth 2.0 / OIDC
- 第三方登录（GitHub / Google / 微信）

**授权模型**
- RBAC（基于角色）：用户 → 角色 → 权限
- ABAC（基于属性）：更细粒度，场景驱动
- 资源级权限：owner / admin / member

**实战要点**
- 密码：bcrypt / argon2 哈希，禁止明文
- Token 刷新策略与 Refresh Token 轮转
- 登出与 Token 失效（黑名单 / 短期 TTL）
- 忘记密码 / 邮箱验证 / 短信验证码流程

### 3.4 中间件（3 ～ 5 天）

- 日志中间件（含 requestId 生成与贯穿）
- 异常统一处理 + 错误码映射
- CORS 配置
- 限流（按 IP / 用户 / 接口）
- 请求体大小限制
- 压缩（gzip / brotli）
- 安全头（Helmet / CSP）

### 3.5 数据库与 ORM（2 周，与阶段 5 并行）

- ORM 选型：
  - Node：Prisma（主推）、TypeORM、Drizzle
  - Go：GORM、sqlc、ent
  - Python：SQLAlchemy、Tortoise ORM
  - Java：Spring Data JPA、MyBatis
- 基础 CRUD 封装
- 事务：声明式（装饰器 / 注解）vs 编程式
- 迁移工具：Prisma Migrate / golang-migrate / Alembic / Flyway
- 关联查询与 N+1 问题
- 软删除、时间戳、审计字段

### 3.6 缓存与 Redis（1 周）

- Redis 常用数据结构：String / Hash / List / Set / ZSet
- 场景：
  - 缓存热点数据
  - 会话存储
  - 分布式锁（`SET NX EX`）
  - 限流（令牌桶 / 滑动窗口）
  - 计数器、排行榜
- 缓存三大问题：
  - 穿透（布隆过滤器 / 空值缓存）
  - 击穿（互斥锁 / 永不过期）
  - 雪崩（过期时间打散 / 多级缓存）
- 缓存一致性：先更新 DB 再删缓存（Cache-Aside）

### 3.7 异步与消息队列（了解，1 周）

- 异步任务：BullMQ（Node）、Asynq（Go）、Celery（Python）、Spring Task
- 消息队列选型：RabbitMQ / Kafka / NATS / Pulsar
- 使用场景：邮件发送、报表生成、事件驱动、削峰填谷
- 可靠性：幂等消费、重试、死信队列

### 3.8 文件上传与存储（3 ～ 5 天）

- 直传 vs 代理上传
- 对象存储：S3 / MinIO / OSS / COS
- 预签名 URL（Presigned URL）
- 白名单：类型（MIME 校验）、大小、扩展名
- 防盗链、鉴权下载
- 图片处理：缩略图、WebP 转换、CDN

### 3.9 日志与可观测性（3 ～ 5 天）

- 结构化日志（JSON）：time、level、requestId、userId、path、latencyMs
- 日志库：Pino（Node）、Zap（Go）、structlog（Python）、Logback（Java）
- 指标：QPS、延迟分位数（p50/p95/p99）、错误率
- 链路追踪：OpenTelemetry 基础
- 健康检查：`/healthz`（存活）+ `/readyz`（就绪）
- 错误上报：Sentry

### 3.10 测试（1 ～ 2 周）

- **单元测试**：Service 层为主，可 mock Repository
- **集成测试**：真实 DB（推荐 Testcontainers）
- **契约测试**：Pact（了解）
- **E2E**：API 级冒烟测试
- 测试数据：factory / fixture、隔离、随机种子固定

---

## 四、每周计划建议

| 周 | 主题 | 产出 |
|----|------|------|
| 1 | 框架基础 + 路由 | Hello API + OpenAPI |
| 2 | 分层架构 + DTO 校验 | CRUD User 模块 |
| 3 | 数据库 + ORM + 迁移 | 多表关联查询 |
| 4 | JWT 鉴权 + RBAC | 完整登录注册 |
| 5 | 中间件 + 异常处理 + 日志 | 统一响应 + requestId |
| 6 | Redis 缓存 + 限流 | 热点接口加速 |
| 7 | 文件上传 + 对象存储 | 头像上传 |
| 8 | 消息队列 + 异步任务 | 异步邮件 / 报表 |
| 9 | 单元测试 + 集成测试 | 覆盖率 > 70% |
| 10 | 可观测性 + 健康检查 | Prometheus 指标 |
| 11 | API 文档完善 | Swagger + Postman 集合 |
| 12 | 复盘 + 性能压测 | wrk/k6 压测报告 |

---

## 五、产出清单

- [ ] 完整的后端项目（用户系统 + 业务模块）
  - RESTful API + OpenAPI 文档
  - JWT + RBAC
  - 事务、缓存、限流全部到位
  - 结构化日志 + requestId
  - 单元测试 + 集成测试，覆盖率 > 70%
  - Dockerfile 可一键启动
- [ ] 一份接口设计规范文档（团队可复用）
- [ ] 一份压测报告（wrk / k6 / vegeta）

---

## 六、自测清单

- [ ] 设计一个限流中间件（令牌桶）
- [ ] 解释 JWT 无状态的优缺点
- [ ] 画出一次请求从 Nginx 到 DB 的完整链路
- [ ] 说清事务隔离级别与脏读/不可重复读/幻读的对应关系
- [ ] 处理一次接口从 500ms 优化到 50ms 的思路

---

## 七、常见坑

1. **Controller 直接查数据库**：分层失守，测试与维护极难。
2. **所有异常都返 500**：没有错误码体系，前端无法做差异化处理。
3. **密码不加盐或 MD5**：生产事故级别。
4. **敏感信息打印到日志**：token、密码、身份证明文入日志 = 泄露。
5. **不做幂等**：重试或网络抖动直接导致重复下单 / 重复扣款。
6. **不写测试**：改一个字段引发全链路崩溃。

---

上一阶段 ← [阶段 3 前端框架进阶](../stage-3-frontend-framework/README.md)
下一阶段 → [阶段 5 数据库与数据建模](../stage-5-database/README.md)

# 4.3 RESTful API 设计

> 目标：设计出一致、好用、易演进的 HTTP API。

---

## 一、资源建模

- **名词**，复数：`/users` `/orders` `/products`
- **嵌套**不超过 2 层：`/users/:id/orders` ✅ ；`/users/:id/orders/:oid/items/:iid` ❌
- **跨资源操作**当作资源：`POST /transfers` 代替 `POST /accounts/:id/transfer`

## 二、HTTP 动词语义

| 方法 | 用途 | 幂等 | 安全 |
|------|------|------|------|
| GET | 读 | ✅ | ✅ |
| POST | 创建 / 非幂等操作 | ❌ | ❌ |
| PUT | 整体替换 | ✅ | ❌ |
| PATCH | 部分更新 | ❌ | ❌ |
| DELETE | 删除 | ✅ | ❌ |

## 三、状态码约定

| 场景 | 状态码 |
|------|--------|
| 读成功 | 200 |
| 创建成功 | 201 + `Location` 头 |
| 异步受理 | 202 |
| 成功无返回 | 204 |
| 参数错 | 400 |
| 未登录 | 401 |
| 无权限 | 403 |
| 未找到 | 404 |
| 冲突 | 409 |
| 校验失败 | 422 |
| 限流 | 429 |
| 服务异常 | 500 |
| 上游故障 | 502 / 504 |

## 四、统一响应结构

### 成功
```json
{
  "data": { ... },
  "meta": { "page": 1, "size": 20, "total": 100 },
  "requestId": "01H..."
}
```

### 失败
```json
{
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "用户不存在",
    "details": { "userId": "42" }
  },
  "requestId": "01H..."
}
```

**争议**：是否用 `data` 包裹？
- 包裹：结构一致，前端好处理
- 不包裹：更 REST 原教旨

选一套，全局一致。

## 五、分页

### Offset 分页
```
GET /users?page=2&size=20
```
简单但**深翻页性能差**，不适合超大数据。

### Cursor 分页（推荐大列表）
```
GET /users?cursor=eyJpZCI6MTAwfQ&limit=20
```
返回下一页 cursor。不支持跳页，但性能稳定。

### 响应
```json
{
  "data": [...],
  "meta": { "nextCursor": "xxx", "hasMore": true }
}
```

## 六、排序与过滤

### 排序
```
?sort=createdAt,-price       // createdAt 升序, price 降序
```
服务端必须白名单校验（防止 SQL 注入）。

### 过滤
```
?status=active&createdAt[gte]=2024-01-01&tag=hot,new
```
或者用结构化：
```
?filter[status]=active&filter[createdAt][gte]=2024-01-01
```

**GraphQL / JSON:API** 提供更复杂的过滤能力。

## 七、字段筛选

```
GET /users/42?fields=id,name,email
```
节省带宽与序列化开销。

## 八、版本管理

三种风格（选一种全局一致）：
- **URL 路径**：`/api/v1/users`（最常见，直观）
- **Header**：`Accept: application/vnd.app.v2+json`
- **Query**：`/api/users?version=2`

### 演进策略
- 新增字段：兼容（客户端忽略未知字段）
- 删除字段：**破坏**，必须升版本
- 枚举新值：约定客户端对未知值降级

## 九、幂等性

### 为什么要幂等
- 网络重试、用户双击、MQ 重投
- 不幂等 = 重复下单 / 扣款

### 天然幂等
- GET / PUT / DELETE

### 非幂等 → 手动幂等
- POST 创建：用 `Idempotency-Key` 头（UUID）
- 业务唯一键：`order_number` 做唯一索引

```
POST /orders
Idempotency-Key: 01HXXX...
```
服务端记录键 → 后续同键请求返回首次结果。

## 十、并发控制（乐观锁）

```
GET /users/42 → 返回 ETag: "v5"
PUT /users/42
If-Match: "v5"
→ 412 Precondition Failed 如果已被他人改
```

或在 body 带 `version` 字段。

## 十一、错误码体系

```ts
enum ErrorCode {
  USER_NOT_FOUND = 'USER_NOT_FOUND',
  BALANCE_INSUFFICIENT = 'BALANCE_INSUFFICIENT',
  RATE_LIMIT_EXCEEDED = 'RATE_LIMIT_EXCEEDED',
  ...
}
```

原则：
- 字符串枚举（可读性强）
- 稳定不变（删除比改动安全）
- 文档化每个 code 的含义与建议操作

## 十二、安全要点

- **HTTPS**：强制
- **认证**：Token / Cookie（下一节详述）
- **CORS**：精确配置（白名单，不要 `*` + credentials）
- **限流**：IP + 用户双维度
- **输入校验**：全字段（DTO）
- **敏感字段过滤**：禁止返回 passwordHash / 内部字段
- **审计日志**：关键写操作

## 十三、文档：OpenAPI

### 自动生成
- **NestJS**：`@nestjs/swagger`
- **FastAPI**：内置
- **Spring Boot**：springdoc-openapi
- **Go**：swag

访问：
- `/api/docs`（Swagger UI）
- `/api/openapi.json`（规范文件）

### 规范 → 类型
前端用 `openapi-typescript` 生成 TS 类型，端到端类型一致。

## 十四、文件上传

- `multipart/form-data` 小文件
- 预签名 URL 直传 OSS（大文件）
- 校验：类型白名单 + 大小限制
- 病毒扫描（如需要）

## 十五、实战清单

- [ ] 统一响应结构 + requestId
- [ ] 错误码表（at 少 20 条）
- [ ] OpenAPI 自动生成
- [ ] 分页 + 排序 + 过滤规范
- [ ] 幂等方案（Idempotency-Key）
- [ ] CORS + 限流 + 输入校验
- [ ] API Changelog

## 十六、动手

1. 为一个业务设计完整 API（含 OpenAPI 文档）
2. 实现 Idempotency-Key 中间件
3. 实现 Cursor 分页与 Offset 分页二选一切换
4. 写一份《API 设计规范》内部文档

---

← 返回 [阶段 4 README](./README.md)

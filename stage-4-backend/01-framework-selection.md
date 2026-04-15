# 4.1 后端框架选型

> 目标：按语言与场景选定主力框架，能用它搭出生产项目骨架。

---

## 一、选型矩阵

| 语言 | 主推 | 轻量备选 | 企业重型 |
|------|------|----------|----------|
| TypeScript | **NestJS** | Fastify、Hono（边缘） | — |
| Go | **Gin** / Echo | Chi（router-only） | Kratos（B 站）、go-zero |
| Python | **FastAPI** | Flask | Django / DRF |
| Java | **Spring Boot 3** | Helidon、Micronaut | Jakarta EE |
| Kotlin | **Ktor** / Spring Boot | — | — |
| Rust | Axum / Actix | — | — |
| C# | ASP.NET Core | — | — |

## 二、框架对比要点

### NestJS
- 基于 Express / Fastify
- 模块化 + DI + 装饰器
- 学习曲线类似 Angular / Spring
- 企业级工程化最佳（TypeScript 生态第一）
- **适合**：中大型 TS 后端

### Fastify / Hono
- 轻量、性能好
- Fastify：插件生态成熟
- Hono：多运行时（Node / Bun / Deno / Cloudflare Workers）
- **适合**：微服务、边缘、自由度高的项目

### Gin
- 最流行的 Go Web 框架
- 极简、高性能
- 生态库丰富（middleware、validator、swag）

### FastAPI
- 基于 Starlette + Pydantic
- 自动生成 OpenAPI / Swagger
- 类型驱动 + 异步原生
- **适合**：AI / 数据 / 快速原型

### Spring Boot
- Java 企业开发事实标准
- 生态无敌（Spring Security / Cloud / Data / Batch ...）
- 启动慢、配置多
- **适合**：中大型企业后端、金融、政企

## 三、NestJS 最小骨架

```bash
pnpm dlx @nestjs/cli new api
```

```ts
// user.controller.ts
@Controller('users')
export class UserController {
  constructor(private readonly service: UserService) {}

  @Get(':id')
  async findOne(@Param('id') id: string) {
    return this.service.findOne(id);
  }

  @Post()
  @UsePipes(ZodValidationPipe)
  async create(@Body() dto: CreateUserDto) {
    return this.service.create(dto);
  }
}
```

### 模块结构
```
src/
  main.ts
  app.module.ts
  users/
    user.controller.ts
    user.service.ts
    user.repository.ts
    user.entity.ts
    dto/
      create-user.dto.ts
  common/
    filters/
    guards/
    interceptors/
    pipes/
  config/
```

## 四、Gin 最小骨架

```go
package main

import "github.com/gin-gonic/gin"

func main() {
  r := gin.Default()

  v1 := r.Group("/api/v1")
  {
    v1.GET("/users/:id", getUser)
    v1.POST("/users", createUser)
  }

  r.Run(":8080")
}
```

### 推荐目录（Clean / Hexagonal 风）
```
cmd/
  api/main.go
internal/
  user/
    handler.go      // HTTP
    service.go      // 业务
    repository.go   // DB
    model.go
  middleware/
  config/
pkg/
```

## 五、FastAPI 最小骨架

```python
from fastapi import FastAPI, Depends
from pydantic import BaseModel

app = FastAPI()

class CreateUser(BaseModel):
    email: str
    name: str

@app.post("/users")
async def create_user(dto: CreateUser, svc: UserService = Depends(get_service)):
    return await svc.create(dto)
```

### 推荐目录
```
app/
  main.py
  api/
    routers/
    deps.py
  core/
    config.py
    security.py
  models/
  schemas/
  services/
  repositories/
```

## 六、Spring Boot 最小骨架

```java
@RestController
@RequestMapping("/api/users")
public class UserController {
  private final UserService service;
  public UserController(UserService service) { this.service = service; }

  @GetMapping("/{id}")
  public UserVO findOne(@PathVariable String id) {
    return service.findOne(id);
  }

  @PostMapping
  public UserVO create(@Valid @RequestBody CreateUserRequest req) {
    return service.create(req);
  }
}
```

### 推荐目录
```
src/main/java/com/company/app/
  Application.java
  user/
    UserController.java
    UserService.java
    UserRepository.java
    User.java
    dto/
  common/
  config/
```

## 七、启动项目必备能力

不论哪个框架，第一周应跑通：
- [ ] 路由 + 控制器
- [ ] 请求参数绑定 + 校验
- [ ] 统一响应结构
- [ ] 统一异常处理
- [ ] 日志 + requestId 中间件
- [ ] 配置管理（环境变量）
- [ ] OpenAPI 文档
- [ ] 热重载开发环境
- [ ] Dockerfile

## 八、动手

- 用主力框架搭一个 Hello World + /health + OpenAPI
- 实现 User CRUD（内存数据先）
- 加统一响应 + 错误处理
- 部署到 Railway / Render / 云函数

---

← 返回 [阶段 4 README](./README.md)

# 4.6 中间件与横切关注点

> 目标：统一处理日志、鉴权、限流、异常等跨请求共性逻辑。

---

## 一、中间件的定位

中间件（Middleware / Interceptor / Filter）处理**横切关注点**：每个请求都要做、但不属于具体业务的事。

常见职责：
- requestId 生成与注入
- 结构化日志
- 鉴权（解析 token）
- 限流
- CORS
- 异常捕获
- 响应包装
- 性能监控

## 二、执行顺序

```
Request
  ↓
[CORS] → [RequestId] → [Logger] → [RateLimit] → [Auth] → [Validation]
  ↓
Controller → Service → Repository
  ↓
[ResponseWrapper] → [ErrorHandler]
  ↓
Response
```

**原则**：
- 越"底层"（日志、id）越靠外
- 鉴权要在业务前
- 异常处理要能捕获所有层

## 三、RequestId

```ts
import { randomUUID } from 'crypto';

@Injectable()
class RequestIdMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    const id = req.headers['x-request-id'] || randomUUID();
    req.requestId = id as string;
    res.setHeader('x-request-id', id);
    next();
  }
}
```

- 优先用上游传入的 id（分布式追踪）
- 没有则生成
- 响应头回传，方便排障

## 四、结构化日志

```ts
logger.info({
  requestId: req.requestId,
  userId: req.user?.id,
  method: req.method,
  path: req.path,
  status: res.statusCode,
  latencyMs: Date.now() - start,
}, 'http_request');
```

**必须**：
- JSON 格式（便于采集）
- 携带 requestId
- 记录延迟与状态码

**禁止**：
- 打印请求 body（可能含敏感信息）
- `console.log` 当日志

### 推荐库
- Node：pino（高性能）、winston
- Python：structlog、loguru
- Go：zap、zerolog
- Java：Logback + Logstash encoder

## 五、全局异常处理

```ts
@Catch()
export class GlobalExceptionFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const res = ctx.getResponse<Response>();
    const req = ctx.getRequest<Request>();

    let status = 500;
    let code = 'INTERNAL_ERROR';
    let message = 'Internal server error';

    if (exception instanceof HttpException) {
      status = exception.getStatus();
      const resp = exception.getResponse();
      code = typeof resp === 'object' ? (resp as any).code : 'HTTP_ERROR';
      message = (exception as any).message;
    }

    logger.error({ requestId: req.requestId, err: exception }, 'unhandled');

    res.status(status).json({
      error: { code, message },
      requestId: req.requestId,
    });
  }
}
```

**原则**：
- 生产环境**不**返回堆栈
- 未知异常归一为 500
- 日志里带完整堆栈

## 六、CORS

```ts
app.enableCors({
  origin: ['https://app.example.com'],
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization', 'X-Request-Id'],
  maxAge: 86400,
});
```

**禁止**：`origin: '*'` + `credentials: true`（浏览器会拒绝）。

## 七、限流

### 内存限流（单机）
```ts
import rateLimit from 'express-rate-limit';

app.use('/auth/login', rateLimit({
  windowMs: 15 * 60 * 1000,
  max: 5,
  keyGenerator: (req) => `${req.ip}:${req.body.email}`,
}));
```

### 分布式限流（Redis）
- 令牌桶：`redis-cell`
- 滑动窗口：Lua 脚本实现

### 维度
- IP：防爬虫 / 爆破
- 用户：防滥用
- 接口：不同接口不同阈值

## 八、响应包装（可选）

```ts
@Injectable()
export class ResponseInterceptor implements NestInterceptor {
  intercept(ctx: ExecutionContext, next: CallHandler) {
    return next.handle().pipe(
      map((data) => ({
        data,
        requestId: ctx.switchToHttp().getRequest().requestId,
      })),
    );
  }
}
```

注意：文件下载、SSE 等需跳过包装。

## 九、性能监控

```ts
const start = process.hrtime.bigint();
await next();
const ns = Number(process.hrtime.bigint() - start);
metrics.histogram('http_duration_ms', ns / 1e6, {
  method: req.method,
  route: req.route?.path,
  status: res.statusCode,
});
```

导出 Prometheus / OpenTelemetry。

## 十、动手

1. 实现 requestId + 结构化日志中间件
2. 全局异常处理：返回统一错误结构
3. 登录接口加 IP + 账号双维度限流
4. 引入 OpenTelemetry，打通 trace

---

← 返回 [阶段 4 README](./README.md)

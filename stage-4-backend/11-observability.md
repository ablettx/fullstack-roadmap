# 4.11 可观测性

> 目标：线上出问题能**快速定位**——日志、指标、追踪三位一体。

---

## 一、三大支柱

| 类型 | 回答的问题 | 工具 |
|------|------------|------|
| **Logs** | 发生了什么 | ELK、Loki、CloudWatch |
| **Metrics** | 聚合趋势如何 | Prometheus、Datadog |
| **Traces** | 请求链路在哪慢 | Jaeger、Zipkin、OTel |

三者通过 **requestId / traceId** 关联。

## 二、结构化日志

### 必含字段
```json
{
  "time": "2026-04-14T10:00:00Z",
  "level": "info",
  "requestId": "01H...",
  "traceId": "4bf92f...",
  "userId": "u_123",
  "method": "POST",
  "path": "/api/orders",
  "status": 201,
  "latencyMs": 45,
  "msg": "order_created"
}
```

### 层级
- `debug`：开发排障
- `info`：关键流程
- `warn`：异常但已处理
- `error`：需人工关注

### 禁止
- 打印密码、token、身份证
- 打印大 body（长度限制）
- 非结构化字符串（无法检索）

### 库
- Node：pino（首选，快）、winston
- Python：structlog、loguru
- Go：zap、zerolog
- Java：Logback + JSON encoder

## 三、指标

### 四大黄金信号（Google SRE）
- **延迟**（Latency）：p50 / p95 / p99
- **流量**（Traffic）：QPS
- **错误**（Errors）：错误率
- **饱和度**（Saturation）：CPU、内存、连接池

### Prometheus 集成
```ts
import { Histogram, Counter } from 'prom-client';

const httpDuration = new Histogram({
  name: 'http_request_duration_ms',
  help: 'HTTP request duration',
  labelNames: ['method', 'route', 'status'],
  buckets: [5, 10, 25, 50, 100, 250, 500, 1000, 2500],
});

const errors = new Counter({
  name: 'http_errors_total',
  labelNames: ['route', 'code'],
});
```

暴露 `/metrics` 端点。

### 业务指标
- 订单创建数 / 支付成功率
- 注册转化、活跃用户
- 队列堆积、缓存命中率

## 四、分布式追踪

### OpenTelemetry（标准）
```ts
import { NodeSDK } from '@opentelemetry/sdk-node';
import { getNodeAutoInstrumentations } from '@opentelemetry/auto-instrumentations-node';

const sdk = new NodeSDK({
  traceExporter: new OTLPTraceExporter({ url: 'http://otel-collector:4318/v1/traces' }),
  instrumentations: [getNodeAutoInstrumentations()],
});
sdk.start();
```

### 手动 span
```ts
const tracer = trace.getTracer('user-service');
await tracer.startActiveSpan('processOrder', async (span) => {
  try {
    span.setAttribute('orderId', id);
    return await doWork();
  } finally {
    span.end();
  }
}
```

### 链路传播
HTTP 头 `traceparent`（W3C 标准）自动透传。

## 五、健康检查

```ts
@Get('healthz')          // liveness：进程活着
health() { return { ok: true }; }

@Get('readyz')           // readiness：依赖 OK
async ready() {
  await db.ping();
  await redis.ping();
  return { ok: true };
}
```

K8s 用：
- `livenessProbe` 失败 → 重启 Pod
- `readinessProbe` 失败 → 从 LB 摘除

## 六、告警

### 原则
- 基于**症状**报警（用户可感知），不基于**原因**
- 必有 runbook（操作手册）
- 分级：P0（立即）/ P1（工作时间）/ P2（提醒）

### 典型规则
- p99 延迟 > 1s 持续 5min
- 5xx 错误率 > 1% 持续 3min
- DB 连接池利用率 > 80%
- 磁盘剩余 < 20%
- 队列堆积 > 10000

**慎用阈值报警**，引入动态基线更好。

## 七、错误追踪

Sentry / Rollbar / Bugsnag：
- 自动捕获未处理异常
- 去重、频次统计
- 带堆栈 + 上下文（requestId、user）
- 发布版本关联（release tag）

```ts
Sentry.init({ dsn, tracesSampleRate: 0.1 });
Sentry.setUser({ id: user.id });
```

## 八、审计日志

关键操作（登录、删除、权限变更）独立记录：
```
{ actor, action, target, before, after, time, ip }
```
- 单独表 / 单独索引
- 长期保留（合规）
- 不可修改（append-only）

## 九、性能剖析

- Node：`--prof`、clinic.js、0x
- Python：cProfile、py-spy
- Go：pprof（内置强大）
- Java：JFR、async-profiler

线上定期采样 CPU / heap profile。

## 十、动手

1. 接入 pino + requestId，输出 JSON 日志
2. 暴露 `/metrics`，在 Grafana 画黄金信号
3. 接 OpenTelemetry，查看一次请求的完整链路
4. 接 Sentry，制造一次异常验证告警

---

← 返回 [阶段 4 README](./README.md)

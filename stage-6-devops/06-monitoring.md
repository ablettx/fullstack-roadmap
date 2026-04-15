# 6.6 监控与告警

> 目标：生产系统出问题能秒级感知、分钟级定位。

---

## 一、监控对象

```
业务指标 > 应用指标 > 中间件 > 主机 > 网络
```

优先级从上到下（用户感知角度）。

## 二、技术栈

| 分类 | 工具 |
|------|------|
| 指标 | Prometheus + Grafana / Datadog / 云监控 |
| 日志 | Loki + Grafana / ELK / CloudWatch Logs |
| 追踪 | Jaeger / Tempo / Zipkin（都用 OpenTelemetry） |
| 错误 | Sentry / Rollbar |
| 拨测 | UptimeRobot / StatusCake / Pingdom |
| APM 一站式 | New Relic / Datadog APM |

## 三、Prometheus 模型

### 指标类型
- **Counter**：只增（请求数、错误数）
- **Gauge**：涨跌（内存、队列长度）
- **Histogram**：分布（延迟）
- **Summary**：分位（服务端计算）

### Pull 模式
Prom 主动从 `/metrics` 拉取。

### 应用暴露
```ts
import { register, Counter, Histogram } from 'prom-client';
register.setDefaultLabels({ app: 'api' });

const reqDuration = new Histogram({
  name: 'http_request_duration_seconds',
  labelNames: ['method', 'route', 'status'],
  buckets: [0.01, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5],
});

app.get('/metrics', async (_, res) => {
  res.set('Content-Type', register.contentType);
  res.end(await register.metrics());
});
```

## 四、黄金信号（必做）

```promql
# p95 延迟
histogram_quantile(0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m])))

# QPS
sum(rate(http_requests_total[1m]))

# 错误率
sum(rate(http_requests_total{status=~"5.."}[5m]))
  / sum(rate(http_requests_total[5m]))
```

基础设施：CPU、内存、磁盘、网络、DB 连接池、Redis 命中率、MQ 堆积。

## 五、业务指标

- 注册 / 登录成功率
- 下单 / 支付 / 退款数
- 核心漏斗转化
- DAU / MAU

**比技术指标更重要**：用户流程出问题但系统指标"正常"的情况很常见。

## 六、日志

### 原则
- 结构化（JSON）
- 携带 requestId / traceId
- 分级（info / warn / error）
- 不打敏感信息

### 查询
- Loki：LogQL（类似 Prom）
- ES：Kibana DSL

### 日志驱动告警
- 某错误日志 1min 内出现 > N 次 → 告警

## 七、分布式追踪

- 一次请求跨多个服务 → 用 traceId 串起来
- OpenTelemetry 自动插桩
- 查问题顺序：看指标 → 看日志 → 看 trace

```
Request
  ↓ traceId: abc123
API
  ↓ span: db_query
DB
  ↓ span: http_call
Upstream
```

## 八、告警

### 分级
| 级别 | 响应时间 | 触达 |
|------|----------|------|
| P0 | 立即 | 电话 / 值班群 @ everyone |
| P1 | 15 min | 钉钉 / Slack |
| P2 | 工作时间 | 邮件 |

### 规则设计
- **基于症状**（用户能感知）而非原因
  - ✓ 错误率 > 1%、p99 > 1s
  - ✗ CPU 80%（不一定影响用户）
- **持续时间**：避免抖动误报（`for: 5m`）
- **可操作**：告警必须有 runbook 链接

### 告警风暴
- 降噪：依赖告警分组、抑制（DB 挂时不重复报所有依赖它的服务）
- 维护窗口：屏蔽

## 九、On-Call

- 值班轮换 + 交接
- 每次告警有 **runbook**：什么现象、如何定位、怎么止损
- 每次 P0/P1 **postmortem**：原因、影响、改进项
- **Blameless** 文化：对事不对人

## 十、拨测与 SLO

### 外部拨测
从公网访问关键 URL，监控可用性 / 延迟。

### SLO（服务等级目标）
- 可用性：99.9%（月度）→ 每月宕机预算 43 min
- 延迟：p99 < 500ms
- **错误预算**：用完了就停新功能上线

## 十一、仪表板

Grafana 建议板子：
1. **Overview**：黄金信号一屏
2. **API 分路由**：慢接口排行
3. **DB**：连接池、慢查询、锁
4. **业务**：下单、支付漏斗
5. **主机**：节点资源

## 十二、成本监控

- 云账单分日 / 分服务
- 告警阈值：单日超出预算 X
- 定期审计未用资源（闲置 EBS、未用 LB）

## 十三、常见坑

| 坑 | 表现 | 修复 |
|----|------|------|
| 指标过多 | cardinality 爆炸 | 限 label 基数 |
| 告警过多 | 疲劳无视 | 降噪 + 分级 |
| 无 runbook | 值班懵圈 | 每条告警配文档 |
| 只监控技术 | 业务出问题没人知道 | 加业务指标 |
| 日志无 traceId | 无法串联 | 全链路注入 |

## 十四、动手

1. 接入 Prometheus，暴露黄金信号
2. Grafana 建 Overview 仪表板
3. 写 2 条告警规则（错误率 / 延迟），持续 5min 触发
4. 接入 Sentry + OTel，制造一次异常查完整链路

---

← 返回 [阶段 6 README](./README.md)

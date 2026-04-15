# 4.9 消息队列与异步任务

> 目标：异步解耦、削峰、重试，用 MQ 处理长耗时与可失败任务。

---

## 一、为什么要异步

典型场景：
- 发邮件 / 短信 / Push
- 生成报表 / 导出
- 图片视频处理
- 第三方 API 调用（慢、可能失败）
- 订单后处理（积分、消息、通知）

**同步的代价**：接口慢、易超时、失败难恢复。

## 二、选型

| 场景 | 推荐 |
|------|------|
| 应用内任务队列（Node） | **BullMQ**（Redis） |
| Python 任务 | **Celery**（Redis/RabbitMQ） |
| Go 任务 | **Asynq**（Redis） |
| Java 任务 | Spring Batch / XXL-Job |
| 跨服务消息 | **Kafka**、**RabbitMQ**、**RocketMQ**、NATS |
| 云托管 | AWS SQS / GCP PubSub |

### Redis 队列 vs 专业 MQ
- Redis（BullMQ 等）：轻量、易用、适合中小规模
- Kafka / RabbitMQ：高吞吐、持久化强、跨服务

## 三、BullMQ 示例

```ts
import { Queue, Worker } from 'bullmq';

const queue = new Queue('email', { connection: redisConfig });

// 生产
await queue.add('send', { to: 'x@y.com', subject: 'hi' }, {
  attempts: 3,
  backoff: { type: 'exponential', delay: 1000 },
  removeOnComplete: 1000,
});

// 消费
new Worker('email', async (job) => {
  await sendEmail(job.data);
}, { connection: redisConfig, concurrency: 5 });
```

## 四、核心概念

### 消息类型
- **队列**（点对点）：一条消息一个消费者处理
- **发布订阅**：一条消息多个订阅者

### 交付保证
- **At-most-once**：最多一次（可能丢）
- **At-least-once**（主流）：至少一次（可能重）
- **Exactly-once**（难）：幂等消费者 + 去重

### ACK
- 消费成功 → ACK → MQ 删除
- 失败 / 超时 → 重新投递

## 五、幂等消费（必做）

至少一次 = **消息可能重复**。消费者必须幂等。

```ts
async function handleOrderPaid(msg: { orderId: string; idemKey: string }) {
  const ok = await redis.set(`idem:${msg.idemKey}`, '1', 'NX', 'EX', 86400);
  if (!ok) return;  // 已处理

  await db.transaction(async (tx) => {
    await updateOrder(tx, msg.orderId);
    await awardPoints(tx, msg.orderId);
  });
}
```

**幂等键来源**：业务 ID（orderId）或显式 idempotencyKey。

## 六、重试与死信

### 重试
- 指数退避：1s → 2s → 4s → 8s
- 最大次数：3 ～ 5

### 死信队列（DLQ）
超最大次数 → 进 DLQ
- 人工介入 / 告警
- 定期消费 DLQ 做修复

## 七、延迟任务

```ts
await queue.add('remind', data, { delay: 3600_000 });  // 1 小时后
```

底层：
- BullMQ：ZSet + 轮询
- RabbitMQ：`x-delayed-message` 插件 / TTL + DLX
- Kafka：不原生支持，要自己实现

## 八、顺序消费

MQ 默认**并发消费 = 无序**。需顺序时：
- Kafka：同一 partition 严格有序 → 按业务键分区（如 userId）
- RabbitMQ：单消费者 + prefetch=1
- 代价：吞吐下降

## 九、消息设计

### 幂等键
每条消息带唯一 `messageId` / `idempotencyKey`。

### 版本化
```json
{
  "version": 1,
  "type": "order.paid",
  "orderId": "xxx",
  "timestamp": 1700000000
}
```

### 避免大消息
- Body 控制在 KB 级
- 大对象：存 OSS，消息里只放 URL

## 十、事务消息（跨库）

**问题**：写 DB 成功，发 MQ 失败 → 不一致。

### 本地消息表
```sql
-- 同一事务
INSERT INTO orders ...;
INSERT INTO outbox (topic, payload) VALUES (...);
```
后台 job 扫 outbox 推 MQ，成功后删/标记。

### CDC（Debezium + Kafka）
读 binlog 自动发事件，零侵入。

## 十一、监控

- 队列长度（堆积）
- 消费延迟
- 重试率 / 死信数
- 消费者存活数

**堆积报警**是重中之重。

## 十二、动手

1. 接一个 BullMQ / Celery，把发邮件改异步
2. 写一个幂等消费者（数据库唯一索引或 Redis NX）
3. 配置重试 + 死信队列
4. 实现一个本地消息表 outbox

---

← 返回 [阶段 4 README](./README.md)

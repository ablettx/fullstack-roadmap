# 4.8 缓存与 Redis

> 目标：用 Redis 解决热点读、计数、锁、限流等典型问题。

---

## 一、缓存层次

```
浏览器缓存 → CDN → 反向代理 → 应用内存 → Redis → DB
```

越近越快，越远越全。

## 二、典型使用模式

### Cache-Aside（最常见）
```ts
async function getUser(id: string) {
  const key = `user:${id}`;
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  const user = await db.user.findUnique({ where: { id } });
  if (user) await redis.set(key, JSON.stringify(user), 'EX', 300);
  return user;
}
```

**更新**：先改 DB，再删缓存（不是更新缓存）。

### Read-Through / Write-Through
框架/代理负责读写透传，应用无感（如部分 ORM 插件）。

### Write-Behind
写 Redis 立即返回，异步刷 DB。性能高但**可能丢数据**。

## 三、缓存三大问题

### 穿透（查不存在的 key）
- 布隆过滤器
- 空值也缓存（短 TTL）

### 击穿（热 key 过期瞬间被打穿）
- 互斥锁（SETNX）重建
- 逻辑过期（不真过期，后台刷新）

### 雪崩（大量 key 同时过期）
- TTL 加随机抖动（`300 + rand(60)`）
- 分级过期

## 四、数据结构选型

| 结构 | 用途 |
|------|------|
| String | 计数器（`INCR`）、简单缓存 |
| Hash | 对象字段 |
| List | 队列、最近 N 条 |
| Set | 去重、标签、好友 |
| ZSet | 排行榜、延迟队列 |
| HyperLogLog | 基数统计（UV） |
| Bitmap | 签到、活跃 |
| Stream | 消息队列（轻量） |

## 五、分布式锁

```ts
async function withLock<T>(key: string, ttl: number, fn: () => Promise<T>) {
  const token = randomUUID();
  const ok = await redis.set(`lock:${key}`, token, 'NX', 'EX', ttl);
  if (!ok) throw new Error('locked');

  try {
    return await fn();
  } finally {
    // Lua 保证原子性：token 匹配才删
    await redis.eval(`
      if redis.call('get', KEYS[1]) == ARGV[1]
      then return redis.call('del', KEYS[1]) else return 0 end
    `, 1, `lock:${key}`, token);
  }
}
```

**要点**：
- `NX`（不存在才设置）+ `EX`（自动过期）
- token 防误删别人的锁
- 业务时间可能超过 TTL：Redlock / 看门狗续期

**慎用**：高并发场景优先考虑乐观锁或队列。

## 六、限流

### 固定窗口
```ts
const count = await redis.incr(`ratelimit:${userId}:${minute}`);
if (count === 1) await redis.expire(key, 60);
if (count > limit) throw new RateLimitError();
```

### 滑动窗口（Lua）
用 ZSet 存时间戳，按窗口清理。

### 令牌桶
`redis-cell` 模块：`CL.THROTTLE key 15 30 60 1`

## 七、消息与延迟

### 发布订阅
```ts
redis.publish('events', JSON.stringify(event));
redis.subscribe('events', (msg) => { ... });
```
**不持久化**，断开会丢，适合通知。

### 延迟任务
- ZSet：score=执行时间戳，后台轮询 `ZRANGEBYSCORE`
- Stream + 消费组：更健壮

## 八、Key 规范

```
<业务>:<资源>:<id>[:<字段>]
user:profile:42
order:status:01HXX
ratelimit:login:192.168.1.1
```

- 英文 + 冒号分层
- TTL 必须加（除非明确永久）
- 大 key 禁止（>10KB 拆分）
- 热 key 注意（可做本地二级缓存）

## 九、监控

- `INFO` / `SLOWLOG`
- 命中率：`keyspace_hits / (hits + misses)`
- 内存：`used_memory` / `maxmemory`
- 慢查询：`slowlog get 10`

## 十、一致性误区

**不存在"先更新 DB 再更新缓存"的完美方案**。
推荐：**删缓存**而不是更新，让下次读重建。
- 删除失败怎么办？→ 短 TTL 兜底 + 重试队列
- 极端一致性要求 → 不用缓存，或用 CDC（binlog 同步）

## 十一、动手

1. 为热点查询加 Cache-Aside
2. 实现一个分布式锁 + 单元测试
3. 实现基于 Redis 的接口限流
4. 用 ZSet 做一个排行榜（Top 10）

---

← 返回 [阶段 4 README](./README.md)

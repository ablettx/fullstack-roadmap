# 1.4 并发与异步

> 目标：理解并发模型，会用主力语言的并发原语解决真实问题。

---

## 一、概念辨析

- **并发（Concurrency）**：同一时间处理多任务（逻辑上）
- **并行（Parallelism）**：真正同时执行（物理上，多核）
- **异步（Asynchrony）**：不阻塞等待，结果通过回调 / Promise / await 获取

比喻：
- 并发 = 一个人同时煮饭、洗衣（切换）
- 并行 = 两个人各干一件
- 异步 = 你点完外卖去干别的，送到再通知

## 二、线程 vs 协程 vs 事件循环

| 模型 | 代表 | 特点 |
|------|------|------|
| 多线程 | Java、C++、C# | 抢占式、栈空间大、切换成本高 |
| 协程 | Go、Kotlin、Python asyncio、Rust async | 用户态调度、轻量、百万级可行 |
| 事件循环 | Node.js、浏览器 | 单线程 + 异步 IO |
| Actor | Erlang / Akka | 消息传递、无共享状态 |

## 三、JavaScript / TypeScript

### 事件循环
```
调用栈 Call Stack
    ↑
微任务队列 Microtask (Promise.then, queueMicrotask)
宏任务队列 Macrotask (setTimeout, setImmediate, I/O)
```

每次执行：执行栈清空 → 执行**所有**微任务 → 取一个宏任务 → 循环。

### Promise
```ts
const p = fetch('/api');
p.then(r => r.json()).catch(e => console.error(e));

Promise.all([p1, p2])       // 全部成功
Promise.race([p1, p2])      // 最先返回
Promise.allSettled([p1,p2]) // 全部完成（不论成功失败）
Promise.any([p1, p2])       // 最先成功
```

### async / await
```ts
async function load() {
  try {
    const r = await fetch(url);
    return await r.json();
  } catch (e) {
    // 处理
  }
}
```

### 并发控制
```ts
// 限制同时 N 个
import pLimit from 'p-limit';
const limit = pLimit(5);
await Promise.all(urls.map(u => limit(() => fetch(u))));
```

### 取消（AbortController）
```ts
const ctrl = new AbortController();
fetch(url, { signal: ctrl.signal });
ctrl.abort();
```

## 四、Go

### goroutine + channel
```go
func main() {
  ch := make(chan int, 10)
  var wg sync.WaitGroup
  for i := 0; i < 5; i++ {
    wg.Add(1)
    go func(id int) {
      defer wg.Done()
      ch <- id * 2
    }(i)
  }
  go func() { wg.Wait(); close(ch) }()
  for v := range ch {
    fmt.Println(v)
  }
}
```

### select
```go
select {
case msg := <-ch1: ...
case ch2 <- 42: ...
case <-time.After(3 * time.Second): ...
case <-ctx.Done(): ...
}
```

### Context（贯穿所有并发 API）
```go
ctx, cancel := context.WithTimeout(parent, 5*time.Second)
defer cancel()
resp, err := http.GetWithContext(ctx, url)
```

### 常用包
- `sync.Mutex` / `sync.RWMutex` / `sync.Once` / `sync.Pool`
- `sync.WaitGroup` / `errgroup.Group`
- `atomic`

## 五、Python

### asyncio
```python
import asyncio, aiohttp

async def fetch(session, url):
    async with session.get(url) as r:
        return await r.text()

async def main():
    async with aiohttp.ClientSession() as s:
        results = await asyncio.gather(
            *(fetch(s, u) for u in urls)
        )

asyncio.run(main())
```

### 多线程 / 多进程
- GIL：CPU 密集用多进程（`multiprocessing` / `concurrent.futures.ProcessPoolExecutor`）
- IO 密集用 asyncio 或线程池

## 六、Java

### 经典
- `Thread` / `Runnable` / `Callable`
- `ExecutorService` + 线程池（FixedThreadPool、CachedThreadPool）
- `Future` / `CompletableFuture`

### 现代
- **虚拟线程（Virtual Threads，Java 21）**：轻量级，百万级可行
- Structured Concurrency（预览）

## 七、通用陷阱

### 竞态条件（Race Condition）
多线程共享变量无保护。

**解决**：锁、原子变量、通道（CSP）、不可变数据。

### 死锁（Deadlock）
A 持有锁 1 等锁 2，B 持有锁 2 等锁 1。

**预防**：锁顺序一致、超时释放、避免嵌套锁。

### 活锁 / 饥饿
不断重试但没人真正前进；或某线程永远拿不到资源。

### 线程池陷阱
- 无界队列 → OOM
- 拒绝策略不合适 → 请求丢失
- 任务包吞异常 → 线程池静默

## 八、练习

1. 并发下载器：给一堆 URL，控制最多 N 并发
2. 超时与取消：10 秒内任一返回就采用结果
3. 生产者 / 消费者模式（channel 或 Queue）
4. 并发计数器（用锁 vs 原子）
5. 实现一个 `sleep(ms)` 但支持取消

## 九、推荐阅读

- 《Java 并发编程实战》
- Go：[Go Concurrency Patterns](https://talks.golang.org/2012/concurrency.slide)
- JS：[What the heck is the event loop](https://www.youtube.com/watch?v=8aGhZQkoFbQ)

---

← 返回 [阶段 1 README](./README.md)

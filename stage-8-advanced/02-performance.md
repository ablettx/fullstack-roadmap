# 8.2 性能工程

> 方向：以数据驱动的方式定位瓶颈、优化系统端到端延迟与吞吐。

---

## 一、方法论

```
定义目标 → 测量 → 定位瓶颈 → 优化 → 验证 → 持续监控
```

**没测量就没有优化**。先定 SLO（延迟、吞吐、错误率），再动手。

## 二、前端性能

### Core Web Vitals
- **LCP**（最大内容绘制）< 2.5s
- **INP**（交互响应）< 200ms
- **CLS**（布局偏移）< 0.1

### 关键手段
- **首屏**：SSR / SSG、关键 CSS 内联、预加载
- **包体积**：代码分割、按需加载、tree-shaking、去重依赖
- **资源**：WebP/AVIF、字体子集、font-display: swap
- **缓存**：HTTP 缓存、Service Worker、CDN
- **渲染**：虚拟列表、防抖节流、减少重排
- **预取**：`<link rel="preload/prefetch/preconnect/dns-prefetch">`

### 工具
- Lighthouse / PageSpeed Insights
- WebPageTest
- Chrome DevTools Performance / Coverage
- `web-vitals` 库上报真实用户指标（RUM）

## 三、后端性能

### 压测
| 工具 | 特点 |
|------|------|
| **k6** | JS 脚本，易维护 |
| wrk | C，极轻量 |
| hey | Go，命令行友好 |
| vegeta | Go，模式灵活 |
| JMeter | GUI，复杂场景 |

```js
// k6
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  scenarios: {
    ramp: {
      executor: 'ramping-vus',
      stages: [
        { duration: '1m', target: 50 },
        { duration: '3m', target: 50 },
        { duration: '30s', target: 0 },
      ],
    },
  },
  thresholds: { http_req_duration: ['p(95)<300'] },
};

export default () => {
  const res = http.get('https://api.example.com/users');
  check(res, { 'status 200': (r) => r.status === 200 });
};
```

### Profiling
| 语言 | 工具 |
|------|------|
| Node | clinic.js、0x、`--prof`、`--cpu-prof` |
| Python | cProfile、py-spy、scalene |
| Go | pprof（内置强大） |
| JVM | async-profiler、JFR、JMC |

关注：CPU 热点、内存分配、GC、锁竞争。

## 四、瓶颈定位顺序

```
1. 网络（RTT、带宽、CDN）
2. 前端渲染（JS / CSS / 图片）
3. 后端接口（业务代码、序列化）
4. 数据库（SQL、索引、连接池）
5. 下游依赖（外部 API）
6. 硬件（CPU / 内存 / 磁盘 / 网络）
```

用 APM / OTel trace 一目了然。

## 五、数据库优化

回顾阶段 5：
- 索引 + EXPLAIN
- 覆盖索引
- 避免 OFFSET 深翻页
- N+1 问题
- 读写分离、分库分表（重活）
- 批量代替循环

## 六、缓存优化

- 多级缓存：浏览器 → CDN → 应用内存 → Redis → DB
- 热点 key 识别 + 本地缓存降级
- 缓存穿透 / 击穿 / 雪崩防护

## 七、并发优化

- 连接池（DB、HTTP）
- 异步化（MQ、Future / Promise.all）
- 批处理（DataLoader、batch API）
- 避免锁竞争（减少临界区、无锁数据结构）

## 八、JVM / Node 调优

### JVM
- Heap 大小、GC 算法（G1 / ZGC）
- -XX:+HeapDumpOnOutOfMemoryError

### Node
- `--max-old-space-size`
- 避免同步阻塞（sync API）
- Worker Threads 处理 CPU 密集

## 九、容量规划

```
目标：双十一峰值 5 万 QPS，p99 < 200ms
估算：
- 单实例 500 QPS → 100 实例
- DB 单库 5k QPS → 需分片 10 片
- 预留 50% 余量
```

周期性压测 + 容量评估。

## 十、可持续性能

- CI 接入性能测试（Lighthouse CI、k6 smoke）
- 性能回归报警（p99 上涨 20% 告警）
- RUM 真实用户数据
- 性能预算：包体积、LCP 门槛

## 十一、动手

1. 用 Lighthouse 给自己网站打分，优化到 90+
2. 用 k6 压测一个关键接口，画延迟分布
3. 用 pprof / clinic 找 CPU 热点
4. 建一个性能看板 + 回归告警

---

← 返回 [阶段 8 README](./README.md)

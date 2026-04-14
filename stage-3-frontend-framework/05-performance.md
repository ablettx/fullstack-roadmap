# 3.5 前端性能优化

> 目标：系统掌握前端性能手段，能把一个慢应用提速到 Lighthouse 90+。

---

## 一、度量指标

### Core Web Vitals
- **LCP**（Largest Contentful Paint）< 2.5s
- **INP**（Interaction to Next Paint）< 200ms（取代 FID）
- **CLS**（Cumulative Layout Shift）< 0.1

### 其他
- FCP（First Contentful Paint）< 1.8s
- TTFB（Time to First Byte）< 600ms
- TBT（Total Blocking Time）< 200ms
- Speed Index

### 线上采集
```ts
import { onLCP, onINP, onCLS } from 'web-vitals';
onLCP(sendToAnalytics);
onINP(sendToAnalytics);
onCLS(sendToAnalytics);
```

## 二、关键路径优化

### 减少请求数
- 合并 CSS / JS（构建自动处理）
- SVG 雪碧图 / 字体图标 / 内联 SVG
- HTTP/2 Server Push → 现代用 preload

### 减小体积
- 按需加载：`import()` 动态导入
- Tree Shaking：Vite / Rollup 默认开启
- 移除未使用依赖：`depcheck` / `knip`
- 包体积分析：`rollup-plugin-visualizer`

### 加快首屏
- SSR / SSG
- Critical CSS 内联
- 预加载关键资源：
  ```html
  <link rel="preload" as="font" href="/fonts/main.woff2" crossorigin>
  <link rel="preconnect" href="https://cdn.example.com">
  <link rel="dns-prefetch" href="https://cdn.example.com">
  ```

## 三、资源优化

### 图片
- 格式：AVIF > WebP > JPEG > PNG
- 响应式：
  ```html
  <img
    srcset="img-320.webp 320w, img-640.webp 640w, img-1280.webp 1280w"
    sizes="(max-width: 768px) 100vw, 50vw"
    loading="lazy" decoding="async"
    src="img-640.webp" alt="..." />
  ```
- 占位：LQIP / BlurHash / 主色背景
- CDN 自动裁剪与格式转换

### 字体
- Subset（只打包需要的字符）
- `font-display: swap`（避免空白）
- `preload` 首屏字体
- 用系统字体栈（中文首选）

### 视频
- HLS / DASH 流式
- 懒加载（IntersectionObserver）

## 四、JS 执行优化

### 代码分割
```tsx
// React
const Heavy = React.lazy(() => import('./Heavy'));
<Suspense fallback={<Loader />}><Heavy /></Suspense>

// Vue
const Heavy = defineAsyncComponent(() => import('./Heavy.vue'));
```

- 路由级分割（每个路由一个 chunk）
- 组件级分割（大弹窗、富文本编辑器）
- 第三方库分割（echarts、monaco-editor）

### 避免长任务
- > 50ms 的 JS 任务会阻塞交互
- 切分：`requestIdleCallback`、`scheduler.postTask`
- 重计算交给 Web Worker
  ```ts
  const worker = new Worker(new URL('./worker.ts', import.meta.url), { type: 'module' });
  ```

### 减少重渲染
- React：`memo` + `useMemo` + `useCallback`（有证据再用）
- Vue：`v-memo`、`shallowRef`
- 避免 props 每次是新对象/函数

## 五、列表优化

### 虚拟滚动
- React：`@tanstack/react-virtual` / `react-window`
- Vue：`@tanstack/vue-virtual` / `vue-virtual-scroller`

适用：列表项 > 200、每项复杂。

### 分页 / 无限滚动
- 优先游标分页（避免深翻页）
- IntersectionObserver 触发下一页

### key 优化
用稳定唯一 ID，避免 index。

## 六、网络层优化

### HTTP 缓存
- 强缓存：带 hash 静态资源 `immutable`
- 协商缓存：HTML / API

### Service Worker
- 离线可用
- 请求拦截与缓存
- 工具：Workbox

### 预取
- `<link rel="prefetch">` 下一个可能访问的路由
- TanStack Query `prefetchQuery`

### 并发控制
- 同一资源去重
- 限流防抖

## 七、渲染优化

### CSS
- 避免通配选择器 `*` 加昂贵属性
- 减少选择器嵌套深度
- 动画用 `transform` / `opacity`（GPU）
- `content-visibility: auto`（跳过屏幕外渲染）

### 避免强制同步布局
```ts
// 差（读写交替）
items.forEach(el => {
  el.style.width = el.offsetWidth + 10 + 'px';  // 每次触发 reflow
});

// 好（先读后写）
const widths = items.map(el => el.offsetWidth);
items.forEach((el, i) => el.style.width = widths[i] + 10 + 'px');
```

### CLS 防抖
- 给图片 / iframe / 广告位置固定尺寸占位
- 字体预加载避免 FOIT/FOUT
- 插入内容避免挤压已有内容

## 八、度量与分析工具

| 工具 | 用途 |
|------|------|
| Lighthouse | 综合评分（本地 / CI） |
| Chrome Performance | 运行时剖析（flame chart） |
| Chrome Memory | 内存泄漏排查 |
| WebPageTest | 真实网络环境测试 |
| PageSpeed Insights | 线上页面评估 |
| Bundle Analyzer | 包体积分析 |
| Sentry Performance | 线上性能监控 |

## 九、性能清单（Checklist）

### 开发期
- [ ] Vite 构建体积控制（主包 < 500KB gzip）
- [ ] 路由级代码分割
- [ ] 图片使用 WebP/AVIF + 响应式
- [ ] 字体 Subset + preload
- [ ] 组件懒加载大型依赖

### 线上
- [ ] HTTPS + HTTP/2 或 HTTP/3
- [ ] 静态资源 CDN
- [ ] 正确缓存策略
- [ ] gzip/brotli 压缩
- [ ] web-vitals 采集
- [ ] Sentry 监控

## 十、动手

1. 找一个现有项目，用 Lighthouse 跑分
2. 针对 LCP / INP / CLS 分别做至少一项优化，记录数据对比
3. 实现虚拟滚动列表（1 万条数据流畅）
4. 用 Web Worker 处理大数据排序

## 十一、推荐资源

- [web.dev Performance](https://web.dev/learn/performance)
- [patterns.dev](https://www.patterns.dev/)
- [High Performance Browser Networking](https://hpbn.co/)

---

← 返回 [阶段 3 README](./README.md)

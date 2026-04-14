# 2.5 浏览器原理与性能

> 周期：3 ～ 5 天
> 目标：理解浏览器从请求到渲染的每一步，能做出合理优化。

---

## 一、渲染流水线

```
HTML → 解析 → DOM Tree
CSS  → 解析 → CSSOM Tree
              ↓
        Render Tree
              ↓
           Layout（计算位置/大小，又称 Reflow）
              ↓
           Paint（绘制到图层）
              ↓
           Composite（合成层）
```

### 重排 vs 重绘
- **重排（Reflow / Layout）**：几何变化（宽高、位置、新增删除节点）
- **重绘（Repaint）**：仅视觉变化（颜色、阴影）

**代价**：重排 > 重绘 > 合成。

### 触发重排的操作
- 读 `offsetWidth / clientHeight / getBoundingClientRect`
- 修改 `width / height / padding / margin / top / left`
- 添加/删除 DOM 节点
- 窗口 resize、字体变化

### 规避
- 批量修改：`display: none` → 改 → 恢复
- 用 `transform` / `opacity` 代替 `top/left`
- `requestAnimationFrame` 对齐帧
- 避免强制同步布局（读写分离）

## 二、关键渲染路径（CRP）

影响首屏的资源：
- **阻塞**：HTML 解析 / CSS / 同步 JS
- **非阻塞**：async JS / 图片 / 字体（loading）

### 优化手段
- CSS 尽快加载（放 `<head>`、避免 `@import`）
- JS 放 `<body>` 末尾 / 用 `defer`
- Critical CSS 内联首屏样式
- 预加载：`<link rel="preload" as="font">`
- DNS 预解析：`<link rel="dns-prefetch">`
- 预连接：`<link rel="preconnect">`

## 三、合成层（Compositing Layer）

触发层创建：
- `transform: translateZ(0)` / `will-change: transform`
- `position: fixed / sticky`
- `opacity < 1` + 动画
- `<video>` / `<canvas>`

**好处**：动画走 GPU，不触发重排重绘。
**坏处**：过多层 → 内存爆炸，慎用 `will-change`。

## 四、事件循环（浏览器版）

```
每一帧：
  宏任务一个
  → 清空微任务
  → requestAnimationFrame 回调
  → 样式/布局计算
  → 绘制
```

`requestIdleCallback`：浏览器空闲时执行（低优先级任务）。

## 五、存储

| 方式 | 容量 | 生命周期 | 跨标签页 |
|------|------|----------|----------|
| Cookie | 4KB | 可设 | ✅ |
| localStorage | 5 ～ 10MB | 永久 | ✅ |
| sessionStorage | 5 ～ 10MB | 标签页关闭 | ❌ |
| IndexedDB | 较大 | 永久 | ✅ |
| Cache API（Service Worker） | 较大 | 永久 | ✅ |

## 六、缓存策略

### 强缓存
- `Cache-Control: max-age=31536000, immutable`
- `Expires`（老字段，已被 Cache-Control 取代）

命中不请求服务器，直接读浏览器缓存。

### 协商缓存
- `ETag` / `If-None-Match`
- `Last-Modified` / `If-Modified-Since`

命中返回 304，节省带宽。

### 实战
- HTML：`Cache-Control: no-cache`（用协商）
- 带 hash 的静态资源：`max-age=31536000, immutable`
- API 响应：按数据特性定

## 七、性能指标（Core Web Vitals）

| 指标 | 含义 | 优秀阈值 |
|------|------|----------|
| **LCP** | 最大内容绘制 | < 2.5s |
| **FID / INP** | 输入延迟 | < 100ms / 200ms |
| **CLS** | 累计布局偏移 | < 0.1 |
| **FCP** | 首次内容绘制 | < 1.8s |
| **TTFB** | 首字节时间 | < 600ms |

### 测量工具
- Chrome DevTools Performance / Lighthouse
- [PageSpeed Insights](https://pagespeed.web.dev/)
- [WebPageTest](https://www.webpagetest.org/)
- `web-vitals` JS 库（线上采集）

## 八、性能优化清单

### 网络
- HTTP/2 或 HTTP/3
- CDN 加速静态资源
- 压缩：gzip / brotli
- 合理缓存策略

### 资源
- 代码分割：路由级 + 组件级
- Tree Shaking
- 图片：WebP / AVIF、响应式 srcset、懒加载
- 字体：`font-display: swap`、Subset（按需切字）

### JS
- 避免长任务（> 50ms）
- 大计算交给 Web Worker
- 列表虚拟化
- memo / 防抖节流

### CSS
- 避免深层选择器
- 减少 CSS-in-JS 的运行时
- 关键 CSS 内联

### 渲染
- 避免强制同步布局
- 动画用 transform/opacity
- `content-visibility: auto`（屏幕外跳过渲染）

## 九、安全

### 同源策略
协议 + 域名 + 端口完全一致。

### CORS
跨源资源共享，详见阶段 0.3。

### CSP（Content Security Policy）
限制资源来源，防 XSS。
```
Content-Security-Policy: default-src 'self'; img-src *; script-src 'self' cdn.example.com
```

### 常见攻击
- **XSS**：输入未转义 → 执行恶意脚本
  - 防御：转义输出、CSP、避免 `innerHTML`
- **CSRF**：借你 cookie 发请求
  - 防御：SameSite Cookie、CSRF Token、验证 Origin/Referer
- **Clickjacking**：iframe 覆盖欺骗点击
  - 防御：`X-Frame-Options: DENY`

### Cookie 安全
```
Set-Cookie: token=xxx; HttpOnly; Secure; SameSite=Strict; Path=/
```

## 十、动手

1. 用 DevTools Performance 录制一段操作，分析长任务
2. 把首屏 LCP 从 > 4s 优化到 < 2.5s
3. 实现一个图片懒加载（IntersectionObserver）
4. 设置完整 CSP 头并修复违规

## 十一、推荐资源

- [High Performance Browser Networking](https://hpbn.co/)（免费）
- [web.dev](https://web.dev/learn/)
- 《Web 性能权威指南》

---

← 返回 [阶段 2 README](./README.md)

# 阶段 2 — 前端基础

> 周期：6 ～ 10 周
> 前置：阶段 0 / 1
> 目标：掌握 Web 三件套与现代前端工具链，能脱离框架写出高质量页面与可复用组件。

---

## 细分文档

| # | 主题 | 文档 |
|---|------|------|
| 2.1 | HTML5 | [01-html.md](./01-html.md) |
| 2.2 | CSS3 | [02-css.md](./02-css.md) |
| 2.3 | JavaScript ES6+ | [03-javascript.md](./03-javascript.md) |
| 2.4 | TypeScript | [04-typescript.md](./04-typescript.md) |
| 2.5 | 浏览器原理与性能 | [05-browser.md](./05-browser.md) |
| 2.6 | 前端工具链 | [06-toolchain.md](./06-toolchain.md) |

以下为阶段总览，细节请进入子文档。

---

## 一、学习目标

- 熟练书写语义化、无障碍、响应式的 HTML/CSS
- 精通现代 JavaScript（ES6+）与 TypeScript
- 理解浏览器渲染原理与性能优化基础
- 能独立搭建构建工具链（Vite + TS + Lint + Prettier）
- 能脱离框架实现常见 UI 组件

---

## 二、HTML5（3 ～ 5 天）

### 核心知识
- 文档结构：`<!DOCTYPE>` / `<html>` / `<head>` / `<body>`
- 语义化标签：`header nav main section article aside footer`
- 表单：`input select textarea` 各类型、`form` 提交与校验
- 多媒体：`img picture video audio`（含懒加载 `loading="lazy"`）
- 无障碍（a11y）：`aria-*` 属性、`role`、语义化、键盘导航
- SEO 基础：meta 标签、Open Graph、结构化数据
- 现代特性：`<dialog>` `<details>` `<template>` `<slot>`（Web Components）

### 动手练习
- 写一个符合 W3C 校验、Lighthouse a11y 满分的个人主页

---

## 三、CSS3（7 ～ 10 天）

### 基础
- 选择器：层级、伪类、伪元素、属性选择器、优先级
- 盒模型：`content-box` vs `border-box`
- 定位：static / relative / absolute / fixed / sticky
- BFC、层叠上下文（stacking context）
- 继承与层叠规则

### 布局
- **Flexbox**：`display: flex`，主轴/交叉轴，对齐、换行、间距
- **Grid**：`grid-template-columns/rows`、`grid-area`、`auto-fit / auto-fill`
- 响应式：媒体查询、`rem / em / vw / vh / clamp()`、容器查询（@container）
- 移动端适配：viewport meta、1px 边框问题、安全区域

### 视觉与交互
- 字体与排版：`font-family` / `line-height` / `letter-spacing`
- 颜色：`rgb / hsl / oklch`、CSS 变量（custom properties）
- 渐变、阴影、圆角、背景图
- 动画：`transition` / `transform` / `animation` + `@keyframes`
- 滤镜：`filter` / `backdrop-filter`

### 工程化
- CSS 变量与主题切换（深色模式）
- CSS Modules / Scoped CSS
- Tailwind CSS（推荐深入）
- Sass / Less（了解即可）

### 动手练习
- 复刻 3 个经典页面（如 Apple、Stripe、Linear 首页片段）
- 实现一个完整的响应式导航栏（移动端抽屉 + 桌面端下拉）

---

## 四、JavaScript ES6+（2 ～ 3 周）

### 语言核心
- `let / const / var`，作用域与暂时性死区
- 箭头函数、默认参数、剩余/展开
- 解构赋值、模板字符串
- 类与继承（class / extends / super）
- 模块化：ES Modules（import / export）、CommonJS 对比

### 异步编程
- 事件循环：宏任务 / 微任务、调用栈、任务队列
- Promise：状态、链式、`all / race / allSettled / any`
- `async / await` 与错误处理
- 生成器（Generator）与迭代器（了解）

### 内置对象与 API
- Array：`map filter reduce find some every flat` 等
- Object：`Object.keys / values / entries`、`Object.freeze`、可选链 `?.`、空值合并 `??`
- String / Number / Date / Math
- Set / Map / WeakMap / WeakSet
- Symbol 与迭代协议

### 浏览器 API
- DOM：选择、遍历、增删、事件委托、自定义事件
- BOM：location、history（pushState）、navigator、storage
- Fetch API、AbortController（请求取消）
- Web Storage：localStorage / sessionStorage
- IndexedDB（了解）
- Intersection / Resize / Mutation Observer
- Web Workers（了解）

### 动手练习
- 手写实现：`debounce` / `throttle` / `deepClone` / `Promise.all` / `EventEmitter`
- 不用框架写一个购物车 + 表单校验的 demo

---

## 五、TypeScript（1 ～ 2 周）

- 基础类型、字面量类型、联合与交叉
- 接口 `interface` vs 类型别名 `type`
- 泛型与泛型约束
- 条件类型、映射类型、模板字面量类型
- 工具类型：`Partial / Required / Pick / Omit / Record / Returntype`
- 类型守卫、断言、unknown vs any
- 声明文件 `.d.ts`
- `tsconfig.json` 关键配置：`strict / target / module / paths`

**动手**：把阶段 4 的 JS 练习全部迁移到 TS。

---

## 六、浏览器原理基础（3 ～ 5 天）

- 渲染流程：HTML → DOM → CSSOM → Render Tree → Layout → Paint → Composite
- 重排（reflow）与重绘（repaint）及其触发场景
- 合成层与 GPU 加速
- 关键渲染路径与首屏优化
- Event Loop 在浏览器中的表现
- 缓存策略：强缓存（`Cache-Control / Expires`）与协商缓存（`ETag / Last-Modified`）
- 同源策略与 CORS、CSP

---

## 七、工具链（3 ～ 5 天）

- **包管理**：pnpm（推荐）/ npm / yarn；workspace 与 monorepo
- **构建工具**：Vite（主推），理解 esbuild / Rollup / webpack 差异
- **Lint / Format**：ESLint + Prettier + EditorConfig
- **Git Hooks**：husky + lint-staged + commitlint
- **版本管理**：语义化版本、changeset
- **浏览器 DevTools**：Elements / Console / Sources（断点）/ Network / Performance / Application

---

## 八、每周计划建议

| 周 | 主题 | 产出 |
|----|------|------|
| 1 | HTML + CSS 基础 | 语义化 + 响应式个人主页 |
| 2 | Flex + Grid 深入 | 3 个页面复刻 |
| 3 | CSS 动画 + Tailwind | 组件样式库雏形 |
| 4 | JS 核心 + 异步 | 手写 debounce/Promise |
| 5 | DOM / 事件 / Fetch | 纯 JS 购物车 demo |
| 6 | TypeScript 基础 | 迁移前面项目到 TS |
| 7 | 浏览器原理 + 性能 | Lighthouse 优化报告 |
| 8 | 工具链 + 组件库 | 发布一个 npm 包 |

---

## 九、产出清单

- [ ] 纯 HTML/CSS/JS 实现的响应式个人主页（含深色模式）
- [ ] 至少 3 个经典页面复刻
- [ ] 一个 TypeScript 小组件库（Button / Modal / Form / Tabs）发布到 npm
- [ ] 一份浏览器渲染与性能优化笔记
- [ ] Lighthouse 分数：Performance / Accessibility / Best Practices / SEO 全 90+ 的页面

---

## 十、自测清单

- [ ] 解释"重排"与"重绘"触发条件
- [ ] 手写 `Promise.all`
- [ ] 说清楚 `==` 与 `===`、`null` 与 `undefined` 差异
- [ ] 能用 Flex 和 Grid 分别实现常见布局
- [ ] 能解释事件循环中宏任务与微任务执行顺序
- [ ] 看到 CORS 报错能迅速定位是请求头还是服务端配置问题

---

## 十一、常见坑

1. **跳过原生直接学框架**：遇到非框架问题（浏览器 API、CSS 布局）就抓瞎。
2. **CSS 全靠 Tailwind**：不理解底层规则，复杂布局会吃力。
3. **TypeScript 滥用 `any`**：相当于没写类型。
4. **不用 DevTools**：调试效率极低。

---

上一阶段 ← [阶段 1 语言与算法](./stage-1-language-ds.md)
下一阶段 → [阶段 3 前端框架进阶](./stage-3-frontend-framework.md)

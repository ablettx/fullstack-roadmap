# 8.7 大前端进阶

> 方向：从组件开发走向前端架构与复杂场景落地。

---

## 一、渲染模式全家桶

| 模式 | 描述 | 代表框架 |
|------|------|----------|
| **CSR** | 客户端渲染 | Vue / React SPA |
| **SSR** | 服务端渲染 | Next / Nuxt / Remix |
| **SSG** | 构建时生成 | Next / Astro / VitePress |
| **ISR** | 增量静态再生成 | Next |
| **Islands** | 部分 hydration | Astro / Qwik |
| **RSC** | React Server Components | Next 14+ |
| **Edge** | 边缘渲染 | Next Edge / CF Workers |

### 选型
- 内容站 / 博客：**SSG / Astro**
- 营销 + 应用混合：**Next / Nuxt**
- 强交互应用：**SPA 或 Remix**
- 超强 SEO + 动态：**SSR + ISR**

## 二、React Server Components

- 组件在**服务端**执行，不打包进 bundle
- 直接读 DB，不需要 API 层
- 与 Client Component 配合
- 代表：Next.js App Router

**适合**：数据密集页面、SEO 场景
**限制**：不能用 state / effect、不能在客户端序列化函数

## 三、Edge Computing

- **Cloudflare Workers / Vercel Edge**：V8 isolate，冷启动 <1ms
- 全球 200+ 节点就近执行
- 适合：个性化、地理路由、鉴权、A/B

**限制**：
- 运行时限制（无 Node API 全家桶）
- 内存 / 执行时间受限
- 不能用长连接

## 四、构建工具生态

### 现状
- **Vite**：Dev 神器，生产用 Rollup
- **Turbopack**：Next 力推，Rust 写
- **Rspack**：字节开源，Webpack 兼容
- **Rolldown**：Rollup 作者新作，Vite 下一代底层
- **Bun**：运行时 + 打包一把梭
- **esbuild**：极致速度，不如 Rollup 灵活

### 插件系统
- Vite 插件 = Rollup 插件扩展
- 学会写自定义插件（处理特殊资源、构建期逻辑）

## 五、微前端

**场景**：巨型应用 / 多团队并行 / 独立部署。

### 方案
- **qiankun**：国内用得多，基于 single-spa
- **Module Federation**（Webpack 5+ / Rspack）
- **Web Components**：标准方案
- **iframe**：最简单但体验差

### 代价
- 状态 / 样式隔离
- 通信复杂
- 构建产物依赖对齐
- SSR 难做

**慎用**：5 人以内团队基本不需要。

## 六、状态管理进阶

### 客户端状态
- 小：useState / Composition API
- 中：Zustand / Pinia（推荐）/ Jotai
- 大 / 企业：Redux Toolkit / MobX

### 服务端状态
- **TanStack Query**（React）/ **Pinia Colada**（Vue）
- 缓存、重新验证、乐观更新一把梭
- 和全局 store 分离

### URL 状态
- query 参数就是 state
- 避免 UI 不可分享

### 表单状态
- React Hook Form + Zod / Vee-Validate + Zod
- 和 TanStack Query 配合

## 七、性能

回顾 8.2 前端章节：
- Core Web Vitals
- 代码分割 + 懒加载
- 资源优先级
- 虚拟列表
- RUM

进阶：
- **React Compiler**（自动 memo，React 19+）
- **Vue Vapor**（无 VDOM，Vue 3.5+）
- **View Transitions API**：原生跨页动画
- **Partial Hydration**（Astro）

## 八、动画 & 图形

- **Motion / Framer Motion**：声明式
- **GSAP**：时间轴强
- **Lottie**：设计师出 JSON
- **Three.js**：3D
- **WebGL / WebGPU**：底层渲染
- **Canvas**：2D 自绘（图表、游戏）

## 九、WebAssembly

- C/C++/Rust/Go 编译到浏览器
- 场景：视频编解码、3D 引擎、PDF / 图像处理、加密
- 结合 JS：WASM 干脏活，JS 做 UI

## 十、设计系统

- 原子化：**Tailwind**、**UnoCSS**
- 组件库：Radix UI / shadcn、Headless UI、Arco
- Tokens 管理：Figma → Style Dictionary → CSS vars
- Storybook：组件文档 + 视觉测试

## 十一、工程化

### Monorepo
- **Turborepo** / **Nx** / Rush
- 共享 types / ui / utils
- 远程缓存（CI 加速）

### Linter / 格式化
- Biome（Rust，一把梭，替代 ESLint + Prettier）

### 测试
- 单元：Vitest
- 组件：Testing Library + Vitest + JSDOM / Happy DOM
- E2E：Playwright（优于 Cypress）
- 视觉：Percy / Chromatic

## 十二、低代码 / 可视化搭建

- **Lowcode Engine**（阿里）
- 图形化编辑 + 代码生成
- 核心：Schema Driven + 拖拽引擎 + 物料
- 适合：表单 / 活动页 / CMS 场景

## 十三、学习路径

1. **精通一个主流框架**（Vue / React）+ 一个 meta 框架（Next / Nuxt）
2. **构建工具源码**读一读（Vite / Rollup）
3. **读源码**：Preact（小而全）、Solid（细粒度响应）
4. **真实场景**：自己做一个有 1000 star 的库 / 组件

## 十四、动手

1. 用 Astro 建一个博客（SSG + Islands）
2. 用 Next App Router + RSC 做一个 SaaS 页面
3. 写一个 Vite 插件（处理自定义资源）
4. 用 Turborepo 搭 Monorepo + 共享组件库

---

← 返回 [阶段 8 README](./README.md)

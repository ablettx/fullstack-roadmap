# 阶段 3 — 前端框架进阶

> 周期：6 ～ 10 周
> 前置：阶段 2
> 目标：精通一个主流前端框架，能独立搭建中大型 SPA，具备状态管理、路由、性能优化、测试全链路能力。

---

## 细分文档

| # | 主题 | 文档 |
|---|------|------|
| 3.1 | Vue 3 路线 | [01-vue.md](./01-vue.md) |
| 3.2 | React 路线 | [02-react.md](./02-react.md) |
| 3.3 | 组件设计与工程架构 | [03-architecture.md](./03-architecture.md) |
| 3.4 | 网络层与数据获取 | [04-network-layer.md](./04-network-layer.md) |
| 3.5 | 前端性能优化 | [05-performance.md](./05-performance.md) |
| 3.6 | 鉴权、表单与权限 | [06-auth-forms.md](./06-auth-forms.md) |
| 3.7 | 前端测试 | [07-testing.md](./07-testing.md) |
| 3.8 | SSR / SSG 与 Meta 框架 | [08-ssr-meta.md](./08-ssr-meta.md) |

以下为阶段总览。

---

## 一、框架选型

二选一精通（其他了解即可）：

| 框架 | 适合场景 | 生态 |
|------|----------|------|
| **Vue 3** | 国内项目多、上手快 | Vite + Pinia + Vue Router + Element Plus/Naive UI |
| **React 18+** | 海外市场广、生态巨大 | Vite/Next + Zustand/Redux + React Router + shadcn/Ant Design |

**建议**：第一门精通后，花 1 ～ 2 周了解另一门，能看懂项目即可。

---

## 二、Vue 3 路线（若选 Vue）

### 2.1 核心概念
- Composition API vs Options API（主推 Composition）
- 响应式原理：`ref` / `reactive` / `computed` / `watch` / `watchEffect`
- 生命周期钩子：`onMounted / onUnmounted / onUpdated` 等
- 模板语法：指令（`v-if / v-for / v-model / v-bind / v-on`）、插槽（默认/具名/作用域）
- 组件：props / emits / provide / inject
- `<script setup>` 语法糖
- defineProps / defineEmits / defineExpose / defineModel（Vue 3.4+）
- 自定义指令与插件

### 2.2 状态管理
- **Pinia**（官方推荐）：store 定义、state / getters / actions、持久化插件
- 何时使用全局状态 vs 组件内状态

### 2.3 路由
- Vue Router 4：路由配置、嵌套路由、动态路由、命名视图
- 导航守卫：`beforeEach / beforeEnter / beforeRouteEnter`
- 权限路由、懒加载

### 2.4 生态
- UI 库：Element Plus / Naive UI / Ant Design Vue / Vuetify
- 工具库：VueUse（组合式函数集合）
- SSR：Nuxt 3

---

## 三、React 路线（若选 React）

### 3.1 核心概念
- JSX 语法与原理
- 函数组件与 Hooks（类组件了解即可）
- 核心 Hooks：`useState / useEffect / useMemo / useCallback / useRef / useReducer / useContext`
- 新 Hooks：`useTransition / useDeferredValue / useId / useSyncExternalStore`
- 自定义 Hook
- Context API 与使用边界
- 受控 vs 非受控组件
- React 18 并发特性：Suspense、startTransition
- Server Components（React 19 / Next 14+）

### 3.2 状态管理
- 轻量：Zustand / Jotai / Valtio
- 重量：Redux Toolkit + RTK Query
- 异步数据：**TanStack Query（React Query）** 强烈推荐
- 表单：React Hook Form + Zod

### 3.3 路由
- React Router 6：`createBrowserRouter`、loader、action、嵌套路由、错误边界
- TanStack Router（新秀，类型安全）

### 3.4 生态
- UI 库：Ant Design / MUI / Chakra UI / **shadcn/ui**（强烈推荐）
- 样式：Tailwind CSS / CSS-in-JS（Emotion、styled-components，新项目不推荐）
- SSR/SSG：Next.js（主推）、Remix

---

## 四、通用能力（不分框架）

### 4.1 组件设计
- 展示组件 vs 容器组件
- 原子设计：Atoms → Molecules → Organisms → Templates → Pages
- 受控与非受控 API 设计
- 组合优于继承（插槽 / children / render props）
- 可访问性（a11y）：键盘导航、ARIA、焦点管理

### 4.2 网络层
- Axios / Fetch 统一封装
- 拦截器：Token 注入、requestId、统一错误处理
- 请求取消（AbortController）
- 重试与指数退避
- 接口 mock：MSW（Mock Service Worker）推荐

### 4.3 表单处理
- 校验：Zod / Yup / Valibot
- 复杂表单：分步骤、动态字段、嵌套对象
- 防重复提交、错误定位

### 4.4 性能优化
- 代码分割：路由级 + 组件级懒加载
- 列表虚拟化：vue-virtual-scroller / react-virtual / TanStack Virtual
- 图片优化：懒加载、WebP/AVIF、响应式 `srcset`
- memo 策略：避免不必要重渲染
- 预加载：`<link rel="preload/prefetch">`
- 打包分析：rollup-plugin-visualizer / webpack-bundle-analyzer
- 首屏优化：SSR / SSG / Streaming

### 4.5 国际化（i18n）
- vue-i18n / react-i18next
- 文案抽取、插值、复数、日期时区

### 4.6 鉴权与权限
- Token 存储策略（memory / httpOnly cookie，禁用 localStorage 存敏感信息）
- Access Token + Refresh Token 流程
- 路由级权限、按钮级权限、指令级权限

### 4.7 测试
- **单元测试**：Vitest + Testing Library（Vue / React）
- **E2E**：Playwright（主推）/ Cypress
- **组件文档**：Storybook
- 快照测试、交互测试

### 4.8 SSR / SSG / Meta 框架
- **Next.js**（React）：App Router、RSC、Server Actions、ISR
- **Nuxt 3**（Vue）：自动路由、服务端组件、Nitro
- **Remix**（React）：表单优先、嵌套路由 loader/action
- 何时需要 SSR：SEO、首屏、动态数据

---

## 五、每周计划建议

| 周 | 主题 | 产出 |
|----|------|------|
| 1 | 框架基础 + 组件 | Todo List + 组件拆分 |
| 2 | 路由 + 状态管理 | 多页面小应用 |
| 3 | 网络层 + 接口 mock | 带鉴权的登录系统 |
| 4 | 表单 + 列表 + 分页 | CRUD 后台页面 |
| 5 | UI 库 + 主题定制 | 完整后台模板 |
| 6 | 性能优化 + 虚拟列表 | 优化前后对比报告 |
| 7 | 测试 + Storybook | 组件库 + 单测 + E2E |
| 8 | SSR（Next/Nuxt）| 博客站点 |
| 9 | 综合项目收尾 | 部署上线 |
| 10 | 复盘 + 补齐 | 技术总结博客 |

---

## 六、产出清单

- [ ] 一个中等规模 SPA（推荐：任务管理 / 博客后台 / 电商前台）
  - 完整鉴权与路由权限
  - 至少 3 个复杂表单
  - 至少 1 个长列表（带虚拟滚动或分页）
  - 单元测试覆盖率 > 50%
  - 至少 1 个 E2E 关键路径
- [ ] 一个组件库（10 个以上通用组件），用 Storybook 展示
- [ ] 一个 SSR 项目（Next.js 或 Nuxt）
- [ ] 一份性能优化报告（Lighthouse / WebPageTest 数据对比）

---

## 七、自测清单

- [ ] 解释 Vue 响应式原理 或 React 的重渲染机制
- [ ] 说出 5 种性能优化手段及适用场景
- [ ] 手写一个简易状态管理库
- [ ] 设计一个通用的请求 Hook（含加载 / 错误 / 取消 / 重试）
- [ ] 说清 SSR / SSG / CSR / ISR 的差异与选型

---

## 八、常见坑

1. **过度使用全局状态**：组件局部状态能解决的别引入 Pinia/Redux。
2. **不用 DevTools**：Vue DevTools / React DevTools 是必备品。
3. **忽视 key**：列表 key 错误会导致诡异 bug。
4. **useEffect 滥用**：派生数据用 `useMemo`，事件处理用事件回调，别什么都塞 effect。
5. **直接把后端数据丢到状态里**：缺少 DTO 转换层，后端改字段前端全崩。

---

上一阶段 ← [阶段 2 前端基础](./stage-2-frontend-basics.md)
下一阶段 → [阶段 4 后端开发](./stage-4-backend.md)

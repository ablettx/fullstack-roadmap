# 3.3 组件设计与工程架构

> 目标：能设计出可复用、可维护的组件与项目结构。

---

## 一、组件分类

### 按职责
- **展示组件（Presentational）**：只接收 props、渲染 UI
- **容器组件（Container）**：连接状态、处理逻辑
- **布局组件（Layout）**：Header、Sidebar、Footer
- **页面组件（Page / View）**：路由级

### 按复用层级（原子设计 Atomic Design）
```
Atoms（原子）: Button / Input / Icon
    ↓
Molecules: SearchBox / FormField / Card
    ↓
Organisms: Header / ProductList / LoginForm
    ↓
Templates: 页面骨架
    ↓
Pages: 实际数据填充
```

## 二、组件 API 设计原则

### 受控 vs 非受控
```tsx
// 非受控
<Input defaultValue="hi" />

// 受控
<Input value={x} onChange={setX} />
```

**最佳实践**：同时支持（类似 React 原生 input）。

### 插槽 / children / render props
```tsx
// children 模式
<Card><p>内容</p></Card>

// render props
<DataList>{(item) => <Row data={item} />}</DataList>

// 具名插槽（Vue）
<Card #header>标题</Card>
```

### 组合优于配置
反例：
```tsx
<Modal
  title="Hi"
  showCloseBtn
  footerButtons={[{ text: 'OK', onClick }]}
/>
```

正例：
```tsx
<Modal>
  <Modal.Header>Hi</Modal.Header>
  <Modal.Body>...</Modal.Body>
  <Modal.Footer>
    <Button onClick={onClick}>OK</Button>
  </Modal.Footer>
</Modal>
```

### Prop 命名
- 布尔值：`isXxx / hasXxx / canXxx`，默认 false（开放式）
- 事件：`onXxx`
- 枚举：字符串字面量（`variant="primary"`）
- 避免泄露实现：不要 prop 叫 `internalStateManager`

## 三、状态放在哪

决策树：
```
这个状态有几个组件用？
├─ 1 个  → 组件内 useState / ref
├─ 父子/兄弟少数 → 提升到共同父组件
├─ 跨路由、跨深层 → Zustand/Pinia/Context
└─ 来自服务端 → TanStack Query / SWR (别塞 store)
```

### 状态最小化
只存"最原始"的状态，派生数据通过计算得出。

```tsx
// 坏
const [list, setList] = useState([]);
const [count, setCount] = useState(0);  // 和 list.length 冗余

// 好
const [list, setList] = useState([]);
const count = list.length;
```

## 四、目录结构

### 按类型划分（小项目）
```
src/
  components/
  pages/
  hooks/
  utils/
  services/
```

### 按特性划分（中大型推荐）
```
src/
  features/
    auth/
      components/
      hooks/
      services/
      types.ts
    cart/
    product/
  shared/
    components/
    utils/
```

### Monorepo（多端复用）
```
apps/
  web/      # 主站
  admin/    # 后台
  mobile/   # RN
packages/
  ui/
  utils/
  api-client/
```

## 五、可访问性（a11y）落地

- `<button>` 用于动作，`<a>` 用于导航
- 键盘导航：Tab 顺序、`Esc` 关闭弹窗、`Enter` 提交
- 焦点管理：弹窗打开锁焦、关闭还原
- 图片 `alt`、图标按钮 `aria-label`
- 颜色对比度 ≥ 4.5:1
- 使用 Radix / HeadlessUI 作为无障碍底座

## 六、样式方案对比

| 方案 | 优势 | 劣势 |
|------|------|------|
| **Tailwind CSS** | 极快、无命名烦恼 | 模板冗长，需工具熟练 |
| **CSS Modules** | 原生、作用域隔离 | 动态样式弱 |
| **Scoped CSS**（Vue） | 简单 | 穿透样式麻烦 |
| **CSS-in-JS**（Emotion） | 动态能力强 | 运行时开销、SSR 复杂 |
| **Vanilla Extract** | 类型安全、零运行时 | 配置偏重 |

**建议**：新项目 Tailwind + CSS 变量（主题）。

## 七、通用基础设施

### API Client 封装（参考阶段 3.4）
- 统一 baseURL、超时
- Token 注入
- 统一错误处理
- Loading 状态

### 错误边界
React：
```tsx
class ErrorBoundary extends React.Component {
  state = { hasError: false };
  static getDerivedStateFromError() { return { hasError: true }; }
  componentDidCatch(err) { report(err); }
  render() { return this.state.hasError ? <Fallback /> : this.props.children; }
}
```

Vue：`onErrorCaptured` + 全局 `app.config.errorHandler`。

### Toast / Notification 全局
- React：`sonner` / `react-hot-toast`
- Vue：组件库自带

### 路由守卫
- 鉴权（未登录跳 login）
- 权限（无权限跳 403）
- 离开确认（表单未保存）

### 主题与国际化
- CSS 变量 + data-theme 切换
- i18n：vue-i18n / react-i18next / [FormatJS](https://formatjs.io/)

## 八、工程规范

### 代码风格
- ESLint + Prettier
- Git Hooks 强制校验
- 统一换行、引号、缩进

### 命名
- 文件：`kebab-case.ts` / `PascalCase.vue/tsx`（按生态）
- 组件：PascalCase
- Hook / composable：camelCase 以 `use` 开头

### 注释
- "为什么"比"是什么"重要
- 复杂逻辑写 JSDoc
- TODO / FIXME / NOTE / HACK 统一标记

## 九、动手

1. 从头设计一个 Modal 组件（受控 / 非受控、插槽、可访问性）
2. 给一个现有项目重构目录到"按特性划分"
3. 实现一个带类型的全局 Toast Hook
4. 设计一套主题切换（light / dark / system）

---

← 返回 [阶段 3 README](./README.md)

# 3.2 React 路线

> 目标：掌握 React 18+ Hooks、生态与最佳实践，能开发中大型应用。

---

## 一、核心概念

### JSX
JSX 会被编译成 `React.createElement` 调用。

```tsx
const el = <div className="box">Hello {name}</div>;
// 等价
const el = React.createElement('div', { className: 'box' }, 'Hello ', name);
```

### 函数组件
```tsx
interface Props { title: string; children?: React.ReactNode }

export function Card({ title, children }: Props) {
  return <div><h3>{title}</h3>{children}</div>;
}
```

## 二、核心 Hooks

### useState
```tsx
const [count, setCount] = useState(0);
setCount(c => c + 1);  // 函数式更新避免闭包陷阱
```

### useEffect
```tsx
useEffect(() => {
  const ctrl = new AbortController();
  fetch(url, { signal: ctrl.signal });
  return () => ctrl.abort();  // 清理
}, [url]);
```

**依赖项坑**：缺了会闭包过时；加了可能死循环。
**规则**：所有在 effect 里用到的外部值都要放依赖。

### useMemo / useCallback
```tsx
const doubled = useMemo(() => expensive(list), [list]);
const onClick = useCallback(() => { ... }, [dep]);
```

**不要默认包裹**，只在有性能证据时用。

### useRef
```tsx
const inputRef = useRef<HTMLInputElement>(null);
const countRef = useRef(0);  // 可变值不触发渲染
```

### useReducer
```tsx
const [state, dispatch] = useReducer(reducer, initialState);
```

复杂状态逻辑优先于 useState。

### useContext
```tsx
const ThemeContext = createContext<'light' | 'dark'>('light');

function App() {
  return <ThemeContext.Provider value="dark"><Child /></ThemeContext.Provider>;
}

function Child() {
  const theme = useContext(ThemeContext);
}
```

**注意**：Context 变化会让所有使用者重渲染，粒度大时用 Zustand 替代。

## 三、React 18+ 新特性

### 并发渲染
- `startTransition` / `useTransition`：标记非紧急更新
- `useDeferredValue`：延迟渲染

```tsx
const [isPending, startTransition] = useTransition();
function onSearch(q: string) {
  setQuery(q);  // 紧急：输入框立即响应
  startTransition(() => {
    setResults(filter(data, q));  // 非紧急：搜索结果
  });
}
```

### Suspense
```tsx
<Suspense fallback={<Spinner />}>
  <LazyComponent />
</Suspense>
```

### Server Components（RSC，Next.js 14+）
- 在服务端渲染，不发 JS 到客户端
- 不能用 state / effect / 浏览器 API
- 可以直接 `await` 异步数据

## 四、自定义 Hook

```tsx
function useDebounce<T>(value: T, delay = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const t = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(t);
  }, [value, delay]);
  return debounced;
}
```

**命名**：`use` 开头。

## 五、状态管理

### 轻量（推荐）
- **Zustand**（推荐）：极简 API
  ```tsx
  const useStore = create<State>((set) => ({
    count: 0,
    inc: () => set(s => ({ count: s.count + 1 })),
  }));
  ```
- **Jotai**：原子化
- **Valtio**：Proxy 响应式（像 Vue）

### 重量
- **Redux Toolkit**（官方推荐的 Redux）
- **MobX**

### 服务端数据
- **TanStack Query（React Query）** —— **强烈推荐**
  ```tsx
  const { data, isLoading } = useQuery({
    queryKey: ['user', id],
    queryFn: () => fetchUser(id),
  });
  ```
- **SWR**

**原则**：
- UI 状态 → Zustand / useState
- 服务端数据 → TanStack Query（不要塞全局 store）

## 六、路由

### React Router 6
```tsx
const router = createBrowserRouter([
  {
    path: '/',
    element: <Layout />,
    children: [
      { path: 'users/:id', element: <UserDetail />, loader: userLoader },
    ],
    errorElement: <ErrorPage />,
  },
]);

<RouterProvider router={router} />
```

### TanStack Router（新秀）
- 类型安全路由、搜索参数、loader

## 七、表单

### React Hook Form + Zod（推荐组合）
```tsx
const schema = z.object({
  email: z.string().email(),
  age: z.number().min(18),
});

const { register, handleSubmit, formState: { errors } } = useForm({
  resolver: zodResolver(schema),
});

<form onSubmit={handleSubmit(data => submit(data))}>
  <input {...register('email')} />
  {errors.email && <p>{errors.email.message}</p>}
</form>
```

## 八、UI 库

| 库 | 特点 |
|----|------|
| **shadcn/ui** ⭐️ | 基于 Radix + Tailwind，可复制到项目，高度可控 |
| **Ant Design** | 企业后台首选 |
| **MUI** | Material 风格 |
| **Chakra UI** | 好用的组合式 API |
| **Mantine** | 功能强大 |
| **HeadlessUI / Radix** | 无头组件，自己定样式 |

## 九、SSR / SSG：Next.js

### App Router（14+）
- 目录即路由：`app/users/[id]/page.tsx`
- 默认 Server Components
- `'use client'` 标记客户端组件
- Server Actions：直接在 RSC 调 `async function` 写入
- ISR、SSG、SSR、边缘运行时

```tsx
// app/users/[id]/page.tsx （RSC）
export default async function Page({ params }: { params: { id: string } }) {
  const user = await db.user.findUnique({ where: { id: params.id } });
  return <div>{user.name}</div>;
}
```

### Remix
- 嵌套路由 + loader/action
- 表单优先理念

## 十、性能优化

- `React.memo` + `useMemo` + `useCallback`（慎用）
- 避免在渲染函数里 new 对象 / 函数
- 列表 `key` 稳定唯一
- 大列表：`react-window` / `@tanstack/react-virtual`
- 代码分割：`React.lazy + Suspense`
- 动态 import
- React DevTools Profiler 定位瓶颈

## 十一、测试

```bash
pnpm add -D vitest @testing-library/react @testing-library/user-event jsdom
```

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

test('clicking button increments', async () => {
  render(<Counter />);
  await userEvent.click(screen.getByRole('button'));
  expect(screen.getByText('1')).toBeInTheDocument();
});
```

## 十二、常见坑

1. **useEffect 无限循环**：依赖是对象/函数每次 new
2. **闭包陷阱**：useEffect 里的变量是旧值 → 补依赖或用 ref
3. **派生数据用 useState**：应直接在渲染时计算或 `useMemo`
4. **Context 过度使用**：所有数据往 Context 塞 → 重渲染爆炸
5. **直接修改 state**：`state.push()` 不会触发更新

## 十三、动手项目

1. Todo + Zustand + TanStack Query
2. 博客前台（Next.js App Router + MDX）
3. 后台（shadcn/ui + React Hook Form + 权限路由）
4. 聊天应用（Suspense + 流式数据）

## 十四、推荐资源

- [React 官方文档](https://zh-hans.react.dev/)
- [TanStack Query 文档](https://tanstack.com/query/latest)
- [Next.js 官方](https://nextjs.org/docs)
- [shadcn/ui](https://ui.shadcn.com/)
- [Josh Comeau 博客](https://www.joshwcomeau.com/)
- [Kent C. Dodds 博客](https://kentcdodds.com/blog)

---

← 返回 [阶段 3 README](./README.md)

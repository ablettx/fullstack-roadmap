# 3.8 SSR / SSG 与 Meta 框架

> 目标：理解服务端渲染的取舍，掌握 Next.js / Nuxt 一套。

---

## 一、渲染模式对比

| 模式 | 何时渲染 | 首屏 | SEO | 复杂度 |
|------|----------|------|-----|--------|
| **CSR**（客户端） | 浏览器 JS 执行后 | 慢 | 差 | 低 |
| **SSR**（服务端） | 每次请求 | 快 | 好 | 中 |
| **SSG**（静态生成） | 构建时 | 最快 | 好 | 低 |
| **ISR**（增量静态再生）| 构建 + 后台更新 | 快 | 好 | 中 |
| **Streaming**（流式 SSR） | 边渲染边发 | 极快 | 好 | 高 |
| **RSC**（服务端组件） | 服务端渲染 + 零 JS | 极快 | 好 | 中高 |

## 二、何时选哪种

### 纯 CSR
- 后台管理系统（登录后使用）
- 无 SEO 需求
- 简单，运维成本低

### SSR / RSC
- 首屏体验关键
- SEO 重要（电商、内容站）
- 动态数据驱动

### SSG
- 博客、文档站、营销页
- 内容更新频率低

### ISR
- 新闻、电商商品页：频繁但不实时更新

## 三、Next.js（React）

### 目录约定（App Router）
```
app/
  layout.tsx         # 根布局
  page.tsx           # /
  users/
    [id]/
      page.tsx       # /users/:id
      loading.tsx    # Suspense fallback
      error.tsx      # 错误边界
  api/
    route.ts         # API 路由
```

### Server vs Client Components
- 默认 Server Component
- 顶部 `'use client'` 标识 Client Component

```tsx
// Server Component（可直接 await）
export default async function UserPage({ params }) {
  const user = await db.user.findUnique({ where: { id: params.id } });
  return <Profile user={user} />;
}
```

```tsx
// Client Component
'use client';
import { useState } from 'react';
export function Counter() {
  const [n, setN] = useState(0);
  return <button onClick={() => setN(n+1)}>{n}</button>;
}
```

**原则**：Server 越多越好，Client 只用于交互部分。

### 数据获取
- Server Component 直接 await
- `fetch` 自动去重与缓存
- `revalidate` 配置 ISR

```tsx
const data = await fetch(url, { next: { revalidate: 60 } });
```

### Server Actions（写入）
```tsx
// form.tsx
async function createTodo(formData: FormData) {
  'use server';
  await db.todo.create({ data: { text: formData.get('text') as string } });
  revalidatePath('/todos');
}

<form action={createTodo}>
  <input name="text" />
  <button>提交</button>
</form>
```

### 路由功能
- 并行路由：`@slot`
- 拦截路由：`(.)photos` 做浮层
- 中间件：`middleware.ts`
- 元数据：`generateMetadata`

### 部署
- **Vercel**（原生支持，零配置）
- Cloudflare Pages + Workers
- 自建：`next start` 或 `next build` + 静态

## 四、Nuxt 3（Vue）

### 目录约定
```
pages/              # 文件路由
layouts/            # 布局
components/         # 自动导入
composables/        # 自动导入（use*）
server/api/         # API 路由
middleware/         # 中间件
```

### 数据获取
```vue
<script setup>
const { data, pending, error, refresh } = await useFetch('/api/users');
const user = await useAsyncData('user', () => $fetch(`/api/user/${id}`));
</script>
```

### 服务端 API
```ts
// server/api/hello.ts
export default defineEventHandler(() => {
  return { message: 'hello' };
});
```

### SEO 元信息
```vue
<script setup>
useSeoMeta({
  title: '页面标题',
  description: '描述',
  ogImage: 'https://...',
});
</script>
```

### Nitro
Nuxt 的服务端引擎，可部署到：
- Node / Bun / Deno
- Vercel / Netlify / Cloudflare / AWS Lambda

## 五、Remix（React 另一种）

### 嵌套路由 + Loader/Action
```tsx
export const loader: LoaderFunction = async ({ params }) => {
  return json(await getUser(params.id));
};

export const action: ActionFunction = async ({ request }) => {
  const form = await request.formData();
  return redirect('/');
};

export default function UserPage() {
  const user = useLoaderData<typeof loader>();
  return <Form method="post">...</Form>;
}
```

**理念**：表单优先 + Web 标准，无需额外状态库。

## 六、Astro（内容站首选）

- 默认 SSG，零 JS
- 可选择性"岛屿水合"（Islands Architecture）
- 支持 React / Vue / Svelte / Solid 混用
- 极快

```astro
---
const posts = await getCollection('blog');
---
<ul>{posts.map(p => <li>{p.title}</li>)}</ul>
<InteractiveCounter client:visible />
```

## 七、选型建议

| 需求 | 推荐 |
|------|------|
| React + SEO | **Next.js** |
| Vue + SEO | **Nuxt 3** |
| 博客 / 文档站 | **Astro** / VitePress |
| 表单优先应用 | **Remix** |
| 纯 SPA 后台 | Vite + React/Vue，无需 SSR |

## 八、SSR 常见坑

1. **`window` / `document` undefined**：SSR 中浏览器 API 不可用 → `typeof window !== 'undefined'` 判断或 `onMounted`
2. **水合（Hydration）不匹配**：服务端与客户端首次渲染必须一致，否则警告 + 重新渲染
3. **状态泄露**：服务端共享单例 store → 不同请求数据串号
4. **cookie 处理**：SSR 下要在 request 中读取
5. **环境变量**：区分客户端可见（`NEXT_PUBLIC_*`）与服务端

## 九、动手

1. 用 Next.js App Router 做一个博客（SSG + ISR）
2. 用 Nuxt 3 做一个知识库（SSR + SEO）
3. 对比同一项目 CSR vs SSR 的 Lighthouse LCP
4. 用 Server Actions 实现表单提交

## 十、推荐资源

- [Next.js 官方](https://nextjs.org/)
- [Nuxt 3 官方](https://nuxt.com/)
- [Remix 官方](https://remix.run/)
- [Astro 官方](https://astro.build/)

---

← 返回 [阶段 3 README](./README.md)

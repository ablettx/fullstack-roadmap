# 3.4 网络层与数据获取

> 目标：设计出统一、类型安全、可观测的前端请求层。

---

## 一、统一 API Client

### 基于 Axios
```ts
import axios from 'axios';

export const http = axios.create({
  baseURL: import.meta.env.VITE_API_URL,
  timeout: 10_000,
  withCredentials: true,
});

// 请求拦截器
http.interceptors.request.use((config) => {
  const token = getToken();
  if (token) config.headers.Authorization = `Bearer ${token}`;
  config.headers['X-Request-Id'] = crypto.randomUUID();
  return config;
});

// 响应拦截器
http.interceptors.response.use(
  (res) => res.data,
  async (err) => {
    if (err.response?.status === 401) {
      // 尝试刷新 Token 或跳转登录
      return refreshAndRetry(err);
    }
    toast.error(mapError(err));
    return Promise.reject(err);
  }
);
```

### 基于 fetch（ky / ofetch）
```ts
import ky from 'ky';

export const http = ky.create({
  prefixUrl: '/api',
  timeout: 10_000,
  hooks: {
    beforeRequest: [req => req.headers.set('Authorization', `Bearer ${getToken()}`)],
    afterResponse: [async (_req, _opts, res) => {
      if (!res.ok) throw await parseError(res);
    }],
  },
});
```

## 二、类型安全

### 手写类型
```ts
interface User { id: string; name: string }

export async function getUser(id: string): Promise<User> {
  return http.get(`users/${id}`);
}
```

### 自动从 OpenAPI 生成
```bash
pnpm add -D openapi-typescript
npx openapi-typescript http://api.example.com/openapi.json -o src/api-types.ts
```

### 运行时校验（防后端变更打脸）
```ts
import { z } from 'zod';

const UserSchema = z.object({ id: z.string(), name: z.string() });

export async function getUser(id: string) {
  const data = await http.get(`users/${id}`);
  return UserSchema.parse(data);
}
```

## 三、数据获取模式

### TanStack Query（强烈推荐）
```tsx
const { data, isLoading, error, refetch } = useQuery({
  queryKey: ['user', id],
  queryFn: () => getUser(id),
  staleTime: 60_000,        // 1 分钟内视为新鲜
  gcTime: 5 * 60_000,       // 5 分钟未使用后垃圾回收
  retry: 2,                 // 失败重试
});
```

**优势**：
- 自动缓存、去重、后台刷新
- 乐观更新、失效策略
- 离线支持
- DevTools 可视化

### 变更（Mutation）
```tsx
const { mutate } = useMutation({
  mutationFn: updateUser,
  onSuccess: () => {
    queryClient.invalidateQueries({ queryKey: ['user'] });
  },
});
```

### 无限列表
```tsx
useInfiniteQuery({
  queryKey: ['posts'],
  queryFn: ({ pageParam }) => fetchPosts({ cursor: pageParam }),
  getNextPageParam: (last) => last.nextCursor,
  initialPageParam: null,
});
```

### SWR（Vercel 出品，更轻）
```tsx
const { data, error, mutate } = useSWR(`/user/${id}`, fetcher);
```

### Vue：VueQuery
TanStack Query 的 Vue 版本，API 基本一致。

## 四、错误处理

### 统一错误类型
```ts
class ApiError extends Error {
  constructor(
    public code: string,
    public status: number,
    message: string,
    public details?: unknown,
  ) { super(message); }
}
```

### 错误分类展示
```tsx
if (error instanceof ApiError) {
  switch (error.code) {
    case 'USER_NOT_FOUND': return <Empty />;
    case 'RATE_LIMIT': return <Retry />;
    default: return <ErrorBox error={error} />;
  }
}
```

### 全局错误边界
- React：`ErrorBoundary`
- Vue：`onErrorCaptured` / `app.config.errorHandler`
- 非渲染错误：`window.onerror` / `window.onunhandledrejection`

## 五、请求取消

```tsx
useEffect(() => {
  const ctrl = new AbortController();
  fetch(url, { signal: ctrl.signal });
  return () => ctrl.abort();
}, [url]);
```

TanStack Query 自带取消（key 变化自动取消旧请求）。

## 六、乐观更新

```tsx
useMutation({
  mutationFn: toggleLike,
  onMutate: async (postId) => {
    await queryClient.cancelQueries({ queryKey: ['post', postId] });
    const prev = queryClient.getQueryData(['post', postId]);
    queryClient.setQueryData(['post', postId], (old) => ({ ...old, liked: !old.liked }));
    return { prev };  // 作为 context
  },
  onError: (err, postId, context) => {
    queryClient.setQueryData(['post', postId], context.prev);
  },
  onSettled: (postId) => {
    queryClient.invalidateQueries({ queryKey: ['post', postId] });
  },
});
```

## 七、接口 Mock

### MSW（Mock Service Worker） —— 推荐
在浏览器或 Node 层拦截请求。

```ts
import { http, HttpResponse } from 'msw';

export const handlers = [
  http.get('/api/users/:id', ({ params }) => {
    return HttpResponse.json({ id: params.id, name: 'Mock' });
  }),
];
```

优点：
- 同一套 mock 可用于开发 + 测试
- 不侵入生产代码
- 支持 REST / GraphQL

## 八、WebSocket / 实时数据

### 原生 WebSocket
```ts
const ws = new WebSocket('wss://api.example.com/ws');
ws.addEventListener('message', (e) => handle(JSON.parse(e.data)));
```

### 库
- [socket.io](https://socket.io/)（有自动重连、回退）
- [Pusher](https://pusher.com/) / [Ably](https://ably.com/)（托管）

### Server-Sent Events（SSE）
单向服务端推送（常用于 AI 流式输出）。
```ts
const es = new EventSource('/api/stream');
es.onmessage = (e) => console.log(e.data);
```

## 九、文件上传

### 简单上传
```ts
const formData = new FormData();
formData.append('file', file);
await http.post('/upload', formData);
```

### 大文件 / 分片上传
- 切片：`file.slice(start, end)`
- 并发上传 + 进度条
- 秒传：先算文件 hash，服务端已有直接返回

### 预签名 URL 直传 OSS
1. 前端请求后端拿预签名 URL
2. 前端直接 PUT 到对象存储
3. 上传完成后通知后端

## 十、动手

1. 封装一个全栈类型安全的 API Client（含 Zod 运行时校验）
2. 用 TanStack Query 实现：列表、详情、编辑、删除、乐观更新
3. 用 MSW 给组件测试做数据 mock
4. 实现大文件分片上传（含进度 + 断点续传）

---

← 返回 [阶段 3 README](./README.md)

# 3.1 Vue 3 路线

> 目标：掌握 Vue 3 Composition API 全家桶，能开发中大型项目。

---

## 一、Composition API 基础

```vue
<script setup lang="ts">
import { ref, reactive, computed, watch, onMounted } from 'vue';

const count = ref(0);
const user = reactive({ name: 'Alice', age: 20 });
const doubled = computed(() => count.value * 2);

watch(count, (n, o) => console.log(n, o));

onMounted(() => console.log('mounted'));

function inc() { count.value++; }
</script>

<template>
  <button @click="inc">{{ count }} / {{ doubled }}</button>
</template>
```

### ref vs reactive
- `ref`：包装任何值，`.value` 访问（模板自动拆包）
- `reactive`：只能包装对象（数组、Map、Set 等）
- **规则**：对外统一用 `ref`，内部随意

### 响应式原理
- Vue 2：Object.defineProperty（有限制）
- Vue 3：Proxy（更彻底）

## 二、模板语法

### 指令
- `v-if / v-else-if / v-else`
- `v-show`（CSS 显隐，不销毁）
- `v-for`（必配 `:key`）
- `v-bind` / `:`（属性绑定）
- `v-on` / `@`（事件，支持 `.stop .prevent .once` 修饰符）
- `v-model`（双向绑定，可自定义）
- `v-slot` / `#`
- `v-html`（警惕 XSS）
- `v-pre / v-once / v-memo`（优化）

### 模板引用
```vue
<template>
  <input ref="inputRef" />
</template>
<script setup>
import { ref, onMounted } from 'vue';
const inputRef = ref<HTMLInputElement>();
onMounted(() => inputRef.value?.focus());
</script>
```

## 三、组件

### Props / Emits
```vue
<script setup lang="ts">
interface Props {
  title: string;
  count?: number;
}
const props = withDefaults(defineProps<Props>(), { count: 0 });

const emit = defineEmits<{
  (e: 'update', v: string): void;
  (e: 'close'): void;
}>();
</script>
```

### defineModel（3.4+）
```vue
<!-- 子组件 -->
<script setup>
const msg = defineModel<string>();
</script>
<template><input v-model="msg" /></template>

<!-- 父组件 -->
<Child v-model="message" />
```

### 插槽
```vue
<!-- 父 -->
<Card>
  <template #header>标题</template>
  <template #default="{ data }">内容 {{ data }}</template>
</Card>

<!-- 子 -->
<div>
  <header><slot name="header" /></header>
  <main><slot :data="somedata" /></main>
</div>
```

### provide / inject
```ts
// 祖先
provide('theme', ref('dark'));

// 后代（不必在直接父子）
const theme = inject<Ref<string>>('theme');
```

## 四、生命周期

| Vue 3 Composition | 含义 |
|-------------------|------|
| `onBeforeMount` | 挂载前 |
| `onMounted` | 挂载完成（DOM 可用） |
| `onBeforeUpdate` | 更新前 |
| `onUpdated` | 更新后 |
| `onBeforeUnmount` | 卸载前（清理副作用） |
| `onUnmounted` | 卸载后 |
| `onErrorCaptured` | 捕获子组件错误 |

## 五、Pinia 状态管理

```ts
// stores/counter.ts
import { defineStore } from 'pinia';

export const useCounter = defineStore('counter', () => {
  const count = ref(0);
  const double = computed(() => count.value * 2);
  function inc() { count.value++; }
  return { count, double, inc };
});

// 组件中
const counter = useCounter();
counter.inc();
```

### 持久化
```bash
pnpm add pinia-plugin-persistedstate
```

## 六、Vue Router 4

```ts
import { createRouter, createWebHistory } from 'vue-router';

const routes = [
  { path: '/', component: () => import('@/pages/Home.vue') },
  {
    path: '/admin',
    meta: { requiresAuth: true },
    children: [
      { path: 'users/:id', component: UserDetail, props: true },
    ],
  },
  { path: '/:pathMatch(.*)*', component: NotFound },
];

const router = createRouter({ history: createWebHistory(), routes });

router.beforeEach((to, from) => {
  if (to.meta.requiresAuth && !isLoggedIn()) return '/login';
});
```

## 七、VueUse（必备工具库）

```bash
pnpm add @vueuse/core
```

常用：
- `useLocalStorage / useSessionStorage`
- `useDebounce / useThrottle`
- `useEventListener`
- `useIntersectionObserver`
- `useDark` / `useColorMode`
- `useFetch`
- `useMouse / useElementSize`
- `useClipboard`

## 八、性能优化

- `v-memo="[dep]"`：依赖不变跳过更新
- `shallowRef` / `shallowReactive`
- `markRaw`：对象永不响应化
- `defineAsyncComponent`：异步组件
- `<KeepAlive>` + `<Transition>`

## 九、UI 库选择

| 库 | 风格 | 适合 |
|----|------|------|
| **Element Plus** | 企业后台经典 | B 端 |
| **Naive UI** | 现代、TS 原生 | B / C 端 |
| **Ant Design Vue** | AntD 风格 | B 端 |
| **Vuetify** | Material | B / C |
| **PrimeVue** | 强大但偏重 | 大型 |
| **Radix Vue + Tailwind** | 无头 | 自定义设计 |

## 十、SSR / SSG：Nuxt 3

- 自动路由（文件约定）
- 服务端渲染 + 客户端水合
- 自动代码分割
- `useFetch` / `useAsyncData`
- 服务端 API 路由（`server/api/`）
- `nitropack` 部署到各种平台

```bash
pnpm dlx nuxi init my-app
```

## 十一、动手项目

1. Todo List + Pinia
2. 博客 SPA（列表、详情、Markdown 渲染）
3. 后台管理系统（登录、表格 CRUD、权限路由）
4. 使用 Nuxt 3 做个博客站（带 SEO）

## 十二、推荐资源

- [Vue 官方文档](https://cn.vuejs.org/)
- [Pinia 官方](https://pinia.vuejs.org/zh/)
- [VueUse](https://vueuse.org/)
- [Nuxt 3](https://nuxt.com/)
- [Vue Mastery](https://www.vuemastery.com/)

---

← 返回 [阶段 3 README](./README.md)

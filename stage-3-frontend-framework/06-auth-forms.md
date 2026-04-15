# 3.6 鉴权、表单与权限

> 目标：设计安全可维护的前端鉴权与表单方案。

---

## 一、鉴权方案

### Token 存储选择
| 存储 | 安全 | 跨 Tab | 推荐 |
|------|------|--------|------|
| localStorage | ❌ XSS 直接读 | ✅ | 小项目可用，不存敏感 |
| sessionStorage | ❌ | ❌ | — |
| Cookie（HttpOnly + Secure + SameSite）| ✅ | ✅ | **推荐** |
| 内存 | ✅ 不持久 | ❌ | 配合 refresh token |

**最佳实践**：access token 放内存 / HttpOnly Cookie；refresh token 放 HttpOnly Cookie。

### Access + Refresh Token 流程
```
登录 → 返回 access(短，15min) + refresh(长，7d)
每次请求带 access
401 → 用 refresh 换新 access → 重试原请求
refresh 失效 → 跳登录
```

### 实现要点
- 并发请求同时 401 要去重 refresh（单例 Promise）
- refresh 成功后重放全部挂起请求
- refresh 失败清理所有状态并跳登录

```ts
let refreshing: Promise<string> | null = null;

async function refreshToken() {
  if (!refreshing) refreshing = doRefresh().finally(() => refreshing = null);
  return refreshing;
}
```

## 二、登录流程

- 账号密码 / 验证码 / 第三方（OAuth）
- 图形/滑动验证码防爆破
- 错误提示不泄露信息（"账号或密码错误"而非"密码错误"）
- 登录后跳回来源页（`redirect` 参数）

## 三、路由级权限

### 未登录拦截
```ts
router.beforeEach((to) => {
  if (to.meta.requiresAuth && !isLoggedIn()) {
    return { path: '/login', query: { redirect: to.fullPath } };
  }
});
```

### 按角色 / 权限码
```ts
const permissions = useUser().permissions;
if (to.meta.permission && !permissions.has(to.meta.permission)) {
  return '/403';
}
```

## 四、按钮级权限

### 指令（Vue）
```ts
app.directive('permission', {
  mounted(el, binding) {
    if (!hasPermission(binding.value)) el.remove();
  },
});
// 使用：<button v-permission="'user:delete'">删除</button>
```

### 组件（React）
```tsx
<Can perm="user:delete"><DeleteButton /></Can>
```

## 五、表单方案

### 简单场景
内置 `v-model` / 受控组件 + 手写校验。

### 复杂场景
- **React**：[React Hook Form](https://react-hook-form.com/) + [Zod](https://zod.dev/)
- **Vue**：[VeeValidate](https://vee-validate.logaretm.com/) / [FormKit](https://formkit.com/) + Zod/Yup

### 完整示例（RHF + Zod）
```tsx
const schema = z.object({
  email: z.string().email('邮箱格式不对'),
  password: z.string().min(8, '至少 8 位'),
  age: z.coerce.number().min(18),
});
type Form = z.infer<typeof schema>;

const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<Form>({
  resolver: zodResolver(schema),
});

async function onSubmit(data: Form) {
  await api.submit(data);
}
```

## 六、表单常见需求

### 分步骤
- 每步独立 schema，拼接成完整对象
- 跨步骤保留数据（store / URL 参数）

### 动态字段（FieldArray）
```tsx
const { fields, append, remove } = useFieldArray({ control, name: 'items' });
```

### 联动
- watch 某字段变化更新另一字段
- 条件显示 / 禁用
- 异步校验（查重用户名）

### 防抖提交
防止双击重复提交。按钮 `disabled={isSubmitting}`。

### 未保存离开确认
```tsx
useBeforeUnload(isDirty, '有未保存修改，确认离开？');
```

## 七、安全

### 防 XSS
- 永远不直接 `v-html` / `dangerouslySetInnerHTML`
- 必要时用 `DOMPurify.sanitize`
- CSP 头

### 防 CSRF
- SameSite Cookie + CSRF Token
- 关键操作二次确认

### 敏感操作
- 删除 / 支付前二次确认
- 敏感接口后端再校验

## 八、动手

1. 实现完整 access + refresh token 自动续期（含并发去重）
2. 做一个权限系统（路由 + 按钮级，支持通配符 `user:*`）
3. 用 React Hook Form + Zod 做一个多步表单
4. 实现一个受控的富文本输入（防 XSS）

---

← 返回 [阶段 3 README](./README.md)

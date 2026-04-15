# 3.7 前端测试

> 目标：掌握单元、组件、E2E 测试全链路，能保障项目长期可维护。

---

## 一、测试金字塔

```
   E2E       少量（关键路径）
  /    \
 集成      中等（页面 / 组件组合）
 ------
单元       大量（纯函数 / Hook / 小组件）
```

## 二、工具选型

| 类型 | 推荐 |
|------|------|
| 单元 / 组件 | **Vitest** + Testing Library |
| E2E | **Playwright**（主推）/ Cypress |
| 组件文档 | **Storybook** |
| 视觉回归 | Chromatic / Percy / Playwright 截图对比 |
| Mock 请求 | **MSW** |

## 三、Vitest 基础

```ts
// src/utils.test.ts
import { describe, test, expect, beforeEach, vi } from 'vitest';
import { add } from './utils';

describe('add', () => {
  test('returns sum', () => {
    expect(add(1, 2)).toBe(3);
  });
});
```

配置 `vitest.config.ts`：
```ts
import { defineConfig } from 'vitest/config';
export default defineConfig({
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: ['./test/setup.ts'],
    coverage: { reporter: ['text', 'html'], thresholds: { lines: 70 } },
  },
});
```

## 四、Testing Library 核心理念

**Testing Library 原则**：从用户视角测试，而非实现细节。

### React
```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

test('login form submits', async () => {
  const user = userEvent.setup();
  render(<LoginForm />);

  await user.type(screen.getByLabelText(/邮箱/i), 'a@b.com');
  await user.type(screen.getByLabelText(/密码/i), 'secret123');
  await user.click(screen.getByRole('button', { name: /登录/i }));

  expect(await screen.findByText(/欢迎/)).toBeInTheDocument();
});
```

### Vue
```ts
import { render, screen } from '@testing-library/vue';
import userEvent from '@testing-library/user-event';
import Login from './Login.vue';

test('submits form', async () => {
  render(Login);
  await userEvent.click(screen.getByRole('button'));
  expect(screen.getByText(/成功/)).toBeInTheDocument();
});
```

### 查询优先级
1. `getByRole`（最接近用户）
2. `getByLabelText`
3. `getByPlaceholderText`
4. `getByText`
5. `getByTestId`（最后选择）

### 常见断言
```ts
expect(el).toBeInTheDocument();
expect(el).toHaveTextContent(/foo/);
expect(el).toBeDisabled();
expect(el).toHaveValue('abc');
expect(el).toHaveAttribute('aria-checked', 'true');
```

## 五、Mock 请求

### MSW
```ts
// test/setup.ts
import { setupServer } from 'msw/node';
import { http, HttpResponse } from 'msw';

export const server = setupServer(
  http.get('/api/users/:id', ({ params }) =>
    HttpResponse.json({ id: params.id, name: 'Mock User' })),
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

测试中覆盖：
```ts
server.use(http.get('/api/users/:id', () => HttpResponse.error()));
```

## 六、Hook 测试（React）

```ts
import { renderHook, act } from '@testing-library/react';

test('useCounter', () => {
  const { result } = renderHook(() => useCounter());
  act(() => result.current.inc());
  expect(result.current.count).toBe(1);
});
```

Vue 的 composable 直接当函数调用即可。

## 七、组件测试原则

**DO**
- 测行为：用户点击 / 输入 → 看到什么
- 测可访问性：`getByRole` 能找到 = 可被屏幕阅读器使用

**DON'T**
- 测组件内部 state
- 测组件实现（方法名、类名）
- 测第三方库本身

## 八、E2E：Playwright

```bash
pnpm create playwright
```

```ts
import { test, expect } from '@playwright/test';

test('user can login', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('邮箱').fill('a@b.com');
  await page.getByLabel('密码').fill('secret123');
  await page.getByRole('button', { name: '登录' }).click();
  await expect(page).toHaveURL('/dashboard');
});
```

### 优势
- 多浏览器（Chromium / Firefox / WebKit）
- 自动等待（不用 sleep）
- 录制生成脚本（`npx playwright codegen`）
- Trace Viewer：失败重放
- 并行执行

### E2E 测什么
- 登录 / 注册
- 核心业务主流程（下单、发帖）
- 权限与路由
- **不要**每个字段都测，基础字段留给单元

## 九、Storybook

```bash
pnpm dlx storybook@latest init
```

```tsx
// Button.stories.tsx
import type { Meta, StoryObj } from '@storybook/react';
import { Button } from './Button';

const meta: Meta<typeof Button> = { component: Button };
export default meta;

export const Primary: StoryObj<typeof Button> = {
  args: { variant: 'primary', children: '点我' },
};
```

用途：
- 组件开发 + 视觉展示
- 设计师 / PM 预览
- 组件文档
- 配合 Chromatic 视觉回归

## 十、覆盖率目标

- 纯工具函数 / Service：**> 80%**
- 组件：**> 60%**
- 整体：**> 70%**

**不要盲目追 100%**，覆盖率是副产品，测试目的是保障信心。

## 十一、CI 集成

```yaml
- run: pnpm lint
- run: pnpm typecheck
- run: pnpm test --coverage
- run: pnpm build
- uses: microsoft/playwright-github-action@v1
- run: pnpm exec playwright test
```

## 十二、动手

1. 给一个 Todo 组件写 5 个单元测试（含交互）
2. 用 MSW 为一个页面的所有请求做 Mock
3. 用 Playwright 写一个登录 + 下单 E2E
4. 给组件库接入 Storybook，导出 3 个组件示例

## 十三、推荐资源

- [Testing Library 文档](https://testing-library.com/)
- [Playwright 官方](https://playwright.dev/)
- [MSW 文档](https://mswjs.io/)
- Kent C. Dodds 博客的测试系列

---

← 返回 [阶段 3 README](./README.md)

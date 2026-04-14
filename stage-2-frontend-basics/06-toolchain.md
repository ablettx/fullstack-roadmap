# 2.6 前端工具链

> 周期：3 ～ 5 天
> 目标：能从零搭建一个现代前端工程。

---

## 一、包管理

### pnpm（推荐）
- 硬链接 + 内容寻址存储 → 节省磁盘、快
- 严格依赖关系（防幽灵依赖）
- 原生 workspace 支持

```bash
npm i -g pnpm
pnpm init
pnpm add react
pnpm add -D typescript
pnpm remove lodash
pnpm update
pnpm run dev
```

### 锁文件
- `pnpm-lock.yaml` / `package-lock.json` / `yarn.lock`
- **必须入 Git**，保证可复现构建

### Monorepo
- pnpm workspace（推荐）
- Turborepo / Nx（构建缓存 + 任务编排）
- 结构：
  ```
  repo/
    apps/web
    apps/api
    packages/ui
    packages/utils
    pnpm-workspace.yaml
  ```

## 二、构建工具

### Vite（主推）
- 开发：原生 ESM + esbuild，毫秒启动
- 生产：Rollup 打包

```bash
pnpm create vite my-app -- --template react-ts
```

`vite.config.ts`：
```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  resolve: { alias: { '@': '/src' } },
  server: { port: 5173, proxy: { '/api': 'http://localhost:3000' } },
  build: { sourcemap: true, target: 'es2022' },
});
```

### 其他
- **Webpack**：老项目、复杂插件需求
- **Rspack**：Rust 版 Webpack，快很多
- **Turbopack**：Next.js 官方，激进但尚未完全成熟
- **esbuild** / **Rollup**：库打包

## 三、Lint 与 Format

### ESLint + Prettier 标配

`.eslintrc` 或 `eslint.config.js`（新版 Flat Config）：
```js
import js from '@eslint/js';
import tsPlugin from '@typescript-eslint/eslint-plugin';
import tsParser from '@typescript-eslint/parser';

export default [
  js.configs.recommended,
  {
    languageOptions: { parser: tsParser },
    plugins: { '@typescript-eslint': tsPlugin },
    rules: {
      'no-unused-vars': 'off',
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
    },
  },
];
```

`.prettierrc`：
```json
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "printWidth": 100,
  "trailingComma": "all"
}
```

### EditorConfig
统一团队编辑器行为：
```ini
root = true
[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
indent_style = space
indent_size = 2
```

## 四、Git Hooks

### husky + lint-staged + commitlint

```bash
pnpm add -D husky lint-staged @commitlint/cli @commitlint/config-conventional
npx husky init
```

`package.json`：
```json
{
  "lint-staged": {
    "*.{ts,tsx}": ["eslint --fix", "prettier --write"]
  }
}
```

`.husky/pre-commit`：
```bash
pnpm lint-staged
```

`.husky/commit-msg`：
```bash
pnpm commitlint --edit $1
```

`commitlint.config.js`：
```js
export default { extends: ['@commitlint/config-conventional'] };
```

## 五、TypeScript 集成

`tsconfig.json`：见 [04-typescript.md](./04-typescript.md)。

增量检查：`tsc --noEmit --watch` 或 Vite 插件。

## 六、测试

### Vitest（推荐，Vite 生态）
```bash
pnpm add -D vitest @testing-library/react jsdom
```

`vitest.config.ts`：
```ts
import { defineConfig } from 'vitest/config';
export default defineConfig({
  test: { environment: 'jsdom', globals: true, coverage: { reporter: ['text', 'html'] } },
});
```

### Playwright（E2E）
```bash
pnpm create playwright
```

### Storybook（组件文档）
```bash
pnpm dlx storybook@latest init
```

## 七、发布 npm 包

```json
{
  "name": "@you/ui",
  "version": "0.0.1",
  "type": "module",
  "main": "./dist/index.cjs",
  "module": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js",
      "require": "./dist/index.cjs"
    }
  },
  "files": ["dist"],
  "scripts": {
    "build": "tsup src/index.ts --dts --format esm,cjs"
  }
}
```

发布：
```bash
npm login
pnpm publish --access public
```

版本管理：[changesets](https://github.com/changesets/changesets) 推荐。

## 八、DevTools 熟练使用

### Chrome DevTools
- **Elements**：实时改 DOM / CSS
- **Console**：`$0` 当前元素、`$_` 上次结果、`monitor(fn)`
- **Sources**：断点（普通/条件/DOM/XHR）、Logpoint
- **Network**：Waterfall、Throttling、Preserve log、Replay XHR
- **Performance**：Flame chart、长任务
- **Memory**：堆快照、对比泄漏
- **Lighthouse**：一键生成性能/a11y/SEO 报告
- **Application**：Storage / Cookies / Service Worker

### 扩展
- Vue DevTools / React DevTools
- Redux DevTools
- [Lighthouse CI](https://github.com/GoogleChrome/lighthouse-ci)

## 九、工程结构推荐

```
src/
├── assets/            # 图片、字体
├── components/        # 通用组件
├── pages/ (或 views/) # 路由页面
├── layouts/           # 布局
├── hooks/ (或 composables/)
├── stores/            # 全局状态
├── services/          # API 封装
├── utils/             # 工具函数
├── types/             # 全局类型
├── styles/            # 全局样式
├── router/            # 路由配置
└── main.ts            # 入口
```

## 十、一键脚手架清单

```bash
# 基础
pnpm create vite app -- --template vue-ts   # 或 react-ts

# 风格
pnpm add -D tailwindcss postcss autoprefixer
pnpm add -D eslint prettier

# 提交
pnpm add -D husky lint-staged @commitlint/cli

# 测试
pnpm add -D vitest @testing-library/vue jsdom

# 类型
pnpm add -D typescript vue-tsc
```

## 十一、动手

- 从零搭建一个 Vite + TS + Vue/React 项目
- 配置完整 ESLint + Prettier + Husky
- 写一个 Rollup 插件或 Vite 插件
- 发布一个简单工具库到 npm

---

← 返回 [阶段 2 README](./README.md)

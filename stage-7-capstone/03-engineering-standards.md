# 7.3 工程规范

> 目标：用一套团队可复用的规范保证代码质量与协作效率。

---

## 一、仓库结构

### Monorepo（推荐中大型）
```
my-app/
├── apps/
│   ├── web/        # 前端
│   ├── admin/      # 后台
│   └── api/        # 后端
├── packages/
│   ├── ui/         # 共享组件
│   ├── types/      # 共享类型
│   └── utils/
├── turbo.json
└── pnpm-workspace.yaml
```

工具：pnpm workspace + Turborepo / Nx。

### 多仓
小项目 / 独立团队：各仓独立。

## 二、脚本统一

`package.json`：
```json
{
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "lint": "turbo run lint",
    "typecheck": "turbo run typecheck",
    "test": "turbo run test",
    "format": "prettier --write ."
  }
}
```

新人一行 `pnpm dev` 能启动。

## 三、代码风格

### 格式化
**Prettier**（零配置思想）：
```json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100
}
```

### Lint
**ESLint** / **@typescript-eslint**：只开启重要规则，别追求满屏警告。
Python：**Ruff**（替代 flake8 + isort）。
Go：**golangci-lint**。

### 编辑器统一
`.editorconfig`：
```
root = true
[*]
indent_style = space
indent_size = 2
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
```

## 四、Git Hooks

**Husky** + **lint-staged**：
```json
{
  "lint-staged": {
    "*.{ts,tsx,js}": ["eslint --fix", "prettier --write"],
    "*.{json,md,yml}": ["prettier --write"]
  }
}
```

提交时自动格式化 + lint，不合规拦住。

**Commitlint**：commit 消息符合 Conventional Commits。

## 五、分支保护

`main` 设置：
- 禁止直接 push
- PR 必须 1+ review
- CI 必须全绿
- 要求线性历史 / squash merge
- 合并后自动删分支

## 六、PR 规范

### 标题
遵循 Conventional Commits：
```
feat(auth): add refresh token rotation
```

### 描述模板
```md
## 做了什么
...

## 为什么
...

## 测试
- [ ] 手动测 A / B / C 场景
- [ ] 单测覆盖

## 截图（UI 改动）
...

## 破坏性变更
无 / 有：...
```

### Review Checklist
- [ ] 命名清晰
- [ ] 错误处理
- [ ] 安全（注入、权限）
- [ ] 性能（N+1、大对象）
- [ ] 测试
- [ ] 文档

**小 PR**（< 400 行）更容易 review。

## 七、类型与接口一致

- 后端：OpenAPI 自动生成
- 前端：`openapi-typescript` / `orval` 生成 TS 类型
- **禁止**前后端各写一遍类型

## 八、错误码体系

```ts
// shared/error-codes.ts
export const ErrorCodes = {
  USER_NOT_FOUND: 'USER_NOT_FOUND',
  BALANCE_INSUFFICIENT: 'BALANCE_INSUFFICIENT',
  ...
} as const;
```

文档化每个 code 的含义与建议操作，前后端共用。

## 九、日志 & requestId

全链路注入：
```
前端 → 请求头 X-Request-Id: uuid
后端 → 所有日志带 requestId
错误响应 → 返回 requestId
```

用户报错 → 问 id → 5 秒定位到链路。

## 十、测试要求

- Service 层**必须**单测
- 关键 API**必须**集成测试
- 覆盖率**底线** 60%，核心模块 80%+
- CI 强制

## 十一、文档

### 必有
- `README.md`：启动、常用命令
- `ARCHITECTURE.md`：模块 + 数据流图
- `DEPLOYMENT.md`：部署、环境变量、密钥
- `CONTRIBUTING.md`：分支策略、PR 流程
- `CHANGELOG.md`：版本变更

### ADR（架构决策记录）
```
docs/adr/
  001-use-postgres.md
  002-jwt-vs-session.md
```

格式：背景 + 决策 + 后果 + 替代方案。

## 十二、安全基线

- 依赖扫描：`pnpm audit` / dependabot / Snyk
- 密钥扫描：gitleaks
- SAST：SonarQube / CodeQL
- 定期升级依赖（月度）

## 十三、发布规范

- **语义化版本**：MAJOR.MINOR.PATCH
- **CHANGELOG**：自动生成（changesets / release-please）
- **Tag**：`v1.2.3`
- **Release Notes**：每次发版写面向用户的变更

## 十四、代码评审文化

- **对事不对人**
- 建议 / 讨论 / 阻塞 用不同标签
- 小问题直接修，别评论（diff 时代"go ahead"）
- 陌生领域多问，少断言

## 十五、动手

1. 给项目配 Prettier + ESLint + Husky
2. 配 commitlint + PR template
3. 写 ARCHITECTURE.md（含模块图）
4. 接入 openapi-typescript 打通类型

---

← 返回 [阶段 7 README](./README.md)

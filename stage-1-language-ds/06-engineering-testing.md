# 1.6 工程化与测试

> 目标：掌握包管理、模块化、测试框架，能交付可维护的代码。

---

## 一、包管理

| 语言 | 包管理 | 锁文件 |
|------|--------|--------|
| Node / TS | **pnpm**（推荐）/ npm / yarn | `pnpm-lock.yaml` |
| Python | **uv**（新秀） / poetry / pip | `uv.lock` / `poetry.lock` |
| Go | go mod | `go.sum` |
| Java | Maven / **Gradle** | 无锁（版本固定） |
| Rust | Cargo | `Cargo.lock` |

### 关键概念
- **语义化版本 SemVer**：`MAJOR.MINOR.PATCH`
- `^1.2.3` 允许 MINOR / PATCH 升；`~1.2.3` 只允许 PATCH；`1.2.3` 精确
- **锁文件**必须入 Git（保证可复现）
- 私有包：npm scope（`@company/pkg`）、GitHub Packages、Nexus、Verdaccio

## 二、模块化

### ES Modules（TS/JS）
```ts
export const add = (a, b) => a + b;
export default function() {}
import { add }, defaultFn from './math';
```

### Go
```go
package utils
// 大写导出，小写私有
```

### Python
```python
from mypkg.utils import add
```

### Java / Kotlin
`package` + 访问修饰符（public / protected / internal / private）

## 三、测试分层

```
          /\     E2E（端到端，少量，关键路径）
         /  \
        /    \   集成（模块间协作）
       /------\
      /        \ 单元（函数/类，最多）
     /----------\
```

**金字塔**：单元 > 集成 > E2E。

### 单元测试
**最小粒度**，覆盖一个函数/方法/类的行为。

**原则**：
- 快（毫秒级）
- 独立（不依赖外部：DB / 网络）
- 可重复
- 可读（测试名 = 行为描述）

### 集成测试
验证模块间协作（含 DB、消息队列、外部服务）。

**工具**：
- [Testcontainers](https://testcontainers.com/) —— 用真实 DB/Redis 跑在容器里（强烈推荐）
- `docker compose` 起依赖

### E2E
从用户视角，走完整流程。

**工具**：
- 前端：Playwright（主推）、Cypress
- API：REST Assured（Java）、Postman/Newman、k6 脚本

## 四、主流测试框架

| 语言 | 单测 | Mock | 断言 |
|------|------|------|------|
| TS | **Vitest**（推荐）/ Jest | vi.mock / jest.mock | expect |
| Go | `testing` + [testify](https://github.com/stretchr/testify) | gomock / mockery | assert / require |
| Python | **pytest** | unittest.mock / pytest-mock | 原生 assert |
| Java | **JUnit 5** | Mockito | AssertJ |

## 五、好测试的特征（F.I.R.S.T）

- **F**ast
- **I**ndependent（互不依赖，随机顺序通过）
- **R**epeatable（任何环境结果一致）
- **S**elf-validating（通过/失败二元判断）
- **T**imely（与代码同时写，而非最后补）

## 六、AAA 结构

```ts
test('add returns sum', () => {
  // Arrange
  const a = 1, b = 2;
  // Act
  const result = add(a, b);
  // Assert
  expect(result).toBe(3);
});
```

## 七、Mock / Stub / Fake / Spy

- **Mock**：预设调用与返回（验证行为）
- **Stub**：只返回预设值
- **Fake**：简化实现（如内存数据库代替真 DB）
- **Spy**：记录调用，不改行为

**建议**：能用真实对象就用，用不了再 Fake，最后才用 Mock。

## 八、测试覆盖率

- 语句 / 分支 / 函数 / 行
- 工具：Istanbul（TS）、go test -cover、Coverage.py、JaCoCo
- **70% 是合理目标**，100% 是病（不值得付出）

## 九、静态检查

- **Lint**：ESLint / golangci-lint / ruff / ktlint / clippy
- **Format**：Prettier / gofmt / Black / ktfmt / rustfmt
- **Type Check**：`tsc --noEmit` / mypy / pyright
- **安全扫描**：npm audit / govulncheck / bandit / Snyk / Trivy

## 十、CI 集成

标准流水线（详见阶段 6）：
```
lint → typecheck → test → build → security scan
```

**任一失败，拒绝合入 main。**

## 十一、练习

1. 给阶段 1 写的工具函数加上单测，覆盖率 > 80%
2. 用 Testcontainers 跑一次真实 DB 集成测试
3. 配置完整 CI：push 后自动 lint + test
4. 把一个小项目发布到 npm（或同等包仓库）

## 十二、推荐阅读

- 《单元测试的艺术》
- Martin Fowler 博客：Mock vs Stub
- 各语言官方测试指南

---

← 返回 [阶段 1 README](./README.md)

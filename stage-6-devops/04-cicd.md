# 6.4 CI/CD

> 目标：用自动化流水线实现 push → 测试 → 构建 → 部署。

---

## 一、CI vs CD

- **CI（持续集成）**：每次提交自动跑 lint / typecheck / test / build
- **CD（持续交付/部署）**：构建产物自动发布到 staging / prod

## 二、选型

| 工具 | 适用 |
|------|------|
| **GitHub Actions** | 开源 / GitHub 项目首选 |
| GitLab CI | GitLab 自建 |
| Jenkins | 企业老项目、完全可控 |
| CircleCI / Buildkite | 托管 SaaS |
| 云原生：Tekton、Argo Workflows | K8s 场景 |

## 三、GitHub Actions 典型流水线

```yaml
# .github/workflows/ci.yml
name: CI
on:
  push: { branches: [main] }
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: { POSTGRES_PASSWORD: pw }
        options: >-
          --health-cmd pg_isready --health-interval 5s
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: pnpm }
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm typecheck
      - run: pnpm test --coverage
      - uses: codecov/codecov-action@v4

  build-push:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v5
        with:
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:${{ github.sha }}
            ghcr.io/${{ github.repository }}:latest
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

## 四、流水线阶段（推荐顺序）

```
1. Checkout
2. Install deps
3. Lint
4. Typecheck
5. Test (unit)
6. Test (integration)
7. Build
8. Security scan
9. Build & push image
10. Deploy (staging)
11. Smoke test
12. Deploy (prod, 手动审批)
```

## 五、部署策略

### 滚动发布
K8s 默认。

### 蓝绿
两套环境，切流量。成本双倍但回滚瞬间。

### 金丝雀
先放 5% → 10% → 50% → 100%，观察指标。
工具：Argo Rollouts、Flagger。

### Feature Flag
代码已合并但功能灰度开关（LaunchDarkly、Unleash）。

## 六、环境策略

```
PR 分支 → 临时预览环境（可选）
develop → staging
main    → production
tag v*  → production（发版）
```

## 七、密钥管理

**禁止**：密钥进代码 / 日志 / 镜像。

- GitHub Secrets / GitLab CI variables
- Vault / AWS Secrets Manager / GCP Secret Manager
- K8s：Sealed Secrets / External Secrets

流水线里用 secret 时注意 mask 日志。

## 八、缓存与加速

- 依赖缓存：`actions/cache` 或工具原生支持
- Docker 层缓存：`type=gha`、registry cache
- 并行 job：矩阵 + fan-out

## 九、质量门禁

PR 合并前**必过**：
- Lint / Typecheck / Test
- 覆盖率阈值
- 安全扫描（Trivy / Snyk / dependabot）
- 代码审查 1+ 人

```yaml
# 分支保护
required status checks:
  - ci / test
  - ci / build
require pull request reviews: 1
```

## 十、回滚

- **镜像标签带版本**（SHA / semver）
- `kubectl rollout undo`
- GitOps：revert git commit，工具自动回滚
- 数据库迁移回滚难 → 向前修复

## 十一、可观测

- 流水线本身：时长、失败率、哪一步慢
- 部署事件打到监控系统（Grafana annotation）
- 发版日志汇总（changelog 自动生成）

## 十二、常见坑

| 坑 | 表现 | 修复 |
|----|------|------|
| 测试在 CI flaky | 偶发失败 | 修根因 / 标记 flaky 单测 |
| 每次全量构建 | 慢 | 加缓存 + 依赖锁 |
| 秘钥在日志 | 泄露 | mask + 最小权限 token |
| 自动部署生产无审批 | 误发 | 加人工审批 gate |
| 回滚要手动 | 慢 | 版本化 + GitOps |

## 十三、动手

1. 给项目加 GitHub Actions：lint + test + build + docker push
2. 加一个自动部署 staging 的 job
3. 加 prod 部署 + 手动审批
4. 实现一次失败自动回滚

---

← 返回 [阶段 6 README](./README.md)

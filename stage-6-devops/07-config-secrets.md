# 6.7 配置与密钥管理

> 目标：应用配置与敏感信息安全、可审计地注入到各环境。

---

## 一、12-Factor 配置原则

- 代码与配置**严格分离**
- 配置走**环境变量**
- **不同环境只改配置**，不改代码
- 代码仓库不含任何环境的密钥

## 二、配置分类

| 类型 | 存储 | 示例 |
|------|------|------|
| 编译时常量 | 代码 | 版本号 |
| 环境无关配置 | 代码 / config 文件 | 超时时间、限流阈值 |
| 环境相关配置 | env / ConfigMap | 数据库 host、端口 |
| 敏感密钥 | Secret 管理器 | DB 密码、API Key |

## 三、.env 方案（开发）

```
# .env.example（进 git）
DATABASE_URL=postgres://user:pw@localhost:5432/app
REDIS_URL=redis://localhost:6379
JWT_SECRET=change-me

# .env.local（gitignore）
DATABASE_URL=postgres://real:real@...
JWT_SECRET=real-secret
```

### Node 加载
```ts
import 'dotenv/config';
```

### 强类型校验
```ts
import { z } from 'zod';

const EnvSchema = z.object({
  NODE_ENV: z.enum(['development', 'staging', 'production']),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  PORT: z.coerce.number().default(3000),
});

export const env = EnvSchema.parse(process.env);
```

**启动时**校验缺失变量，fail fast。

## 四、密钥存储

### 等级从低到高
1. **.env 文件** — 仅开发
2. **CI Secrets**（GitHub / GitLab）— 流水线用
3. **云密钥管理** — AWS Secrets Manager / GCP Secret Manager / 阿里云 KMS
4. **Vault**（HashiCorp）— 自托管、审计、动态凭证
5. **硬件 HSM** — 金融 / 合规

### K8s 场景
- **原生 Secret**：仅 base64，etcd 静态加密
- **Sealed Secrets**：加密后可进 git
- **External Secrets Operator**：从外部密钥库同步到 Secret

### 流程
```
Vault / Secrets Manager
        ↓ (ESO 同步)
K8s Secret
        ↓ (env / volume)
Pod
```

## 五、注入方式

### 环境变量
```yaml
env:
  - name: DATABASE_URL
    valueFrom:
      secretKeyRef: { name: api-secrets, key: database-url }
```

### 文件挂载（证书、大 JSON）
```yaml
volumeMounts:
  - name: gcp-key
    mountPath: /secrets
    readOnly: true
volumes:
  - name: gcp-key
    secret: { secretName: gcp-key }
```

### 启动时拉取（Vault sidecar / init container）
动态凭证，更安全。

## 六、轮换（Rotation）

- 定期轮换数据库密码、API Key
- 应用要支持**热更新**或平滑重启
- 自动轮换 + 双密钥窗口（旧密钥渐退出）

## 七、最小权限

- 数据库用户按服务分，只给需要的表权限
- 云 IAM：专用 Role，最小策略
- Secret 读权限按服务分，不共用

## 八、审计

- 谁、何时、从哪里读了哪个 secret
- Vault / 云 KMS 有审计日志
- 进 SIEM（如 Splunk）留存

## 九、禁忌清单

❌ 密钥硬编码
❌ 密钥进 git（即使是私有仓库）
❌ 密钥进 Docker 镜像（层历史里）
❌ 密钥打日志
❌ 密钥响应给客户端
❌ 生产用 .env 文件（必须密钥管理系统）
❌ 全员共用 root 密钥
❌ 长期不轮换

## 十、泄露应急

1. **立即吊销**：删除 / 禁用密钥
2. **生成新密钥**：替换到所有使用方
3. **滚动重启**：应用重新加载
4. **审计访问**：查泄露期间是否被使用
5. **根因分析**：如何泄露，下次怎么防
6. **清理历史**：git 历史、镜像、日志

### Git 误 commit
```bash
# 立即吊销密钥！然后清理历史（不等于解决，密钥已泄露）
git filter-repo --path secrets.env --invert-paths
```
即使 force push，密钥也已在网络上。**重点永远是吊销**。

## 十一、功能开关（Feature Flag）

与配置不同：
- 运行时**动态**切换
- 支持按用户 / 比例灰度
- 工具：LaunchDarkly、Unleash、ConfigCat、自建

```ts
if (await featureFlag.isEnabled('new-checkout', user)) { ... }
```

## 十二、动手

1. 用 Zod 给环境变量做 schema 校验
2. K8s 接入 External Secrets + AWS Secrets Manager
3. 演练一次密钥轮换（零停机）
4. 接入一个功能开关工具

---

← 返回 [阶段 6 README](./README.md)

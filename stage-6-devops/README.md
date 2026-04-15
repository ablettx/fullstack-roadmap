# 阶段 6 — 工程化与 DevOps

> 周期：4 ～ 6 周
> 前置：阶段 4 / 5
> 目标：把项目从本地跑起来到生产上线全链路打通，具备 CI/CD、容器化、监控基础能力。

---

## 子文档索引

| # | 主题 | 文档 |
|---|------|------|
| 6.1 | Docker 基础 | [01-docker.md](./01-docker.md) |
| 6.2 | Docker Compose | [02-docker-compose.md](./02-docker-compose.md) |
| 6.3 | Kubernetes 入门 | [03-kubernetes.md](./03-kubernetes.md) |
| 6.4 | CI/CD | [04-cicd.md](./04-cicd.md) |
| 6.5 | 部署与发布 | [05-deployment.md](./05-deployment.md) |
| 6.6 | 监控与告警 | [06-monitoring.md](./06-monitoring.md) |
| 6.7 | 配置与密钥管理 | [07-config-secrets.md](./07-config-secrets.md) |

---

## 一、学习目标

- 容器化任意项目并编排多服务
- 搭建完整 CI/CD 流水线
- 独立完成项目上线（域名 + HTTPS + 监控）
- 能排查线上故障（日志、指标、资源使用）

---

## 二、容器化（1 ～ 2 周）

### 2.1 Docker 基础
- 镜像 / 容器 / 仓库的概念
- 常用命令：`run / ps / exec / logs / build / push / pull / rm / rmi`
- 网络：bridge / host / none / 自定义网络
- 数据卷：`-v` 与 `named volume`
- 环境变量注入

### 2.2 Dockerfile 编写
- 指令：`FROM / RUN / COPY / ADD / ENV / ARG / WORKDIR / EXPOSE / CMD / ENTRYPOINT / HEALTHCHECK`
- **多阶段构建**（强制使用，瘦身镜像）
- `.dockerignore` 必备
- 镜像层缓存利用：依赖安装先于源码拷贝
- 安全：非 root 用户运行、最小镜像（alpine / distroless）

### 2.3 Docker Compose
- 多服务编排：`web + api + db + redis`
- `depends_on` 与健康检查
- 环境变量分离（`.env` 文件）
- volumes、networks
- dev / prod 配置分离

### 2.4 Kubernetes 入门（了解，约 1 周）
- 概念：Pod / Deployment / Service / Ingress / ConfigMap / Secret / Namespace
- 基本命令：`kubectl get / describe / logs / exec / apply`
- Helm 基础
- 本地实验环境：minikube / kind / k3d

**建议**：小项目用 Docker Compose 足够，Kubernetes 放入阶段 8 选修。

---

## 三、CI/CD（1 周）

### 3.1 GitHub Actions（主推）
- 工作流文件 `.github/workflows/*.yml`
- 触发器：push / pull_request / schedule / workflow_dispatch
- Job / Step / Runner
- Matrix 多版本测试
- Secret 管理
- 缓存策略（actions/cache、setup-node 内置）

### 3.2 流水线设计
标准顺序：
```
1. Lint & Format
2. Type Check
3. Unit Test
4. Build
5. Security Scan（npm audit / Snyk / Trivy）
6. Integration Test
7. Docker Build & Push
8. Deploy
```

### 3.3 部署策略
- 滚动更新（Rolling Update）
- 蓝绿部署（Blue-Green）
- 金丝雀（Canary）
- 回滚方案

### 3.4 备选平台
- GitLab CI / Jenkins / Drone / CircleCI

---

## 四、部署方式（按规模选）

### 4.1 轻量级（个人 / 小项目）
- **前端**：Vercel / Netlify / Cloudflare Pages（零配置）
- **后端**：Railway / Render / Fly.io（按量付费）
- **数据库**：Neon（Postgres）、Upstash（Redis）、PlanetScale

### 4.2 VPS 自建（中等）
- 云厂商：阿里云 / 腾讯云 / AWS Lightsail / DigitalOcean / Hetzner
- 系统配置：
  - 防火墙（ufw / 安全组）
  - SSH 密钥登录、禁 root 密码登录
  - fail2ban 防爆破
- 反向代理：**Nginx**（或 Caddy 更简单，自动 HTTPS）
- 进程管理：systemd / PM2
- HTTPS：Let's Encrypt + certbot / acme.sh / Caddy 自动申请
- 备份：定时任务 + 对象存储

### 4.3 云原生（生产级）
- Kubernetes + Helm
- Service Mesh（Istio / Linkerd，了解）
- GitOps：ArgoCD / Flux

---

## 五、配置与密钥管理（3 天）

- 12-Factor App 原则
- 环境变量 `.env`（开发）vs 云平台 Secret（生产）
- 专用工具：
  - Vault（HashiCorp）
  - Doppler / Infisical
  - AWS Secrets Manager / GCP Secret Manager
- **禁止**：Secret 入 Git、日志打印 Secret

---

## 六、监控与日志（1 周）

### 6.1 监控栈
- **Prometheus** + **Grafana**（主流开源栈）
- 指标：
  - 系统：CPU / 内存 / 磁盘 / 网络
  - 应用：QPS / 延迟分位数 / 错误率 / 活跃连接
  - 业务：订单量 / 支付成功率 / 登录成功率
- 告警：Alertmanager + 企业微信 / 钉钉 / Slack

### 6.2 日志栈
- **ELK**：Elasticsearch + Logstash + Kibana
- **轻量替代**：Loki + Grafana、Signoz、OpenObserve
- 日志等级使用：DEBUG < INFO < WARN < ERROR < FATAL
- 日志采集：Filebeat / Fluent Bit / Vector

### 6.3 错误追踪
- **Sentry**（主推）：前后端错误自动上报
- 采样率配置、sourcemap 上传

### 6.4 链路追踪
- OpenTelemetry 标准
- Jaeger / Tempo / Zipkin

---

## 七、域名与 HTTPS（1 ～ 2 天）

- 域名注册：Namecheap / Cloudflare / 阿里云
- DNS 解析：A / AAAA / CNAME / MX / TXT
- Cloudflare 代理（免费 CDN + DDoS 防护）
- HTTPS：
  - Let's Encrypt + certbot / acme.sh
  - Caddy 自动 HTTPS
  - Nginx SSL 配置最佳实践（TLS 1.2+、HSTS）

---

## 八、每周计划建议

| 周 | 主题 | 产出 |
|----|------|------|
| 1 | Docker 基础 + Dockerfile | 把阶段 4 项目容器化 |
| 2 | Compose 多服务编排 | 一键启动完整环境 |
| 3 | GitHub Actions CI | 自动化测试 + 镜像构建 |
| 4 | VPS 部署 + Nginx + HTTPS | 上线真实域名 |
| 5 | 监控 + 日志 + Sentry | 可观测看板 |
| 6 | K8s 入门（选修）| 本地 k3d 跑一个 Deployment |

---

## 九、产出清单

- [ ] 已部署上线的项目（真实域名 + HTTPS + 绿锁）
- [ ] 完整 `Dockerfile` + `docker-compose.yml`（可复用模板）
- [ ] 完整 CI/CD 流水线（push 自动部署）
- [ ] Grafana 监控面板 + Sentry 错误上报
- [ ] 一份《线上故障排查手册》（起步版）

---

## 十、自测清单

- [ ] 解释 Docker 与虚拟机区别
- [ ] 写一个多阶段构建的 Dockerfile，镜像 < 100MB
- [ ] 设计一条从 git push 到生产部署的流水线
- [ ] 线上 CPU 飙升，你的排查顺序是什么？
- [ ] Nginx 配置 HTTPS + 反向代理 + 静态资源缓存

---

## 十一、常见坑

1. **镜像臃肿**：基础镜像选 `ubuntu`、把 node_modules 打包进去，动辄 1GB+。
2. **Secret 入 Git**：事故高发点，必须配合 gitleaks / pre-commit 扫描。
3. **无回滚方案**：部署失败只能重新构建 = 停服时间长。
4. **日志不结构化**：线上排查全靠 grep，痛苦不堪。
5. **不做健康检查**：容器假死不自愈。
6. **CORS / HTTPS 配置错**：前后端分离项目上线第一天必中。

---

上一阶段 ← [阶段 5 数据库](../stage-5-database/README.md)
下一阶段 → [阶段 7 综合全栈项目](../stage-7-capstone/README.md)

# 6.5 部署与发布

> 目标：把应用安全稳定地送到生产，具备零停机与可回滚能力。

---

## 一、部署方式光谱

```
裸机 → VM → 容器 → K8s → PaaS → Serverless
  手工                             托管
```

### 选型
| 规模 | 建议 |
|------|------|
| 个人 / demo | Vercel / Railway / Fly.io（PaaS） |
| 小团队 | Docker Compose + 单 VPS，或 K8s 托管 |
| 中大型 | EKS / GKE / 阿里云 ACK + GitOps |
| 流量峰值陡 | Serverless（Lambda / Cloud Run） |

## 二、零停机发布（前置条件）

1. **无状态服务**：实例可随时起停
2. **健康检查**：区分 liveness / readiness
3. **优雅关闭**：收到 SIGTERM 先停接新请求，处理完在途
4. **向后兼容的迁移**：新旧代码同时跑不报错

### 优雅关闭示例（Node）
```ts
const server = app.listen(3000);
process.on('SIGTERM', async () => {
  server.close();
  await cleanupConnections();
  process.exit(0);
});
```

### K8s 配合
```yaml
terminationGracePeriodSeconds: 30
lifecycle:
  preStop:
    exec: { command: ["sleep", "5"] }   # 等 LB 摘除
```

## 三、发布策略对比

| 策略 | 风险 | 成本 | 回滚速度 |
|------|------|------|----------|
| 重建 | 高（停机） | 最低 | 慢 |
| 滚动 | 中 | 低 | 中 |
| 蓝绿 | 低 | 翻倍 | 秒级 |
| 金丝雀 | 最低 | 中 | 可自动 |

生产推荐：**滚动** 打底，**金丝雀** 做关键变更。

## 四、数据库变更与发布

**黄金法则**：
- 先发 schema 兼容变更
- 再发新代码
- 最后清理老 schema

**不允许**：
- 删列 + 新代码同一次发布
- 改字段类型 + 新代码同一次

参考 [5.6 数据库迁移](../stage-5-database/06-migrations.md) 的三步走。

## 五、配置管理

### 原则：12-Factor
- 代码与配置分离
- 配置走环境变量
- 不同环境只改配置，不改代码

### 环境分层
```
.env.example       # 进 git，作为模板
.env.local         # 开发，gitignore
env vars / secret store  # 生产
```

## 六、域名与 HTTPS

### DNS
- A / AAAA 记录指 IP
- CNAME 指向负载均衡域名
- TTL：生产 300s，切换前降到 60s

### HTTPS
- **Let's Encrypt** + cert-manager（K8s）/ caddy / traefik（免费自动续期）
- 或云厂商托管证书（ACM、阿里云 SSL）

### HSTS
```
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
```

## 七、CDN

静态资源 / 图片 / 视频必走：
- Cloudflare / CloudFront / 阿里云 CDN
- 缓存策略：HTML 短缓存，静态资源强缓存（内容哈希命名）

## 八、负载均衡

- L4：TCP 层（AWS NLB、阿里云 SLB）
- L7：HTTP 层（Nginx、ALB、Traefik、Envoy）

### 健康检查
LB 必须配健康检查，把坏实例摘掉。

### 粘性会话（sticky）
无状态设计下**避免**用，除非 WebSocket 必须。

## 九、扩容

### 垂直扩容
加 CPU / 内存。简单但有上限。

### 水平扩容
多实例。需要：
- 无状态
- Session 外置（Redis）
- 上传文件放对象存储（不是本地盘）

### 自动扩容
- K8s HPA：CPU / 自定义指标
- 云厂商 Auto Scaling Group

## 十、回滚

- **镜像版本固定**（`:v1.2.3` / `:<sha>`）
- 一键回滚上个版本（`kubectl rollout undo`）
- GitOps：`git revert` 即回滚
- **数据库回滚难** → 向前修复

## 十一、发布清单

```
□ 功能测试通过（staging）
□ 迁移已跑（兼容旧代码）
□ 监控指标看板打开
□ 预案写好（回滚步骤、联系人）
□ 低峰时间窗口
□ 灰度 / 金丝雀
□ 发布后观察 30min
□ 发公告 / 复盘
```

## 十二、应急响应

1. **止损**：回滚、降级、限流
2. **定位**：看日志 + 指标 + 链路
3. **修复**：临时补丁 + 根因修复
4. **复盘**：Blameless Postmortem，写文档，形成改进项

## 十三、动手

1. 用 Fly.io / Railway 一键部署一个应用
2. 用 cert-manager 配置自动 HTTPS
3. 演练一次回滚
4. 写一份内部《发布 SOP》

---

← 返回 [阶段 6 README](./README.md)

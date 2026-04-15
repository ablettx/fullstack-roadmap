# 6.3 Kubernetes 入门

> 目标：看懂常用资源清单，能部署/升级/排障一个典型 Web 应用。

---

## 一、为什么要 K8s

- 多机调度：自动分布到节点
- 自愈：容器挂了自动拉起
- 滚动发布 / 回滚
- 水平扩缩容（HPA）
- 服务发现 + 负载均衡
- 配置与密钥管理

**代价**：复杂度高。小项目用 Docker Compose / 托管 PaaS 更划算。

## 二、核心资源

| 资源 | 作用 |
|------|------|
| **Pod** | 最小调度单元，1~N 个容器 |
| **Deployment** | 管理无状态应用，滚动发布 |
| **StatefulSet** | 有状态应用（DB） |
| **DaemonSet** | 每节点一份（日志采集） |
| **Job / CronJob** | 一次性 / 定时任务 |
| **Service** | 稳定 IP + 负载均衡 |
| **Ingress** | HTTP 入口（域名路由） |
| **ConfigMap** | 非敏感配置 |
| **Secret** | 敏感配置 |
| **PVC / PV** | 持久化存储 |
| **Namespace** | 逻辑隔离 |

## 三、最小 Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels: { app: api }
  template:
    metadata:
      labels: { app: api }
    spec:
      containers:
        - name: api
          image: ghcr.io/me/api:1.2.3
          ports:
            - containerPort: 3000
          env:
            - name: DATABASE_URL
              valueFrom:
                secretKeyRef: { name: api-secrets, key: database-url }
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits:   { cpu: 500m, memory: 512Mi }
          livenessProbe:
            httpGet: { path: /healthz, port: 3000 }
            initialDelaySeconds: 10
          readinessProbe:
            httpGet: { path: /readyz, port: 3000 }
---
apiVersion: v1
kind: Service
metadata:
  name: api
spec:
  selector: { app: api }
  ports:
    - port: 80
      targetPort: 3000
```

## 四、Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: api
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt
spec:
  ingressClassName: nginx
  tls:
    - hosts: [api.example.com]
      secretName: api-tls
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: { name: api, port: { number: 80 } }
```

## 五、配置与密钥

```yaml
apiVersion: v1
kind: ConfigMap
metadata: { name: api-config }
data:
  LOG_LEVEL: info
---
apiVersion: v1
kind: Secret
metadata: { name: api-secrets }
type: Opaque
stringData:
  database-url: postgres://user:pw@db:5432/app
```

**Secret 默认只 base64**，不加密。生产用：
- Sealed Secrets
- External Secrets + Vault / AWS Secrets Manager

## 六、探针（Probe）

| 探针 | 用途 |
|------|------|
| `livenessProbe` | 活着吗？挂了就重启 |
| `readinessProbe` | 准备好接流量了吗？没好就摘 LB |
| `startupProbe` | 启动慢的应用（如 Java） |

**关键**：
- Liveness 不要查外部依赖（DB 挂会重启全部 Pod）
- Readiness 可以查（依赖没好就不接流量）

## 七、滚动发布

Deployment 默认 RollingUpdate：
```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 25%
    maxSurge: 25%
```

```bash
kubectl rollout status deploy/api
kubectl rollout history deploy/api
kubectl rollout undo deploy/api        # 回滚上一版本
```

## 八、扩缩容

### 手动
```bash
kubectl scale deploy/api --replicas=5
```

### HPA（自动）
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: api }
spec:
  scaleTargetRef: { kind: Deployment, name: api }
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target: { type: Utilization, averageUtilization: 70 }
```

## 九、常用 kubectl

```bash
kubectl get pods -A
kubectl describe pod <name>
kubectl logs -f <pod> [-c <container>]
kubectl exec -it <pod> -- sh
kubectl apply -f deploy.yaml
kubectl delete -f deploy.yaml
kubectl port-forward svc/api 8080:80
kubectl top pods                    # 资源占用
kubectl rollout restart deploy/api
```

## 十、有状态应用

- **StatefulSet**：稳定 hostname + 持久卷
- 数据库**优先用托管服务**（RDS、Cloud SQL）
- 自建要配合 Operator（PG Operator、Redis Operator）

## 十一、包管理：Helm

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install pg bitnami/postgresql --values values.yaml
```

- Chart = 可复用的 K8s 模板包
- 你的应用也可以打成 Chart 给多环境部署

## 十二、GitOps：ArgoCD / Flux

- git 仓库 = 期望状态
- 工具监听变更自动 `apply`
- 无人工 kubectl，可审计、易回滚

## 十三、常见坑

| 坑 | 表现 | 修复 |
|----|------|------|
| 没 resource limit | 某 Pod 吃光节点 | 所有容器加 requests/limits |
| Liveness 查 DB | 级联重启 | 只查自身 |
| Secret 进 git | 泄露 | Sealed Secrets / External Secrets |
| latest 镜像 | 不可回滚 | 固定 tag + SHA |
| 没 readiness | 流量打到没就绪实例 | 加探针 |

## 十四、动手

1. 部署一个 Nginx + 应用 + PG，用 Ingress 对外暴露
2. 加 HPA，压测观察扩容
3. 演练滚动发布 + 回滚
4. 用 Helm 部署一个应用

---

← 返回 [阶段 6 README](./README.md)

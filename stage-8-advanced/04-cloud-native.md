# 8.4 云原生

> 方向：以容器 + 编排 + IaC 为核心，掌握云上大规模系统的运维。

---

## 一、CNCF 生态全景

```
容器         : Docker / containerd
编排         : Kubernetes
包管理       : Helm / Kustomize
Service Mesh : Istio / Linkerd
可观测       : OpenTelemetry / Prometheus / Grafana / Loki / Tempo
GitOps       : ArgoCD / Flux
CI           : Tekton / Argo Workflows
存储         : Rook / OpenEBS / Longhorn
消息         : NATS / Kafka Operator
安全         : Falco / Kyverno / OPA
```

CNCF Landscape 太大，**挑一两个核心场景深入**。

## 二、Kubernetes 深入

### 控制面
```
kube-apiserver ← 所有交互入口
etcd           ← 状态存储
scheduler      ← Pod 调度
controller-mgr ← 各种控制器循环
```

### 数据面
```
kubelet        ← 节点代理
kube-proxy     ← Service → Pod 流量
CNI            ← 网络插件（Calico / Cilium）
CSI            ← 存储插件
```

### 进阶主题
- **Operator + CRD**：扩展 K8s
- **调度策略**：nodeAffinity / taints / topologySpread
- **网络策略**：NetworkPolicy + Cilium
- **Pod 安全**：SecurityContext、Pod Security Standards
- **多租户**：Namespace、ResourceQuota、LimitRange

## 三、Helm vs Kustomize

### Helm
- 模板 + values，支持复杂参数化
- 适合发布软件包

### Kustomize
- 纯 YAML overlay，无模板
- 适合同一应用多环境差异

二选一或组合。

## 四、GitOps

**原理**：Git 仓库 = 期望状态，工具持续 reconcile。

```
开发者 → PR → Git 仓库
                  ↓
            ArgoCD / Flux
                  ↓
             K8s 集群
```

**好处**：可审计、易回滚、一致性。

### 布局
```
infra/
  apps/
    staging/
      my-app/
        kustomization.yaml
    prod/
      my-app/
        kustomization.yaml
  clusters/
    staging/
      argocd-apps.yaml
```

## 五、Service Mesh

解决：流量治理、mTLS、细粒度可观测。

### Istio 能力
- 流量路由（灰度、流量镜像）
- 熔断 / 重试 / 超时
- 全链路 mTLS
- 策略 + 遥测

**代价**：sidecar 开销、复杂度高。中小项目**没必要上**。

## 六、可观测性栈

| 类别 | 开源组合 |
|------|----------|
| Metrics | Prometheus + Grafana |
| Logs | Loki + Grafana |
| Traces | Tempo + Grafana |
| 采集 | OpenTelemetry Collector |

OTel 是跨厂商标准，**优先用**。

## 七、基础设施即代码（IaC）

### Terraform
- HashiCorp 生态，最成熟
- 多云支持
- 状态文件注意并发锁

```hcl
resource "aws_eks_cluster" "main" {
  name     = "prod"
  role_arn = aws_iam_role.eks.arn
  version  = "1.29"
  vpc_config { subnet_ids = var.subnets }
}
```

### Pulumi
- 用真正编程语言（TS / Python / Go）
- 适合熟悉代码的团队

### 原则
- **一切资源代码化**，禁止控制台手改
- State 放远端（S3 + DynamoDB 锁）
- 分模块、分环境

## 八、多云 / 混合云

- Kubernetes 抽象了基础设施差异
- 但**托管服务**（RDS、S3）不同
- 实际：一般**单云为主** + 避免深度锁定

## 九、云厂商认证

| 厂商 | 入门 | 进阶 |
|------|------|------|
| AWS | Cloud Practitioner | Solutions Architect Associate/Pro |
| GCP | Cloud Digital Leader | Professional Cloud Architect |
| Azure | AZ-900 | AZ-305 |
| K8s | CKAD（开发者）| CKA（管理员） |

**建议**：CKA + 云厂商 SAA 各一。

## 十、成本控制

- **右量化**：观察实际用量，调 request/limit
- **Spot / 抢占式**：非关键任务省 70%
- **自动扩缩**：HPA、VPA、Cluster Autoscaler
- **冷热分层**：S3 IA / Glacier
- **定期审计**：闲置资源清理

## 十一、FinOps

运维 + 财务的交叉：
- 成本归因（按团队 / 产品打 tag）
- 预算告警
- 优化循环（月度复盘）

## 十二、动手

1. 自建一个 K8s（kind / k3s）部署应用
2. 用 Helm 打一个自己的 Chart
3. 接 ArgoCD 做 GitOps
4. 写 Terraform 部署一个 VPC + K8s 集群

---

← 返回 [阶段 8 README](./README.md)

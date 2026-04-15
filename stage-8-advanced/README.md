# 阶段 8 — 进阶与专项

> 周期：持续（按岗位方向与兴趣选修）
> 前置：阶段 7 完成
> 目标：在某一个或多个方向深挖，形成差异化竞争力。

---

## 子文档索引

| # | 主题 | 文档 |
|---|------|------|
| 8.1 | 系统架构 | [01-architecture.md](./01-architecture.md) |
| 8.2 | 性能工程 | [02-performance.md](./02-performance.md) |
| 8.3 | 安全工程 | [03-security.md](./03-security.md) |
| 8.4 | 云原生 | [04-cloud-native.md](./04-cloud-native.md) |
| 8.5 | AI 与 LLM 应用开发 | [05-ai-llm.md](./05-ai-llm.md) |
| 8.6 | 移动端 | [06-mobile.md](./06-mobile.md) |
| 8.7 | 大前端进阶 | [07-frontend-advanced.md](./07-frontend-advanced.md) |
| 8.8 | 数据工程 | [08-data-engineering.md](./08-data-engineering.md) |
| 8.9 | 软技能与职业发展 | [09-soft-skills.md](./09-soft-skills.md) |

---

## 一、学习定位

阶段 0 ～ 7 让你具备"独立交付全栈产品"的能力，达到初级 → 中级工程师水准。
阶段 8 的目标：
- 冲击高级 / 资深工程师
- 向架构师 / 领域专家方向延伸
- 或切换到特定细分方向（AI、云原生、移动端、前端架构等）

**原则**：选 1 ～ 2 个方向深挖，而非全部涉猎。

---

## 二、方向列表

### 2.1 系统架构

**核心主题**
- 领域驱动设计（DDD）：战略与战术设计、限界上下文、聚合、事件溯源
- 微服务架构：拆分原则、服务发现、配置中心、熔断降级
- 事件驱动架构（EDA）：CQRS、事件溯源、Saga
- 高可用设计：多活、灾备、容灾演练
- 分布式一致性：CAP、BASE、分布式事务（2PC / TCC / Saga / 本地消息表）

**推荐书籍**
- 《领域驱动设计》Eric Evans
- 《实现领域驱动设计》Vaughn Vernon
- 《微服务设计》Sam Newman
- 《数据密集型应用系统设计》（DDIA）

---

### 2.2 性能工程

**前端性能**
- Core Web Vitals（LCP / FID / CLS / INP）
- 白屏优化、首屏优化
- 图片与字体优化（WebP/AVIF、Subset、font-display）
- 预加载策略（preload / prefetch / preconnect / dns-prefetch）
- Edge Runtime（Cloudflare Workers / Vercel Edge）
- 微前端（qiankun / Module Federation）

**后端性能**
- 压测工具：k6、wrk、vegeta、JMeter
- Profiling：pprof（Go）、clinic.js（Node）、py-spy（Python）、async-profiler（JVM）
- DB 优化：索引、分库分表、读写分离、缓存
- 并发优化：连接池、批处理、异步化

**工具**
- Lighthouse、WebPageTest、PageSpeed Insights
- Chrome DevTools Performance / Memory

---

### 2.3 安全工程

**核心主题**
- OWASP Top 10 深入
- 认证授权进阶：OAuth 2.1 / OIDC / SAML
- 零信任架构
- 常见漏洞：SSRF、SQL 注入、XSS、CSRF、XXE、反序列化、SSTI
- 密码学基础：对称 / 非对称 / 哈希 / HMAC / JWT 签名算法
- 供应链安全：依赖审计、SBOM
- 渗透测试基础（Burp Suite、OWASP ZAP）
- SAST / DAST / IAST 工具

**学习路径**
- HackTheBox / TryHackMe 实战
- CTF 比赛（XCTF、Pwn 入门）

---

### 2.4 云原生

**必学**
- Kubernetes 深入：Operator、CRD、Informer、调度器
- Helm / Kustomize
- Service Mesh：Istio / Linkerd / Envoy
- 可观测性：OpenTelemetry、Prometheus、Grafana、Loki、Tempo
- GitOps：ArgoCD / Flux

**云平台**
- AWS / GCP / Azure 至少一家的认证（CKA / CKAD / AWS SA Associate）
- Terraform / Pulumi（基础设施即代码）

---

### 2.5 AI 与 LLM 应用开发

**工程方向**
- Prompt Engineering
- RAG（检索增强生成）：向量数据库、分块、rerank
- Function Calling / Tool Use / Agent
- 流式输出、token 计费优化
- 模型微调基础（LoRA / QLoRA）
- Agent 框架：LangChain / LlamaIndex / LangGraph / Anthropic SDK

**必备**
- 熟悉 Claude / GPT / Gemini API
- 向量库：pgvector / Milvus / Qdrant / Weaviate
- Embeddings 模型选型
- Evaluation：LLM 评估方法

---

### 2.6 移动端

**跨平台**
- Flutter：Dart 语言、Widget 树、状态管理（Provider / Riverpod / Bloc）
- React Native：新架构（Fabric / TurboModules）、Expo
- Kotlin Multiplatform + Compose Multiplatform

**原生**
- Android：Kotlin + Jetpack Compose + Coroutines + Room
- iOS：Swift + SwiftUI + Combine + Core Data

---

### 2.7 大前端进阶

- SSR / SSG / ISR 框架精通（Next / Nuxt / Remix / SvelteKit / Astro）
- Edge Computing（Cloudflare Workers、Deno Deploy）
- 构建工具底层：Vite 插件、Rollup、Rspack、Turbopack
- 微前端架构
- 低代码 / 可视化搭建
- WebAssembly 与 Rust 前端
- 动画与渲染：Three.js、Canvas、WebGL、Lottie

---

### 2.8 数据工程

- 数据管道：Airflow / Dagster / Prefect
- 流式处理：Kafka、Flink、Spark Streaming
- 数据仓库：Snowflake、BigQuery、ClickHouse、Doris
- ETL / ELT、Data Lake、Lakehouse（Iceberg / Delta Lake / Hudi）
- BI 工具：Metabase / Superset

---

### 2.9 软技能与职业发展

**技术沟通**
- 技术方案文档（RFC / ADR）
- 架构评审
- Code Review 文化

**协作**
- 敏捷 / Scrum / 看板
- 跨职能沟通（产品、设计、运营）

**成长**
- 1 对 1 辅导、结对编程
- 内外部技术分享
- 开源贡献
- 写作与演讲

---

## 三、路线组合建议

### 组合 A：全栈架构师
架构 + 性能 + 云原生 + 安全

### 组合 B：AI 应用工程师
LLM 应用 + 大前端 + 数据工程

### 组合 C：基础设施方向
云原生 + 性能 + 安全 + 数据工程

### 组合 D：产品型全栈
大前端 + 移动端 + AI 应用 + 软技能

---

## 四、持续成长节奏

**每月**
- 读 1 本技术书
- 写 1 篇技术博客
- 读 2 ～ 3 个优秀开源项目源码

**每季度**
- 完成一个专项学习目标（如读完 DDIA）
- 做一个小实验项目验证新技术
- 复盘个人技术栈与职业规划

**每年**
- 深挖 1 个方向到"行业中上水平"
- 参与至少 1 个开源项目
- 在社区输出（博客 / 演讲 / 开源）

---

## 五、如何判断自己"学到位了"

- 能独立设计并落地一个中型子系统
- 遇到线上问题能 30 分钟内定位根因
- 能指导 2 ～ 3 位初级工程师
- 技术方案被团队采纳 / 文章被社区引用
- 面试高级岗位能拿到 offer

---

## 六、学习资源

- [资源清单](./resources.md)

---

上一阶段 ← [阶段 7 综合全栈项目](../stage-7-capstone/README.md)
回到首页 → [README](../README.md)

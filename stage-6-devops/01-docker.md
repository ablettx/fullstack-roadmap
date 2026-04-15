# 6.1 Docker 基础

> 目标：能为应用写出生产级 Dockerfile，理解镜像、容器、网络、卷。

---

## 一、核心概念

- **镜像（Image）**：只读模板，分层存储
- **容器（Container）**：镜像的运行实例
- **仓库（Registry）**：镜像存储与分发（Docker Hub、GHCR、ECR、阿里云）
- **卷（Volume）**：持久化数据
- **网络（Network）**：容器间通信

## 二、基础命令

```bash
# 镜像
docker pull node:20-alpine
docker images
docker rmi <image>

# 容器
docker run -d --name api -p 3000:3000 myapp:latest
docker ps
docker logs -f api
docker exec -it api sh
docker stop api && docker rm api

# 清理
docker system prune -a --volumes
```

## 三、Dockerfile 基础

```dockerfile
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

**常用指令**：
- `FROM`：基础镜像
- `WORKDIR`：工作目录
- `COPY` / `ADD`：复制文件
- `RUN`：构建期执行
- `ENV`：环境变量
- `EXPOSE`：声明端口（不实际开放）
- `CMD` / `ENTRYPOINT`：启动命令

## 四、多阶段构建（必须）

```dockerfile
# ---- Build ----
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# ---- Runtime ----
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

**好处**：
- 运行镜像不含构建工具 / 源码
- 体积小（300MB → 80MB）
- 安全面小

## 五、镜像优化

### 小基础镜像
- `alpine`（5MB 基础）：注意 glibc 兼容
- `distroless`（Google）：只含运行时
- `slim`：debian 裁剪版

### 层缓存
```dockerfile
# ✅ 依赖先拷，代码后拷
COPY package*.json ./
RUN npm ci
COPY . .

# ❌ 代码先拷 → 每次改代码都重装依赖
COPY . .
RUN npm ci
```

### .dockerignore
```
node_modules
.git
.env*
dist
coverage
*.md
```

### 合并 RUN
```dockerfile
RUN apt-get update && apt-get install -y curl git \
    && rm -rf /var/lib/apt/lists/*
```
减少层数、清理缓存。

## 六、安全

- 不用 `root` 运行：`USER node` / `USER 1000`
- 不用 `latest` 标签（不可复现）
- 固定基础镜像 SHA（最高安全）
- 扫描漏洞：`docker scan`、Trivy
- 敏感信息**不进镜像**，走 ENV / secret

## 七、健康检查

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD curl -f http://localhost:3000/healthz || exit 1
```

Kubernetes 下通常用 probe 代替。

## 八、网络

```bash
# 默认 bridge 网络
docker network create mynet
docker run --network mynet --name db postgres
docker run --network mynet --name api myapp
# api 可用 hostname `db` 访问数据库
```

## 九、卷

```bash
# 命名卷（推荐）
docker run -v pgdata:/var/lib/postgresql/data postgres

# 绑定挂载（开发）
docker run -v $(pwd):/app node
```

**原则**：
- 容器是 cattle not pets，状态写卷
- 数据库数据必须挂卷
- 生产备份卷

## 十、开发技巧

### 热重载
```bash
docker run -v $(pwd):/app -v /app/node_modules node:20-alpine npm run dev
```

### 日志
```bash
docker logs -f --tail 100 api
```

### 进入容器调试
```bash
docker exec -it api sh
```

## 十一、常见坑

| 坑 | 表现 | 修复 |
|----|------|------|
| alpine + 原生模块 | 编译失败 | 用 `node:slim` 或 `bullseye` |
| 镜像 2GB+ | 推拉慢 | 多阶段 + alpine |
| 每次 build 重装依赖 | 慢 | 分层：先 COPY package*.json |
| .env 进镜像 | 密钥泄露 | .dockerignore + ENV 运行时注入 |
| root 运行 | 容器逃逸风险 | USER 指令 |
| 没 HEALTHCHECK | 僵尸容器 | 加健康检查 |

## 十二、动手

1. 给你的后端项目写生产级 Dockerfile（多阶段 + 非 root）
2. 对比 alpine / slim / distroless 的镜像体积
3. 用 Trivy 扫描镜像漏洞
4. 构建 + 推送到 GHCR / Docker Hub

---

← 返回 [阶段 6 README](./README.md)

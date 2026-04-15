# 6.2 Docker Compose

> 目标：用 Compose 一键启动本地开发环境与小规模部署。

---

## 一、适用场景

- 本地开发：DB + Redis + 应用一起起
- 小规模单机部署
- CI 集成测试环境

**不适用**：多机集群 → 用 Kubernetes。

## 二、最小示例

```yaml
# docker-compose.yml
services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgres://app:pw@db:5432/appdb
      REDIS_URL: redis://redis:6379
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: pw
      POSTGRES_DB: appdb
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 5s
      retries: 10

  redis:
    image: redis:7-alpine
    volumes:
      - redisdata:/data

volumes:
  pgdata:
  redisdata:
```

```bash
docker compose up -d
docker compose logs -f api
docker compose down             # 保留卷
docker compose down -v          # 删卷
```

## 三、开发环境配置

```yaml
services:
  api:
    build:
      context: .
      target: builder         # 多阶段的 builder 阶段
    command: npm run dev
    volumes:
      - .:/app
      - /app/node_modules     # 保留容器内的
    environment:
      NODE_ENV: development
```

- 挂源码 → 热重载
- `command` 覆盖 Dockerfile 的 CMD

## 四、环境分层

```
docker-compose.yml            # 基础（所有环境通用）
docker-compose.override.yml   # 开发专用（默认加载）
docker-compose.prod.yml       # 生产
```

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

## 五、环境变量

```yaml
services:
  api:
    env_file: .env.local
    environment:
      LOG_LEVEL: info
```

- `.env` 自动加载
- 敏感信息不进 git：`.env.local` 进 `.gitignore`
- CI 用 CI 的 secret 注入

## 六、网络

- Compose 自动为服务建共享网络
- 服务名 = hostname：`db`、`redis`
- 多个 compose 文件要联通 → 显式声明外部网络

```yaml
networks:
  default:
    external:
      name: shared-net
```

## 七、资源限制

```yaml
services:
  api:
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
        reservations:
          memory: 128M
```

防止失控占满宿主机。

## 八、Profile（按需启动）

```yaml
services:
  api: ...
  db: ...
  mailhog:
    image: mailhog/mailhog
    profiles: ["dev"]
```

```bash
docker compose --profile dev up   # 带上 mailhog
docker compose up                 # 不启 mailhog
```

## 九、常用命令

```bash
docker compose ps                  # 状态
docker compose logs -f <svc>       # 日志
docker compose exec api sh         # 进入
docker compose restart api         # 重启
docker compose build --no-cache    # 强制重建
docker compose pull                # 拉最新
```

## 十、常见坑

| 坑 | 表现 | 修复 |
|----|------|------|
| `depends_on` 只保证启动顺序，不保证就绪 | DB 没起 api 就连 | 加 `healthcheck` + `condition: service_healthy` |
| 挂了源码 node_modules 被覆盖 | 找不到模块 | 加空卷 `- /app/node_modules` |
| 端口冲突 | 启动失败 | 改宿主端口 `8000:3000` |
| 生产用 compose | 单点无高可用 | K8s / Swarm / 托管服务 |

## 十一、动手

1. 写一个 compose 起 PG + Redis + API + 前端
2. 加 healthcheck，保证依赖就绪
3. 写一个 `docker-compose.prod.yml` 覆盖生产配置
4. 用 `profiles` 按需启动 MailHog / Jaeger

---

← 返回 [阶段 6 README](./README.md)

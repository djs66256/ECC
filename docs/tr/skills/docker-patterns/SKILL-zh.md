---
name: docker-patterns
description: 用于本地开发、容器安全、网络、卷策略和多服务编排的 Docker 和 Docker Compose 模式。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Docker 模式

用于容器化开发的 Docker 和 Docker Compose 最佳实践。

## 何时使用

- 为本地开发搭建 Docker Compose 时
- 设计多容器架构时
- 排查容器网络或卷问题时
- 审查 Dockerfile 的安全性和体积时
- 从本地开发迁移到容器化工作流时

## 本地开发用的 Docker Compose

### 标准 Web 应用技术栈

```yaml
# docker-compose.yml
services:
  app:
    build:
      context: .
      target: dev                     # 使用多阶段 Dockerfile 的 dev 阶段
    ports:
      - "3000:3000"
    volumes:
      - .:/app                        # 用于热重载的 bind mount
      - /app/node_modules             # 匿名卷 -- 保留容器依赖
    environment:
      - DATABASE_URL=postgres://postgres:postgres@db:5432/app_dev
      - REDIS_URL=redis://redis:6379/0
      - NODE_ENV=development
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    command: npm run dev

  db:
    image: postgres:16-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app_dev
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./scripts/init-db.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      timeout: 3s
      retries: 5

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redisdata:/data

  mailpit:                            # 本地邮件测试
    image: axllent/mailpit
    ports:
      - "8025:8025"                   # Web UI
      - "1025:1025"                   # SMTP

volumes:
  pgdata:
  redisdata:
```

### 开发与生产 Dockerfile

```dockerfile
# 阶段：依赖
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

# 阶段：开发 (hot reload, debug 工具)
FROM node:22-alpine AS dev
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
EXPOSE 3000
CMD ["npm", "run", "dev"]

# 阶段：构建
FROM node:22-alpine AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build && npm prune --production

# 阶段：生产 (最小化镜像)
FROM node:22-alpine AS production
WORKDIR /app
RUN addgroup -g 1001 -S appgroup && adduser -S appuser -u 1001
USER appuser
COPY --from=build --chown=appuser:appgroup /app/dist ./dist
COPY --from=build --chown=appuser:appgroup /app/node_modules ./node_modules
COPY --from=build --chown=appuser:appgroup /app/package.json ./
ENV NODE_ENV=production
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "dist/server.js"]
```

### 覆盖文件

```yaml
# docker-compose.override.yml (自动加载，仅开发设置)
services:
  app:
    environment:
      - DEBUG=app:*
      - LOG_LEVEL=debug
    ports:
      - "9229:9229"                   # Node.js debugger

# docker-compose.prod.yml (生产环境显式指定)
services:
  app:
    build:
      target: production
    restart: always
    deploy:
      resources:
        limits:
          cpus: "1.0"
          memory: 512M
```

```bash
# 开发 (自动加载覆盖文件)
docker compose up

# 生产
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

## 网络 (Networking)

### 服务发现

同一 Compose 网络中的服务通过服务名解析：
```
# 从 "app" 容器：
postgres://postgres:postgres@db:5432/app_dev    # "db" 解析为 db 容器
redis://redis:6379/0                             # "redis" 解析为 redis 容器
```

### 自定义网络

```yaml
services:
  frontend:
    networks:
      - frontend-net

  api:
    networks:
      - frontend-net
      - backend-net

  db:
    networks:
      - backend-net              # 仅 api 可访问，frontend 不可访问

networks:
  frontend-net:
  backend-net:
```

### 仅暴露必要端口

```yaml
services:
  db:
    ports:
      - "127.0.0.1:5432:5432"   # 仅主机可访问，网络不可访问
    # 生产中完全移除端口 -- 仅通过 Docker 网络内部访问
```

## 卷策略

```yaml
volumes:
  # 命名卷：容器重启后持久化，由 Docker 管理
  pgdata:

  # Bind mount：将主机目录映射到容器（用于开发）
  # - ./src:/app/src

  # 匿名卷：在 bind mount 覆盖中保留容器生成的内容
  # - /app/node_modules
```

### 常见模式

```yaml
services:
  app:
    volumes:
      - .:/app                   # 源代码（用于热重载的 bind mount）
      - /app/node_modules        # 保护容器的 node_modules 不被主机覆盖
      - /app/.next               # 保留构建缓存

  db:
    volumes:
      - pgdata:/var/lib/postgresql/data          # 持久化数据
      - ./scripts/init.sql:/docker-entrypoint-initdb.d/init.sql  # 初始化脚本
```

## 容器安全

### Dockerfile 加固

```dockerfile
# 1. 使用特定标签（绝不使用 :latest）
FROM node:22.12-alpine3.20

# 2. 以非 root 用户运行
RUN addgroup -g 1001 -S app && adduser -S app -u 1001
USER app

# 3. 降低能力（在 compose 中）
# 4. 尽可能使用只读根文件系统
# 5. 镜像 layer 中不包含密钥
```

### Compose 安全

```yaml
services:
  app:
    security_opt:
      - no-new-privileges:true
    read_only: true
    tmpfs:
      - /tmp
      - /app/.cache
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE          # 仅用于绑定 < 1024 端口
```

### 密钥管理

```yaml
# 好：使用环境变量（在运行时注入）
services:
  app:
    env_file:
      - .env                     # 绝不要将 .env 提交到 git
    environment:
      - API_KEY                  # 从主机环境继承

# 好：Docker secrets (Swarm mode)
secrets:
  db_password:
    file: ./secrets/db_password.txt

services:
  db:
    secrets:
      - db_password

# 差：在镜像中硬编码
# ENV API_KEY=sk-proj-xxxxx      # 绝不要这样做
```

## .dockerignore

```
node_modules
.git
.env
.env.*
dist
coverage
*.log
.next
.cache
docker-compose*.yml
Dockerfile*
README.md
tests/
```

## 调试

### 常用命令

```bash
# 查看日志
docker compose logs -f app           # 跟踪 app 日志
docker compose logs --tail=50 db     # db 的最后 50 行

# 在运行中的容器中执行命令
docker compose exec app sh           # 通过 shell 进入 app
docker compose exec db psql -U postgres  # 连接到 postgres

# 检查
docker compose ps                     # 运行中的服务
docker compose top                    # 每个容器中的进程
docker stats                          # 资源使用情况

# 重新构建
docker compose up --build             # 重新构建镜像
docker compose build --no-cache app   # 强制完全重建

# 清理
docker compose down                   # 停止并移除容器
docker compose down -v                # 同时移除卷（破坏性操作）
docker system prune                   # 移除未使用的镜像/容器
```

### 调试网络问题

```bash
# 检查容器内 DNS 解析
docker compose exec app nslookup db

# 检查连接
docker compose exec app wget -qO- http://api:3000/health

# 检查网络
docker network ls
docker network inspect <project>_default
```

## 反模式

```
# 差：在生产中使用 docker compose 而不加编排
# 生产环境多容器工作负载请使用 Kubernetes、ECS 或 Docker Swarm

# 差：在容器中存储数据而不使用卷
# 容器是临时的 -- 不使用卷重启时所有数据将丢失

# 差：以 root 用户运行
# 始终创建并使用非 root 用户

# 差：使用 :latest 标签
# 固定到特定版本以实现可重现的构建

# 差：单个开发容器包含所有服务
# 分离关注点：每个容器一个进程

# 差：将密钥放入 docker-compose.yml
# 使用 .env 文件（已 gitignore）或 Docker secrets
```

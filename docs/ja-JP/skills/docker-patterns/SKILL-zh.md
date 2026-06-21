---
name: docker-patterns
description: Docker 镜像构建、优化、多阶段构建、网络、卷管理。生产环境部署的最佳实践。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Docker 模式 (Docker Patterns)

面向生产环境的 Docker 镜像和容器。

## 使用时机

- 编写 Dockerfile
- 优化镜像大小
- 多阶段构建 (Multi-stage Build)
- 配置网络和持久化
- 部署策略

## Dockerfile 最佳实践

### 1. 最小化镜像大小

```dockerfile
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install

FROM node:18-alpine
WORKDIR /app
COPY --from=build /app/node_modules ./node_modules
COPY . .
CMD ["node", "server.js"]
```

### 2. 层优化

```dockerfile
# 为了利用缓存，将不常变动的部分放在上方
FROM node:18-alpine
WORKDIR /app

# 依赖（变动较少）
COPY package*.json ./
RUN npm install

# 应用程序（频繁变动）
COPY . .

CMD ["node", "server.js"]
```

### 3. 安全性

- 不要以 root 用户运行
- 避免使用机密信息
- 添加健康检查 (Healthcheck)

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node healthcheck.js
```

## docker-compose

```yaml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    volumes:
      - ./data:/app/data
    depends_on:
      - db
  db:
    image: postgres:15
    environment:
      - POSTGRES_PASSWORD=secret
```

## 检查清单

- [ ] 镜像大小优化
- [ ] 安全扫描
- [ ] 健康检查
- [ ] 日志管理
- [ ] 网络配置

详细信息请参阅文档。

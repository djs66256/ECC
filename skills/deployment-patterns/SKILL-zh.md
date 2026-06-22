---
name: deployment-patterns
description: 部署工作流、CI/CD 流水线模式、Docker 容器化、健康检查、回滚策略以及 Web 应用的生产就绪检查清单。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# 部署模式 (Deployment Patterns)

生产部署工作流和 CI/CD 最佳实践。

## 何时激活 (When to Activate)

- 设置 CI/CD 流水线（pipeline）
- 对应用进行 Docker 容器化（Dockerizing）
- 规划部署策略（蓝绿部署、金丝雀发布、滚动更新）
- 实现健康检查和就绪探测（readiness probes）
- 准备生产发布
- 配置环境特定设置

## 部署策略 (Deployment Strategies)

### 滚动更新（Rolling Deployment，默认）

逐个替换实例 — 旧版本和新版本在发布过程中同时运行。

```
Instance 1: v1 → v2  (update first)
Instance 2: v1        (still running v1)
Instance 3: v1        (still running v1)

Instance 1: v2
Instance 2: v1 → v2  (update second)
Instance 3: v1

Instance 1: v2
Instance 2: v2
Instance 3: v1 → v2  (update last)
```

**优点：** 零停机，逐步发布
**缺点：** 两个版本同时运行 — 需要向后兼容的变更
**适用场景：** 标准部署，向后兼容的变更

### 蓝绿部署（Blue-Green Deployment）

运行两个相同的环境，以原子方式切换流量。

```
Blue  (v1) ← traffic
Green (v2)   idle, running new version

# After verification:
Blue  (v1)   idle (becomes standby)
Green (v2) ← traffic
```

**优点：** 即时回滚（切回蓝色环境），干净切换
**缺点：** 部署期间需要 2 倍的基础设施
**适用场景：** 关键服务，对问题零容忍

### 金丝雀发布（Canary Deployment）

首先将一小部分流量路由到新版本。

```
v1: 95% of traffic
v2:  5% of traffic  (canary)

# If metrics look good:
v1: 50% of traffic
v2: 50% of traffic

# Final:
v2: 100% of traffic
```

**优点：** 在全量发布前通过真实流量发现潜在问题
**缺点：** 需要流量分流基础设施和监控
**适用场景：** 高流量服务、高风险变更、功能开关

## Docker

### 多阶段 Dockerfile（Node.js）

```dockerfile
# Stage 1: Install dependencies
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --production=false

# Stage 2: Build
FROM node:22-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build
RUN npm prune --production

# Stage 3: Production image
FROM node:22-alpine AS runner
WORKDIR /app

RUN addgroup -g 1001 -S appgroup && adduser -S appuser -u 1001
USER appuser

COPY --from=builder --chown=appuser:appgroup /app/node_modules ./node_modules
COPY --from=builder --chown=appuser:appgroup /app/dist ./dist
COPY --from=builder --chown=appuser:appgroup /app/package.json ./

ENV NODE_ENV=production
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget --no-verbose --tries=1 --spider http://localhost:3000/health || exit 1

CMD ["node", "dist/server.js"]
```

### 多阶段 Dockerfile（Go）

```dockerfile
FROM golang:1.22-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /server ./cmd/server

FROM alpine:3.19 AS runner
RUN apk --no-cache add ca-certificates
RUN adduser -D -u 1001 appuser
USER appuser

COPY --from=builder /server /server

EXPOSE 8080
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:8080/health || exit 1
CMD ["/server"]
```

### 多阶段 Dockerfile（Python/Django）

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /app
RUN pip install --no-cache-dir uv
COPY requirements.txt .
RUN uv pip install --system --no-cache -r requirements.txt

FROM python:3.12-slim AS runner
WORKDIR /app

RUN useradd -r -u 1001 appuser
USER appuser

COPY --from=builder /usr/local/lib/python3.12/site-packages /usr/local/lib/python3.12/site-packages
COPY --from=builder /usr/local/bin /usr/local/bin
COPY . .

ENV PYTHONUNBUFFERED=1
EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health/')" || exit 1
CMD ["gunicorn", "config.wsgi:application", "--bind", "0.0.0.0:8000", "--workers", "4"]
```

### Docker 最佳实践

```
# 良好实践
- 使用特定的版本标签（node:22-alpine，而非 node:latest）
- 多阶段构建以最小化镜像体积
- 以非 root 用户运行
- 首先复制依赖文件（利用层缓存）
- 使用 .dockerignore 排除 node_modules、.git、测试文件
- 添加 HEALTHCHECK 指令
- 在 docker-compose 或 k8s 中设置资源限制

# 不良实践
- 以 root 用户运行
- 使用 :latest 标签
- 在一个 COPY 层中复制整个仓库
- 在生产镜像中安装开发依赖
- 在镜像中存储机密（使用环境变量或密钥管理器）
```

## CI/CD 流水线 (CI/CD Pipeline)

### GitHub Actions（标准流水线）

```yaml
name: CI/CD

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run typecheck
      - run: npm test -- --coverage
      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: coverage
          path: coverage/

  build:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v5
        with:
          push: true
          tags: ghcr.io/${{ github.repository }}:${{ github.sha }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: build
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment: production
    steps:
      - name: Deploy to production
        run: |
          # Platform-specific deployment command
          # Railway: railway up
          # Vercel: vercel --prod
          # K8s: kubectl set image deployment/app app=ghcr.io/${{ github.repository }}:${{ github.sha }}
          echo "Deploying ${{ github.sha }}"
```

### 流水线阶段 (Pipeline Stages)

```
PR opened:
  lint → typecheck → unit tests → integration tests → preview deploy

Merged to main:
  lint → typecheck → unit tests → integration tests → build image → deploy staging → smoke tests → deploy production
```

## 健康检查 (Health Checks)

### 健康检查端点 (Health Check Endpoint)

```typescript
// Simple health check
app.get("/health", (req, res) => {
  res.status(200).json({ status: "ok" });
});

// Detailed health check (for internal monitoring)
app.get("/health/detailed", async (req, res) => {
  const checks = {
    database: await checkDatabase(),
    redis: await checkRedis(),
    externalApi: await checkExternalApi(),
  };

  const allHealthy = Object.values(checks).every(c => c.status === "ok");

  res.status(allHealthy ? 200 : 503).json({
    status: allHealthy ? "ok" : "degraded",
    timestamp: new Date().toISOString(),
    version: process.env.APP_VERSION || "unknown",
    uptime: process.uptime(),
    checks,
  });
});

async function checkDatabase(): Promise<HealthCheck> {
  try {
    await db.query("SELECT 1");
    return { status: "ok", latency_ms: 2 };
  } catch (err) {
    return { status: "error", message: "Database unreachable" };
  }
}
```

### Kubernetes 探针 (Kubernetes Probes)

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 3000
  initialDelaySeconds: 10
  periodSeconds: 30
  failureThreshold: 3

readinessProbe:
  httpGet:
    path: /health
    port: 3000
  initialDelaySeconds: 5
  periodSeconds: 10
  failureThreshold: 2

startupProbe:
  httpGet:
    path: /health
    port: 3000
  initialDelaySeconds: 0
  periodSeconds: 5
  failureThreshold: 30    # 30 * 5s = 150s max startup time
```

## 环境配置 (Environment Configuration)

### 十二要素应用模式 (Twelve-Factor App Pattern)

```bash
# All config via environment variables — never in code
DATABASE_URL=postgres://user:pass@host:5432/db
REDIS_URL=redis://host:6379/0
API_KEY=${API_KEY}           # injected by secrets manager
LOG_LEVEL=info
PORT=3000

# Environment-specific behavior
NODE_ENV=production          # or staging, development
APP_ENV=production           # explicit app environment
```

### 配置验证 (Configuration Validation)

```typescript
import { z } from "zod";

const envSchema = z.object({
  NODE_ENV: z.enum(["development", "staging", "production"]),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  REDIS_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  LOG_LEVEL: z.enum(["debug", "info", "warn", "error"]).default("info"),
});

// Validate at startup — fail fast if config is wrong
export const env = envSchema.parse(process.env);
```

## 回滚策略 (Rollback Strategy)

### 即时回滚 (Instant Rollback)

```bash
# Docker/Kubernetes: point to previous image
kubectl rollout undo deployment/app

# Vercel: promote previous deployment
vercel rollback

# Railway: redeploy previous commit
railway up --commit <previous-sha>

# Database: rollback migration (if reversible)
npx prisma migrate resolve --rolled-back <migration-name>
```

### 回滚检查清单 (Rollback Checklist)

- [ ] 上一个镜像/构建制品可用且已打标签
- [ ] 数据库迁移是向后兼容的（无破坏性变更）
- [ ] 功能开关（feature flags）可以在不部署的情况下禁用新功能
- [ ] 已配置监控告警以应对错误率飙升
- [ ] 在预发布环境（staging）中测试过回滚，再进行生产发布

## 生产就绪检查清单 (Production Readiness Checklist)

任何生产部署前必须检查：

### 应用层 (Application)
- [ ] 所有测试通过（单元测试、集成测试、端到端测试）
- [ ] 代码和配置文件中没有硬编码的机密
- [ ] 错误处理覆盖所有边界情况
- [ ] 日志结构化为 JSON 格式且不包含个人身份信息（PII）
- [ ] 健康检查端点返回有意义的状态

### 基础设施 (Infrastructure)
- [ ] Docker 镜像构建可重现（固定版本号）
- [ ] 环境变量已文档化并在启动时验证
- [ ] 已设置资源限制（CPU、内存）
- [ ] 已配置水平伸缩（最小/最大实例数）
- [ ] 所有端点已启用 SSL/TLS

### 监控 (Monitoring)
- [ ] 导出应用指标（请求速率、延迟、错误）
- [ ] 已配置错误率超过阈值的告警
- [ ] 已设置日志聚合（结构化日志、可搜索）
- [ ] 在健康检查端点上设置了在线监控

### 安全 (Security)
- [ ] 依赖项已扫描 CVE 漏洞
- [ ] CORS 仅配置允许的来源
- [ ] 公共端点已启用速率限制（rate limiting）
- [ ] 已验证身份验证和授权
- [ ] 已设置安全头部（CSP、HSTS、X-Frame-Options）

### 运维 (Operations)
- [ ] 回滚计划已记录并测试
- [ ] 数据库迁移已针对生产级数据量测试
- [ ] 针对常见故障场景准备了操作手册（runbook）
- [ ] 已定义值班轮换和升级路径

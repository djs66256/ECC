# 更新文档

将文档与代码库同步，根据真源 (Source of Truth) 文件生成。

## 第 1 步：确定真源 (Sources of Truth)

| Source (源文件) | Generates (生成内容) |
|--------|-----------|
| `package.json` scripts | 可用命令参考 |
| `.env.example` | 环境变量文档 |
| `openapi.yaml` / 路由文件 | API 端点参考 |
| 源代码导出 | 公共 API 文档 |
| `Dockerfile` / `docker-compose.yml` | 基础设施搭建文档 |

## 第 2 步：生成脚本 (Scripts) 参考

1. 读取 `package.json`（或 `Makefile`、`Cargo.toml`、`pyproject.toml`）
2. 提取所有脚本/命令及其描述
3. 生成参考表格：

```markdown
| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server with hot reload |
| `npm run build` | Production build with type checking |
| `npm test` | Run test suite with coverage |
```

## 第 3 步：生成环境文档

1. 读取 `.env.example`（或 `.env.template`、`.env.sample`）
2. 提取所有变量及其用途
3. 分类为 required (必需) 与 optional (可选)
4. 记录预期格式和有效值

```markdown
| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `DATABASE_URL` | Yes | PostgreSQL connection string | `postgres://user:pass@host:5432/db` |
| `LOG_LEVEL` | No | Logging verbosity (default: info) | `debug`, `info`, `warn`, `error` |
```

## 第 4 步：更新贡献指南

生成或更新 `docs/CONTRIBUTING.md`，包含：
- 开发环境搭建（前置条件、安装步骤）
- 可用脚本及其用途
- 测试流程（如何运行、如何编写新测试）
- 代码风格强制要求 (linter, formatter, pre-commit hooks)
- PR 提交清单 (checklist)

## 第 5 步：更新 Runbook (运维手册)

生成或更新 `docs/RUNBOOK.md`，包含：
- 部署流程（逐步指导）
- 健康检查端点与监控
- 常见问题及解决方法
- 回滚流程
- 告警与升级路径

## 第 6 步：检查过时文档

1. 找到超过 90 天未修改的文档文件
2. 对照源代码的近期变更
3. 标记可能已过时的文档，等待人工审查

## 第 7 步：显示摘要

```
Documentation Update
──────────────────────────────
Updated:  docs/CONTRIBUTING.md (scripts table)
Updated:  docs/ENV.md (3 new variables)
Flagged:  docs/DEPLOY.md (142 days stale)
Skipped:  docs/API.md (no changes detected)
──────────────────────────────
```

## 规则

- **唯一真源 (Single Source of Truth)**：始终从代码生成，绝不手动编辑已生成的章节
- **保留手写部分**：仅更新自动生成的章节；保持手动撰写的正文内容不变
- **标记生成内容**：在生成的章节周围使用 `<!-- AUTO-GENERATED -->` 标记
- **未经要求不创建文档**：仅当命令明确要求时才创建新的文档文件

---
description: 从事实来源文件（如脚本、schema、路由和导出）同步文档。
translated_from: update-docs.md
translated_at: 2026-06-21
---

# 更新文档 (Update Documentation)

将文档与代码库同步，从事实来源文件生成。

## 第 1 步：识别事实来源

| 来源 | 生成内容 |
|------|----------|
| `package.json` 脚本 | 可用命令参考 |
| `.env.example` | 环境变量文档 |
| `openapi.yaml` / 路由文件 | API 端点参考 |
| 源代码导出 | 公开 API 文档 |
| `Dockerfile` / `docker-compose.yml` | 基础设施配置文档 |

## 第 2 步：生成脚本参考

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

## 第 3 步：生成环境变量文档

1. 读取 `.env.example`（或 `.env.template`、`.env.sample`）
2. 提取所有变量及其用途
3. 分类为必需与可选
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
- 代码风格检查（linter、formatter、pre-commit hooks）
- PR 提交检查清单

## 第 5 步：更新 Runbook

生成或更新 `docs/RUNBOOK.md`，包含：
- 部署流程（分步骤）
- 健康检查端点与监控
- 常见问题及其修复
- 回滚流程
- 告警与升级路径

## 第 6 步：陈旧性检查

1. 查找 90 天以上未修改的文档文件
2. 与近期源代码变更交叉引用
3. 标记可能过时的文档供人工审阅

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

## 规则 (Rules)

- **单一事实来源 (Single source of truth)**：始终从代码生成，绝不手动编辑已生成的章节
- **保留手动撰写的部分 (Preserve manual sections)**：仅更新生成的章节，保留手写内容不变
- **标记生成内容 (Mark generated content)**：在生成的章节周围使用 `<!-- AUTO-GENERATED -->` 标记
- **不主动创建文档 (Don't create docs unprompted)**：仅在命令明确请求时才创建新的文档文件

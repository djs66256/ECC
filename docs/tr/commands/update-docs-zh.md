# 更新文档 (Update Documentation)

将文档与代码库 (codebase) 同步，从真实来源 (truth-of-source) 文件生成。

## 第 1 步：定义真实来源 (Truth Sources)

| 来源 (Source) | 生成内容 (Generates) |
|--------|-----------|
| `package.json` scripts | 当前命令参考 |
| `.env.example` | 环境变量文档 |
| `openapi.yaml` / 路由文件 | API 端点参考 |
| 源代码导出 (exports) | 公共 API 文档 |
| `Dockerfile` / `docker-compose.yml` | 基础设施部署文档 |

## 第 2 步：创建脚本参考 (Script Reference)

1. 读取 `package.json`（或 `Makefile`、`Cargo.toml`、`pyproject.toml`）
2. 提取所有脚本/命令及其说明
3. 创建一个参考表格：

```markdown
| Command | Description |
|---------|-------------|
| `npm run dev` | Hot reload ile development server'ı başlat |
| `npm run build` | Type checking ile production build |
| `npm test` | Coverage ile test suite'ini çalıştır |
```

## 第 3 步：创建环境文档 (Environment Documentation)

1. 读取 `.env.example`（或 `.env.template`、`.env.sample`）
2. 提取所有变量及其用途
3. 分类为必需变量与可选变量
4. 记录预期的格式和有效值

```markdown
| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `DATABASE_URL` | Yes | PostgreSQL bağlantı string'i | `postgres://user:pass@host:5432/db` |
| `LOG_LEVEL` | No | Log detay seviyesi (varsayılan: info) | `debug`, `info`, `warn`, `error` |
```

## 第 4 步：更新贡献指南 (Contributing Guide)

创建或更新 `docs/CONTRIBUTING.md`，包含以下内容：
- 开发环境搭建（前置条件、安装步骤）
- 现有脚本及其用途
- 测试流程（如何运行、如何编写新测试）
- 代码风格强制（linter、formatter、pre-commit hooks）
- PR 提交流程检查清单

## 第 5 步：更新运行手册 (Runbook)

创建或更新 `docs/RUNBOOK.md`，包含以下内容：
- 部署流程（逐步说明）
- 健康检查 (health check) 端点与监控
- 常见问题及解决方法
- 回滚 (rollback) 流程
- 告警与升级路径

## 第 6 步：新鲜度检查 (Freshness Check)

1. 查找超过 90 天未修改的文档文件
2. 与最近的源代码变更进行交叉引用
3. 标记可能过时的文档，供人工审查

## 第 7 步：显示摘要 (Show Summary)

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

- **单一真实来源 (Single truth of source)**：始终从代码生成，绝不手动编辑生成的章节
- **保护手动编写的部分**：只更新自动生成的章节；保留手动编写的叙述 (prose) 不被破坏
- **标记生成的内容**：在自动生成的章节周围使用 `<!-- AUTO-GENERATED -->` 标记
- **不随意创建文档**：仅在命令明确要求时才创建新的文档文件

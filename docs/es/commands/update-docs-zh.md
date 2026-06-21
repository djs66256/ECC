---
description: 从脚本、Schema、路由和导出等真实源文件同步文档
translated_from: update-docs.md
translated_at: 2026-06-21
---

# 更新文档

将文档与代码库同步，从真实源文件生成文档。

## 步骤 1：识别真实源

| 源文件 | 生成内容 |
|--------|--------|
| `package.json` 中的脚本 | 可用命令参考 |
| `.env.example` | 环境变量文档 |
| `openapi.yaml` / 路由文件 | API 端点参考 |
| 源代码导出 | 公共 API 文档 |
| `Dockerfile` / `docker-compose.yml` | 基础设施配置文档 |

## 步骤 2：生成脚本参考

1. 读取 `package.json`（或 `Makefile`、`Cargo.toml`、`pyproject.toml`）
2. 提取所有脚本/命令及其描述
3. 生成参考表格：

```markdown
| 命令 | 描述 |
|---------|-------------|
| `npm run dev` | 启动开发服务器，支持热重载 |
| `npm run build` | 生产构建，含类型检查 |
| `npm test` | 运行测试套件，含覆盖率 |
```

## 步骤 3：生成环境文档

1. 读取 `.env.example`（或 `.env.template`、`.env.sample`）
2. 提取所有变量及其用途
3. 分类为必需变量与可选变量
4. 记录预期格式和有效值

```markdown
| 变量 | 必需 | 描述 | 示例 |
|----------|-----------|-------------|---------|
| `DATABASE_URL` | 是 | PostgreSQL 连接字符串 | `postgres://user:pass@host:5432/db` |
| `LOG_LEVEL` | 否 | 日志详细程度（默认：info） | `debug`、`info`、`warn`、`error` |
```

## 步骤 4：更新贡献指南

生成或更新 `docs/CONTRIBUTING.md`，包含：
- 开发环境设置（前置条件、安装步骤）
- 可用脚本及其用途
- 测试流程（如何运行、如何编写新测试）
- 代码风格规范（linter、formatter、pre-commit hooks）
- PR 提交清单

## 步骤 5：更新 Runbook

生成或更新 `docs/RUNBOOK.md`，包含：
- 部署流程（逐步说明）
- 健康检查端点与监控
- 常见问题及其解决方案
- 回滚流程
- 告警路径与升级流程

## 步骤 6：检查过时文档

1. 查找 90 天内未修改的文档文件
2. 与源代码最近的变更进行交叉引用
3. 标记可能已过时的文档，供人工审核

## 步骤 7：显示摘要

```
更新文档
──────────────────────────────
已更新：  docs/CONTRIBUTING.md（脚本表格）
已更新：  docs/ENV.md（3 个新变量）
已标记：  docs/DEPLOY.md（142 天未更新）
已跳过：  docs/API.md（未检测到变更）
──────────────────────────────
```

## 规则

- **唯一真实源**：始终从代码生成，切勿手动编辑生成的章节
- **保留手动章节**：仅更新生成的章节；保留手写的散文内容不变
- **标记生成内容**：在生成章节周围使用 `<!-- AUTO-GENERATED -->` 标记
- **未经指示不创建文档**：仅在命令明确要求时才创建新的文档文件

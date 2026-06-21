---
name: update-docs
description: 基于代码库同步文档并更新自动生成的部分。
translated_from: update-docs.md
translated_at: 2026-06-21
---

# 文档更新

将文档与代码库同步，并从原始源文件生成。

## 第一步：识别原始源

| 源文件 | 生成目标 |
|------|----------|
| `package.json` scripts | 可用命令参考 |
| `.env.example` | 环境变量文档 |
| `openapi.yaml` / 路由文件 | API 端点参考 |
| 源代码 exports | 公开 API 文档 |
| `Dockerfile` / `docker-compose.yml` | 基础设施配置文档 |

## 第二步：生成脚本参考

1. 读取 `package.json`（或 `Makefile`、`Cargo.toml`、`pyproject.toml`）
2. 提取所有脚本/命令及其说明
3. 生成参考表格：

```markdown
| 命令 | 说明 |
|--------|------|
| `npm run dev` | 使用热重载启动开发服务器 |
| `npm run build` | 包含类型检查的生产构建 |
| `npm test` | 运行包含覆盖率测试的测试套件 |
```

## 第三步：生成环境变量文档

1. 读取 `.env.example`（或 `.env.template`、`.env.sample`）
2. 提取所有变量及其用途
3. 分类为必填与可选
4. 记录预期格式和有效值

```markdown
| 变量 | 必填 | 说明 | 示例 |
|------|------|------|------|
| `DATABASE_URL` | 是 | PostgreSQL 连接字符串 | `postgres://user:pass@host:5432/db` |
| `LOG_LEVEL` | 否 | 日志详细程度（默认值: info） | `debug`、`info`、`warn`、`error` |
```

## 第四步：更新贡献指南

创建或更新 `docs/CONTRIBUTING.md`：
- 开发环境设置（前置条件、安装步骤）
- 可用脚本及其用途
- 测试流程（运行方法、编写新测试的方法）
- 代码风格规范（linter、formatter、pre-commit hook）
- PR 提交检查清单

## 第五步：更新运维手册

创建或更新 `docs/RUNBOOK.md`：
- 部署流程（分步骤）
- 健康检查端点及监控
- 常见问题及解决方法
- 回滚流程
- 告警及升级路径

## 第六步：检查过时项

1. 查找超过 90 天未修改的文档文件
2. 与最近的源代码变更进行交叉引用
3. 将可能过时的文档标记为待人工审查

## 第七步：显示摘要

```
文档更新
──────────────────────────────
已更新: docs/CONTRIBUTING.md（脚本表格）
已更新: docs/ENV.md（3 个新变量）
已标记: docs/DEPLOY.md（已过 142 天）
已跳过: docs/API.md（无变更）
──────────────────────────────
```

## 规则

- **单一源文件**：始终从代码生成，不要手动编辑已生成的部分
- **保留手动编写部分**：仅更新自动生成的部分；人工编写的内容保持不变
- **标记生成内容**：在生成的章节周围使用 `<!-- AUTO-GENERATED -->` 标记
- **未经请求不创建文档**：仅在命令明确要求时才创建新的文档文件

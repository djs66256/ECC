---
description: 运行确定性仓库 Harness 审计并返回优先级排序的记分卡。
translated_from: harness-audit.md
translated_at: 2026-06-21
---

# Harness Audit 命令

运行确定性仓库 Harness 审计并返回优先级排序的记分卡。

## 使用方法

`/harness-audit [scope] [--format text|json] [--root path]`

- `scope`（可选）：`repo`（默认）、`hooks`、`skills`、`commands`、`agents`
- `--format`：输出格式（`text` 默认，`json` 用于自动化）
- `--root`：审计指定路径而非当前工作目录

## 确定性引擎

始终执行：

```bash
node scripts/harness-audit.js <scope> --format <text|json> [--root <path>]
```

此脚本是评分和检查的权威来源。请勿添加额外维度或临时分值。

评分表版本：`2026-05-19`。

该脚本计算最多 12 个固定类别（每个标准化为 `0-10`）。前七个始终适用；GitHub Integration 始终适用；部署目标类别仅在检测到匹配标记时适用。

1. Tool Coverage（工具覆盖率）
2. Context Efficiency（上下文效率）
3. Quality Gates（质量门禁）
4. Memory Persistence（内存持久化）
5. Eval Coverage（评估覆盖率）
6. Security Guardrails（安全护栏）
7. Cost Efficiency（成本效率）
8. GitHub Integration（GitHub 集成）
9. Vercel Integration（Vercel 集成）*（当存在 `vercel.json` 或 `.vercel/` 时）*
10. Netlify Integration（Netlify 集成）*（当存在 `netlify.toml` 或 `.netlify/` 时）*
11. Cloudflare Integration（Cloudflare 集成）*（当存在 `wrangler.toml` 或 `wrangler.jsonc` 时）*
12. Fly Integration（Fly 集成）*（当存在 `fly.toml` 时）*

分数来源于显式的文件/规则检查，并且对于同一提交是可重现的。
该脚本默认审计当前工作目录，并自动检测目标是否为 ECC 仓库本身或使用 ECC 的消费者项目。

## 输出契约

返回：

1. `overall_score` 除以 `max_score`。`max_score` 取决于目标适用的类别；切勿假定固定总分。
2. `applicable_categories[]` 和 `category_count`，描述哪些类别参与了评分。
3. 各类别分数及具体发现。
4. 失败的检查及其精确文件路径。
5. 确定性输出中的前 3 项操作（`top_actions`）。
6. 建议接下来应用的 ECC 技能。

## 检查清单

- 直接使用脚本输出；不要手动重新评分。
- 如果请求 `--format json`，则原样返回脚本 JSON。
- 如果请求文本格式，则总结失败的检查和首要操作。
- 包含 `checks[]` 和 `top_actions[]` 中的精确文件路径。

## 示例结果

```text
Harness Audit (repo, repo): 71/80
- Tool Coverage: 10/10 (10/10 pts)
- Context Efficiency: 9/10 (9/10 pts)
- Quality Gates: 10/10 (10/10 pts)
- GitHub Integration: 2/10 (2/10 pts)

Top 3 Actions:
1) [GitHub Integration] Add at least one workflow under .github/workflows/. (.github/workflows/)
2) [Security Guardrails] Add prompt/tool preflight security guards in hooks/hooks.json. (hooks/hooks.json)
3) [Eval Coverage] Increase automated test coverage across scripts/hooks/lib. (tests/)
```

## 参数

$ARGUMENTS:
- `repo|hooks|skills|commands|agents`（可选 scope）
- `--format text|json`（可选输出格式）

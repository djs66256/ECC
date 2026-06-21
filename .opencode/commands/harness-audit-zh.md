---
description: 运行确定性的仓库工具集审核并返回优先级评分卡。
translated_from: harness-audit.md
translated_at: 2026-06-21
---

# 工具集审核命令 (Harness Audit Command)

运行确定性的仓库工具集审核并返回优先级评分卡。

## 用法 (Usage)

`/harness-audit [scope] [--format text|json] [--root path]`

- `scope`（可选）：`repo`（默认）、`hooks`、`skills`、`commands`、`agents`
- `--format`：输出样式（`text` 为默认，`json` 用于自动化）
- `--root`：审核指定路径而非当前工作目录

## 确定性引擎 (Deterministic Engine)

始终运行：

```bash
node scripts/harness-audit.js <scope> --format <text|json> [--root <path>]
```

此脚本是评分和检查的权威来源。不要添加额外维度或临时分值。

评分规则版本：`2026-05-19`。

该脚本最多计算 12 个固定类别（每个类别归一化为 `0-10` 分）。前七个类别始终适用；GitHub 集成始终适用；部署目标类别仅在检测到匹配标记时适用。

1. 工具覆盖率 (Tool Coverage)
2. 上下文效率 (Context Efficiency)
3. 质量门禁 (Quality Gates)
4. 记忆持久性 (Memory Persistence)
5. 评估覆盖率 (Eval Coverage)
6. 安全防护 (Security Guardrails)
7. 成本效率 (Cost Efficiency)
8. GitHub 集成 (GitHub Integration)
9. Vercel 集成 *(当存在 `vercel.json` 或 `.vercel/` 时)*
10. Netlify 集成 *(当存在 `netlify.toml` 或 `.netlify/` 时)*
11. Cloudflare 集成 *(当存在 `wrangler.toml` 或 `wrangler.jsonc` 时)*
12. Fly 集成 *(当存在 `fly.toml` 时)*

评分源自明确的文件/规则检查，对于同一个提交是可重复的。
该脚本默认审核当前工作目录，并自动检测目标是 ECC 仓库本身还是使用 ECC 的消费者项目。

## 输出约定 (Output Contract)

返回：

1. `overall_score`（总分），满分 `max_score`。`max_score` 取决于哪些类别适用于目标；切勿假定固定总分。
2. `applicable_categories[]` 和 `category_count`，描述哪些类别参与了评分。
3. 类别评分和具体发现。
4. 失败的检查项及精确文件路径。
5. 确定性输出中的前 3 项行动（`top_actions`）。
6. 建议下一步应用的 ECC 技能。

## 检查清单 (Checklist)

- 直接使用脚本输出；不要手动重新评分。
- 如果请求 `--format json`，直接返回脚本 JSON，不做改动。
- 如果请求文本格式，总结失败的检查项和主要行动。
- 包含来自 `checks[]` 和 `top_actions[]` 的精确文件路径。

## 示例结果 (Example Result)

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

## 参数 (Arguments)

$ARGUMENTS:
- `repo|hooks|skills|commands|agents`（可选的作用域）
- `--format text|json`（可选的输出格式）

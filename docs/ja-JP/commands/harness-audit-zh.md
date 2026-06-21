---
description: 执行确定性仓库工具链（harness）审计，并返回带优先级的评分卡。
translated_from: harness-audit.md
translated_at: 2026-06-21
---

# 工具链审计命令 (Harness Audit Command)

执行确定性仓库工具链（harness）审计，并返回带优先级的评分卡。

## 使用方法

`/harness-audit [scope] [--format text|json] [--root path]`

- `scope`（可选）: `repo`（默认）、`hooks`、`skills`、`commands`、`agents`
- `--format`: 输出样式（默认为`text`，自动化推荐使用`json`）
- `--root`: 审计指定路径而非当前工作目录

## 确定性引擎 (Deterministic Engine)

始终执行:

```bash
node scripts/harness-audit.js <scope> --format <text|json> [--root <path>]
```

该脚本是评分和检查的唯一可信来源。请勿自行添加额外维度或临时评分点。

评分表版本 (Rubric Version): `2026-03-30`。

脚本计算 7 个固定类别（各归一化至 `0-10` 分）:

1. 工具覆盖率 (Tool Coverage)
2. 上下文效率 (Context Efficiency)
3. 质量门禁 (Quality Gates)
4. 内存持久性 (Memory Persistence)
5. 评估覆盖率 (Eval Coverage)
6. 安全护栏 (Security Guardrails)
7. 成本效率 (Cost Efficiency)

分数源自明确的文件/规则检查，对同一提交可重现。
脚本默认审计当前工作目录，并自动检测目标是 ECC 仓库本身还是使用 ECC 的消费者项目。

## 输出契约 (Output Contract)

返回内容:

1. `overall_score` / `max_score`（`repo` 范围为 70，限定范围审计时更小）
2. 类别分数及具体发现
3. 附带精确文件路径的失败检查项
4. 从确定性输出中提取的前 3 项行动（`top_actions`）
5. 接下来应应用的推荐 ECC 技能

## 检查清单

- 直接使用脚本输出。请勿手动重新评分。
- 若请求 `--format json`，则按原样返回脚本 JSON。
- 若请求文本格式，则汇总失败检查项和首要行动。
- 包含来自 `checks[]` 和 `top_actions[]` 的精确文件路径。

## 结果示例

```text
Harness Audit (repo): 66/70
- Tool Coverage: 10/10 (10/10 pts)
- Context Efficiency: 9/10 (9/10 pts)
- Quality Gates: 10/10 (10/10 pts)

Top 3 Actions:
1) [Security Guardrails] 在 hooks/hooks.json 中添加提示/工具预检安全护栏。(hooks/hooks.json)
2) [Tool Coverage] 同步 commands/harness-audit.md 与 .opencode/commands/harness-audit.md。(.opencode/commands/harness-audit.md)
3) [Eval Coverage] 增加 scripts/hooks/lib 整体的自动化测试覆盖率。(tests/)
```

## 参数

$ARGUMENTS:
- `repo|hooks|skills|commands|agents`（可选的作用域）
- `--format text|json`（可选的输出格式）

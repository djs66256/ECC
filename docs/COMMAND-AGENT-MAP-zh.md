---
translated_from: COMMAND-AGENT-MAP.md
translated_at: 2026-06-21
---

# 命令与 Agent / Skill 映射表

本文档列出了每个斜杠命令及其调用的主要 Agent 或 Skill，以及值得注意的可直接调用的 Agent。使用本文档可以了解哪些命令使用了哪些 Agent，并保持重构的一致性。

| 命令 | 主要 Agent | 说明 |
|------|------------|------|
| `/plan` | planner | 编码前的实现规划 |
| `/tdd` | tdd-guide | 测试驱动开发 |
| `/code-review` | code-reviewer | 质量与安全审查 |
| `/build-fix` | build-error-resolver | 修复构建/类型错误 |
| `/e2e` | e2e-runner | Playwright E2E 测试 |
| `/refactor-clean` | refactor-cleaner | 死代码清理 |
| `/update-docs` | doc-updater | 文档同步 |
| `/update-codemaps` | doc-updater | 代码映射/架构文档更新 |
| `/go-review` | go-reviewer | Go 代码审查 |
| `/go-test` | tdd-guide | Go TDD 工作流 |
| `/go-build` | go-build-resolver | 修复 Go 构建错误 |
| `/python-review` | python-reviewer | Python 代码审查 |
| `/harness-audit` | — | Harness 评分卡（无单一 Agent） |
| `/loop-start` | loop-operator | 启动自主循环 |
| `/loop-status` | loop-operator | 查看循环状态 |
| `/quality-gate` | — | 质量流水线（类似 Hook） |
| `/model-route` | — | 模型推荐（无 Agent） |
| `/orchestrate` | planner, tdd-guide, code-reviewer, security-reviewer, architect | 多 Agent 交接 |
| `/multi-plan` | architect（Codex/Gemini 提示） | 多模型规划 |
| `/multi-execute` | architect / frontend 提示 | 多模型执行 |
| `/multi-backend` | architect | 后端多服务 |
| `/multi-frontend` | architect | 前端多服务 |
| `/multi-workflow` | architect | 通用多服务 |
| `/learn` | — | continuous-learning skill、instincts |
| `/learn-eval` | — | continuous-learning-v2，评估后保存 |
| `/instinct-status` | — | continuous-learning-v2 |
| `/instinct-import` | — | continuous-learning-v2 |
| `/instinct-export` | — | continuous-learning-v2 |
| `/evolve` | — | continuous-learning-v2，聚类 instincts |
| `/promote` | — | continuous-learning-v2 |
| `/projects` | — | continuous-learning-v2 |
| `/skill-create` | — | skill-create-output 脚本、git 历史 |
| `/checkpoint` | — | verification-loop skill |
| `/verify` | — | verification-loop skill |
| `/eval` | — | eval-harness skill |
| `/test-coverage` | — | 覆盖率分析 |
| `/sessions` | — | 会话历史 |
| `/setup-pm` | — | 包管理设置脚本 |
| `/claw` | — | NanoClaw CLI（scripts/claw.js） |
| `/pm2` | — | PM2 服务生命周期 |
| `/security-scan` | security-reviewer（skill） | 通过 security-scan skill 运行的 AgentShield |

## 可直接调用的 Agent

| 直接 Agent | 用途 | 适用范围 | 说明 |
|------------|------|----------|------|
| `typescript-reviewer` | TypeScript/JavaScript 代码审查 | TypeScript/JavaScript 项目 | 当审查需要 TS/JS 专有发现且尚无专用斜杠命令时，直接调用此 Agent。 |

## 命令引用的 Skill

- **continuous-learning**、**continuous-learning-v2**：`/learn`、`/learn-eval`、`/instinct-*`、`/evolve`、`/promote`、`/projects`
- **verification-loop**：`/checkpoint`、`/verify`
- **eval-harness**：`/eval`
- **security-scan**：`/security-scan`（运行 AgentShield）
- **strategic-compact**：建议在压缩点（hooks）使用

## 如何使用此映射表

- **可发现性**：了解哪个命令触发哪个 Agent（例如"使用 `/code-review` 调用 code-reviewer"）。
- **重构**：在重命名或移除某个 Agent 时，在此文档及各命令文件中搜索相关引用。
- **CI/文档**：目录统计脚本（`node scripts/ci/catalog.js`）会输出 Agent/命令/Skill 的计数；此映射表则以命令与 Agent 之间的关联关系作为补充。

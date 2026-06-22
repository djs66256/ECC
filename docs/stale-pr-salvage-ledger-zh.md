# 过时拉取请求抢救台账 (Stale PR Salvage Ledger)

本台账记录从过时、冲突或已关闭的拉取请求 (Pull Request, PR) 中抢救回来的有用成果。规则很简单：队列清理会关闭过时 PR，但不丢弃有用的成果。维护者 (Maintainer) 应审查已关闭的差异内容，将兼容的部分移植到新分支，并注明来源 PR。

## 分类状态 (Classification States)

| 状态 | 含义 |
| --- | --- |
| 已抢救 (Salvaged) | 有用成果已通过维护者 PR 移植到当前的 `main` 分支。 |
| 已存在 (Already present) | 当前的 `main` 分支在抢救之前已包含该有用成果。 |
| 已取代 (Superseded) | 当前的 `main` 分支以不同方式解决了相同问题。 |
| 已跳过 (Skipped) | 该 PR 是意外提交、范围过广、不安全或信号过弱，不适合移植。 |
| 需翻译/人工审核 (Translator/manual review) | 内容可能有用，但在导入前需要人工语言或领域审核。 |

## 已抢救到当前 Main 分支 (Salvaged Into Current Main)

| 来源 PR | 原始贡献 | 抢救结果 |
| --- | --- | --- |
| #1232 | `skill-scout` 搜索前创建工作流 | 在 5 月 12 日的 cost/skill-scout 维护者检查中抢救，采用当前仓库措辞、外部来源审查，并移除过时的目录计数编辑。 |
| #1304 | 成本追踪技能 (Cost tracking skill) 和 `/cost-report` 命令 | 在 5 月 12 日的 cost/skill-scout 维护者检查中抢救，采用当前的命令/技能规范，并移除过时的硬编码模型定价。 |
| #1309 | 交易/社区项目资料 | 在 #1761 中作为中立的社区项目 README 列表被抢救。 |
| #1310 | Django 审查器、构建解析器和 Celery 异步任务指南 | 在 5 月 12 日的 Django/Celery 维护者检查中抢救，采用当前目录计数并进行少量示例清理。 |
| #1322 | 越南语 README 翻译 | 在 #1764 中作为 `docs/vi-VN/README.md` 及选择器更新被抢救。 |
| #1325 | Quarkus 框架指南、Java 智能体 (Agent) 和本地化资料 | 跨 #1771 和 #1803 抢救；过时的宽泛 docs/count 编辑未被复制。 |
| #1326 | Angular 开发者技能和规则 | 在 #1763 中抢救，采用当前的技能、规则、安装接线和目录更新。 |
| #1328 | 持续学习 (Continuous-learning) Windows UTF-8 标准输出修复 | 在 #1761 中抢救。 |
| #1329 | 插件安装检测加固 | 在 #1761 中通过当前的 harness 审计检测支持被抢救。 |
| #1334 | Windows 桌面端到端 (E2E) 技能 | 在 #1762 中抢救，包含安装、包和目录接线。 |
| #1352 | Qwen 安装目标 | 在 #1738 中通过当前的 Qwen 安装目标被抢救。 |
| #1413 | 网络和家庭实验室 (Homelab) 技能/智能体 | 通过 #1729、#1731、#1745 和 #1778 抢救。 |
| #1414 | F# 规则、审查智能体和测试技能 | 在 #1770 中抢救，包含当前的安装清单、检测测试和目录接线。 |
| #1429 | JoyCode 安装目标 | 在 #1737 中通过当前的 JoyCode 安装目标被抢救。 |
| #1467 | 科学技能和 OpenCode 发现工作 | 有用的 USPTO 和 gget 部分在 #1740 中抢救；过时的生成声明未被复制。 |
| #1478 | HarmonyOS/ArkTS 规则、解析智能体和 CLAUDE 示例 | 在 #1769 中抢救，包含当前的安装接线；过时的 `ecc2` 会话/TUI 编辑未被保留。 |
| #1493 | SessionStart 上下文范围设置 | 在 #1774 中抢救，采用当前的钩子语义和测试。 |
| #1498 | PRD 规划流程 | 在 #1777 中抢救。 |
| #1504 | 状态行/上下文监视器钩子 | 在 #1776 中抢救，采用当前的钩子清单结构和测试。 |
| #1528/#1529/#1547 | Astraflow 和 UModelVerse 提供商支持 | 在 #1775 中抢救，采用当前的提供商接线和防御性工具调用解析。 |
| #1558 | `agentic-os` 技能 | 在 #1772 中抢救。 |
| #1559 | `error-handling` 技能 | 在 #1772 中抢救。 |
| #1566 | 智能体架构审计技能 | 在 #1772 中抢救。 |
| #1578 | OpenCode 文件探测加固 | 在 #1773 中抢救。 |
| #1603 | `plan-orchestrate` 技能 | 在 #1766 中抢救，包含当前的清单/目录接线。 |
| #1658 | 代码审查器 (Code-reviewer) 误报抑制 | 在 5 月 12 日的 code-reviewer 维护者检查中抢救，采用当前的审查智能体措辞、HIGH/CRITICAL 发现项的验证门控、常见误报排除列表和回归测试。 |
| #1659 | 前端设计方向和界面优化技能 | 在 5 月 12 日的 frontend-design 维护者检查中抢救，采用规范的 `skills/` 布局和当前 ECC 前端指南，同时保留仓库防护规则，即官方 `frontend-design` 技能应从 `anthropics/skills` 安装。 |
| #1674 | 生产审计技能 | 在供应链/隐私审查和重写后于 #1732 中抢救。 |
| #1687 | zh-CN 本地化同步 | 大量安全子集在 #1746-#1752 中抢救；剩余部分需要翻译/人工审核。 |
| #1694 | 投资组合策展 | 有用的聚焦策展更新在 #1723 和 #1724 中抢救。 |
| #1695 | 俄语 README 翻译 | 在 #1722 中移植。 |
| #1697 | 已保存的 LLM 选择器配置 | 作为提供商配置/工具模式工作的一部分在 #1720 中抢救。 |
| #1699 | Windows post-edit-format 路径防护 | 在 #1719 中移植。 |
| #1700 | 提供商工具序列化 | 在 #1720 中移植。 |
| #1705/#1780 | 生产 UI 动效系统 | 在 #1772、#1781 和 #1782 中抢救，示例已在合并前修复。 |
| #1713 | Swift 语言支持 | 在 #1721 中移植。 |
| #1716 | CI 个人路径验证器加固 | 通过 CI 验证器加固在 #1717 中移植。 |
| #1727 | MySQL 模式技能 | 在 #1733 中抢救。 |
| #1757 | 机器学习工程工作流 | 在 #1758 中抢救，并在 #1759 中调优。 |

## 2026-05-12 缺口检查 (Gap Pass)

初始过时关闭台账涵盖了 P0 清理队列和最大的抢救分支。针对 2026 年 5 月 11 日关闭的 PR 进行的后续缺口检查发现了额外的有用项目，这些项目要么已存在于 `main` 上，要么仍值得移植。

| 来源 PR | 处理结果 |
| --- | --- |
| #1310 | 通过 Django/Celery 维护者分支移植，确认 `agents/django-reviewer.md`、`agents/django-build-resolver.md` 和 `skills/django-celery/SKILL.md` 仍然缺失。 |
| #1325 | 有用的 Quarkus 框架资料已通过 #1771 和 #1803 保留；当前的 `main` 包含 Quarkus 规则/技能以及 Java 审查器/构建解析器功能。 |
| #1360 | 已作为 `skills/security-bounty-hunter/` 存在。 |
| #1414 | 有用的 F# 支持已通过 #1770 保留；当前的 `main` 包含 F# 规则、审查智能体、测试技能、安装接线和检测测试。 |
| #1415 | 已作为 `skills/vite-patterns/` 存在。 |
| #1478 | 有用的 HarmonyOS/ArkTS 支持已通过 #1769 保留；当前的 `main` 包含 ArkTS 规则、解析智能体、CLAUDE 示例和安装接线。 |
| #1438 | 已作为 `skills/ui-to-vue/` 存在。 |
| #1504 | 已在持久抢救表中映射到 #1776。 |
| #1508 | 已作为 `skills/fastapi-patterns/` 和 `agents/fastapi-reviewer.md` 存在。 |
| #1563/#1564/#1565 | 需翻译/人工审核：zh-TW、tr 和 pt-BR README 同步可能包含有用的本地化更新，但过时的 README/版本/计数文本必须在导入前由语言所有者审查。 |
| #1567 | 已作为当前的 GateGuard 子智能体文件门控存在于 `scripts/hooks/gateguard-fact-force.js` 中，保留了 Bash 门控并在 `tests/hooks/gateguard-fact-force.test.js` 中有回归测试。 |
| #1570 | 已作为公共 `llm.prompt` 导入、基于关键字的 `PromptBuilder` 构造和模板注册表辅助函数存在；当前测试通过 `tests/conftest.py` 注册 `unit` 标记。 |
| #1584 | 已作为 iTerm2 原生桌面通知快速路径存在于 `scripts/hooks/desktop-notify.js` 中，并带有 multiplexer 回退到 `osascript`。 |
| #1589 | 已作为带引号的 `actions/checkout` 检测存在于 `scripts/ci/validate-workflow-security.js` 中，并带有双引号/单引号回归测试。 |
| #1594 | 已作为 HTTP MCP 可达性处理存在，将 HTTP 400、401 和 403 探测响应视为可达/已认证门控，并带有钩子测试。 |
| #1597 | 已作为 README、AGENTS、zh-CN 文档、`.claude-plugin/plugin.json` 和 `.claude-plugin/marketplace.json` 的目录计数验证存在。 |
| #1602 | 已作为 `continuous-learning` v1 废弃处理存在，将新用法路由到 `continuous-learning-v2`，同时保留存档的 v1 功能。 |
| #1603 | 有用的 `/plan-orchestrate` 工作已通过 #1766 保留，包含当前的包/目录元数据。 |
| #1604 | 已跳过：Windows 拖放本地安装程序直接复制文件并运行 `git pull`；当前托管安装程序/配置文件流程更安全，取代了它。 |
| #1609 | 需翻译/人工审核：波斯语 README 翻译可能有用，但需要语言审查并在导入前更新当前目录/版本。 |
| #1613 | 已作为 `tsc --incremental` 加上超时限制的 PostToolUse 示例存在于 `rules/web/hooks.md` 中。 |
| #1631 | 已存在于 `scripts/hooks/suggest-compact.js` 和 `tests/hooks/hooks.test.js` 中；当前代码在回退到 `CLAUDE_SESSION_ID` 之前先从 stdin JSON 读取 `session_id`。 |
| #1648 | 已存在于 `src/llm/providers/claude.py` 中；当前 Claude 提供商收集所有文本和工具使用内容块，并在 `tests/test_claude_provider.py` 中覆盖该行为。 |
| #1658 | 通过 code-reviewer 维护者分支移植，确认误报验证门控和常见误报跳过列表仍然缺失。 |
| #1693 | 已作为 `skills/redis-patterns/` 存在。 |

## 已存在或已取代 (Already Present Or Superseded)

| 来源 PR | 处理结果 |
| --- | --- |
| #1306 | 钩子 (Hook) 问题规避方案已作为 `docs/hook-bug-workarounds.md` 存在于 `main` 上。 |
| #1318 | Gemini 智能体适配工具已存在于当前的 `main` 上。 |
| #1323 | 钩子配置更新已存在于当前的 `main` 上。 |
| #1337 | 目录计数更新已被当前的目录计数同步取代。 |
| #1631 | `suggest-compact` stdin `session_id` 隔离已存在于当前的 `main` 上，并带有钩子测试。 |
| #1608 | 不安全的仪表盘文档/终端打开处理已通过安全的运行时辅助函数和项目限定的文档打开方式存在于当前的 `main` 上。 |
| #1678 | Windows MCP `.cmd`/`.bat` 回退行为已存在于当前的 `main` 上，并带有当前的健康检查测试。 |
| #1682/#1701 | 战略性的 compact 钩子路径修复已直接合并，或被当前的文档修复取代。 |
| JARVIS #4/#5/#6 | 过时的仅依赖项失败 PR；未来的依赖项状态应由 Dependabot 重新生成。 |

## 2026-05-18 全所有者队列清理 (Owner-Wide Queue Cleanup)

ECC 发布仓库已经干净，但一次全所有者的 `gh search` 扫描在较旧的公共/私人项目中发现了过时的队列。清理工作关闭了 24 个过时的依赖机器人 PR (Dependabot PR) 和 72 个过时的旧版支付/0EM 路线图问题 (Issue)，然后关闭了最后 9 个过时/生成/冲突/测试 PR 和 5 个旧版/外联/占位问题。`affaan-m` 所有者命名空间现在通过实时 `gh search` 显示为 0 个开放 PR 和 0 个开放 Issue。详细的清理前后对比和最终队列处理结果记录在 `docs/releases/2.0.0-rc.1/owner-queue-cleanup-2026-05-18.md` 中。

| 范围 | 处理结果 |
| --- | --- |
| `stoictradingAI`、`Behavioral_RL`、`dprc-autotrader-v2`、`x-algorithm-score`、`polycule-secure` 和 `pragmAItism_defAInce` 中的 Dependabot PR | 已跳过，属过时的生成依赖项更新；如果仍然需要，从当前基础重新生成。 |
| `payments0-api`、`payments0-sdk`、`agent-payments-gateway`、`0EM_Frontend`、`0em-payments-dashboard` 和 `yield-optimizer` 中的旧版 Issue | 已被 ECC Tools 原生支付、托管分析、账单回读和 Linear/项目路线图通道取代。 |
| 因 PR 关闭而触及的已归档仓库 | `stoictradingAI`、`dprc-autotrader-v2`、`polycule-secure` 和 `pragmAItism_defAInce` 在过时 PR 关闭后已恢复为归档状态。 |
| 最终 PR/Issue 扫描 | 关闭了剩余的生成 ECC 捆绑包、过时的 Cloudflare 重命名 PR、过时的 README-card PR、测试/噪音 PR、公共 outreach Issue 和空的占位 Issue。在关闭前将 `dexploy#25` 的发现保留在 Linear `ITO-62` 中。 |

## 已跳过 (Skipped)

| 来源 PR | 原因 |
| --- | --- |
| #1308 | 过时的 zh-CN 同步会回退或删除过多当前仓库树状态；具体的选择器链接修复已存在。 |
| #1320 | 包管理器移除与当前的 npm/pnpm/yarn/bun CI 策略冲突。 |
| #1341 | 非常大的低信号生成变更，没有安全的聚焦抢救单元。 |
| #1416/#1465 | 意外的 fork 同步 PR，无聚焦贡献。 |
| #1475 | 一行的 Gemini CLI 桥接想法过于过时且定义不足，无法安全移植。 |
| #1604 | 拖放 Windows 安装程序绕过当前托管安装程序，执行直接的广泛复制，并从本地安装脚本运行 `git pull`。 |

## 待审人工审核积压 (Remaining Manual-Review Backlog)

剩余的潜在有用积压是翻译/本地化工作，在没有语言所有者审查的情况下自动移植不安全。这部分积压关联到 Linear ITO-55，不是阻塞发布的抢救任务；发布工作只需确认积压已被记录并从盲目导入中排除即可：

- #1687 zh-CN 本地化剩余部分
- #1609 波斯语 README 翻译
- #1563 zh-TW README 同步
- #1564 土耳其语 README 同步
- #1565 pt-BR README 同步

处理规则：

1. 将这些 PR 保留在翻译/人工审核状态。
2. 按范围拆分未来的工作：智能体 (Agent)、命令、顶层文档、发布和计数范围，然后是技能 (Skill)。
3. 不要导入携带旧版本或目录计数事实的过时顶层文档。
4. 除非原始作者带着当前的重定基 (Rebase) 返回，否则不要重新打开旧 PR；维护者方的抢救应在带署名的新分支上进行。

## 未来清理规则 (Future Cleanup Rule)

对每批过时/冲突 PR 清理：

1. 根据队列策略关闭或评论 PR。
2. 将来源 PR 添加到此台账或一个带日期的新台账中。
3. 将其分类为已抢救、已存在、已取代、已跳过或需翻译/人工审核。
4. 如果有用，在一个新的维护者分支上移植一个小的兼容子集。
5. 在维护者 PR 正文中注明来源 PR 和作者。

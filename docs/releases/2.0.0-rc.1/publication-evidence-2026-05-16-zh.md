# ECC v2.0.0-rc.1 发布证据 - 2026-05-16

本文档仅为发布就绪证据。它不创建 GitHub Release（发布）、npm 发布、插件标签、市场提交或公告帖子。

## 源提交 (Source Commit)

| 字段 | 证据 |
| --- | --- |
| 上游主分支 (Upstream main) | `6bced468d76b269243a6f0bd28472853aa78e0e4` |
| Git 远程仓库 | `https://github.com/affaan-m/everything-claude-code.git` |
| 证据范围 (Evidence scope) | 当前 `main` 分支，包含 PR #1944、PR #1945、issue #1946 分类、PR #1947 供应链保护、AgentShield PR #87、AgentShield PR #88、AgentShield PR #89、AgentShield PR #90、AgentShield PR #91、AgentShield PR #92、ECC-Tools PR #76、ECC-Tools PR #77、ECC-Tools PR #78、日语本地化分类、ITO-57 同步以及操作员仪表盘 (Operator Dashboard) 刷新 |
| 本地状态说明 | `git status --short --branch` 显示 `## main...origin/main` 以及无关的未跟踪 `docs/drafts/` |

实际的发布操作员应在最终发布提交时，使用严格干净的检出 (clean checkout) 重复所有面向发布的检查，然后再进行发布。

## 队列与讨论状态 (Queue And Discussion State)

| 面板 | 命令 | 结果 |
| --- | --- | --- |
| 主干 PR (Trunk PRs) | `gh pr list --state open --json number,title,url --limit 20` | 6 个开放的 PR：Dependabot #1959-#1963 以及 PR #1953，该 PR 仍处于开放状态，因日语本地化对等性而要求变更 |
| 主干 Issue (Trunk issues) | `gh issue list --state open --json number,title,url --limit 20` | 3 个开放的 Issue：#1951 关联到被搁置的本地化 PR，以及 #1957 和 #1958 等待下一个队列批次 |
| 平台审计 (Platform audit) | `node scripts/platform-audit.js --json --allow-untracked docs/drafts/` | 就绪；开放 PR 6 个、开放 Issue 3 个、讨论维护者接触空白 0 个、讨论未解答空白 0 个、干净检出上阻塞性脏文件 0 个；当前分支生成将镜像编辑视为本地脏工作 |
| 操作员仪表盘 (Operator dashboard) | `npm run operator:dashboard -- --json --allow-untracked docs/drafts/` | `dashboardReady: true`，`platformReady: true`，头部 `6bced468d76b269243a6f0bd28472853aa78e0e4` |

## 合并与分类批次 (Merge And Triage Batch)

| 条目 | 结果 |
| --- | --- |
| PR #1944 | 合并了状态行 ANSI 调色板更新，提交为 `50ac061f9e72d7daa137f1bd08760cf74e9b577d`；合并前通过了 `node tests/hooks/ecc-statusline.test.js` 和 `node scripts/ci/validate-hooks.js` 测试 |
| PR #1945 | 合并了 `recsys-pipeline-architect` 社区技能 (Community Skill)，提交为 `9e973b29fb1a2a0aeb9e6980017b67c3ddb05201`；维护者补丁同步了目录计数并移除了被 Unicode 安全检查阻止的表情符号 |
| Issue #1946 | 已分类关闭，附有修正后的维护者评论；Linear `ITO-60` 现在追踪 GateGuard 主动事实驱动的预检用户体验 (UX) |
| PR #1947 | 合并了定时供应链监控/建议来源证据，提交为 `4093d1bb7a14db1b4d4ea5bd00f2073baf94bfb0`；主干现在已将 TanStack/Mini Shai-Hulud/node-ipc IOC（入侵指标）扫描以及建议来源报告面板接入定时监控证据 |
| AgentShield PR #87 | 合并了插件缓存运行时可信度分类，提交为 `26bb44650663816d07180e0d20c1895e431a326c`；已安装的 Claude 插件缓存发现现在输出 `runtimeConfidence: plugin-cache`，`plugins/cache` 仅映射到 `.claude` 下的 Claude 缓存，缓存的钩子实现不再被错误标记为活跃的 `hook-code` |
| AgentShield PR #88 | 合并了证据包检查/回读，提交为 `65ed6e2a87545dc99d962b58413f49096a4d70ec`；`agentshield evidence-pack inspect` 现在对报告、策略、基线、供应链、CI（持续集成）上下文、修复以及格式错误的工件输出验证后的 JSON/文本摘要 |
| AgentShield PR #89 | 合并了证据包舰队路由，提交为 `521ada9091bb6d818511ab8589ae675b920c106a`；`agentshield evidence-pack fleet <dirs...> [--json]` 现在将多个已验证的包聚合为就绪、安全阻塞、策略审查、基线回归、供应链审查和无效路由，并附有发现、策略、基线、供应链和修复总计 |
| AgentShield PR #90 | 合并了舰队审查项，提交为 `6d1c57c92000541d65a3b6bc366f0322d7d0dacc`；`agentshield evidence-pack fleet --json` 现在输出包含路由、严重性、仓库/目标上下文、来源证据路径、原因和所有者就绪建议的 `reviewItems`，文本 CLI 打印 `Review items` 块 |
| AgentShield PR #91 | 合并了基于校验和的策略导出，提交为 `73e1e3586dc4513a462e39c9799f75eea104e110`；`agentshield policy export` 为每个选定包写入一个 JSON 策略文件以及附带 SHA-256 摘要的 `manifest.json`，并支持包选择、重复所有者、名称前缀和 JSON 输出 |
| AgentShield PR #92 | 合并了基于校验和验证的策略升级，提交为 `e7e259dc6212b63a8e03a253ca6b8c1e3c2abff7`；`agentshield policy promote` 验证导出清单和所选策略摘要、拒绝被篡改的 JSON、要求对多包清单进行显式包选择、支持 dry-run JSON 审查，并在验证通过后才写入活跃策略 |
| ECC-Tools PR #76 | 合并了 AgentShield 舰队摘要消费，提交为 `5bde2328d15f584481fb6334e6960716dbf3e16f`；托管的 `security-evidence-review` 现在识别 `agentshield-evidence/fleet-summary.json`，将其分类为 `evidence-pack-fleet`，将无效/安全阻塞/策略/基线/供应链舰队结果路由到托管发现中，并在格式错误的舰队 JSON 上以失败安全方式关闭 (fail closed) |
| ECC-Tools PR #77 | 合并了托管发现来源证据输出，提交为 `31fd883b3f0cee135aee4839b01d34855b7867f6`；托管任务的 PR 评论和检查运行详情现在包含一个 `Evidence` 列，每个发现最多显示三个来源证据路径，包括 AgentShield 舰队派生的发现 |
| ECC-Tools PR #78 | 合并了 AgentShield 舰队路由工具集审查，提交为 `0d4eb949aa56f56da88e6654273a22ffb95983a1`；托管的 `harness-compatibility-audit` 现在收集舰队摘要、将路由目标路径映射到 Claude/Codex/OpenCode/MCP/插件工具集 (harness) 所有者，并输出附带来源证据路径的所有者审查发现 |
| ITO-57 | 更新了 PR #1947 建议来源证据、合并后来源刷新、IOC 扫描、npm audit/签名检查以及 OpenAI 应用更新说明 |
| ITO-49 | 更新了 AgentShield PR #87、#88、#89、#90、#91 和 #92 合并证据、本地测试证据、CI 状态、实时 `~/.claude` 扫描分类计数、本地 Mini Shai-Hulud 保护扫描结果以及策略升级验证 |
| ITO-50 | 更新了 ECC-Tools PR #76、PR #77 和 PR #78 合并证据、托管安全审查行为、托管发现证据路径行为、工具集舰队路由所有者审查行为、本地测试证据以及远程 Verify/Security Audit/Workers 构建检查 |
| ITO-44 | 更新了队列清理、仪表盘刷新以及剩余的宏差距 |

## 发布门控命令 (Release Gate Commands)

| 门控 | 命令 | 结果 |
| --- | --- | --- |
| 根套件 (Root suite) | `npm test` | 2469 通过，0 失败 |
| Rust `ecc2` 套件 | `cd ecc2 && cargo test` | 462 通过，0 失败；仅存在已有的死代码/未使用警告 |
| 发布面 (Release surface) | `node tests/docs/ecc2-release-surface.test.js` | 20 通过 |
| 工具集适配器 (Harness adapters) | `npm run harness:adapters -- --check` | 通过；11 个适配器 |
| 工具集审计 (Harness audit) | `npm run harness:audit -- --format json` | 70/70，无顶级操作 |
| 可观测性就绪 (Observability readiness) | `npm run observability:ready` | 21/21，就绪 |
| 供应链 IOC 扫描 | `npm run security:ioc-scan` | 通过；检查了 227 个文件 |
| 建议来源刷新 (Advisory source refresh) | `npm run security:advisory-sources -- --refresh --json` | 就绪；9 个活跃来源；Linear 负载仍指向 `ITO-57` 进行同步 |
| npm audit | `npm audit --audit-level=moderate` | 0 个漏洞 |
| npm 签名 | `npm audit signatures` | 241 个已验证的注册表签名；30 个已验证的证明 |
| 仪表盘渲染器 (Dashboard renderer) | `node tests/scripts/operator-readiness-dashboard.test.js` | 7 通过，0 失败 |

## 当前发布阻塞项 (Current Publication Blockers)

- GitHub 预发布 (prerelease) `v2.0.0-rc.1` 在本轮仍未创建。
- npm `ecc-universal@2.0.0-rc.1` 尚未发布到 `next` 分发标签 (dist-tag)。
- Claude 插件标签和市场分发仍处于审批门控阶段 (approval-gated)。
- Codex 仓库市场分发已验证可用于 rc.1，但官方插件目录 (Plugin Directory) 的发布仍受限于 OpenAI 即将推出的自助发布面板 (self-serve publishing surface)。
- ECC Tools 计费/原生支付文案仍处于阻塞状态，需等待由市场管理的测试账户回读返回一个可宣布的门控 (announcement-ready gate)。
- 发布说明、X、LinkedIn、GitHub Release 和长文文案仍需在发布/包/插件 URL 就绪后获取最终的实时 URL。
- 本地检出仍存在无关的未跟踪 `docs/drafts/`，因此在真正发布前仍需进行一次严格的干净检出发布 (clean-checkout release pass)。

## 结论 (Result)

公共 PR 队列、Issue 队列和讨论队列均已清理完毕，rc.1 预览包于 2026 年 5 月 16 日通过了主要的 Node、Rust、发布面、工具集、可观测性和供应链门控。这提高了发布就绪度，但并未取代 `publication-readiness.md` 中需要审批门控的发布、包、插件和公告步骤。

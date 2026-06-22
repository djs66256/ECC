# ECC 运维就绪仪表盘 (Operator Readiness Dashboard)

本仪表盘由 `npm run operator:dashboard` 生成。这是一个运维快照 (operator snapshot)，而非发布审批 (release approval)。

生成时间：2026-05-18T01:50:19.099Z
提交 (Commit)：000df72d6b9c5b11feb11deef609911943b48424
状态：尚有待完成工作 (work remaining)

## 当前状态 (Current Status)

| 领域 (Area) | 状态 (Status) | 证据 (Evidence) |
| --- | --- | --- |
| PR 队列 | 已处理 (Current) | 所有跟踪仓库的开放 PR 为 0 |
| Issue 队列 | 已处理 (Current) | 所有跟踪仓库的开放 Issue 为 0 |
| 讨论 (Discussions) | 已处理 (Current) | 0 条需要维护者跟进；0 条缺少已采纳答案 |
| 本地工作树 (Local worktree) | 已处理 (Current) | 0 个阻塞性脏文件；1 个已忽略的脏条目 |
| 仪表盘生成 | 已处理 (Current) | 平台审计就绪 (platform audit ready)：true；GitHub 跳过：false |
| 发布 (Publication) | 未完成 (Not complete) | release、npm、plugin、billing 及公告门控 (announcement gates) 均在下方跟踪中 |

## 提示到制品检查清单 (Prompt-To-Artifact Checklist)

| 客观要求 (Objective requirement) | 制品或门控 (Artifact or gate) | 状态 (Status) | 证据 (Evidence) | 差距 (Gap) |
| --- | --- | --- | --- | --- |
| 保持公开 PR 低于 20 个 | scripts/platform-audit.js 实时 GitHub 扫描 | 已处理 (current) | 5 个跟踪仓库中的开放 PR 为 0 | 发布前重复执行 |
| 保持公开 Issue 低于 20 个 | scripts/platform-audit.js 实时 GitHub 扫描 | 已处理 (current) | 5 个跟踪仓库中的开放 Issue 为 0 | 发布前重复执行 |
| 回应并管理仓库讨论 (discussions) | scripts/platform-audit.js 讨论汇总 | 已处理 (current) | 0 条需要维护者跟进；0 条可解答讨论缺少已采纳答案 | 发布前重复执行 |
| 将 ITO-44 完成仪表盘构建为可重复执行的命令 | npm run operator:dashboard | 已完成 (complete) | operator:dashboard 包脚本已存在 | 保持生成的仪表盘附属于发布证据 |
| ECC 2.0 预览包 (preview pack) 就绪 | docs/releases/2.0.0-rc.1/preview-pack-manifest.md | 已处理 (current) | 预览包清单及确定性冒烟门控 (deterministic smoke gate) 已在仓库中 | 发布前重复执行 clean-checkout 预览包冒烟测试 |
| 安全地包含 Hermes 专用技能 (specialized skills) | docs/HERMES-SETUP.md 及 skills/hermes-imports/SKILL.md | 已处理 (current) | Hermes 设置/导入制品已包含在预览包冒烟测试中 | 发布审查前重复执行预览包冒烟测试 |
| 准备名称变更、Claude 插件及 Codex 插件相关路径 | naming-and-publication-matrix 及 publication-readiness | 进行中 (in_progress) | 命名矩阵及插件就绪门控已存在 | 实际 tag/push、市场提交 (marketplace submission) 及最终渠道选择仍为审批门控 |
| 准备发布说明、文章、推文及推送通知 | docs/releases/2.0.0-rc.1 社交媒体及发布文案文件 | 进行中 (in_progress) | 发布说明、X 线程及 LinkedIn 草稿已存在 | URL 支持的刷新及发布审批仍待处理 |
| 推进 AgentShield 企业版迭代 | AgentShield PR 证据及企业路线图 (enterprise roadmap) | 进行中 (in_progress) | AgentShield 策略提升 `reviewItems` 已在 `87aec47` 提交中落地；包管理器强化漂移检测已在 `28d08c7` 中落地；工作流操作运行时引脚已在 `659f569` 中刷新；npm 年龄门控指导已在 `ee585cd` 中修正；包管理器强化 Action 输出已在 `1124535` 中落地；策略提升 Action 输出及运行时冒烟任务摘要证据已在 `1593925` 中落地；ECC-Tools 在 `8658951` 中消费这些输出，在 `16c537f` 中呈现运维可读的状态/包/计数/摘要遥测，在 `05d4e82` 中渲染托管的提升裁判审计追踪；以上均已反映在 GA 路线图中 | 在市场 (Marketplace)/支付门控后深化实时运维审批/回读 |
| 推进 ECC Tools 原生支付及 AI 原生无工具架应用 (harness-agnostic app) | ECC Tools PR 证据、计费门控 (billing gate)、托管分析通道 (hosted analysis lanes) | 进行中 (in_progress) | 计费公告门控、托管分析通道、AgentShield 集群汇总消费、托管发现证据路径、工具架路由策略链接、策略提升 Action 输出遥测、运维可见的提升输出详情、托管提升裁判审计追踪、计费公告预检及生产 KV 回读状态均已反映在 GA 路线图中 | 完成市场 (Marketplace) 购买/webhook 回读，然后运行实时公告门控 |
| 审计、清理或关联遗留工作 | docs/stale-pr-salvage-ledger.md 及遗留清单 (legacy inventory) | 已处理 (current) | 遗留抢救台账及清单为最新；所有本地化收尾工作已关联至 Linear ITO-55，待语言所有者手动审阅 | 发布前重复执行遗留扫描 |
| 保持 Linear 路线图详细且进度跟踪同步 | Linear 项目镜像及进度同步契约 (progress-sync contract) | 已处理 (current) | Linear 实时同步及项目进度快照为最新；进度同步契约定义了基于文件的工作项/状态路径 | 每次重要合并批次后重复执行 Linear/项目状态更新及本地工作项同步 |
| 为自身使用提供 ECC 2.0 可观测性 (observability) | 可观测性就绪门控 (observability readiness gate) | 已完成 (complete) | observability:ready 命令及就绪文档已存在 | 运行时/仪表盘实现可在发布门控之后继续 |
| 保持 Mini Shai-Hulud/TanStack 防护循环最新 | 供应链监控 (supply-chain watch) 及操作手册 (runbook) 及 AgentShield 包管理器强化 | 已处理 (current) | 定时供应链监控可生成 IOC/建议源刷新制品；ECC 扫描器覆盖 gh-token-monitor 令牌存储持久化；AgentShield 现已检测已知 AI 工具持久化 IOC、npm 生命周期/令牌漂移、不受支持的 npm 年龄键漂移及 pnpm/Yarn 冷却漂移；ITO-57 在 5 月 17 日有 Linear 证据更新 | 每次重要供应链批次后重复执行建议/源刷新及 Linear 同步 |

## 首要行动 (Top Actions)

- `naming-and-plugin-publication`：实际 tag/push、市场提交及最终渠道选择仍为审批门控
- `release-notes-and-notifications`：URL 支持的刷新及发布审批仍待处理
- `agentshield-enterprise-iteration`：在市场 (Marketplace)/支付门控后深化实时运维审批/回读
- `ecc-tools-next-level`：完成市场 (Marketplace) 购买/webhook 回读，然后运行实时公告门控

## 下一步工作安排 (Next Work Order)

1. 在记录发布证据之前，从最终发布提交 (final release commit) 重新生成此仪表盘。
2. 在下次重要合并批次或建议源刷新后，重复 ITO-57 Linear/项目状态同步。
3. 完成 ECC Tools 市场 (Marketplace) 购买/webhook 回读，然后在发布原生支付文案之前运行预检及实时公告门控。
4. 仅在生成的仪表盘及最终发布门控刷新后，再恢复 ITO-45、ITO-46 及 ITO-56 的工作。

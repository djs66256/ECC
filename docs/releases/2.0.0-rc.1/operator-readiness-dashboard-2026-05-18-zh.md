# ECC 运维就绪仪表盘 (ECC Operator Readiness Dashboard)

本仪表盘通过 `npm run operator:dashboard` 生成。这是一个运维快照，而非版本发布审批。

生成时间：2026-05-18T20:25:22.649Z
提交：4470e2e6702f17099d6feb137ba03ff00582c202
状态：仍有工作待完成

## 当前状态 (Current Status)

| 领域 | 状态 | 证据 |
| --- | --- | --- |
| PR 队列 | 正常 | 各跟踪仓库中开放 PR 为 0 |
| Issue 队列 | 正常 | 各跟踪仓库中开放 Issue 为 0 |
| 讨论 (Discussions) | 正常 | 0 条需要维护者处理；0 条缺少已接受的回答 |
| 本地工作树 (Worktree) | 正常 | 0 个阻塞性脏文件；0 个已忽略的脏条目 |
| 仪表盘生成 | 正常 | 平台审计就绪：true；GitHub 跳过：false |
| 发布 (Publication) | 未完成 | 版本发布、npm、插件、计费和公告门控均在下方跟踪 |

## 提示到产物检查清单 (Prompt-To-Artifact Checklist)

| 客观要求 | 产物或门控 (Artifact/Gate) | 状态 | 证据 | 差距 (Gap) |
| --- | --- | --- | --- | --- |
| 保持公开 PR 低于 20 个 | scripts/platform-audit.js 实时 GitHub 扫描及所有者级队列清理台账 | 正常 | 5 个跟踪仓库中开放 PR 为 0；清理后所有者级开放 PR 为 0 | 发布前重复执行 platform:audit 和所有者级 gh 搜索 |
| 保持公开 Issue 低于 20 个 | scripts/platform-audit.js 实时 GitHub 扫描及所有者级队列清理台账 | 正常 | 5 个跟踪仓库中开放 Issue 为 0；清理后所有者级开放 Issue 为 0 | 发布前重复执行 platform:audit 和所有者级 gh 搜索 |
| 响应并管理仓库讨论 | scripts/platform-audit.js 讨论摘要 | 正常 | 0 条需要维护者处理；0 条可回答的讨论缺少已接受的回答 | 发布前重复检查 |
| 将 ITO-44 完成仪表盘构建为可重复命令 | npm run operator:dashboard | 已完成 | operator:dashboard 包脚本已存在 | 将生成的仪表盘附在发布证据中 |
| ECC 2.0 预览包就绪 | docs/releases/2.0.0-rc.1/preview-pack-manifest.md | 正常 | 预览包清单及确定性烟雾测试门控已入库 | 发布前重复执行 clean-checkout 预览包烟雾测试 |
| 安全包含 Hermes 专用技能 | docs/HERMES-SETUP.md 和 skills/hermes-imports/SKILL.md | 正常 | Hermes 设置/导入产物已被预览包烟雾测试覆盖 | 发布审阅前重复执行预览包烟雾测试 |
| 准备名称变更、Claude 插件和 Codex 插件路径 | 命名与发布矩阵 (naming-and-publication-matrix) 及版本发布名称-插件-发布检查清单及发布就绪度 | 进行中 | 命名矩阵、版本发布检查清单和插件就绪门控已存在 | 实际标签/推送、市场提交和最终渠道选择仍需审批门控 |
| 准备发布说明、文章、推文和推送通知 | docs/releases/2.0.0-rc.1 社交媒体和发布文案文件 | 进行中 | 发布说明、X 平台帖子、LinkedIn 草稿和 URL 台账已就绪 | 最终上线版本发布/npm/插件/计费 URL 及发布审批仍待定 |
| 推进 AgentShield 企业迭代 | AgentShield PR 证据及企业路线图 | 进行中 | AgentShield 策略提升 `reviewItems` 已在 `87aec47` 落地；包管理器加固漂移检测已在 `28d08c7` 落地；工作流操作运行时固定已在 `659f569` 刷新；npm 时效门控指导已在 `ee585cd` 更正；包管理器加固 Action 输出已在 `1124535` 落地；策略提升 Action 输出及运行时烟雾测试任务摘要证据已在 `1593925` 落地；舰队审阅票据负载及当前 Mini Shai-Hulud IOC 痕迹已在 `840952a` 落地；ECC-Tools 在 `8658951` 中消费这些输出，在 `16c537f` 中呈现运维人员可读的状态/打包/计数/摘要遥测，并在 `05d4e82` 中渲染托管式提升裁判审计痕迹；以上全部已镜像到 GA 路线图 | 在 Marketplace/支付门控之后深化实时运维审批/回读 |
| 推进 ECC Tools 原生支付和 AI 原生无框架应用 | ECC Tools PR 证据、计费门控、托管分析通道 | 进行中 | 计费公告门控、托管分析通道、AgentShield 舰队摘要消费、托管发现证据路径、框架-路由策略链接、策略提升 Action 输出遥测、运维人员可见的提升输出详情、托管式提升裁判审计痕迹、计费公告预检、聚合生产计费 KV 回读、Wrangler OAuth 回读、目标账户计费回读、来源感知的 Marketplace 计费状态门控、经过清理的 Marketplace 计划/操作来源计数、托管式团队学习反馈控制以及 ECC-Tools Dependabot 警报修复均已镜像到 GA 路线图 | 创建或验证由 Marketplace 管理的 Pro 目标计费状态（含 Webhook 来源证明），配置目标账户和 INTERNAL_API_SECRET，然后重新运行目标回读和上线公告门控 |
| 审计、清理或关联遗留工作 | docs/stale-pr-salvage-ledger.md 及遗留资产清单 | 正常 | 遗留资产清理台账和清单均为最新；所有本地化尾部已关联到 Linear ITO-55 等待人工语言所有者审阅 | 发布前重复执行遗留扫描 |
| 保持 Linear 路线图详细且进度跟踪同步 | Linear 项目镜像及进度同步契约 | 正常 | Linear 实时同步和项目进度展示均为最新；进度同步契约定义了基于文件的工作项/状态路径 | 每次重要合并批次后重复执行 Linear/项目状态更新和本地工作项同步 |
| 为自身使用提供 ECC 2.0 可观测性 | 可观测性就绪门控 | 已完成 | observability:ready 命令和就绪文档已存在 | 运行时可观测性/仪表盘实现可在发布门控后继续 |
| 保持 Mini Shai-Hulud/TanStack 防护循环最新 | 供应链监控加上运行手册加上 AgentShield 包管理器加固 | 正常 | 定时供应链监控发出 IOC/建议源刷新产物；ECC 扫描器覆盖 gh-token-monitor 令牌存储持久化；AgentShield 现已检测已知 AI 工具持久化 IOC、npm 生命周期/令牌漂移、不支持的 npm 时效密钥漂移以及 pnpm/Yarn 冷却漂移；当前头部监控证据和 ITO-57 5 月 18 日 Linear 证据更新均为最新 | 每次重要供应链批次后重复执行建议/源刷新和 Linear 同步 |

## 首要行动 (Top Actions)

- `naming-and-plugin-publication`（命名与插件发布）：实际标签/推送、市场提交和最终渠道选择仍需审批门控
- `release-notes-and-notifications`（发布说明与通知）：最终上线版本发布/npm/插件/计费 URL 及发布审批仍待定
- `agentshield-enterprise-iteration`（AgentShield 企业迭代）：在 Marketplace/支付门控之后深化实时运维审批/回读
- `ecc-tools-next-level`（ECC Tools 下一阶段）：创建或验证由 Marketplace 管理的 Pro 目标计费状态（含 Webhook 来源证明），配置目标账户和 INTERNAL_API_SECRET，然后重新运行目标回读和上线公告门控

## 下一步工作指令 (Next Work Order)

1. 在记录发布证据之前，从最终发布提交重新生成此仪表盘。
2. 在下一次重要合并批次或建议源刷新后，重复执行 ITO-57 Linear/项目状态同步。
3. 创建或验证由 Marketplace 管理的 Pro 目标计费状态（含 Webhook 来源证明），配置目标账户和 INTERNAL_API_SECRET，然后重新运行目标回读和上线公告门控，之后再发布原生支付文案。
4. 仅在生成的仪表盘和最终发布门控刷新后，再恢复 ITO-45、ITO-46 和 ITO-56 的工作。

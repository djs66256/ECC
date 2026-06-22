# ECC 操作者就绪仪表板 (ECC Operator Readiness Dashboard)

本仪表板由 `npm run operator:dashboard` 生成。它是一份操作者快照 (operator snapshot)，而非发布批准 (release approval)。

生成时间：2026-05-17T05:08:31.916Z
提交哈希：6d130cfcd5d06b42c7eb30be8e109cfa87fde197
状态：待完成工作

## 当前状态 (Current Status)

| 领域 | 状态 | 证据 |
| --- | --- | --- |
| PR 队列 (PR queue) | 当前正常 | 6 个开放 PR（跨已追踪仓库） |
| Issue 队列 (Issue queue) | 当前正常 | 3 个开放 Issue（跨已追踪仓库） |
| 讨论 (Discussions) | 当前正常 | 0 个需要维护者介入；0 个缺少已采纳答案 |
| 本地工作树 (Local worktree) | 需要处理 | 7 个阻塞性脏文件；1 个被忽略的脏条目 |
| 仪表板生成 (Dashboard generation) | 当前正常 | 平台审计就绪：true；GitHub 跳过：false |
| 发布 (Publication) | 未完成 | 发布、npm、插件、计费和公告门控均在下方追踪 |

## Prompt 到产物清单 (Prompt-To-Artifact Checklist)

| 客观要求 | 产物或门控 | 状态 | 证据 | 差距 |
| --- | --- | --- | --- | --- |
| 保持公开 PR 在 20 以下 | scripts/platform-audit.js 实时 GitHub 扫描 | 当前正常 | 6 个开放 PR（跨 5 个已追踪仓库） | 发布前重复执行 |
| 保持公开 Issue 在 20 以下 | scripts/platform-audit.js 实时 GitHub 扫描 | 当前正常 | 3 个开放 Issue（跨 5 个已追踪仓库） | 发布前重复执行 |
| 响应并管理仓库讨论 | scripts/platform-audit.js 讨论摘要 | 当前正常 | 0 个需要维护者介入；0 个缺少已采纳答案的可解答讨论 | 发布前重复执行 |
| 将 ITO-44 完成仪表板构建为可重复的命令 | npm run operator:dashboard | 已完成 | operator:dashboard 包脚本已存在 | 将生成的仪表板附加到发布证据中 |
| ECC 2.0 预览包 (preview pack) 就绪 | docs/releases/2.0.0-rc.1/preview-pack-manifest.md | 进行中 | 预览包清单已纳入仓库 | 最终的干净签出发布批准和发布证据仍待处理 |
| 安全包含 Hermes 专用技能 | docs/HERMES-SETUP.md 和 skills/hermes-imports/SKILL.md | 进行中 | Hermes 设置和导入技能已存在 | 最终的预览包冒烟测试和发布审核待处理 |
| 准备名称变更、Claude 插件和 Codex 插件路径 | naming-and-publication-matrix 加 publication-readiness | 进行中 | 命名矩阵和插件就绪门控已存在 | 实际的 tag/push、市场提交和最终渠道选择仍需审批门控 |
| 准备发布说明、文章、推文和推送通知 | docs/releases/2.0.0-rc.1 社交媒体和发布文案文件 | 进行中 | 发布说明、X 帖子 (X thread) 和 LinkedIn 草稿已存在 | 基于 URL 的刷新和发布批准仍待处理 |
| 推进 AgentShield 企业版迭代 | AgentShield PR 证据加企业路线图 | 进行中 | AgentShield 企业版 PR 证据已镜像至 GA 路线图 | 策略推广发布后，围绕受保护发布的流程自动化和更丰富的运行时审核用户体验待处理 |
| 推进 ECC Tools 原生支付和 AI 原生、与运行环境无关的应用 | ECC Tools PR 证据、计费门控、托管分析通道 | 进行中 | 计费公告门控、托管分析通道、AgentShield 集群摘要消费、托管发现证据路径和运行环境路由策略链接已镜像至 GA 路线图 | 实时 Marketplace 测试账户回读、托管推广遥测和更丰富的操作者审核用户体验待处理 |
| 审计、清理或附加遗留工作 | docs/stale-pr-salvage-ledger.md 和遗留清单 | 进行中 | 遗留抢救账本和 ITO-55 追踪已存在 | 最终的翻译/手动审查收尾工作仍待完成 |
| 保持 Linear 路线图详细且进度跟踪同步 | Linear 项目镜像加进度同步契约 | 进行中 | 仓库镜像和进度同步契约已存在 | 定期的 Linear 状态同步和产品化的实时同步仍待处理 |
| 提供 ECC 2.0 自用可观测性 | 可观测性就绪门控 | 已完成 | observability:ready 命令和就绪文档已存在 | 运行时/仪表板实现可在发布门控之后继续推进 |
| 保持 Mini Shai-Hulud/TanStack 防护循环当前有效 | 供应链监控加运行手册 | 当前正常 | 定期的供应链监控现在会生成 IOC 和预警源刷新产物 | Linear 状态同步仍作为 ITO-57 的后续工作，在每个重大合并批次之后执行 |

## 首要行动 (Top Actions)

- `ecc-preview-pack`：最终的干净签出发布批准和发布证据仍待处理
- `hermes-specialized-skills`：最终的预览包冒烟测试和发布审核待处理
- `naming-and-plugin-publication`：实际的 tag/push、市场提交和最终渠道选择仍需审批门控
- `release-notes-and-notifications`：基于 URL 的刷新和发布批准仍待处理
- `agentshield-enterprise-iteration`：策略推广发布后，围绕受保护发布的流程自动化和更丰富的运行时审核用户体验待处理
- `ecc-tools-next-level`：实时 Marketplace 测试账户回读、托管推广遥测和更丰富的操作者审核用户体验待处理
- `legacy-salvage`：最终的翻译/手动审查收尾工作仍待完成
- `linear-roadmap-and-progress`：定期的 Linear 状态同步和产品化的实时同步仍待处理

## 下一个工作指令 (Next Work Order)

1. 在记录发布证据之前，从最终的发布提交重新生成此仪表板。
2. 继续推进 ITO-57，针对定期供应链监控预警源报告进行 Linear 状态同步。
3. 在发布原生支付公告文案之前，推进 ECC Tools 实时 Marketplace 测试账户回读。
4. 仅在生成的仪表板和最终发布门控刷新之后，才恢复 ITO-45、ITO-46 和 ITO-56 的工作。

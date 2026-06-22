# ECC 操作者就绪仪表板 (ECC Operator Readiness Dashboard)

本仪表板由 `npm run operator:dashboard` 生成。这是一个操作者快照，并非发布审批。

生成时间：2026-05-20T03:14:39.338Z
提交哈希 (Commit)：66733b511b70cf1cb501e8a3298b1cbd9968a9a0
状态：待完成工作

## 当前状态 (Current Status)

| 领域 (Area) | 状态 (Status) | 证据 (Evidence) |
| --- | --- | --- |
| PR 队列 | 最新 | 各跟踪仓库中开放 PR 数为 0 |
| Issue 队列 | 最新 | 各跟踪仓库中开放 Issue 数为 0 |
| 讨论 (Discussions) | 最新 | 0 项需要维护者介入；0 项缺少已接受的答案 |
| 本地工作树 (Local worktree) | 最新 | 0 个阻塞性脏文件；0 个被忽略的脏条目 |
| 仪表板生成 | 最新 | 平台审计就绪：true；GitHub 跳过：false |
| 发布 (Publication) | 未完成 | 版本发布、npm、插件、计费和公告关卡均在下方跟踪 |

## 增长基线 (Growth Baseline)

| 指标 (Metric) | 当前值 | 目标值 | 差距 |
| --- | ---: | ---: | ---: |
| 月度经常性收入 (MRR) | $1,728/月 | $10,000/月 | $8,272/月 |

增长通道：GitHub Sponsors 及开源合作伙伴赞助；ECC Tools Pro 订阅；咨询与实施合同；演讲、播客、会议演示及合作伙伴网络研讨会。

## 提示到制品检查清单 (Prompt-To-Artifact Checklist)

| 客观需求 (Objective requirement) | 制品或关卡 (Artifact or gate) | 状态 | 证据 (Evidence) | 差距 (Gap) |
| --- | --- | --- | --- | --- |
| 保持公开 PR 低于 20 个 | scripts/platform-audit.js 实时 GitHub 扫描加全组织队列清理账本 | 最新 | 5 个跟踪仓库中开放 PR 数为 0；清理后全组织开放 PR 数为 0 | 发布前重复执行 platform:audit 和全组织 gh 搜索 |
| 保持公开 Issue 低于 20 个 | scripts/platform-audit.js 实时 GitHub 扫描加全组织队列清理账本 | 最新 | 5 个跟踪仓库中开放 Issue 数为 0；清理后全组织开放 Issue 数为 0 | 发布前重复执行 platform:audit 和全组织 gh 搜索 |
| 响应并管理仓库讨论 | scripts/platform-audit.js 讨论摘要 | 最新 | 0 项需要维护者介入；0 项可回答的讨论缺少已接受的答案 | 发布前重复执行 |
| 将 ITO-44 完成仪表板构建为可重复命令 | npm run operator:dashboard | 已完成 | operator:dashboard 包脚本已存在 | 保持生成的仪表板附在发布证据中 |
| ECC 2.0 预览包就绪 | docs/releases/2.0.0-rc.1/preview-pack-manifest.md | 最新 | 预览包清单和确定性冒烟关卡已在仓库内 | 发布前重复执行干净检出预览包冒烟测试 |
| 安全地包含 Hermes 专用技能 | docs/HERMES-SETUP.md 和 skills/hermes-imports/SKILL.md | 最新 | Hermes 设置/导入工件已包含在预览包冒烟测试中 | 发布审查前重复执行预览包冒烟测试 |
| 准备名称变更、Claude 插件和 Codex 插件路径 | naming-and-publication-matrix 加上 release-name-plugin-publication 检查清单加上 publication-readiness | 进行中 | 命名矩阵、发布发布检查清单和插件就绪关卡已存在 | 实际标签/推送、市场提交和最终渠道选择仍待审批 |
| 准备发布说明、文章、推文和推送通知 | docs/releases/2.0.0-rc.1 社交媒体和发布文案文件 | 进行中 | 发布说明、X 平台帖子、LinkedIn 草稿和 URL 账本已存在 | 最终的正式发布/npm/插件/计费 URL 和发布审批仍待处理 |
| 准备最终所有者审批包 (owner approval packet) | docs/releases/2.0.0-rc.1/owner-approval-packet-2026-05-19.md | 最新 | 所有者审批包涵盖了发布、包、插件、视频、计费、社交媒体和对外发布决策 | 在任何发布或对外操作前，从最终发布提交中审阅所有者审批 |
| 创建第二阶段高速增长发布指挥中心 | docs/releases/2.0.0/ecc-2-hypergrowth-release-command-center.md 加上 5 月 19 日证据 | 最新 | 当前 MRR、目标 MRR、差距、发布声明、视频通道、分发计划和审批边界已在仓库内 | 在公开发布前，每次 MRR、渠道或审批状态变更后刷新 |
| 制作 ECC 2.0 发布视频套件 | docs/releases/2.0.0-rc.1/video-suite-production.md 和 npm run release:video-suite | 最新 | 视频套件关卡已就绪，包含 15/15 个源素材、13/13 个套件工件、12/12 个发布候选、主要自评以及 5 月 19 日证据中记录的无检测到黑帧片段 | 最终所有者审批、上传和公开视频 URL 仍待审批 |
| 准备赞助商、合作伙伴、咨询、播客、演讲和讨论文案 | docs/releases/2.0.0-rc.1/partner-sponsor-talks-pack.md | 进行中 | 赞助商对外、平台合作伙伴私信、咨询介绍、演讲/播客推介、GitHub Discussion 公告、行动号召钩子和禁止发送关卡已草拟 | 在发布关卡之后替换最终 URL，然后在对外或个人账户发帖前获得明确批准 |
| 推进 AgentShield 企业级迭代 (AgentShield enterprise iteration) | AgentShield PR 证据加企业路线图 | 进行中 | AgentShield 策略提升 `reviewItems` 已在 `87aec47` 中落地；包管理器强化漂移检测已在 `28d08c7` 中落地；工作流操作运行时固定已在 `659f569` 中刷新；npm 年龄关卡指导已在 `ee585cd` 中修正；包管理器强化 Action 输出已在 `1124535` 中落地；策略提升 Action 输出和运行时冒烟任务摘要证据已在 `1593925` 中落地；车队审查工单载荷和当前 Mini Shai-Hulud IOC 面包屑已在 `840952a` 中落地；ECC-Tools 在 `8658951` 中消费这些输出，在 `16c537f` 中展示操作者可读的状态/打包/计数/摘要遥测数据，并在 `05d4e82` 中呈现托管提升判断审计追踪；以上所有均已在 GA 路线图中镜像 | 在市场/支付关卡之后深化实时操作者审批/回读 |
| 推进 ECC Tools 原生支付和 AI 原生、工具无关的应用 | ECC Tools PR 证据、计费关卡、托管分析通道 | 进行中 | 计费公告关卡、选定目标公告关卡、计费关卡环境文件操作者路径、非破坏性操作者承载路径、托管分析通道、AgentShield 车队摘要消费、托管发现证据路径、工具路由策略链接、策略提升 Action 输出遥测、操作者可查看的提升输出详情、托管提升判断审计追踪、计费公告预检、聚合生产计费 KV 回读、Wrangler 选定目标回读、目标账户计费回读、可溯源感知的 Marketplace 计费状态关卡、经过清理的 Marketplace 计划/操作溯源计数、就绪的 Marketplace Pro 目标选择、托管团队学习反馈控制以及 ECC-Tools Dependabot 警报修复已在 GA 路线图中镜像 | 在启动前立即重复 KV 回读和选定目标公告关卡；将原生支付文案保持在最终发布、插件、URL 和所有者审批关卡之后 |
| 审计、清理或归档遗留工作 | docs/stale-pr-salvage-ledger.md 和遗留库存清单 | 最新 | 遗留清理账本和库存清单均为最新；所有本地化尾项已附加到 Linear ITO-55 等待手动语言所有者审查 | 发布前重复遗留扫描 |
| 保持 Linear 路线图详细且进度跟踪同步 | Linear 项目镜像加进度同步契约 | 最新 | Linear 实时同步与 5 月 20 日 Marketplace Pro 发布关卡对 ITO-61 的评论以及 ECC 平台路线图保持同步；进度同步契约定义了基于文件的工作项/状态路径 | 在每次重要合并批次后重复 Linear/项目状态更新和本地工作项同步 |
| 为自用提供 ECC 2.0 可观测性 (observability) | 可观测性就绪关卡 | 已完成 | observability:ready 命令和就绪文档已存在 | 运行时/仪表板实现可在发布关卡之后继续 |
| 保持 Mini Shai-Hulud/TanStack 保护循环最新 | 供应链监控加运行手册加 AgentShield 包管理器强化 | 最新 | 定时供应链监控生成 IOC/咨询源刷新工件；ECC 扫描器覆盖 gh-token-monitor 令牌存储持久化；AgentShield 现已检测已知 AI 工具持久化 IOC、npm 生命周期/令牌漂移、不支持的 npm 年龄密钥漂移以及 pnpm/Yarn 冷却漂移；当前头部监控证据和 ITO-57 5 月 18 日 Linear 证据更新均为最新 | 在每次重要供应链批次后重复咨询/源刷新和 Linear 同步 |

## 首要行动 (Top Actions)

- `naming-and-plugin-publication`：实际标签/推送、市场提交和最终渠道选择仍待审批
- `release-notes-and-notifications`：最终的正式发布/npm/插件/计费 URL 和发布审批仍待处理
- `partner-sponsor-talks-pack`：在发布关卡之后替换最终 URL，然后在对外或个人账户发帖前获得明确批准
- `agentshield-enterprise-iteration`：在市场/支付关卡之后深化实时操作者审批/回读
- `ecc-tools-next-level`：在启动前立即重复 KV 回读和选定目标公告关卡；将原生支付文案保持在最终发布、插件、URL 和所有者审批关卡之后

## 下一步工作指令 (Next Work Order)

1. 在记录发布证据之前，从最终发布提交重新生成此仪表板。
2. 从最终发布提交中审阅所有者审批包，并批准、暂缓或阻止每条发布和对外通道。
3. 审阅所有者批准的主要发布视频候选，选择最终版本，在审批后上传，并将公开视频 URL 附加到发布包中。
4. 在合作伙伴/赞助商/演讲包中替换最终的发布、npm、插件、计费和视频 URL，然后在对外发布前获得明确批准。
5. 在下一次重要合并批次或咨询源刷新后，重复 ITO-57 Linear/项目状态同步。
6. 在启动前立即重复 KV 回读和选定目标计费公告关卡；将原生支付文案保持在最终发布、插件、URL 和所有者审批关卡之后。

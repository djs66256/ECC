# ECC 运维就绪仪表板 (ECC Operator Readiness Dashboard)

本仪表板由 `npm run operator:dashboard` 生成。这是一个运维快照，非发布审批批准。

生成时间：2026-05-20T01:28:52.541Z
提交哈希：a2bbc45504ff55f09e9e06be0e253d72f3c54f90
状态：待完成工作

## 当前状态

| 领域 | 状态 | 证据 |
| --- | --- | --- |
| PR 队列 | 最新 | 各跟踪仓库中无未结 PR |
| Issue 队列 | 最新 | 各跟踪仓库中无未结 Issue |
| Discussions（讨论区） | 最新 | 0 个需要维护者介入；0 个缺少已接受的回答 |
| 本地工作树 | 最新 | 0 个阻塞性脏文件；0 个被忽略的脏条目 |
| 仪表板生成 | 最新 | 平台审计就绪：true；GitHub 跳过：false |
| 发布 | 未完成 | 发布、npm、插件、计费及公告门控均在下方跟踪 |

## 增长基线

| 指标 | 当前值 | 目标值 | 差距 |
| --- | ---: | ---: | ---: |
| 月经常性收入 (MRR) | $1,728/月 | $10,000/月 | $8,272/月 |

增长通道：GitHub Sponsors 与 OSS 合作伙伴赞助；ECC Tools Pro 订阅；咨询与实施合同；演讲、播客、会议演示及合作伙伴网络研讨会。

## 从提示到产物的检查清单 (Prompt-To-Artifact Checklist)

| 客观要求 | 产物或门控 | 状态 | 证据 | 差距 |
| --- | --- | --- | --- | --- |
| 将公开 PR 控制在 20 以下 | scripts/platform-audit.js 实时 GitHub 扫描加全局队列清理台账 | 最新 | 5 个跟踪仓库中 0 个未结 PR；清理后全局 0 个未结 PR | 发布前重复执行 platform:audit 和全局 gh 搜索 |
| 将公开 Issue 控制在 20 以下 | scripts/platform-audit.js 实时 GitHub 扫描加全局队列清理台账 | 最新 | 5 个跟踪仓库中 0 个未结 Issue；清理后全局 0 个未结 Issue | 发布前重复执行 |
| 响应并管理仓库 Discussions | scripts/platform-audit.js discussion 摘要 | 最新 | 0 个需要维护者介入；0 个可回答的讨论缺少已接受的回答 | 发布前重复执行 |
| 将 ITO-44 完成仪表板构建为可重复命令 | npm run operator:dashboard | 已完成 | operator:dashboard 包脚本已存在 | 将生成的仪表板附在发布证据中 |
| ECC 2.0 预览包就绪 | docs/releases/2.0.0-rc.1/preview-pack-manifest.md | 最新 | 预览包清单和确定性冒烟测试门控已在仓库中 | 发布前重复执行干净检出的预览包冒烟测试 |
| 安全引入 Hermes 专业技能 (Hermes specialized skills) | docs/HERMES-SETUP.md 和 skills/hermes-imports/SKILL.md | 最新 | Hermes 安装/导入产物已包含在预览包冒烟测试中 | 发布审查前重复执行预览包冒烟测试 |
| 准备名称变更、Claude 插件和 Codex 插件路径 | 命名与发布矩阵加发布名称插件发布检查表加发布就绪度 | 进行中 | 命名矩阵、发布检查表和插件就绪门控已存在 | 实际 tag/推送、市场提交和最终渠道选择仍待审批门控 |
| 准备发布说明、文章、推文及推送通知 | docs/releases/2.0.0-rc.1 社交媒体和发布文案文件 | 进行中 | 发布说明、X 线程、LinkedIn 草稿和 URL 台账已存在 | 最终正式发布/npm/插件/计费 URL 及发布审批仍待处理 |
| 准备最终所有者审批包 | docs/releases/2.0.0-rc.1/owner-approval-packet-2026-05-19.md | 最新 | 所有者审批包涵盖发布、包、插件、视频、计费、社交及对外发布决策 | 在任何发布或对外行动前，从最终发布提交中审查所有者审批意见 |
| 创建第二阶段超高速增长发布指挥中心 | docs/releases/2.0.0/ecc-2-hypergrowth-release-command-center.md 及 5 月 19 日证据 | 最新 | 当前 MRR、目标 MRR、差距、发布声明、视频通道、分发计划及审批边界已在仓库中 | 在公开发布前，每次 MRR、渠道或审批状态变更后刷新 |
| 制作 ECC 2.0 发布视频套件 | docs/releases/2.0.0-rc.1/video-suite-production.md 及 npm run release:video-suite | 最新 | 视频套件门控已就绪：15/15 个源素材、13/13 个套件产物、12/12 个发布候选、主自我评估及零检测到的黑帧片段已记录在 5 月 19 日证据中 | 最终所有者审批、上传及公开视频 URL 仍待审批门控 |
| 准备赞助商、合作伙伴、咨询、播客、演讲及 Discussion 文案 | docs/releases/2.0.0-rc.1/partner-sponsor-talks-pack.md | 进行中 | 赞助商外联、平台合作伙伴私信、咨询介绍、演讲/播客推介、GitHub Discussion 公告、CTA 钩子及禁止发送门控已起草 | 发布门控通过后替换最终 URL，然后在对外发送或个人账号发帖前获取明确审批 |
| 推进 AgentShield 企业迭代 | AgentShield PR 证据加企业路线图 | 进行中 | AgentShield 策略提升 `reviewItems` 已在 `87aec47` 中落地；包管理器加固漂移检测已在 `28d08c7` 中落地；工作流操作运行时锁定已在 `659f569` 中刷新；npm 年龄门控指导已在 `ee585cd` 中修正；包管理器加固 Action 输出已在 `1124535` 中落地；策略提升 Action 输出及运行时冒烟任务摘要证据已在 `1593925` 中落地；集群审查任务负载及当前 Mini Shai-Hulud IOC 痕迹已在 `840952a` 中落地；ECC-Tools 在 `8658951` 中消费这些输出，在 `16c537f` 中展示运维可读的状态/包/计数/摘要遥测，在 `05d4e82` 中呈现托管式提升评审审计痕迹；以上均已镜像至 GA 路线图 | 在市场/支付门控通过后，深化实时运维审批与回读 |
| 推进 ECC Tools 原生支付及 AI 原生无绑定应用 | ECC Tools PR 证据、计费门控、托管分析通道 | 进行中 | 计费公告门控、托管分析通道、AgentShield 集群摘要消费、托管发现证据路径、绑定路由策略链接、策略提升 Action 输出遥测、运维可见的提升输出详情、托管提升评审审计痕迹、计费公告预检、聚合生产计费 KV 回读、Wrangler OAuth 回读、目标账户计费回读、来源感知市场计费状态门控、已清理市场计划/行动来源计数、就绪市场 Pro 目标选择、托管团队学习反馈控制及 ECC-Tools Dependabot 警报修复均已镜像至 GA 路线图 | 获取或轮换本地/内部 `INTERNAL_API_SECRET` bearer-token 路径，然后在发布原生支付文案前，对所选市场 Pro 目标运行实时计费公告门控 |
| 审计、清理或关联遗留工作 | docs/stale-pr-salvage-ledger.md 及遗留清单 | 最新 | 遗留抢救台账和清单为最新状态；所有本地化遗留任务已关联到 Linear ITO-55，由人工语言所有者审阅 | 发布前重复执行遗留扫描 |
| 保持 Linear 路线图详细且进度跟踪同步 | Linear 项目镜像加进度同步合约 | 最新 | Linear 实时同步当前已与 PR #2002 后的 5 月 19 日同步文档、项目评论及活跃问题通道更新保持同步；进度同步合约定义了基于文件的工作项/状态路径 | 每次重要合并批次后重复执行 Linear/项目状态更新和本地工作项同步 |
| 提供 ECC 2.0 自用可观测性 | 可观测性就绪门控 | 已完成 | observability:ready 命令和就绪文档已存在 | 运行时/仪表板实现可在发布门控后继续 |
| 保持 Mini Shai-Hulud/TanStack 防护循环最新 | 供应链监控加运行手册加 AgentShield 包管理器加固 | 最新 | 定时供应链监控生成 IOC/建议源刷新产物；ECC 扫描器覆盖 gh-token-monitor 令牌存储持久化；AgentShield 现可检测已知 AI 工具持久化 IOC、npm 生命周期/令牌漂移、不受支持的 npm 年龄键漂移及 pnpm/Yarn 冷却漂移；当前头部监控证据和 ITO-57 5 月 18 日 Linear 证据更新为最新 | 每次重要供应链批次后重复执行建议源刷新和 Linear 同步 |

## 首要行动项 (Top Actions)

- `naming-and-plugin-publication`: 实际 tag/推送、市场提交和最终渠道选择仍待审批门控
- `release-notes-and-notifications`: 最终正式发布/npm/插件/计费 URL 及发布审批仍待处理
- `partner-sponsor-talks-pack`: 发布门控通过后替换最终 URL，然后在对外发送或个人账号发帖前获取明确审批
- `agentshield-enterprise-iteration`: 在市场/支付门控通过后，深化实时运维审批与回读
- `ecc-tools-next-level`: 获取或轮换本地/内部 `INTERNAL_API_SECRET` bearer-token 路径，然后在发布原生支付文案前，对所选市场 Pro 目标运行实时计费公告门控

## 下一步工作安排 (Next Work Order)

1. 在记录发布证据前，从最终发布提交重新生成此仪表板。
2. 从最终发布提交审查所有者审批包，并对每条发布和对外通道进行审批、推迟或阻止。
3. 审查所有者批准的主发布视频候选，选择最终版本，在审批后上传，并将公开视频 URL 附加到发布包中。
4. 在合作伙伴/赞助商/演讲包中替换最终发布、npm、插件、计费和视频 URL，然后在对外发送前获取明确审批。
5. 在下一个重要合并批次或建议源刷新后，重复执行 ITO-57 Linear/项目状态同步。
6. 获取或轮换本地/内部 `INTERNAL_API_SECRET` bearer-token 路径，然后在发布原生支付文案前，对所选市场 Pro 目标运行实时计费公告门控。

---
translated_from: preview-pack-manifest.md
translated_at: 2026-06-22
---

# ECC v2.0.0-rc.1 预览包清单 (Preview Pack Manifest)

本清单定义了 `2.0.0-rc.1` 已审查的预览包 (preview pack)。它本身不是一个发布操作。请使用它来验证：在 GitHub 预发布和 npm `next` 发布之后、在标记插件表面、上传视频或发布公告之前，公开启动面 (public launch surface) 是否保持完好。

## 包内容 (Pack Contents)

| 制品 (Artifact) | 角色 (Role) | 门控 (Gate) |
| --- | --- | --- |
| `README.md` | 公开入口和安装面 | 链接至 Hermes 设置、rc.1 说明、插件安装、手动安装、重置和卸载指南 |
| `docs/HERMES-SETUP.md` | 公开 Hermes 操作员拓扑 | 不包含原始工作区导出、凭据、私有账户名或仅限本地的操作员状态 |
| `skills/hermes-imports/SKILL.md` | 经过净化的 Hermes 到 ECC 导入工作流 | 包含导入规则、净化检查清单、转换模式和输出合约 |
| `docs/architecture/cross-harness.md` | Claude Code、Codex、OpenCode、Cursor、Gemini、Hermes 及仅终端使用的共享底层模型 (shared substrate model) | 指明可移植性边界，不声称未受支持的原生对等能力 |
| `docs/architecture/harness-adapter-compliance.md` | 适配器矩阵和评分卡 | 通过 `npm run harness:adapters -- --check` 验证 |
| `docs/architecture/platform-value-loop.md` | 产品集成和全栈平台论点 | 保持外部产品技能包、门控 API、案例研究、赞助、Pro 和咨询循环与未受支持的 GA/控制面声明分开 |
| `docs/architecture/observability-readiness.md` | 本地操作员就绪门控 | 通过 `npm run observability:ready` 验证 |
| `docs/architecture/progress-sync-contract.md` | GitHub、Linear、交接、路线图和工作项同步边界 | 通过 `node scripts/platform-audit.js --json` 检查 |
| `scripts/preview-pack-smoke.js` | 确定性预览包冒烟测试门控 (deterministic preview-pack smoke gate) | 通过 `npm run preview-pack:smoke` 验证 |
| `scripts/release-approval-gate.js` | 最终所有者决策、实时 URL 和发布文案门控 | 在任何额外的发布/包操作、插件标记、视频上传、公告或外发批量操作之前，必须返回 ready true |
| `docs/releases/2.0.0-rc.1/release-notes.md` | GitHub 发布文案来源 | 在发布前必须与实时 GitHub/npm URL 及剩余的插件/视频/计费门控保持一致 |
| `docs/releases/2.0.0-rc.1/quickstart.md` | 从克隆到首个工作流的路径 | 涵盖克隆、安装、验证、首个技能和切换底层 (harness switch) |
| `docs/releases/2.0.0-rc.1/launch-checklist.md` | 操作员启动检查清单 | 插件、视频、计费和公告操作必须保持审批门控 |
| `docs/releases/2.0.0-rc.1/publication-readiness.md` | 发布门控 | 需要来自确切发布提交的新鲜证据 |
| `docs/releases/2.0.0-rc.1/publication-evidence-2026-05-15.md` | 当前 5 月 15 日队列、路线图、安全、供应链监控、无生命周期 CI 安装加固、AgentShield #86 证据包溯源、ECC Tools 计费门控、Actions 缓存清理以及截至 PR #1941 的 `ecc2` 测试证据 | 在实际发布前必须被最终的干净检出证据文件取代 |
| `docs/releases/2.0.0-rc.1/publication-evidence-2026-05-16.md` | 当前 5 月 16/17 日队列清理、recsys 技能合并、GateGuard 分类、PR #1947 供应链保护、AgentShield #87 插件缓存置信度证据、AgentShield #88 证据包检查/回读、AgentShield #89 证据包集群路由、AgentShield #90 集群审查项、AgentShield #91 策略导出、AgentShield #92 策略提升、ECC-Tools #76 集群摘要消费、ECC-Tools #77 托管发现证据路径、ECC-Tools #78 底层策略路由链接、仪表盘刷新以及截至 5 月 16 日镜像的 Node/Rust/发布面联合门控证据 | 在实际发布前仍须从严格的干净检出重新执行 |
| `docs/releases/2.0.0-rc.1/publication-evidence-2026-05-17.md` | 5 月 17 日队列清零状态、日文本地化合并、Dependabot TypeScript 和 Node 类型合并、合并后 ja-JP lint 修复、Mini Shai-Hulud/TanStack 保护重新检查、npm audit/签名检查、遗留和 Linear 进度路由、确定性预览包冒烟测试、操作员仪表盘刷新、Linear 同步以及 `27dc2918` 的 GitHub CI 证据 | 已被 5 月 18 日证据快照取代；在实际发布前从严格的干净检出重新执行 |
| `docs/releases/2.0.0-rc.1/publication-evidence-2026-05-18.md` | 5 月 18 日队列清零状态、#1970/#1971/#1972 合并批次、#1978 审查/关闭、供应链重新检查、AgentShield 证据镜像、Linear 同步、当前头部 `4470e2e6` 的 CI/安全扫描成功以及 ITO-46 命名/插件发布关闭 | 已被 5 月 19 日 ECC 身份、视频和增长证据快照取代 |
| `docs/releases/2.0.0-rc.1/publication-evidence-2026-05-19.md` | 当前 5 月 19/20 日证据：规范 ECC 身份、发布视频套件、合作伙伴/赞助商/演讲推广包、所有者审批包、发布审批门控、5 月 20 日操作员仪表盘、预览包冒烟摘要 `eebb8a66c33e`、2568 测试本地套件、PR #1998 视觉 QA CI 成功、PR #1999 仪表盘证据 CI 成功、PR #2000 套件计数证据成功、PR #2001 所有者审批包 CI 成功、PR #2002 所有者审批仪表盘门控 CI 成功、PR #2004 Linear 就绪证据同步 CI 成功、PR #2008 供应链证据门控 CI 成功、PR #2006 后 main CI 成功、PR #2009 项目注册表合规 CI 成功、PR #2009 后 main CI 成功、PR #2011 后 GateGuard CI 成功、PR #2013 后发布审批门控 CI 成功、PR #2017/#2018 AgentShield 证据同步、ECC-Tools #79 计费公告编辑加固、ECC-Tools #80-#93 运行时收据、AgentShield 审批 ID、Linear 同步、修复同步、托管可观测性事件/状态/深度计划/API 回读、Marketplace Pro 选定目标回读、选定目标公告门控、env-file 计费操作员路径、非中断操作员承载路径、实时 `announcementGateReady: true`、AgentShield #94 Zed/VS Code 适配器覆盖、AgentShield #95 Dependabot 告警关闭、JARVIS #15/#16 队列/部署修复、ECC #2019/#2020 Marketplace Pro 门控同步以及 5 月 19/20 日 Linear 同步评论 | 当前最强的就绪快照；在实际发布前仍须从严格的干净检出重新执行 |
| `docs/releases/2.0.0-rc.1/operator-readiness-dashboard-2026-05-17.md` | 之前的提示到制品操作员仪表盘 | 已被 5 月 18 日生成的仪表盘取代 |
| `docs/releases/2.0.0-rc.1/operator-readiness-dashboard-2026-05-18.md` | 之前的提示到制品操作员仪表盘 | 已被 5 月 19 日生成的仪表盘取代 |
| `docs/releases/2.0.0-rc.1/operator-readiness-dashboard-2026-05-19.md` | 之前的提示到制品操作员仪表盘 | 已被 5 月 20 日生成的仪表盘取代 |
| `docs/releases/2.0.0-rc.1/operator-readiness-dashboard-2026-05-20.md` | 当前提示到制品操作员仪表盘 | 展示 PR/问题/讨论/平台/供应链门控当前状态，并添加当前 `$1,728/月` 到 `$10,000/月` 的超增长、视频所有者审批、Linear 发布门控同步、选定目标计费门控、操作员承载路径、实时计费门控通过以及外发包操作通道 |
| `docs/releases/2.0.0-rc.1/owner-approval-packet-2026-05-19.md` | 面向发布、包、插件、视频、计费、社交和外发审批的最终人类决策表 | 在任何发布或外发操作前必须由所有者审阅 |
| `docs/releases/2.0.0-rc.1/release-url-ledger-2026-05-19.md` | 用于发布文案的实时 URL 和审批门控 URL 账本 | 在公开公告前必须从最终发布提交重新生成 |
| `docs/releases/2.0.0-rc.1/video-suite-production.md` | 发布视频制作清单 | 门控本地媒体库存、粗略主渲染、字幕、时间线、自我评估和无私有路径的发布规则 |
| `docs/releases/2.0.0-rc.1/partner-sponsor-talks-pack.md` | 合作伙伴、赞助商、咨询、会议、播客和讨论文案 | 必须保持审批门控，且在没有证据的情况下避免涉及实时计费、发布、包或插件的声明 |
| `docs/releases/2.0.0-rc.1/naming-and-publication-matrix.md` | 命名、URL 片段和发布路径决策记录 | rc.1 版本保留 `ECC`、npm `ecc-universal` 和插件 slug `ecc` |
| `docs/releases/2.0.0-rc.1/release-name-plugin-publication-checklist-2026-05-18.md` | 发布名称、包、Claude 插件、Codex 插件和发布顺序检查清单 | 冻结 rc.1 身份，在插件、计费或公告操作前需要最终提交证据 |
| `docs/releases/2.0.0-rc.1/x-thread.md` | X 平台发布草案 | 必须使用实时 GitHub/npm URL，并保持其余插件/视频/计费 URL 处于门控状态 |
| `docs/releases/2.0.0-rc.1/linkedin-post.md` | LinkedIn 发布草案 | 必须使用实时 GitHub/npm URL，并保持其余插件/视频/计费 URL 处于门控状态 |
| `docs/releases/2.0.0-rc.1/article-outline.md` | 长文发布大纲 | 在 GA 证据存在之前必须保持发布候选框架 |
| `docs/releases/2.0.0-rc.1/telegram-handoff.md` | 内部/可分享的交接文案 | 不得包含私有工作区或凭据详情 |
| `docs/releases/2.0.0-rc.1/demo-prompts.md` | 演示提示词和工作量证明提示词 | 必须将私有 Hermes 工作流抽象化为公开示例 |
| `docs/releases/2.0.0-rc.1/ito-prediction-market-skill-pack.md` | 公开 Itô 技能包分发说明 | 保持 Itô API 访问门控、非咨询性质，并与 ECC Tools 计费分离 |

## Itô 技能包边界 (Itô Skill Pack Boundary)

通用的产品集成合约记录在 `docs/architecture/platform-value-loop.md` 中。Itô 包是首个实践示例：实用的公开工作流、独立的门控 API 访问，以及经过净化的操作员模式，在不合并业务所有权的前提下反馈回 ECC。

预览包包含六个面向预测市场和 Itô 相关工作流的公开预告技能 (teaser skills)：

- `skills/ito-market-intelligence/SKILL.md`
- `skills/ito-basket-compare/SKILL.md`
- `skills/ito-trade-planner/SKILL.md`
- `skills/ito-data-atlas-agent/SKILL.md`
- `skills/prediction-market-oracle-research/SKILL.md`
- `skills/prediction-market-risk-review/SKILL.md`

它们是研究、比较、规划和风险审查技能。它们不执行交易，不提供投资建议，也不会将 ECC Tools 与 Itô 合并。任何由 Itô 支持的数据调用都需要通过 `ITO_API_KEY` 进行明确的门控 API 访问。

## Hermes 技能边界 (Hermes Skill Boundary)

预览包包含一个公开的 Hermes 专用技能：

- `skills/hermes-imports/SKILL.md`

这对 rc.1 版本是有意为之。该技能是一个净化和转换工作流，而非私有 Hermes 自动化流程的转储。其他 Hermes 生成的技能只有在通过以下相同规则后才能进入 ECC：

- 无原始工作区导出；
- 无实时账户名、客户数据、财务数据、CRM 数据、健康数据或私有联系人图谱；
- 供应商要求按能力描述，而非按密钥值描述；
- 使用仓库相对路径的示例，而非本地绝对路径；
- 提供测试或文档证明该工作流在无私有状态下仍然有用。

## 参考启发的适配器方向 (Reference-Inspired Adapter Direction)

预览包将外部系统作为设计压力，而非复制目标：

| 参考压力 (Reference pressure) | ECC 预览包解读 (ECC preview-pack interpretation) |
| --- | --- |
| Claude Code | 原生插件、技能、命令、钩子、MCP 惯例和状态栏导向的工作流 |
| Codex | 指令支持的插件元数据、共享技能、MCP 参考配置以及明确的钩子对等性注意事项 |
| OpenCode | 适配器支持的包/插件表面，边缘带有共享钩子逻辑 |
| Zed 相关工具 | 在已验证的原生适配器存在之前的指令支持可移植性 |
| dmux | 会话/运行时编排信号和交接导出，非仓库验证的替代品 |
| Orca, Superset, Ghast | 工作树生命周期、会话分组、通知和工作区预设的纯参考压力 |
| Hermes Agent, meta-harness, autocontext 风格系统 | 通过公开制品、验证器输出和评估器/RAG 原型路由的评估、记忆和上下文路由压力 |

## 最终验证命令 (Final Verification Commands)

从确切的发布提交运行以下命令，时间在发布之前：

```bash
git status --short --branch
node scripts/platform-audit.js --json
npm run preview-pack:smoke
npm run release:approval-gate -- --format json
npm run release:video-suite -- --format json
npm run harness:adapters -- --check
npm run harness:audit -- --format json
npm run observability:ready
npm run security:ioc-scan
npm audit --audit-level=moderate
npm audit signatures
node tests/docs/ecc2-release-surface.test.js
node tests/run-all.js
cd ecc2 && cargo test
```

## 发布阻塞项 (Publication Blockers)

预览包已组装完毕，首个发布/包表面现已上线。完整发布仍处于阻塞状态，直到这些实时表面和决策被记录在最终的证据文件中：

- 从目标发布提交重新生成最终发布 URL 账本；
- 在所有者审批和实时 URL 回读记录后，`npm run release:approval-gate -- --format json` 返回 ready true；
- 从目标发布提交重新运行最终发布名称/插件发布检查清单；
- GitHub 预发布 `v2.0.0-rc.1` 实时回读；
- npm `ecc-universal@2.0.0-rc.1` 在 `next` 分发标签上的实时回读；
- Claude 插件标签 / 面向 `ecc@ecc` 的市场传播；
- Codex 仓库市场分发证据以及官方插件目录 (Plugin Directory) 可用性状态；
- X、LinkedIn、GitHub 发布和长文文案中的最终公告 URL；
- ECC Tools 计费/产品就绪证据保持新鲜：5 月 20 日的选定目标 KV 回读和实时公告门控已通过操作员承载路径。在任何原生支付公告文案发布之前，立即重新执行计费回读和门控检查。

## 结论 (Result)

rc.1 预览包已准备好进行最终的干净检出发布门控，但在完成上述剩余的审批门控发布、包、插件和公告步骤之前，尚不适用于完整公开发布。GitHub 和 npm 现已记录；插件、视频、计费和外发审批仍处于开放状态。

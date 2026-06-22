# ECC 2.0 超增长发布指挥中心 (ECC 2.0 Hypergrowth Release Command Center)

快照日期：2026-05-19。

这份文件是将 ECC 2.0 打造成完整公开版本、合作方漏斗、赞助方漏斗、咨询界面和内容发布行动的**执行地图**。它面向运营者编写。用它来决定哪些功能发布、哪些内容宣布，以及哪些事项在获得证据之前保持阻塞。

## 发布主张 (Release Claim)

ECC 2.0 是面向智能体工作的原生 harness 操作员系统。

公开证明必须展示出实际的系统：

- 可复用的 skill、规则、hook、MCP 约定和发布门禁 (release gates)；
- 将 Claude Code、Codex、OpenCode、Cursor、Gemini、Zed、GitHub Copilot 以及纯终端工作流作为支持的执行界面；
- `ecc2/` 作为 alpha 控制平面/TUI 方向；
- Hermes 作为可选的 operator shell，用于聊天、定时任务、交接和日常工作路由；
- ECC Tools Pro、GitHub Sponsors 和咨询服务作为资助开源层的商业界面。

避免将其表述为旧项目的重命名或退却。发布文案应直接呈现 2.0 的产品形态。

## 当前增长基线 (Current Growth Baseline)

| 指标 | 当前值 | 目标值 | 差距 |
| --- | ---: | ---: | ---: |
| MRR（月度经常性收入） | `$1,728/mo` | `$10,000/mo` | `$8,272/mo` |
| 赞助方动作 | 活跃的 GitHub Sponsors 加上开放式入站请求 | 可复现的赞助方闭环 | 需审批的出站联络 |
| 咨询动作 | 开放式、非主营业务 | 面向合作伙伴的标准服务包 | 公开证明、演讲和入站收集 |
| 内容动作 | 发布视频候选素材已就绪 | 每周发布宣传片段和创始人证明 | 所有者审批、上传和公开链接 |
| 社区动作 | Discord 已存在 | 有用的编程/运营者社区 | 邀请、频道、置顶、内容审核 |

MRR（月度经常性收入）增长应同时从四条渠道推进：

- GitHub Sponsors 和开源合作伙伴赞助；
- ECC Tools Pro 订阅；
- 咨询和实施合同；
- 通过演讲、播客、会议演示和合作伙伴网络研讨会创造入站需求。

## 第二超增长阶段 (Second Hypergrowth Phase)

本次发布的定位应是一个**证明引擎 (proof engine)**，而非名称变更公告。每一个公开界面都应在第一屏、第一段、第一个剪辑或第一个演示中让产品一目了然：

| 工作流 | 公开证明 | 收入路径 |
| --- | --- | --- |
| 产品类别 | ECC 是原生 harness 操作员系统，而非仅限 Claude 的配置包 | 将困惑的开源流量转化为安装、Pro 和赞助意图 |
| Harness 覆盖范围 | 展示 Claude Code、Codex、OpenCode、Cursor、Gemini、Zed、GitHub Copilot 和终端工作流作为执行界面 | 与工具、IDE、模型提供商和平台团队展开合作伙伴对话 |
| 控制平面 | `ecc2/` alpha 仪表盘/状态/会话界面和 Hermes operator shell 清晰定位为方向性可用的产品 | 咨询和团队实施冲刺 |
| 企业信任 | AgentShield、供应链、发布、可观测性和 CI 门禁展示为可重复的证据 | 安全供应商、代码审查供应商、平台赞助方和企业试点 |
| 媒体引擎 | 主要发布视频、五个证明剪辑、浏览器录制、文字稿、EDL（剪辑决策表）、字幕和可编辑的时间线 | 社交媒体触达、播客/演讲预约、赞助方证明、合作伙伴演示 |
| 社区漏斗 | GitHub Discussions、待审批的 Discord、赞助方层级、Pro 和咨询 CTA，无杂乱路由 | 可重复的入站流量，而非一次性发布峰值 |

发布后的运营节奏应为每周一次：

1. 一个产品证明剪辑；
2. 一个安全或发布纪律证明剪辑；
3. 经所有者批准后的一轮合作伙伴/赞助方/演讲外联；
4. 一个公开讨论或社区话题；
5. 一份可衡量的漏斗回读报告，涵盖仓库流量、赞助方点击、Pro 转化、MRR 变动和入站回复。

## 平台价值循环 (Platform Value Loop)

长期平台论点记录于
[`docs/architecture/platform-value-loop.md`](../../architecture/platform-value-loop.md)。
ECC 应作为免费开源软件保持实用，而管理价值则围绕团队记忆、可观测会话、发布门禁、评估 (evals)、安全证据、托管分析、计费、合作伙伴工作流和特定产品集成来累积。

产品集成应像可重复的分发循环一样运作：

1. 发布无需私密凭证即可使用的公开 skill 包；
2. 将实时产品数据或操作隐藏在明确的门控 API 路径之后；
3. 添加测试夹具 (fixtures)、文档、评估 (evals) 和风险门禁，使工作流可测试；
4. 将经过脱敏的产品使用成果转化为 ECC skill、文档或证据；
5. 将严肃团队导向赞助方、Pro、合作伙伴或咨询服务。

Itô 是当前的例子：预测市场研究、篮子对比、手动非咨询规划以及数据图谱工作流可通过 ECC 分发，而实时 Itô 数据和账户特定调用仍由 `ITO_API_KEY` 门控，并与 ECC Tools 计费分离。

## 发布门禁 (Release Gates)

| 通道 | 完成条件 | 当前行动 |
| --- | --- | --- |
| 仓库身份 | README、包元数据、插件元数据、发布文档、工作流和发布文案均在需要公开 URL 的地方使用 `affaan-m/ECC` | 规范 URL 清理 |
| 包和插件发布 | `ecc-universal@2.0.0-rc.1` 试运行无误，npm `next` 已获批，Claude 插件标签试运行通过，Codex 仓库市场冒烟测试通过，OpenCode 构建通过 | 从最终提交刷新发布证据 |
| 产品证明 | 快速入门、跨 harness 架构、演示提示词、`ecc2/` alpha 边界、AgentShield 安全证明和托管 ECC Tools 链接保持一致 | 保持证明界面具体明确 |
| 收入证明 | 赞助方层级、Pro 定价、咨询 CTA、合作伙伴 CTA 和计费回读文案为最新 | 在实时回读确认之前不宣布计费声明 |
| 内容证明 | 发布视频、短视频片段、截图、发布说明、GitHub Discussion、X、LinkedIn 和长文帖子保持一致 | 选定最终视频剪辑，获批后上传并附加公开 URL |
| 社区证明 | Discord 邀请、规则、频道、新手引导和赞助方/社区路由已就绪 | 在公开链接前需要邀请/令牌决策 |

## 视频套件 (Video Suite)

视频通道应使用现有的 ECC 视频编辑 skill，并在有用时结合 `browser-use/video-use` 模型：以文字稿作为编辑界面，渲染前进行策略审批，确定性剪辑，在可用时输出时间线/项目文件，以及在发布前进行自我评估。

参考模式：<https://github.com/browser-use/video-use>

主要素材类已存在于本地 ECC 媒体库中。避免在公开文档中包含原始绝对路径；在将工作交给编辑或智能体时，使用基础文件名或私有的制作清单。

| 交付物 | 时长 | 素材来源 | 证明目标 |
| --- | ---: | --- | --- |
| 主要发布视频 | 90-150 秒 | `longform-full-wide.mp4`, `sf-longform-full.mp4`, `architecture-2-wide.mp4`, `terminal-scan-2-wide.mp4`, `new_site_raw.mp4` | ECC 2.0 作为操作员系统 |
| 安装证明 | 30 秒 | README 安装、终端扫描、快速入门、插件安装 | 更少点击的采用路径 |
| 什么是 ECC | 45-60 秒 | `sf-thread-2-whatisecc.mp4`, `vertical-2-whatisecc.mp4`, `architecture-2-*` | 产品类别清晰度 |
| 安全证明 | 45-60 秒 | `sf-thread-4-security.mp4`、AgentShield 证据、供应链门禁 | 企业信任 |
| 资金/证明剪辑 | 30-45 秒 | `thread-2-ghapp-money.mp4`, `metrics-ticker-2-*`, `gh_app_*.png` | 赞助方、Pro 和合作伙伴可信度 |
| 覆盖/社交证明 | 30-45 秒 | `coverage-montage-wide.mp4`, `100k.png`, `star_history.png`, `x_analytics.png`、覆盖范围截图 | 分发杠杆 |

制作步骤：

1. 生成长视频和短视频原始素材的文字稿。
2. 构建包含钩子、证明、演示、商业 CTA 和最终 CTA 片段的剪辑决策表 (EDL)。
3. 使用 FFmpeg 进行确定性剪辑。
4. 在 Remotion 或 Manim 中添加叠加层和数据动画。
5. 添加字幕、轻微调色、音频标准化以及各平台适配调整。
6. 执行自我评估，检查空白帧、错误字幕、跳切、弱钩子、缺失产品证明和过时 URL。
7. 导出最终 MP4 文件及可编辑的时间线/项目状态。

## 分发计划 (Distribution Plan)

| 渠道 | 内容资产 | CTA（号召性用语） |
| --- | --- | --- |
| GitHub Release | 发布说明、快速入门、发布视频、赞助方链接 | 加星标、安装、赞助 |
| GitHub Discussion | 简短公告和证明要点 | 提问、反馈、赞助 |
| X（推特） | 发布主题帖、30 秒安装剪辑、证明剪辑 | 仓库、赞助方、Pro |
| LinkedIn | 面向合作伙伴的产品证明、咨询 CTA | 赞助方、咨询、演讲 |
| YouTube/Shorts/Reels/TikTok | 主要发布视频和剪辑 | 仓库、网站、新闻通讯/社区 |
| 播客/演讲 | 单页推介、演示大纲、创始人证明 | 预约、合作伙伴 |
| 赞助方外联 | 直接赞助方通知和层级表格 | GitHub Sponsors 或 Pro |

赞助方、合作伙伴、咨询、会议、播客和 GitHub Discussion 文案的**最新来源**是
`docs/releases/2.0.0-rc.1/partner-sponsor-talks-pack.md`。
发布、包、插件、视频、计费、社交媒体和外联行动的所有者审批**最新来源**是
`docs/releases/2.0.0-rc.1/owner-approval-packet-2026-05-19.md`。

## 文案规则 (Copy Rules)

使用直接的产品语言：

- `ECC 2.0 is the harness-native operator system for agentic work.`
- `One reusable layer across Claude Code, Codex, OpenCode, Cursor, Gemini, Zed, GitHub Copilot, and terminal workflows.`
- `OSS stays free. Sponsors and Pro fund the work.`
- `Use ECC for skills, hooks, rules, MCP conventions, release gates, and operator workflows.`

避免：

- `we renamed the repo`；
- `pivot`；
- 传统配置包的表述方式；
- `Claude-only`；
- 通用的创始人故事语言；
- 在实时证据存在之前声称计费、市场支付或官方目录收录信息。

## 首批构建顺序 (First Build Order)

1. 落实公开仓库身份修复。
2. 刷新包、插件、工作流、发布和发布文案的 URL。
3. 从确切的发布提交记录最终的发布证据。
4. 使用 `npm run release:video-suite -- --format json` 保持视频套件清单、文字稿、发布候选版本和视觉 QA 为最新。
5. 通过浏览器录制 README、ECC Tools 应用、安装流程和相关证明界面的 b-roll（补充素材）。
6. 选定经所有者批准的主要发布视频和五个短视频片段，然后上传并附加最终公开 URL。
7. 最终确定 GitHub Release、X 主题帖、LinkedIn 文章、Discussion 公告、赞助方邮件文案、咨询介绍、合作伙伴私信和播客/演讲推介。
8. 仅在 npm、插件、发布 URL 和计费回读门禁已上线或明确标记为阻塞之后再进行发布。

## 所有者审批 (Owner Approvals)

以下行动需要人工审批或凭证才能推进：

- 发送年度升级或赞助方邮件；
- 更新 LinkedIn 个人资料文本；
- 使用机器人令牌和服务器 ID 配置 Discord；
- 发布 npm 或创建插件标签；
- 宣布计费/原生支付功能；
- 发送合作伙伴、咨询、会议、播客或赞助方外联信息；
- 从个人账户发布最终的社交媒体文案。

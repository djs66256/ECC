# ECC 2.0 视频套件制作清单 (Video Suite Production Manifest)

快照日期：2026-05-19。

本文是 ECC 2.0 发布版视频套件的制作合同。它将公开发布说明、本地源素材清单、渲染输出和自评估关卡整合在一处，而不提交原始素材、私有字幕导出文件或绝对本地路径。

## 声明 (Claim)

ECC 2.0 是面向 agentic（代理驱动）工作的原生 harness（操作框架）操作系统。

视频应当直接证明这一声明：

- 一个跨 Claude Code、Codex、OpenCode、Cursor、Gemini、Zed、GitHub Copilot 和终端工作流的可复用层；
- 可复用的 skills（技能）、rules（规则）、hooks（钩子）、agents（代理）、MCP（模型上下文协议）约定、发布关卡和 operator（操作者）工作流；
- `ecc2/` 作为 alpha 控制平面 / TUI（终端用户界面）方向，而非整个产品；
- AgentShield（代理防护盾）和供应链关卡作为企业信任层；
- OSS（开源软件）保持免费，以 GitHub Sponsors、ECC Tools Pro 和咨询作为资金支持面。

请勿将本次发布描述为更名、转型、配置包或仅限 Claude 的软件包。

## 私有输入 (Private Inputs)

请勿提交原始素材、字幕 JSON 或时间线导出文件。

操作者应通过环境变量将验证器指向本地媒体：

```bash
ECC_VIDEO_SOURCE_ROOT=/path/to/ecc_2_raws \
ECC_VIDEO_RELEASE_SUITE_ROOT=/path/to/ecc_2_release_suite \
npm run release:video-suite -- --format json
```

`ECC_VIDEO_SOURCE_ROOT` 应包含证明图片，并可能包含一个 `_edited/` 子目录存放已编辑的素材片段。`ECC_VIDEO_RELEASE_SUITE_ROOT` 应包含 `edl/`、`segments/`、`renders/`、`timelines/` 和 `transcripts/` 目录。

## 源素材清单 (Source Inventory)

以下基础文件名是发布套件验证器所需的本地输入。

| 素材 | 路线 | 证明内容 |
| --- | --- | --- |
| `longform-full-wide.mp4` | 主要发布视频 | 操作者系统、控制平面方向、收尾证明 |
| `sf-longform-full.mp4` | 主要发布视频 | 结构化上下文开场 |
| `sf-thread-2-whatisecc.mp4` | 什么是 ECC | 类别清晰度和 GitHub App 说明 |
| `sf-thread-4-security.mp4` | 安全证明 | AgentShield、hooks、MCP、权限风险 |
| `thread-2-ghapp-money.mp4` | 资金/证明片段 | OSS 加付费托管及服务 |
| `architecture-2-wide.mp4` | B-roll | 原生 harness 架构 |
| `terminal-scan-2-wide.mp4` | 安装证明 | 终端工作流和安装信心 |
| `new_site_raw.mp4` | B-roll | 网站与产品界面 |
| `coverage-montage-wide.mp4` | 覆盖面/社交证明 | 分发与社交证明 |
| `metrics-ticker-2-wide.mp4` | 资金/证明片段 | 牵引力与漏斗证明 |
| `growth-timeline-2-wide.mp4` | 覆盖面/社交证明 | 发布节奏时间线 |
| `gh_app_1.png` | 资金/证明片段 | 托管的 GitHub App 界面 |
| `star_history.png` | 覆盖面/社交证明 | OSS 采用率图表 |
| `x_analytics.png` | 覆盖面/社交证明 | 社交分发证明 |
| `100k.png` | 覆盖面/社交证明 | 触达里程碑证明 |

## 交付物 (Deliverables)

| 交付物 | 时长 | 宽高比 | 输出文件 |
| --- | ---: | --- | --- |
| 主要发布视频 | 90-150s | 16:9 | `ecc-2-primary-launch.mp4` |
| 安装证明片段 | 25-35s | 16:9 和 9:16 | `ecc-2-install-proof-*` |
| 什么是 ECC 片段 | 45-60s | 16:9 和 9:16 | `ecc-2-what-is-ecc-*` |
| 安全证明片段 | 45-60s | 16:9 和 9:16 | `ecc-2-security-proof-*` |
| 资金/证明片段 | 30-45s | 16:9 和 9:16 | `ecc-2-money-proof-*` |
| 覆盖面/社交证明片段 | 30-45s | 16:9 和 9:16 | `ecc-2-social-proof-*` |

## 主要发布视频 (Primary Launch Video)

粗略版 v1 主要发布剪辑是当前的主干。它应保持以演讲为主导，用产品证明覆盖跳切和旧措辞。

| 序号 | 源素材 | 入点 | 出点 | 用途 |
| --- | --- | ---: | ---: | --- |
| 01 | `sf-longform-full.mp4` | 161.12 | 177.68 | 更清晰的开场：ECC 作为包含 skills、commands、agents、hooks 和项目设置的结构化上下文。 |
| 02 | `thread-2-ghapp-money.mp4` | 21.84 | 30.40 | 直接的产品论点：agentic harness 优化。 |
| 03 | `thread-2-ghapp-money.mp4` | 41.00 | 59.72 | 不是又一个 harness；ECC 是在 harness 之上的层和工具集。 |
| 04 | `longform-full-wide.mp4` | 254.60 | 271.20 | Agentic IDE、可观测性、追踪和多代理控制平面方向。 |
| 05 | `sf-thread-2-whatisecc.mp4` | 40.08 | 60.60 | GitHub App 分析仓库并注入项目特定的 skills、prompts 和 hooks。 |
| 06 | `sf-thread-4-security.mp4` | 17.60 | 32.72 | 安全风险设置：hooks、MCP 服务器、权限。 |
| 07 | `sf-thread-4-security.mp4` | 37.28 | 51.32 | AgentShield 证明：规则、分类、等级、机密、注入、数据泄露。 |
| 08 | `thread-2-ghapp-money.mp4` | 59.72 | 75.96 | OSS 优先的商业模式及托管的 GitHub App 界面。 |
| 09 | `longform-full-wide.mp4` | 507.34 | 525.62 | 收尾：工作流、经测试的上线流程和安全日常代理工作。 |

所需的本地粗略版 v1 产物：

- `edl/primary-launch.edl.md`
- `timelines/primary-launch-v1.timeline.json`
- `renders/ecc-2-primary-launch-rough-v1.mp4`
- `renders/ecc-2-primary-launch-rough-v1.captions.srt`
- `segments/primary-launch-v1/01-structured-context.mp4`
- `segments/primary-launch-v1/02-agentic-harness-optimization.mp4`
- `segments/primary-launch-v1/03-not-another-harness.mp4`
- `segments/primary-launch-v1/04-agentic-ide-surface.mp4`
- `segments/primary-launch-v1/05-github-app-proof.mp4`
- `segments/primary-launch-v1/06-security-risk.mp4`
- `segments/primary-launch-v1/07-agentshield-proof.mp4`
- `segments/primary-launch-v1/08-oss-paid-model.mp4`
- `segments/primary-launch-v1/09-close-shipping-system.mp4`

## 发布候选输出 (Publish-Candidate Outputs)

发布验证器还期望在 `renders/publish-candidates/` 下存在当前的发布候选集。这些仍是本地审阅文件，不是公开上传或已提交的媒体。

| 输出 | 目标 |
| --- | --- |
| `ecc-2-primary-launch.mp4` | 90-150s，1920x1080，含音频 |
| `ecc-2-primary-launch.captions.srt` | 主要字幕 |
| `ecc-2-install-proof-wide.mp4` | 25-35s，1920x1080，含音频 |
| `ecc-2-install-proof-vertical.mp4` | 25-35s，1080x1920，含音频 |
| `ecc-2-what-is-ecc-wide.mp4` | 45-60s，1920x1080，含音频 |
| `ecc-2-what-is-ecc-vertical.mp4` | 45-60s，1080x1920，含音频 |
| `ecc-2-security-proof-wide.mp4` | 45-60s，1920x1080，含音频 |
| `ecc-2-security-proof-vertical.mp4` | 45-60s，1080x1920，含音频 |
| `ecc-2-money-proof-wide.mp4` | 30-45s，1920x1080，含音频 |
| `ecc-2-money-proof-vertical.mp4` | 30-45s，1080x1920，含音频 |
| `ecc-2-social-proof-wide.mp4` | 30-45s，1920x1080，含音频 |
| `ecc-2-social-proof-vertical.mp4` | 30-45s，1080x1920，含音频 |

## 与 video-use 兼容的工作流

使用与 Video Use 相同的制作形态，同时保持 ECC 特定的媒体栈不变：

1. 将字幕和时间线数据作为编辑界面。
2. 按需保留视觉检查：仅在模糊的剪辑点使用胶片条、波形/时间线合成图或帧样本。
3. 在渲染前提出编辑策略和 EDL（编辑决策列表）。
4. 使用 FFmpeg（音视频处理工具）进行确定性剪辑。
5. 在产品声明需要视觉证据时，使用 Remotion（视频编程框架）或 Manim（数学动画引擎）添加证明叠加层。
6. 导出 MP4 以及可编辑的时间线和字幕状态。
7. 在任何上传或社交媒体发布前，运行剪辑边界、音频、字幕、黑帧和产品声明的自评估。

请勿将帧转储到仓库中。用于自评估的帧样本应保存在本地发布套件工作区中。

## 浏览器录制方案 (Browser Capture Plan)

仅对必须在发布日保持最新的证明素材使用浏览器或等效的桌面录制：

| 界面 | 录制内容 |
| --- | --- |
| GitHub 仓库 | README 首屏、安装块、赞助链接、发布说明 |
| Codex 插件 | 插件市场安装路径和本地插件 README |
| OpenCode 包 | 包安装和插件横幅 |
| ECC Tools Pro | 仅在实况回读确认声明后录制计费/产品页面 |
| AgentShield | CLI 输出、策略分类视图、供应链关卡 |
| `ecc2/` | 带有 alpha 标识的 alpha 控制平面 / TUI 界面 |

如果某个界面尚未上线，请使用本地浏览器录制并标注为本地或发布候选证明。在存在证据之前，请勿声称市场、计费或官方目录可用性。

## 自评估关卡 (Self-Eval Gate)

运行验证器：

```bash
ECC_VIDEO_SOURCE_ROOT=/path/to/ecc_2_raws \
ECC_VIDEO_RELEASE_SUITE_ROOT=/path/to/ecc_2_release_suite \
npm run release:video-suite -- --format json
```

然后手动检查最终渲染：

- 验证器自评估通过主要渲染：90-150 秒、至少 1280x720、存在视频流、存在音频流、输出非空；
- 验证器自评估通过发布候选集：主要 MP4 加上字幕和五个短片段（横版和竖版两种格式）；
- 验证器视觉 QA 报告每个发布候选 MP4 的检测黑帧段数为零；
- 无空白帧或意外的桌面曝光；
- 字幕中无过期的仓库名称、转型、更名或仅限 Claude 的表述；
- 无将演讲内容改写为虚假声明的字幕；
- 无过期 URL、旧安装命令或更名前的仓库链接；
- 除非文章明确需要，否则不出现内部 MRR 数字；
- 每个剪辑点之间的音频连续性；
- 前 10 秒清楚说明 ECC 是什么；
- 最终 CTA（行动号召）引导至仓库、赞助商、Pro 或咨询，无杂乱信息。

## 以下情况请勿发布 (Do Not Publish If)

- `npm run release:video-suite` 尚未准备好指向本地源根目录。
- 主要发布渲染时长超出 90-150 秒的目标范围。
- 字幕中提到了旧的仓库名称。
- 产品证明依赖于私有屏幕截图、机密、客户数据或原始本地路径。
- 发布 URL、npm、插件、计费或市场声明超出了 `publication-readiness.md` 中的证据范围。

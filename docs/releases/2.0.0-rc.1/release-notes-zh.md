# ECC v2.0.0-rc.1 发布说明

## 定位

ECC v2.0.0-rc.1 是 ECC 作为跨运行环境（cross-harness）的智能体工作操作系统所发布的第一个候选版本（Release Candidate）。

Claude Code 仍是一个核心目标平台。Codex、OpenCode、Cursor、Gemini 及其他运行环境（harness）被视为可共享相同技能（skills）、规则（rules）、MCP 约定及操作员工作流（operator workflows）的执行面。ECC 是可复用的基础层（reusable substrate）；Hermes 则被记录为可构建在该层之上的操作员外壳（operator shell）。

## 变更内容

- 将经过脱敏处理的 Hermes 部署指南添加到公开发布体系中。
- 在仓库内添加了发布配套材料，使发布可从单一经审阅的界面完成。
- 明确了 ECC 作为可复用基础层与 Hermes 作为操作员外壳之间的分工。
- 记录了技能（skills）、钩子（hooks）、MCP、规则（rules）及指令（instructions）的跨运行环境可移植模型。
- 添加了 Hermes 导入手册，用于将本地操作员模式转化为可发布的 ECC 技能。
- 添加了 Zed 作为项目本地的规划和安装目标，同时将 BYOK（Bring Your Own Key）和 OpenRouter 密钥保留在 ECC 管理的项目文件之外。
- 添加了命令注册表覆盖、平台审计、讨论审计、操作员仪表盘、Linear 进度就绪检查及预览包烟雾测试门控（smoke gates）。
- 添加了本地[可观测性就绪检查门控](../../architecture/observability-readiness.md)，用于循环状态、会话追踪、运行环境审计及 ECC2 工具风险日志。
- 添加了公开预告 [Itô 预测市场技能包](ito-prediction-market-skill-pack.md)，用于只读篮子研究、比较、预言机式市场情报及风险审查。实时 Itô API 访问保持受限，且与 ECC Tools 计费分开。
- 添加了基于推广衍生（rollout-derived）的优化技能包：并行执行、基准循环、数据吞吐加速、延迟关键系统及递归决策账本。
- 在 2026 年 5 月 Mini Shai-Hulud/TanStack 战役后续跟进之后，刷新了发布就绪证据，包括全战役 AgentShield IOC（Indicators of Compromise）覆盖、队列归零/讨论检查、详细的 Linear 路线图门控、5 月 18 日操作员仪表盘快照，以及用于公告门控的已上线/待定发布 URL 账本。
- 将 `ecc-universal@2.0.0-rc.1` 以 `next` 发布标签推送到 npm。在 rc.1 窗口期间，`latest` 标签仍保持在 `1.10.0`。

## 自 v1.10.0 以来的变化

rc.1 版本现已包含 2.0 的主要方向，而非单一隔离的功能分支：

- 面向 Claude Code、Codex、OpenCode、Cursor、Gemini、Zed 及纯终端工作流的跨运行环境基础层工作；
- 针对 npm、Claude 插件、Codex 仓库市场、OpenCode 及智能体元数据的更完善的包和插件发布面；
- 针对 PR、议题、讨论、过时遗留工作、Linear 进度、发布证据及仪表盘可重复性的操作员门控；
- Mini Shai-Hulud/TanStack 战役后的供应链加固，包括 IOC 扫描、无生命周期 CI 安装、安全公告源刷新、npm 审计/签名检查及用户级 AI 工具持久化目标；
- AgentShield 企业路线图镜像，涵盖包管理器加固、证据包溯源、策略导出、策略升级、车队路由及 GitHub Action 输出遥测；
- ECC Tools 路线图镜像，涵盖托管分析、车队摘要消费、证据路径查找、运行环境策略路由链接、托管升级裁判审计追踪、计费公告预检及生产环境 Marketplace 回读状态；
- 文档扩展、日语本地化、简体中文至日文（zh-CN to ja-JP）一致性修复，以及通过 TypeScript 6 和 Node 类型更新的依赖就绪；
- 面向 GitHub 发布文案、X（Twitter）、LinkedIn、文章大纲、Telegram/Hermes 交接、演示提示、合作伙伴/赞助商/演讲推广及审批门控式发布检查清单的发布配套材料。
- 受限的 Itô 技能分发，作为公开工作流预告，而非实时交易声明或 ECC Tools 与 Itô 所有权的合并。
- 一个发布 URL 账本，将已可访问的链接与需要等待插件标签/目录、视频上传及 ECC Tools 计费回读的链接分开。

## 为何重要

ECC 不再仅仅是 Claude Code 的一个插件或配置包。

该系统现在有了更清晰的结构：

- 可复用的技能（skills），而非一次性的提示词（prompts）
- 用于工作流纪律的钩子（hooks）和测试
- 基于 MCP 的文档、代码、浏览器自动化和研究访问
- 面向 Claude Code、Codex、OpenCode、Cursor 及相关工具的跨运行环境安装面
- Hermes 作为可选的聊天、定时任务、交接及日常工作路由操作员外壳

## 候选版本边界

这是一个候选版本（Release Candidate），而非最终的正式发布（GA）。

此版本包含的内容：

- 公开的 Hermes 部署文档
- 发布说明及发布配套材料
- 跨运行环境架构文档
- 面向脱敏操作员工作流的 Hermes 导入指南
- 关于队列状态、讨论状态、Linear 路线图覆盖、操作员仪表盘状态及供应链后续工作的发布就绪证据
- 预览包烟雾测试证据，证明公开包是在不包含私有 Hermes 状态的情况下组装的

本地保留的内容：

- 密钥、OAuth 令牌及 API 密钥
- 私有工作区导出
- 个人数据集
- 尚未脱敏的操作员特定自动化脚本
- 更深入的 CRM、财务及 Google Workspace 手册

## 升级步骤

1. 参阅 [rc.1 快速入门指南](quickstart.md)。
2. 阅读 [Hermes 部署指南](../../HERMES-SETUP.md)。
3. 查看[跨运行环境架构文档](../../architecture/cross-harness.md)。
4. 运行[可观测性就绪检查门控](../../architecture/observability-readiness.md)。
5. 在使用任何公告链接前，先查看[发布 URL 账本](release-url-ledger-2026-05-19.md)。
6. 从一条工作流跑道开始：工程、研究、内容或推广。
7. 仅将经过脱敏的操作员模式导入 ECC 技能。
8. 在发布打包和安装程序行为最终确定之前，将 `ecc2/` 视为 alpha 控制平面。

## 发布状态

GitHub 预发布版本和 npm `next` 包已上线：

- GitHub 预发布版本：
  <https://github.com/affaan-m/ECC/releases/tag/v2.0.0-rc.1>
- npm rc 包：
  <https://www.npmjs.com/package/ecc-universal/v/2.0.0-rc.1>

这仍是一个候选版本，而非正式发布声明。剩余的公开发布声明在以下条件满足前仍保持审批门控：Claude 插件标签/市场路径的验证回读、Codex 仓库市场或官方插件目录状态、视频上传 URL、ECC Tools 计费/原生支付就绪，以及最终对外文案。

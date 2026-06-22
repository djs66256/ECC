# X 平台帖子草稿 — ECC v2.0.0-rc.1

1/ ECC v2.0.0-rc.1 是迈向 2.0 方向的首个候选版本 (release candidate)。

该仓库正从一套 Claude Code 配置包转型为一个面向代理工作的元编排框架 (meta-harness)。

2/ 重要的划分：

ECC 是可复用的底层基础。
Hermes 是可在其上运行的 operator shell（操作员外壳）。

技能 (Skills)、钩子 (Hooks)、MCP 配置、规则和工作流包都存放在 ECC 中。

3/ 元编排框架之所以重要，是因为代理层正在分化。

Claude Code、Codex、OpenCode、Cursor、Gemini、Zed、Copilot 以及终端工作流都需要相似的基础操作原语：

- 上下文 (context)
- 工具 (tools)
- 记忆 (memory)
- 门控 (gates)
- 评估 (evaluation)
- 发布证据 (release evidence)
- 安全检查 (security checks)

4/ ECC 为这些原语提供了一种共享形态，而不是让每个工作流困在单一客户端内部。

使用你喜欢的编排框架。保持工作流层的可移植性。

5/ 自 v1.10.0 起，工作范围也扩展到了操作员层：

PR/issue/讨论审计、Linear 进度同步、发布证据、可观测性检查，以及生成的就绪度仪表盘。

6/ 安全态势也发生了变化。

Mini Shai-Hulud/TanStack 事件迫使建立了真正的供应链闭环：

- IOC (Indicator of Compromise) 扫描
- 无生命周期 CI 安装
- 安全公告源更新
- npm audit/签名检查
- AI 工具持久化目标

7/ rc.1 版本发布了公开部分：

- Hermes 安装指南
- 发布说明
- 发布检查清单
- 跨编排框架架构文档
- Hermes 导入指南
- preview-pack 烟雾测试门控
- X、LinkedIn 和文章草稿

8/ 同时还增加了 Itô 预测市场技能包 (Itô prediction-market skill pack) 的公开预告内容。

这与 ECC Tools 计费是分开的，Itô 仍然是一个独立的业务。

公开的技能包括：研究、比较、规划及风险审查。

9/ 重要边界：

不提供投资建议。
默认不开通实盘交易。
不包含私钥。
未经明确门控 API 访问，不进行任何 Itô 支持的调用。

首先是有用的工作流形态，其次是门控数据访问。

10/ 它不包含私有工作区状态。

无密钥。
无 OAuth 令牌。
无原始本地导出。
无个人数据集。

重点在于发布可复用的系统形态。

11/ 为什么 Hermes 很重要：

大多数代理系统在日常操作循环中失败。

它们可以编码，但无法将研究、内容、交接、提醒和执行整合到一个可衡量的界面上。

12/ ECC 提供了可复用层。

Hermes 提供了操作员 shell。

两者结合，让工作不再像是分散的聊天窗口，而更像是一个可以运行的系统。

13/ 这仍然是候选版本。

公开文档和可复用界面已准备好接受审查。

更深层的本地集成在清理完成前保持本地状态。GitHub 预发布版和 npm `next` 包已上线；插件、视频、计费和最终对外 URL 仍需通过审批门控。

14/ 从这里开始：

仓库：
<https://github.com/affaan-m/ECC>

Hermes x ECC 安装：
<https://github.com/affaan-m/ECC/blob/main/docs/HERMES-SETUP.md>

15/ 发布说明：
<https://github.com/affaan-m/ECC/blob/main/docs/releases/2.0.0-rc.1/release-notes.md>

Itô 技能包边界：
<https://github.com/affaan-m/ECC/blob/main/docs/releases/2.0.0-rc.1/ito-prediction-market-skill-pack.md>

URL 台账：
<https://github.com/affaan-m/ECC/blob/main/docs/releases/2.0.0-rc.1/release-url-ledger-2026-05-19.md>

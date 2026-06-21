# AgentShield 企业研究路线图 (AgentShield Enterprise Research Roadmap)

生成日期：2026-05-12；已使用 5 月 18 日 AgentShield fleet-ticket 和
Mini Shai-Hulud IOC 证据刷新。

本文是下一轮 AgentShield 企业迭代的规划产物。它不修改 AgentShield 代码。目标是将当前的扫描器、
策略门控 (policy gate)、语料库 (corpus) 和报告层转变为一个安全控制平面 (security control plane)，
供跨多个 harness 运行 AI 编码 agent 的团队使用。

## 已审阅证据 (Evidence Reviewed)

当前 AgentShield 仓库状态：

- AgentShield 检出在干净的 `main` 分支上。
- `README.md`、`API.md`、`package.json`、`.github/workflows/*` 以及
  `src/`/`tests/` 模块布局。
- 当前支持的用户界面：`agentshield scan`、`agentshield init`、
  `agentshield miniclaw start`、扫描器 JSON、MiniClaw API、GitHub Action、
  HTML、SARIF、markdown、终端和 JSON 报告。
- 当前企业级界面：策略包 (policy packs)、GitHub Action 策略执行、
  SARIF 策略违规、供应链溯源 (supply-chain provenance)、语料库基准 (corpus benchmark)、
  HTML 高管报告和异常生命周期审计 (exception lifecycle audit)。

来自官方 GitHub 仓库或 README 源的外部参考：

- [stablyai/orca](https://github.com/stablyai/orca)：多 agent IDE，
  工作树隔离 (worktree isolation)、实时 agent 状态、GitHub 集成、差异审查 (diff review) 和
  通知。
- [superset-sh/superset](https://github.com/superset-sh/superset)：AI agent
  编辑器，支持工作树编排 (worktree orchestration)、内置 diff 审查、工作区预设 (workspace presets)，
  以及通用 CLI-agent 兼容性。
- [standardagents/dmux](https://github.com/standardagents/dmux)：tmux/worktree
  多路复用器，包含生命周期钩子 (lifecycle hooks)、多 agent 启动、窗格可见性 (pane visibility) 和
  合并/PR 工作流。
- [jarrodwatts/claude-hud](https://github.com/jarrodwatts/claude-hud)：Claude
  Code 状态行、上下文健康度、工具活动、agent 追踪、待办
  进度、对话记录解析和使用遥测 (usage telemetry)。
- [stanford-iris-lab/meta-harness](https://github.com/stanford-iris-lab/meta-harness)：
  通过可重复任务、日志化的提议者交互 (proposer interactions)
  和已评估的脚手架变更 (scaffold changes) 进行 harness 优化。
- [greyhaven-ai/autocontext](https://github.com/greyhaven-ai/autocontext)：
  递归改进循环，包含追踪 (traces)、评分生成 (scored generations)、操作手册 (playbooks)、
  持久化知识 (persisted knowledge)、场景评估 (scenario evaluation) 和可选的生成追踪 (production traces)。
- [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)：
  自我改进技能、记忆、会话搜索、多平台网关、
  定时自动化、终端后端和轨迹生成 (trajectory generation)。
- [anthropics/claude-code](https://github.com/anthropics/claude-code)：
  终端、IDE、GitHub、插件、权限、MCP 和数据保留 (data-retention) 界面。
- [anomalyco/opencode](https://github.com/anomalyco/opencode)：供应商无关的
  开源编码 agent，包含构建/规划 agent、桌面 beta 版、
  客户端/服务器架构和 LSP 支持。
- [opencode-ai/opencode](https://github.com/opencode-ai/opencode)：较早的
  已归档的基于 Go 的终端 agent，包含会话、供应商、LSP、文件变更
  追踪、自定义命令和自动压缩。
- [zed-industries/zed](https://github.com/zed-industries/zed)：高性能
  多人编辑器，具有严格的许可/合规 CI 预期。
- [aidenybai/ghast](https://github.com/aidenybai/ghast)：基于 Ghostty 构建的原生终端
  多路复用器，包含工作区分组、分屏、拖放、
  通知和终端搜索。

本地 Claude Code 源码检查：

- 仅从私有 Claude Code 源码快照审阅了非机密的本地文件/模块结构。
- 观察到的相关界面：`tools/`、`utils/permissions/`、`utils/mcp/`、
  `utils/hooks/`、`utils/plugins/`、`types/permissions.ts`、
  `types/plugin.ts`、`remote/`、`tasks/`、`assistant/sessionHistory.ts`
  以及会话/历史工具。
- 未复制任何代码。结论是 AgentShield 应将权限、
  插件、MCP、钩子、远程会话、任务/subagent 活动和历史记录作为
  一级审计域 (first-class audit domains) 进行追踪，而不是将 `.claude/` 目录树视为唯一的
  事实来源。

## 当前 AgentShield 定位 (Current AgentShield Position)

AgentShield 已不仅仅是一个静态检查工具 (static lint tool)：

- 规则覆盖范围涵盖密钥、权限、钩子、MCP 服务器、agent 配置、
  提示注入 (prompt injection)、供应链 (supply chain)、污点分析 (taint analysis)、沙箱执行 (sandbox execution)、策略
  评估 (policy evaluation)、运行时修复/状态、语料库验证、MiniClaw 和 Opus
  分析。
- 报告可供人类和机器使用：终端、JSON、markdown、HTML、
  SARIF、扫描日志和 GitHub Action 输出。
- 企业级钩子已存在：策略包、异常元数据、过期/已过期
  异常报告、SARIF 代码扫描和 job-summary 输出。
- 准确性工作正在进行中：`runtimeConfidence`、模板/示例权重、
  docs-example 降级、已安装的 Claude 插件缓存置信度、
  钩子清单解析、误报审计指导以及语料库就绪度。
- 证据包 (evidence-pack) 消费现已达到供下游工具使用的一级标准：
  `agentshield evidence-pack inspect` 验证一个 bundle 并输出紧凑的
  JSON/文本摘要，包含报告得分、发现数量、运行时置信度、
  策略、基线、供应链、CI 上下文、修复建议和格式错误的
  工件错误。
- 车队级 (fleet-level) 证据包消费现已具备本地路由原语：
  `agentshield evidence-pack fleet <dirs...> [--json]` 将多个
  已检查的 bundle 聚合到就绪、安全阻断、策略审查、
  基线回归、供应链审查和无效路由类别中。
- ECC-Tools 现在在托管安全审查中使用该车队原语：
  `agentshield-evidence/fleet-summary.json` 将无效包、安全
  阻断项、策略审查、基线回归和供应链审查路由到
  托管发现结果中。

5 月 16 日更新：AgentShield PR #87 已合并，提交哈希为
`26bb44650663816d07180e0d20c1895e431a326c`。它将已安装的 Claude
插件缓存内容分类为 `runtimeConfidence: plugin-cache`，将非机密
插件缓存评分影响保持在 `0.5x`，避免降级仓库本地
非 Claude 的 `plugins/cache` 路径，并使插件缓存分类在
缓存的钩子实现可能显示为活跃 `hook-code` 之前生效。
AgentShield PR #88 已合并，提交哈希为
`65ed6e2a87545dc99d962b58413f49096a4d70ec`。它新增了
`agentshield evidence-pack inspect <dir> [--json]`，在回读
之前验证 bundle，汇总每个面向消费者的证据工件，并防止
格式错误但有效的 JSON 工件导致检查崩溃。
AgentShield PR #89 已合并，提交哈希为
`521ada9091bb6d818511ab8589ae675b920c106a`。它新增了
`agentshield evidence-pack fleet <dirs...> [--json]`，通过
检查路径验证每个包，聚合发现、策略、基线、供应链和
修复统计，并将每个包分配到确定性的车队路由。
AgentShield 提交 `840952a7a07f820f24081c43df656d7f7295f23b` 新增了
面向 Linear/operator 的车队审查工单负载，包含优先级、标签、
标题和 Markdown 正文。同一提交扩展了当前 Mini
Shai-Hulud/TanStack IOC 覆盖范围，涵盖集群内 Vault 端点以及
临时锁文件面包屑 (breadcrumb)，包含本地类型检查、lint、完整测试、
`git diff --check` 以及 GitHub CI/Self-Scan/Action-test 证据。

车队路由之后的下一步迭代不应默认为"添加更多正则规则"。
ECC-Tools 后续路由现在消费车队摘要，并在托管发现中展示
源证据路径，第一个跨 harness 策略切片
现在将 AgentShield 车队路由目标路径链接到 harness 所有者审查。
AgentShield 车队输出现在也会输出包含源证据路径
和面向所有者的建议的 `reviewItems`，以及已路由包的
复制就绪工单负载。更高的杠杆率举措是持久化的 operator 批准/回读
以及已路由车队发现的工作流自动化。

## 企业差距 (Enterprise Gaps)

### 1. 组织基线与漂移 (Organization Baselines And Drift)

企业买家需要知道一个仓库、团队或 agent 车队随时间推移是变得更安全
还是风险更高。AgentShield 拥有扫描日志和基线比较
模块，PR #63 现在通过 GitHub Action 输入、
输出、注释和 job-summary 证据暴露了这种漂移。PR #64 通过 `agentshield baseline write` 增加了
一级基线快照创建。剩余的
产品界面应使 CLI 漂移摘要、证据包和
面向所有者的差异 (deltas) 显式化。

目标能力：

- `agentshield baseline write --path .claude --output agentshield-baseline.json`
- `agentshield scan --baseline agentshield-baseline.json`
- 新增、已修复、未变更、已抑制和策略例外的发现结果的报告章节。
- GitHub Action 输出应发布"安全态势已改变"而不仅仅是
  一个时间点的评分。

### 2. 多 Harness 安全适配器 (Multi-Harness Security Adapters)

市场正在走向多个并行的 agent harness，而非单一工具。Orca、
Superset、dmux、OpenCode、Claude Code、Codex、Gemini、Zed 和终端
多路复用器都创造了不同的安全界面。

目标能力：

- 为 `claude-code`、`opencode`、`codex`、`gemini`、
  `zed`、`dmux`、`orca`、`superset` 和 `generic-terminal` 建立一个小型适配器注册表。
- 每个适配器声明配置路径、权限概念、插件界面、
  MCP/工具约定、历史/会话界面和 CI 证据。
- 报告输出按 harness 和置信度对发现结果分组，使模板/docs
  发现结果看起来不像活跃的运行时暴露。

### 3. 会话与工作树感知 (Session And Worktree Awareness)

原生工作树编排器 (Worktree-native orchestrators) 改变了风险模型。一个团队可以并行运行多个
agent，每个 agent 拥有自己的分支、shell、MCP 配置和本地状态。

目标能力：

- 可选的扫描元数据，包含分支、工作树路径、agent 名称、会话 ID、
  供应商和编排器。
- 一个扫描历史表，用于回答：哪个工作树引入了新的权限、
  哪个 agent 运行添加了有风险的 MCP、哪个分支放宽了策略、以及
  最终合并的分支是否修复了它。
- 一个紧凑的"安全 HUD"摘要，可供状态行、GitHub 检查和
  本地仪表板使用。

### 4. 面向买家和审计师的证据包 (Evidence Packs For Buyers And Auditors)

HTML 报告是当下正确的面向买家的产物；原生 PDF 已推迟。
更深层的需求是一个可移植的证据包，可以附加到审计、
安全审查和客户问卷中。

目标能力：

- `agentshield scan --evidence-pack out/agentshield-evidence`
- 包中包含 JSON 报告、HTML 报告、SARIF、策略评估、
  异常审计、基线差异、依赖/供应链摘要，以及一份简短的
  README 解释如何解读这些工件。
- 可选的编辑模式 (redaction mode)，用于隐藏密钥、本地路径、用户名和项目名称。

### 5. 回归语料库与参考集 (Regression Corpus And Reference Sets)

Meta-Harness 和 Autocontext 指向同一个教训：改进需要评分
场景、追踪和操作手册。AgentShield 已经拥有语料库基准，
但企业信任需要一个精心策划的参考集，用于误报、
漏报和策略回归。

目标能力：

- 版本化的场景测试夹具 (scenario fixtures)，用于关键规则、误报抑制、
  策略异常、模板/docs 示例、插件清单和钩子代码
  解析。
- 按类别划分的精确度/覆盖率报告，而不仅仅是总体就绪度。
- 一个"无准确度回归"门控，必须在发布前通过。
- 操作手册注释，说明抑制存在的原因以及何时应过期。

### 6. 修复工作流 (Remediation Workflow)

安全工具在能够将发现结果转化为可问责的工作而不淹没维护者时，
就达到了企业级水准。

目标能力：

- 一键式或 CLI 生成的修复分支，用于安全转换 (safe transforms)。
- 策略评论按所有者和风险对发现结果分组，而不是按文件
  顺序。
- GitHub App 支持检查运行注释、问题上限、Linear 同步和
  延迟积压导出 (deferred backlog export)。
- 发现指纹 (finding fingerprints) 可避免跨重复扫描产生重复问题。

### 7. 威胁情报与包信誉 (Threat Intelligence And Package Reputation)

Agent 安全性取决于 MCP 包、插件仓库、操作 bundle
和快速变化的 CLI 生态系统。静态检查需要一个持续维护的外部
信誉层。

目标能力：

- 一个本地优先的威胁情报缓存，用于已知的 MCP/包风险、CVE、恶意软件
  包名称、可疑安装脚本、可变的 git 依赖项和
  已知的安全包。
- 离线确定性模式仍然可用。
- 在线增强是可选的，并为每个外部声明生成清晰的溯源记录。

### 8. 商业与团队控制 (Commercial And Team Controls)

AgentShield 已概念性地连接到 ECC Tools GitHub App。
原生 GitHub 支付使产品路径更加具体：免费的本地扫描、
付费的组织策略门控、付费的证据包和付费的漂移/历史记录。

目标能力：

- 分层的 GitHub App 检查：免费静态扫描、付费组织策略执行、
  付费证据包、付费历史漂移和付费深度分析。
- 策略所有者和异常审批人的席位/团队映射。
- 与 ECC-Tools 共享的计费就绪检查，确保支付状态不会静默改变
  执行行为。

## 推荐的构建顺序 (Recommended Build Order)

### 切片 1：基线漂移 MVP (Baseline Drift MVP)

实现最小的企业控制平面原语：将本次扫描与
上次接受的基线进行比较。

产物：

- 基线 JSON schema。
- 基线写入器和比较器。
- 新增、已修复、未变更发现结果的终端和 JSON 报告章节。
- 覆盖稳定指纹、已修复发现、新发现和策略
  异常结转的测试。

为什么第一：

- 它复用了现有的扫描输出。
- 它同时提升了 CLI、GitHub Action 和 GitHub App 的价值。
- 它不需要托管服务。

### 切片 2：证据包 Bundle (Evidence Pack Bundle)

将现有的机器可读和人类可读报告打包成可移植的审计工件。

产物：

- `--evidence-pack <dir>` CLI 标志。
- 经过编辑的 bundle README。
- HTML、JSON、SARIF、策略、异常和基线差异文件。
- 测试文件布局、编辑功能和确定性输出名称。

为什么第二：

- 它将现有的报告工作转化为买家就绪的证明。
- 它在推迟原生 PDF 的同时，仍然满足审计交接需求。

### 切片 3：Harness 适配器注册表 (Harness Adapter Registry)

使 harness 支持显式化而非隐式化。

产物：

- 针对 Claude Code、OpenCode、Codex、Gemini、dmux、通用
  终端和项目本地模板的适配器元数据。
- 发现输出，报告哪些适配器匹配以及原因。
- 按适配器分组的报告。
- 使用每个适配器的测试夹具目录进行测试。

为什么第三：

- 它使 AgentShield 与 ECC 的 harness 无关的定位保持一致。
- 它为未来的 Zed、Orca、Superset 和 Hermes 集成创造了稳定的界面，
  而不必假设所有 harness 都共享 Claude 的配置模型。

### 切片 4：语料库准确度门控 (Corpus Accuracy Gate)

将语料库从基准提升为发布门控。

产物：

- 按类别的语料库报告。
- 必要的类别阈值。
- 已知误报抑制的回归快照。
- 发布清单条目，要求在发布前确认语料库就绪。

为什么第四：

- 它防止企业信誉随着规则扩展而下降。
- 它为后续的 Meta-Harness/Autocontext 风格改进循环
  创建了持久的路径。

### 切片 5：GitHub App 与 Linear 同步连接 (GitHub App And Linear Sync Wiring)

将 AgentShield 发现结果连接到 ECC-Tools 后续路由。

产物：

- 与 ECC-Tools 问题上限兼容的发现指纹。
- 面向基线漂移和策略违规的 Linear 就绪积压导出。
- 按所有者/风险分组检查运行注释。
- 测试确保重复扫描不会产生重复的垃圾问题。

为什么第五：

- 它需要切片 1 中的基线/指纹工作。
- 它是从本地 CLI 到付费团队工作流的桥梁。

## 本迭代的非目标 (Non-Goals For This Iteration)

- 原生 PDF 生成，除非买家/合规工作流明确要求
  生成 PDF 而非 HTML 加打印为 PDF。
- 在本地基线/证据/指纹契约稳定之前建成托管仪表板。
- 在确定性语料库门控和参考追踪存在之前进行微调或模型训练。
- 对风险发现进行广泛的自动代码重写，除非有明确、
  可审查的转换和测试。

## 验收门控 (Acceptance Gates)

AgentShield 企业迭代在满足以下条件之前不算完成：

- 从 AgentShield 仓库根目录本地运行 `npm run typecheck`、`npm run lint`、`npm test` 和 `npm run build`
  全部通过。
- 已构建的 CLI 冒烟测试覆盖新的标志或报告模式。
- GitHub Action 自测覆盖新的 CI 可见输出。
- 文档分别命名免费/本地路径和付费/团队路径。
- 运行时置信度变更包含实时扫描证据，证明低置信度
  的插件/包界面保持可见而非被抑制。
- 该功能产生的证据具有足够的确定性，可用于 CI 差异比较。
- ECC-Tools 能够消费发现指纹或积压导出，而不超出
  GitHub/Linear 对象上限。
- GA 路线图和 Linear 项目状态链接到已合并的 AgentShield PR。

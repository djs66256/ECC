# 跨 Harness 架构 (Cross-Harness Architecture)

ECC 是可复用的工作流层。Harness 是执行面 (execution surfaces)。

目标是将 agentic 工作的持久化部分集中在一个仓库中：

- skills
- rules 和 instructions
- hooks（在 harness 支持的情况下）
- MCP 配置
- 安装清单
- 会话与编排模式

Claude Code、Codex、OpenCode、Cursor、Gemini 以及未来的 harness 应当在外围适配这些资产，而不是为每个工具重新设计工作流模型。

有关面向操作者的支持矩阵和评分卡工作流，请参阅
[Harness 适配器合规矩阵](harness-adapter-compliance.md)。
有关全栈平台框架和产品集成循环，请参阅
[ECC 平台价值循环](platform-value-loop.md)。

## 可移植性模型 (Portability Model)

| 面 (Surface) | 共享源头 | Harness 适配器 | 当前状态 |
|---------|---------------|-----------------|----------------|
| Skills | `skills/*/SKILL.md` | Claude plugin、Codex plugin、`.agents/skills`、Cursor skill 副本、OpenCode plugin/config | 支持，带 harness 特定打包 |
| Rules 和 instructions | `rules/`、`AGENTS.md`、翻译文档 | Claude rules install、Codex `AGENTS.md`、Cursor rules、OpenCode instructions | 支持，但各 harness 间不完全一致 |
| Hooks | `hooks/hooks.json`、`scripts/hooks/` | Claude 原生 hooks、OpenCode plugin events、Cursor hook adapter | Claude/OpenCode/Cursor 使用 hook 支持；Codex 使用 instruction 支持 |
| MCPs | `.mcp.json`、`mcp-configs/` | 各 harness 原生 MCP 配置导入 | 在 harness 暴露 MCP 的情况下支持 |
| Commands | `commands/`、CLI 脚本 | Claude 斜杠命令、兼容性 shim、CLI 入口点 | 支持，但命令语义各不相同 |
| 会话 | `ecc2/`、session adapters、编排脚本 | TUI/daemon、tmux/worktree 编排、harness 特定运行器 | Alpha 阶段 |

## 不变的部分 (What Travels Unchanged)

`SKILL.md` 是移植性最强的单元。

一个好的 ECC skill 应当：

- 使用包含 `name`、`description` 和 `origin` 的 YAML frontmatter
- 描述何时使用该 skill
- 声明所需的工具或连接器，但不要嵌入机密信息
- 保持示例相对于仓库或通用化
- 除非章节已明确标注，否则避免仅针对特定 harness 的命令假设

同一个源头 skill 可以安装到多个 harness，因为它主要是指令、约束和工作流形态。

## 需要适配的部分 (What Gets Adapted)

每个 harness 的加载和执行行为不同：

- Claude Code 加载插件资产，具有原生 hook 执行能力。
- Codex 读取 `AGENTS.md`、plugin 元数据、skills 和 MCP 配置，但 hook 对等性 (hook parity) 通过 instruction 驱动。
- OpenCode 拥有 plugin/event 系统，可通过适配器层复用 ECC hook 逻辑。
- Cursor 使用自己的 rule 和 hook 布局，因此 ECC 在 `.cursor/` 下维护经过翻译的面。
- Gemini 支持以安装/指令为导向，应视为兼容性面，而非完全的 hook 对等性。

适配器应保持轻量。共享行为应放在 `skills/`、`rules/`、`hooks/`、`scripts/` 和 `mcp-configs/` 中。

## Hermes 边界 (Hermes Boundary)

Hermes 不是公开的 ECC 运行时。

Hermes 是一个操作者 shell，可以消费 ECC 资产：

- 将选定的 ECC skill 导入 Hermes skills 目录
- 使用 ECC MCP 约定进行工具访问
- 通过可复用的 ECC 模式路由聊天、CLI、定时任务和交接工作流
- 将重复的本地操作者工作提炼回经过脱敏的 ECC skill

公开仓库应发布可复用的模式，而非本地的 Hermes 状态。

应当发布：

- 经过脱敏的设置文档
- 相对于仓库的演示提示
- 通用操作者 skill
- 不依赖私有凭据的示例

不应当发布：

- OAuth 令牌或 API 密钥
- 原始的 `~/.hermes` 导出
- 个人工作空间记忆
- 私有数据集
- 未经审查的纯本地自动化包

## 实操示例 (Worked Example)

使用 `skills/hermes-imports/SKILL.md` 作为跨 harness 的同一 skill 源。

工作流如下：

1. 在 `skills/hermes-imports/SKILL.md` 中一次性编写持久化行为。
2. 将机密信息、本地路径和原始操作者记忆排除在 skill 之外。
3. 让每个 harness 适配该 skill 的加载方式。
4. 分别测试源头 skill 和面向 harness 的元数据。

Claude Code 通过 Claude 插件面获取该 skill，并可原生执行相关 hook。

Codex 读取仓库指令、`.codex-plugin/plugin.json` 和 MCP 参考配置。相同的 skill 源仍然描述了工作流，但 hook 对等性通过 instruction 驱动——除非 Codex 添加原生 hook 面。

OpenCode 通过 OpenCode 包/插件面获取该 skill。事件处理可通过适配器层复用 ECC hook 逻辑，而 skill 文本保持不变。

如果一项变更需要编辑同一工作流的三个 harness 副本，说明共享源头放错了位置。应将工作流放回 `skills/`，然后仅在 harness 边缘适配加载、事件形态或命令路由。

## 当前与未来 (Today vs Later)

目前已支持：

- `skills/` 中的共享 skill 源
- Claude Code 插件打包
- Codex 插件元数据和 MCP 参考配置
- OpenCode 包/插件面
- Cursor 适配的 rules、hooks 和 skills
- `ecc2/` 作为 Alpha 阶段的 Rust 控制平面

仍在成熟中：

- 所有 harness 间的精确 hook 对等性
- 自动化 skill 同步到 Hermes
- `ecc2/` 的发布打包
- 跨 harness 会话恢复语义
- 更深入的记忆和操作者规划层
- 完整平台循环——外部产品将 skill 包、门控 API、评估和案例研究贡献回 ECC

## 新工作的规则 (Rule For New Work)

添加工作流时，先将持久化行为放在 ECC 中。

仅将以下内容放在 harness 特定文件中：

- 加载共享资产
- 适配事件形态
- 映射命令名称
- 处理平台限制

如果一个工作流仅适用于某个 harness，请直接记录该边界。

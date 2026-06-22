---
translated_from: the-longform-guide.md
translated_at: 2026-06-22
---

# Claude Code 万能长篇指南 (The Longform Guide to Everything Claude Code)

![Header: The Longform Guide to Everything Claude Code](../assets/images/longform/01-header.png)

---

> **前置条件**: 本指南建立在 [Claude Code 万能短篇指南](./the-shortform-guide.md) 的基础上。如果你尚未配置好技能 (skill)、钩子 (hook)、子代理 (subagent)、MCP 和插件 (plugin)，请先阅读短篇指南。

![Reference to Shorthand Guide](../assets/images/longform/02-shortform-reference.png)
*短篇指南——请先阅读*

在短篇指南中，我介绍了基本配置：构成高效 Claude Code 工作流 (workflow) 支柱的技能 (skill) 和命令 (command)、钩子 (hook)、子代理 (subagent)、MCP、插件 (plugin) 以及配置模式 (pattern)。那是安装指南和基础设施。

这篇长篇指南深入探讨了将高效会话与低效会话区分开来的技术。如果你还没有阅读短篇指南，请返回并先完成配置。接下来的内容假设技能、代理、钩子和 MCP 已经配置完毕并正常运行。

本指南的核心主题包括：令牌经济 (token economics)、记忆持久化 (memory persistence)、验证模式 (validation patterns)、并行化策略 (parallelization strategies) 以及构建可复用工作流的复利效应。这些是我在 10 多个月的日常使用中总结出的模式，它们决定了是在第一小时内就因上下文 (context) 衰退而苦恼，还是维持数小时的高效会话。

短篇和长篇指南中涵盖的所有内容都可以在 GitHub 上找到: `github.com/affaan-m/everything-claude-code`

---

## 技巧与窍门

### 部分 MCP 是可替代的，能释放你的上下文窗口 (Context Window)

对于版本控制 (GitHub)、数据库 (Supabase)、部署 (Vercel、Railway) 等 MCP——这些平台大多已经拥有强大的 CLI，而 MCP 本质上只是对这些 CLI 的封装。MCP 是一个不错的封装器，但它是有代价的。

为了让 CLI 更像 MCP 那样工作（而无需真正使用 MCP 及其带来的上下文窗口缩减），可以考虑将功能打包到技能 (skill) 和命令 (command) 中。提取 MCP 暴露的那些简化操作的工 (tool) 具，并将它们转化为命令。

例如：与其一直保持 GitHub MCP 加载状态，不如创建一个 `/gh-pr` 命令来封装带首选选项的 `gh pr create`。与其让 Supabase MCP 消耗上下文，不如创建直接使用 Supabase CLI 的技能。

通过懒加载 (lazy loading)，上下文窗口问题已基本解决。但令牌使用量和成本问题并未以同样方式解决。CLI + 技能的方法仍然是一种令牌优化手段。

---

## 重要事项

### 上下文与记忆管理

对于跨会话的记忆共享，最佳方案是创建一个技能或命令，用于汇总进度、进行检查，然后将其保存到 `.claude` 文件夹中的一个 `.tmp` 文件中，并在会话期间持续追加。第二天你可以将其作为上下文使用并继续工作，为每个会话创建新文件，这样就不会用旧上下文污染新工作。

![Session Storage File Tree](../assets/images/longform/03-session-storage.png)
*会话存储示例 -> <https://github.com/affaan-m/everything-claude-code/tree/main/examples/sessions>*

Claude 会创建一个汇总当前状态的文件。查看它，必要时提出修改意见，然后重新开始。对于新对话，只需提供文件路径即可。这在超出上下文限制且需要维持复杂工作时尤其有用。这些文件应包含：
- 哪些方法有效（可通过证据验证）
- 哪些方法已尝试但无效
- 哪些方法尚未尝试以及下一步该做什么

**策略性地清理上下文 (Context)：**

当计划就绪并清空上下文后（现在 Claude Code 的规划模式中已有默认选项），你可以基于计划开展工作。当你积累了太多与执行不再相关的探索性上下文时，这很有用。对于策略性压缩，请禁用自动压缩。在逻辑间隔处手动压缩，或创建一个技能代你完成。

**进阶：动态系统提示注入 (Dynamic System Prompt Injection)**

我采用的一个模式：与其把所有内容都放在 CLAUDE.md（用户范围）或 `.claude/rules/`（项目范围）中让每个会话都加载，不如使用 CLI 标志 (flag) 来动态注入上下文。

```bash
claude --system-prompt "$(cat memory.md)"
```

这样可以更精确地控制在何时加载何种上下文。系统提示 (system prompt) 内容的优先级高于用户消息，用户消息的优先级又高于工具结果。

**实际配置：**

```bash
# 日常开发
alias claude-dev='claude --system-prompt "$(cat ~/.claude/contexts/dev.md)"'

# PR 审查模式
alias claude-review='claude --system-prompt "$(cat ~/.claude/contexts/review.md)"'

# 研究/探索模式
alias claude-research='claude --system-prompt "$(cat ~/.claude/contexts/research.md)"'
```

**进阶：记忆持久化钩子 (Memory Persistence Hooks)**

大多数人不了解的与记忆相关的钩子：

- **PreCompact Hook**：在上下文压缩发生之前，将重要状态保存到文件中
- **Stop Hook（会话结束）**：在会话结束时，将学习内容持久化到文件中
- **SessionStart Hook**：在新会话中，自动加载先前的上下文

我已经创建了这些钩子，它们在仓库的 `github.com/affaan-m/everything-claude-code/tree/main/hooks/memory-persistence` 目录下

---

### 持续学习 / 记忆 (Continuous Learning / Memory)

你需要反复重复某个提示词，而 Claude 卡在了同一个问题上，或者给出了你之前听过的回答——这些模式需要被添加到技能中。

**问题：** 浪费令牌、浪费上下文、浪费时间。

**解决方案：** 当 Claude Code 发现非琐碎的内容时——一个调试技术、一个变通方法、一个项目特有的模式——将此信息保存为一个新技能。下次类似问题出现时，该技能会自动加载。

我创建了一个实现此功能的持续学习技能：`github.com/affaan-m/everything-claude-code/tree/main/skills/continuous-learning`

**为什么是 Stop Hook（而非 UserPromptSubmit）：**

关键设计决策是使用 **Stop hook** 而不是 UserPromptSubmit。UserPromptSubmit 会在每条消息时触发——为每个提示词增加延迟。Stop 只在会话结束时触发一次——轻量且不会在会话期间拖慢你。

---

### 令牌优化 (Token Optimization)

**首要策略：子代理架构 (Subagent Architecture)**

优化你使用的工具，以及子代理架构——该架构旨在将任务委托给足以胜任的最廉价模型。

**模型选择快速参考：**

![Model Selection Table](../assets/images/longform/04-model-selection.png)
*各种常见任务中子代理的假设性配置及选择背后的推理*

| 任务类型            | 模型   | 原因                                            |
| ------------------- | ------ | ------------------------------------------------ |
| 探索/搜索           | Haiku  | 快速、廉价，对于查找文件来说足够好              |
| 简单编辑            | Haiku  | 单文件更改，指令清晰                            |
| 多文件实现          | Sonnet | 编码的最佳平衡                                  |
| 复杂架构            | Opus   | 需要深度推理                                    |
| PR 审查             | Sonnet | 能理解上下文，捕捉细微之处                      |
| 安全分析            | Opus   | 不能冒错过漏洞的风险                            |
| 文档编写            | Haiku  | 结构简单                                        |
| 复杂 Bug 调试       | Opus   | 需要在脑海中保持整个系统                        |

90% 的编码任务默认使用 Sonnet。当首次尝试失败、任务涉及 5+ 个文件、架构决策或安全关键代码时，升级到 Opus。

**价格参考：**

![Claude Model Pricing](../assets/images/longform/05-pricing-table.png)
*来源: <https://platform.claude.com/docs/en/about-claude/pricing>*

**工具特定优化：**

用 mgrep 替换 grep——与传统 grep 或 ripgrep 相比，平均减少约 50% 的令牌：

![mgrep Benchmark](../assets/images/longform/06-mgrep-benchmark.png)
*在我们的 50 项任务基准测试中，mgrep + Claude Code 相比基于 grep 的工作流，使用了约 2 倍的令牌减少，且质量评分相似或更优。来源: mgrep by @mixedbread-ai*

**模块化代码库的益处：**

拥有更模块化的代码库——主要文件只有几百行而非数千行——既有助于令牌优化成本，也有助于一次性正确完成任务。

---

### 验证循环与评估 (Validation Loops and Evals)

**基准测试工作流 (Benchmarking Workflow)：**

在有技能和没有技能的情况下请求相同的内容，然后检查输出差异：

分叉 (fork) 对话，在其中一份中不带技能启动一个新的工作树 (worktree)，最后进行差异比较，查看记录了什么。

**评估模式类型 (Eval Pattern Types)：**

- **基于检查点的评估 (Checkpoint-based Evals)**：设置明确的检查点，根据定义的准则进行验证，在继续之前修正
- **持续评估 (Continuous Evals)**：每 N 分钟或在重大更改后运行，包括完整测试套件 + 代码检查

**关键指标：**

```
pass@k: k 次尝试中至少有一次成功
        k=1: 70%  k=3: 91%  k=5: 97%

pass^k: 所有 k 次尝试都必须成功
        k=1: 70%  k=3: 34%  k=5: 17%
```

当只需要能工作时使用 **pass@k**。当需要一致性时使用 **pass^k**。

---

## 并行化 (PARALLELIZATION)

在多 Claude 终端的设置中分叉对话时，确保分叉和原始对话中操作的范围都有明确定义。在代码更改方面，尽量减少重叠。

**我偏好的模式：**

主对话用于代码更改，分叉用于关于代码库和当前状态的问题，或关于外部服务的研究。

**关于任意终端数量：**

![Boris on Parallel Terminals](../assets/images/longform/07-boris-parallel.png)
*Boris (Anthropic) 关于运行多个 Claude 实例 (instance) 的讨论*

Boris 有一些关于并行化的技巧。他建议了诸如本地运行 5 个 Claude 实例和上游运行 5 个实例之类的方法。我不建议随意设定终端数量。添加一个终端应该源于真正的需求。

你的目标应该是：**用最小可行的并行化量完成多少工作。**

**并行实例的 Git Worktree：**

```bash
# 为并行工作创建工作树
git worktree add ../project-feature-a feature-a
git worktree add ../project-feature-b feature-b
git worktree add ../project-refactor refactor-branch

# 每个工作树分配一个 Claude 实例
cd ../project-feature-a && claude
```

当你开始扩展你的实例，并且有多个 Claude 实例在相互重叠的代码上工作时，你必须使用 git worktree，并为每个实例制定一个非常明确的计划。使用 `/rename <name here>` 为所有对话命名。

![Two Terminal Setup](../assets/images/longform/08-two-terminals.png)
*初始配置：左侧终端用于编码，右侧终端用于提问——使用 /rename 和 /fork*

**级联方法 (Cascade Method)：**

运行多个 Claude Code 实例时，采用"级联 (cascade)"模式进行组织：

- 在右侧新标签页中打开新任务
- 从左到右处理，从最旧到最新
- 同时最多聚焦 3-4 个任务

---

## 基础工作 (FUNDAMENTALS)

**双实例启动模式：**

对于我自己的工作流管理，我喜欢用 2 个打开的 Claude 实例来启动一个空仓库。

**实例 1: Scaffolding Agent（脚手架代理）**
- 搭建脚手架和基础
- 创建项目结构
- 配置设置（CLAUDE.md、rules、agents）

**实例 2: Deep Research Agent（深度研究代理）**
- 连接你所有服务，进行网络搜索
- 生成详细的 PRD
- 创建架构 mermaid 图
- 收集带有实际文档片段的参考资料

**llms.txt 模式：**

如果存在的话，在许多文档引用中，访问文档页面后在其后面加上 `/llms.txt`，可以找到一个 `llms.txt`。这会为你提供文档的干净、针对 LLM 优化过的版本。

**理念：构建可复用的模式**

来自 @omarsar0："早期，我花时间构建可复用的工作流/模式。构建过程很繁琐，但随着模型和代理框架的发展，这会产生巨大的复利效应。"

**值得投资的领域：**

- 子代理 (Subagent)
- 技能 (Skill)
- 命令 (Command)
- 规划模式 (Planning patterns)
- MCP 工具 (MCP tools)
- 上下文工程模式 (Context engineering patterns)

---

## 代理与子代理的最佳实践 (Agent and Sub-Agent Best Practices)

**子代理上下文问题 (Sub-Agent Context Problem)：**

子代理的存在是为了通过返回摘要而非倾泻所有内容来节省上下文。然而，编排器 (orchestrator) 拥有子代理所缺失的语义上下文。子代理只知道实际查询，不知道请求背后的目的。

**迭代检索模式 (Iterative Retrieval Pattern)：**

1. 编排器评估每个子代理的返回结果
2. 在接受之前提出追问
3. 子代理返回源头，获取答案，返回
4. 循环直到足够为止（最多 3 轮）

**关键：** 不仅传递查询，还要传递目的上下文。

**带顺序阶段的编排器 (Orchestrator with Sequential Phases)：**

```markdown
阶段 1: 研究 (使用 Explore agent) → research-summary.md
阶段 2: 规划 (使用 planner agent) → plan.md
阶段 3: 实现 (使用 tdd-guide agent) → 代码更改
阶段 4: 审查 (使用 code-reviewer agent) → review-comments.md
阶段 5: 验证 (必要时使用 build-error-resolver) → 完成或循环
```

**关键规则：**

1. 每个代理接收一个明确的输入并产生一个明确的输出
2. 输出成为下一阶段的输入
3. 绝不跳过阶段
4. 在代理之间使用 `/clear`
5. 将中间输出保存在文件中

---

## 趣味内容 / 非关键但有趣的技巧

### 自定义状态栏 (Custom Status Line)

使用 `/statusline` 进行设置——Claude 会说没有人设置过，但它会为你设置并询问你想要什么内容。

另见：ccstatusline（用于自定义 Claude Code 状态栏的社区项目）

### 语音转录 (Voice Transcription)

用你的声音与 Claude Code 交流。对许多人来说比打字更快。

- Mac 上的 superwhisper、MacWhisper
- 即使有转录错误，Claude 也能理解意图

### 终端别名 (Terminal Aliases)

```bash
alias c='claude'
alias gb='github'
alias co='code'
alias q='cd ~/Desktop/projects'
```

---

## 里程碑

![25k+ GitHub Stars](../assets/images/longform/09-25k-stars.png)
*不到一周获得 25,000+ GitHub 星标*

---

## 资源

**代理编排 (Agent Orchestration)：**

- claude-flow — 社区构建的企业级编排平台，拥有 54+ 个专用代理

**自我完善的记忆 (Self-Improving Memory)：**

- 查看本仓库中的 `skills/continuous-learning/`
- rlancemartin.github.io/2025/12/01/claude_diary/ - 会话反思模式

**系统提示词参考 (System Prompts Reference)：**

- system-prompts-and-models-of-ai-tools — AI 系统提示词的社区合集（110k+ 星标）

**官方资源：**

- Anthropic Academy: anthropic.skilljar.com

---

## 参考资料

- [Anthropic: 为 AI 代理揭开评估的神秘面纱](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [YK: 32 个 Claude Code 技巧](https://agenticcoding.substack.com/p/32-claude-code-tips-from-basics-to)
- [RLanceMartin: 会话反思模式](https://rlancemartin.github.io/2025/12/01/claude_diary/)
- @PerceptualPeak: 子代理上下文协商
- @menhguin: 代理抽象层级列表
- @omarsar0: 复利效应哲学

---

*两份指南中涵盖的所有内容均可在 GitHub 上的 [everything-claude-code](https://github.com/affaan-m/everything-claude-code) 获取*

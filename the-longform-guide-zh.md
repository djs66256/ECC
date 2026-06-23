# Everything Claude Code 长篇指南 (The Longform Guide to Everything Claude Code)

![Header: The Longform Guide to Everything Claude Code](./assets/images/longform/01-header.png)

---

> **前置条件**：本指南建立在 [Everything Claude Code 速查指南 (The Shorthand Guide to Everything Claude Code)](./the-shortform-guide.md) 的基础上。如果尚未配置技能（skills）、钩子（hooks）、子代理（subagents）、MCP 和插件（plugins），请先阅读速查指南。

![Reference to Shorthand Guide](./assets/images/longform/02-shortform-reference.png)
*速查指南（The Shorthand Guide）—— 请先阅读*

在速查指南中，我讲解了基础配置：技能和命令、钩子、子代理、MCP、插件以及构成有效 Claude Code 工作流支柱的配置模式。那是配置指南和基础架构。

本长篇指南将深入探讨那些区分高效会话与低效会话的技巧。如果你尚未阅读速查指南，请先返回并完成配置。以下内容假设你已配置并运行了技能、代理、钩子和 MCP。

这里的主题包括：令牌经济学（token economics）、内存持久化（memory persistence）、验证模式（verification patterns）、并行化策略（parallelization strategies）以及构建可复用工作流的复利效应。这些是我经过 10 个多月日常使用后提炼出的模式，它们决定了你是会在第一小时内就受困于上下文腐烂（context rot），还是能保持高效会话数小时之久。

速查指南和长篇指南涵盖的所有内容均可从 GitHub 获取：`github.com/affaan-m/everything-claude-code`

---

## 提示与技巧 (Tips and Tricks)

### 部分 MCP 是可替代的，可释放你的上下文窗口

对于版本控制（GitHub）、数据库（Supabase）、部署（Vercel、Railway）等 MCP——这些平台大多已有强大的命令行工具（CLI），MCP 本质上只是在封装它们。MCP 是一个不错的封装，但有其代价。

要让 CLI 更像 MCP 那样工作，同时又不实际使用 MCP（以及随之而来的上下文窗口缩减），可以考虑将功能打包到技能和命令中。剥离 MCP 暴露的那些让事情变得简单的工具，将其转化为命令。

例如：与其始终加载 GitHub MCP，不如创建一个 `/gh-pr` 命令，用你偏好的选项封装 `gh pr create`。与其让 Supabase MCP 消耗上下文，不如创建直接使用 Supabase CLI 的技能。

通过懒加载（lazy loading），上下文窗口问题基本得到解决。但令牌使用量和成本并不能以同样的方式解决。CLI 加技能的方法仍然是一种令牌优化手段。

---

## 重要内容 (IMPORTANT STUFF)

### 上下文与内存管理 (Context and Memory Management)

要在会话之间共享内存（memory），最佳方案是创建一个技能或命令，用于总结并检查进度，然后保存到 `.claude` 文件夹中的 `.tmp` 文件，并在整个会话期间持续追加内容。第二天可以用它作为上下文，从上次结束的地方继续工作。为每个会话创建新文件，以免将旧上下文污染到新工作中。

![Session Storage File Tree](./assets/images/longform/03-session-storage.png)
*会话存储示例 -> <https://github.com/affaan-m/everything-claude-code/tree/main/examples/sessions>*

Claude 会创建一个文件来总结当前状态。审阅它，如果需要编辑就提出要求，然后重新开始。对于新的对话，只需提供文件路径。当达到上下文限制需要继续复杂工作时，这尤其有用。这些文件应包含：
- 哪些方法有效（附有可验证的证据）
- 哪些方法尝试过但未能成功
- 哪些方法尚未尝试以及还有哪些工作要做

**策略性地清除上下文 (Clearing Context Strategically)：**

一旦你的计划确定并清除了上下文（现在 Claude Code 的计划模式中默认选项），你就可以按照计划工作了。当你积累了大量与执行不再相关的探索上下文时，这非常有用。对于策略性压缩，请禁用自动压缩（auto compact）。在逻辑间隔处手动压缩，或创建一个为你执行此操作的技能。

**进阶：动态系统提示注入 (Advanced: Dynamic System Prompt Injection)**

我发现的一个模式：与其把所有内容都放在每次会话都会加载的 `CLAUDE.md`（用户作用域）或 `.claude/rules/`（项目作用域）中，不如使用 CLI 标志来动态注入上下文。

```bash
claude --system-prompt "$(cat memory.md)"
```

这样可以更精准地控制上下文何时加载。系统提示内容具有高于用户消息的优先级，用户消息又高于工具结果。

**实际配置 (Practical setup)：**

```bash
# Daily development
alias claude-dev='claude --system-prompt "$(cat ~/.claude/contexts/dev.md)"'

# PR review mode
alias claude-review='claude --system-prompt "$(cat ~/.claude/contexts/review.md)"'

# Research/exploration mode
alias claude-research='claude --system-prompt "$(cat ~/.claude/contexts/research.md)"'
```

**进阶：内存持久化钩子 (Advanced: Memory Persistence Hooks)**

有一些大多数人不知道的钩子可以帮助管理内存：

- **PreCompact 钩子 (PreCompact Hook)**：在上下文压缩发生之前，将重要状态保存到文件
- **Stop 钩子（会话结束）(Stop Hook, Session End)**：会话结束时，将学到的知识持久化到文件
- **SessionStart 钩子 (SessionStart Hook)**：新会话开始时，自动加载之前的上下文

我已经构建了这些钩子，它们位于仓库中：`github.com/affaan-m/everything-claude-code/tree/main/hooks/memory-persistence`

---

### 持续学习 / 记忆 (Continuous Learning / Memory)

如果某个提示你不得不重复多次，而 Claude 遇到了同样的问题或给出了你之前听过的响应——这些模式必须追加到技能中。

**问题所在 (The Problem)：** 浪费令牌、浪费上下文、浪费时间。

**解决方案 (The Solution)：** 当 Claude Code 发现非琐碎的内容时——一个调试技巧、一种变通方案、某种项目特定的模式——它会将该知识保存为新的技能。下次遇到类似问题时，该技能会自动加载。

我已经构建了一个实现此功能的持续学习技能：`github.com/affaan-m/everything-claude-code/tree/main/skills/continuous-learning`

**为什么选择 Stop 钩子（而非 UserPromptSubmit）：**

关键的设计决策是使用 **Stop 钩子**而非 UserPromptSubmit。UserPromptSubmit 会在每条消息上运行——给每个提示增加延迟。Stop 仅在会话结束时运行一次——轻量级，不会在会话期间拖慢你。

---

### 令牌优化 (Token Optimization)

**主要策略：子代理架构 (Primary Strategy: Subagent Architecture)**

优化你使用的工具以及子代理架构，设计原则是委派给足够完成任务的最便宜的模型。

**模型选择快速参考 (Model Selection Quick Reference)：**

![Model Selection Table](./assets/images/longform/04-model-selection.png)
*子代理在各种常见任务上的假设配置以及选择背后的理由*

| 任务类型 (Task Type)        | 模型 (Model) | 原因 (Why)                                  |
| ---------------------------- | ------------- | -------------------------------------------- |
| 探索 / 搜索                  | Haiku         | 快速、便宜，查找文件足够好                    |
| 简单编辑                     | Haiku         | 单文件变更，指令清晰                          |
| 多文件实现                   | Sonnet        | 编码的最佳平衡                                |
| 复杂架构                     | Opus          | 需要深度推理                                  |
| PR 审查                      | Sonnet        | 理解上下文，捕捉细微之处                      |
| 安全分析                     | Opus          | 不能遗漏漏洞                                  |
| 编写文档                     | Haiku         | 结构简单                                      |
| 调试复杂错误                 | Opus          | 需要将整个系统牢记于心                        |

90% 的编码任务默认使用 Sonnet。当首次尝试失败、任务涉及 5 个以上文件、需要架构决策或安全关键代码时，升级到 Opus。

**定价参考 (Pricing Reference)：**

![Claude Model Pricing](./assets/images/longform/05-pricing-table.png)
*来源：<https://platform.claude.com/docs/en/about-claude/pricing>*

**工具特定优化 (Tool-Specific Optimizations)：**

将 grep 替换为 mgrep——与传统 grep 或 ripgrep 相比，平均减少约 50% 的令牌使用：

![mgrep Benchmark](./assets/images/longform/06-mgrep-benchmark.png)
*在我们 50 项任务的基准测试中，mgrep + Claude Code 使用的令牌数比基于 grep 的工作流少约 2 倍，且判断质量相当或更优。来源：mgrep by @mixedbread-ai*

**模块化代码库的优势 (Modular Codebase Benefits)：**

拥有更模块化的代码库——主文件只有几百行而非几千行——有助于降低令牌优化成本，并提高一次性正确完成任务的几率。

---

### 验证循环与评估 (Verification Loops and Evals)

**基准测试工作流 (Benchmarking Workflow)：**

对比在有无技能的情况下请求相同内容，并检查输出差异：

分叉（Fork）对话，在其中一份对话中不使用技能启动新的工作树（worktree），最后拉取差异（diff），查看记录了哪些内容。

**评估模式类型 (Eval Pattern Types)：**

- **基于检查点的评估 (Checkpoint-Based Evals)**：设置明确的检查点，根据定义的标准进行验证，修复后再继续
- **持续评估 (Continuous Evals)**：每 N 分钟或在重大更改后运行，包含完整测试套件 + 代码检查

**关键指标 (Key Metrics)：**

```
pass@k: k 次尝试中至少 ONE 次成功
        k=1: 70%  k=3: 91%  k=5: 97%

pass^k: 所有 k 次尝试必须 ALL 成功
        k=1: 70%  k=3: 34%  k=5: 17%
```

当只需要让它工作时，使用 **pass@k**。当一致性至关重要时，使用 **pass^k**。

---

## 并行化 (PARALLELIZATION)

在多终端 Claude 设置中分叉对话时，请确保分叉和原始对话中操作的范围有明确定义。在代码变更方面力求最小重叠。

**我偏好的模式 (My Preferred Pattern)：**

主聊天用于代码变更，分叉用于询问代码库及其当前状态的问题，或对外部服务进行研究。

**关于任意终端数量 (On Arbitrary Terminal Counts)：**

![Boris on Parallel Terminals](./assets/images/longform/07-boris-parallel.png)
*Boris (Anthropic) 谈运行多个 Claude 实例*

Boris 在并行化方面有一些建议。他提出过诸如本地运行 5 个 Claude 实例、上游再运行 5 个等方案。我建议不要设置任意的终端数量。增加终端应该出于真正的必要性。

你的目标应该是：**在最低可行的并行化程度下，你能完成多少工作。**

**使用 Git Worktrees 实现并行实例 (Git Worktrees for Parallel Instances)：**

```bash
# Create worktrees for parallel work
git worktree add ../project-feature-a feature-a
git worktree add ../project-feature-b feature-b
git worktree add ../project-refactor refactor-branch

# Each worktree gets its own Claude instance
cd ../project-feature-a && claude
```

如果你要开始扩展实例数量，并且有多个 Claude 实例在对相互重叠的代码进行操作，那么你必须使用 git worktrees，并为每个实例制定非常明确的计划。使用 `/rename <name here>` 为你所有的聊天命名。

![Two Terminal Setup](./assets/images/longform/08-two-terminals.png)
*初始设置：左侧终端用于编码，右侧终端用于提问——使用 /rename 和 /fork*

**级联方法 (The Cascade Method)：**

在运行多个 Claude Code 实例时，采用"级联"模式组织：

- 在新标签页中打开新任务，排列在右侧
- 从左到右扫描，从最旧到最新
- 一次最多关注 3-4 个任务

---

## 基础工作 (GROUNDWORK)

**双实例启动模式 (The Two-Instance Kickoff Pattern)：**

对于我自己的工作流程管理，我喜欢用 2 个打开的 Claude 实例来启动一个空仓库。

**实例 1：脚手架代理 (Instance 1: Scaffolding Agent)**
- 铺设脚手架和基础工作
- 创建项目结构
- 设置配置（CLAUDE.md、规则、代理）

**实例 2：深度研究代理 (Instance 2: Deep Research Agent)**
- 连接到所有服务、网络搜索
- 创建详细的 PRD（产品需求文档）
- 创建架构 mermaid 图表
- 使用实际文档片段汇编参考资料

**llms.txt 模式 (llms.txt Pattern)：**

如果可用，你可以通过在许多文档参考页面上输入 `/llms.txt` 来找到 `llms.txt`。这将为你提供一份简洁、经过 LLM 优化的文档版本。

**理念：构建可复用的模式 (Philosophy: Build Reusable Patterns)**

来自 @omarsar0："早期，我花时间构建可复用的工作流和模式。构建过程很繁琐，但随着模型和代理框架（harnesses）的改进，这产生了惊人的复利效应。"

**值得投入的方面 (What to invest in)：**

- 子代理（Subagents）
- 技能（Skills）
- 命令（Commands）
- 规划模式（Planning patterns）
- MCP 工具（MCP tools）
- 上下文工程模式（Context engineering patterns）

---

## 代理与子代理的最佳实践 (Best Practices for Agents & Sub-Agents)

**子代理上下文问题 (The Sub-Agent Context Problem)：**

子代理的存在是为了通过返回摘要而不是倾倒所有内容来节省上下文。但编排器（orchestrator）拥有子代理所缺乏的语义上下文。子代理只知道字面查询，而不知道请求背后的**目的（PURPOSE）**。

**迭代检索模式 (Iterative Retrieval Pattern)：**

1. 编排器评估每个子代理的返回结果
2. 在接受之前提出后续问题
3. 子代理返回源头获取答案并返回
4. 循环直到足够满意（最多 3 个周期）

**关键：** 传递目标上下文（objective context），而不仅仅是查询。

**带有序阶段的编排器 (Orchestrator with Sequential Phases)：**

```markdown
Phase 1: RESEARCH (use Explore agent) → research-summary.md
Phase 2: PLAN (use planner agent) → plan.md
Phase 3: IMPLEMENT (use tdd-guide agent) → code changes
Phase 4: REVIEW (use code-reviewer agent) → review-comments.md
Phase 5: VERIFY (use build-error-resolver if needed) → done or loop back
```

**关键规则 (Key rules)：**

1. 每个代理获得 ONE 个明确的输入并产生 ONE 个明确的输出
2. 输出成为下一阶段的输入
3. 绝不跳过阶段
4. 在代理之间使用 `/clear`
5. 将中间输出存储在文件中

---

## 有趣的内容 / 非关键但有趣的技巧 (FUN STUFF / NOT CRITICAL JUST FUN TIPS)

### 自定义状态行 (Custom Status Line)

你可以使用 `/statusline` 进行设置——然后 Claude 会说你没有状态行但可以为你设置，并询问你希望其中包含什么。

另见：ccstatusline（自定义 Claude Code 状态行的社区项目）

### 语音转录 (Voice Transcription)

用你的声音与 Claude Code 对话。对许多人来说比打字更快。

- 在 Mac 上使用 superwhisper、MacWhisper
- 即使转录有错误，Claude 也能理解意图

### 终端别名 (Terminal Aliases)

```bash
alias c='claude'
alias gb='github'
alias co='code'
alias q='cd ~/Desktop/projects'
```

---

## 里程碑 (Milestone)

![25k+ GitHub Stars](./assets/images/longform/09-25k-stars.png)
*一周内获得 25,000+ GitHub Stars*

---

## 资源 (Resources)

**代理编排 (Agent Orchestration)：**

- claude-flow — 社区构建的企业级编排平台，拥有 54 个以上专业代理

**自我改进记忆 (Self-Improving Memory)：**

- 参见本仓库的 `skills/continuous-learning/`
- rlancemartin.github.io/2025/12/01/claude_diary/ - 会话反思模式（Session reflection pattern）

**系统提示参考 (System Prompts Reference)：**

- system-prompts-and-models-of-ai-tools — 社区收集的 AI 系统提示合集（110k+ stars）

**官方资源 (Official)：**

- Anthropic Academy: anthropic.skilljar.com

---

## 参考资料 (References)

- [Anthropic: Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [YK: 32 Claude Code Tips](https://agenticcoding.substack.com/p/32-claude-code-tips-from-basics-to)
- [RLanceMartin: Session Reflection Pattern](https://rlancemartin.github.io/2025/12/01/claude_diary/)
- @PerceptualPeak: 子代理上下文协商（Sub-Agent Context Negotiation）
- @menhguin: 代理抽象层次列表（Agent Abstractions Tierlist）
- @omarsar0: 复利效应哲学（Compound Effects Philosophy）

---

*两份指南涵盖的所有内容均可从 GitHub 获取：[everything-claude-code](https://github.com/affaan-m/everything-claude-code)*

# Everything Claude Code 扩展指南

![页眉：Everything Claude Code 扩展指南](../../assets/images/longform/01-header.png)

---

> **先决条件**：本指南基于 [Everything Claude Code 简明指南](./the-shortform-guide.md)。如果尚未配置 skills、hooks、子代理、MCP 和插件，请先阅读那篇指南。

![引用简明指南](../../assets/images/longform/02-shortform-reference.png)
*简明指南 — 请先阅读*

在简明指南中，我介绍了基础配置：skills 与命令、hooks、子代理、MCP、插件，以及构成 Claude Code 高效工作流骨干的配置模式。那是关于配置和基础架构的指南。

本扩展指南深入探讨了那些区分高效会话与浪费资源的会话的技术。如果你还没有阅读简明指南，请先回去完成配置。以下内容假设你已经配置好 skills、agent、hooks 和 MCP 并能正常运行。

涉及的主题包括：token 经济性、记忆持久化、验证模式、并行化策略，以及构建可复用工作流所带来的复合效应。这些是我在超过 10 个月的日常使用中提炼出的模式，它们决定了你是会在第一个小时就遭遇上下文退化，还是能够保持数小时的高效会话。

本指南和简明指南涵盖的所有内容均可在 GitHub 上获取：`github.com/affaan-m/everything-claude-code`

---

## 提示与技巧

### 部分 MCP 是可替代的，能释放你的上下文窗口

对于版本控制 (GitHub)、数据库 (Supabase)、部署 (Vercel, Railway) 等 MCP — 这些平台大多已经拥有强大的 CLI，MCP 本质上只是对其的封装。MCP 是个不错的封装，但有其代价。

要让 CLI 的工作方式更像 MCP 而不实际使用 MCP（以及随之而来的上下文窗口缩减），可以考虑将功能打包成 skills 和命令。提取 MCP 为简化操作而暴露的工具，将其转化为命令。

例如：与其让 GitHub MCP 一直处于加载状态，不如创建一个 `/gh-pr` 命令来封装 `gh pr create` 并带上你偏好的选项。与其让 Supabase MCP 消耗上下文，不如创建使用 Supabase CLI 的 skills。

通过懒加载（lazy loading），上下文窗口问题已在很大程度上得到解决。但 token 使用量和成本并不能以同样的方式解决。CLI + skills 的方法仍然是一种 token 优化手段。

---

## 重要部分

### 上下文与记忆管理

要在会话之间共享记忆，最佳方案是创建一个 skill 或命令来总结和验证进度，然后将其保存到 `.claude` 文件夹中的 `.tmp` 文件中，并持续追加直到会话结束。第二天可以通过该文件作为上下文，从上次中断的地方继续；每次会话创建新文件，避免旧上下文污染新工作。

![会话存储文件树](../../assets/images/longform/03-session-storage.png)
*会话存储示例 -> <https://github.com/affaan-m/everything-claude-code/tree/main/examples/sessions>*

Claude 会创建一个总结当前状态的文件。审阅它，如果需要修改就提出编辑请求，然后重新开始。对于新的对话，只需提供文件路径即可。这在接近上下文限制、需要继续复杂工作时尤为有用。这些文件应包含：
- 哪些方法有效（可验证且有证据）
- 哪些方法尝试过但未奏效
- 哪些方法尚未尝试，以及还有哪些工作要做

**策略性清理上下文：**

一旦计划确定且上下文已清理（现在是 Claude Code 计划模式的默认选项），你就可以从计划开始工作了。这在积累了大量与执行无关的探索性上下文时非常有用。要进行策略性压缩，请禁用自动压缩。在逻辑间隔手动压缩，或创建一个 skill 来为你完成这项工作。

**高级：动态 System Prompt 注入**

我采用的一个模式：与其把所有内容都放在 CLAUDE.md（用户范围）或 `.claude/rules/`（项目范围）中——它们会在每次会话时加载——不如使用 CLI 标志动态注入上下文。

```bash
claude --system-prompt "$(cat memory.md)"
```

这样你可以更精确地控制加载哪些上下文以及何时加载。System prompt 内容的优先级高于用户消息，而用户消息的优先级高于工具结果。

**实用配置：**

```bash
# 日常开发
alias claude-dev='claude --system-prompt "$(cat ~/.claude/contexts/dev.md)"'

# PR 审查模式
alias claude-review='claude --system-prompt "$(cat ~/.claude/contexts/review.md)"'

# 研究/探索模式
alias claude-research='claude --system-prompt "$(cat ~/.claude/contexts/research.md)"'
```

**高级：记忆持久化 Hooks**

有一些大多数人不知道的 hooks 有助于记忆管理：

- **PreCompact Hook**：在上下文压缩发生之前，将重要状态保存到文件中
- **Stop Hook（会话结束）**：会话结束时，将学到的内容持久化到文件中
- **SessionStart Hook**：启动新会话时，自动加载之前的上下文

我已经构建了这些 hooks，它们位于仓库的 `github.com/affaan-m/everything-claude-code/tree/main/hooks/memory-persistence`

---

### 持续学习 / 记忆

如果你不得不重复某个 prompt 多次，而 Claude 遇到了同样的问题，或者给出了你之前听过的回答——这些模式应添加到 skills 中。

**问题：** 浪费的 token、浪费的上下文、浪费的时间。

**解决方案：** 当 Claude Code 发现某些非平凡的内容——一种调试技术、一种变通方法、某个项目特定的模式——将该知识保存为新的 skill。下次出现类似问题时，该 skill 会自动加载。

我已经构建了一个实现此功能的持续学习 skill：`github.com/affaan-m/everything-claude-code/tree/main/skills/continuous-learning`

**为什么使用 Stop Hook（而非 UserPromptSubmit）：**

关键的设计决策是使用 **Stop hook** 而非 UserPromptSubmit。UserPromptSubmit 在每条消息时都会执行——为每个提示增加延迟。Stop 在会话结束时执行一次——它很轻量，不会在会话期间拖慢你的速度。

---

### Token 优化

**主要策略：子代理架构**

优化你使用的工具和子代理架构，设计为将任务委托给最经济且足以胜任的模型。

**模型选择快速参考：**

![模型选择表](../../assets/images/longform/04-model-selection.png)
*针对各种常见任务的假设性子代理配置及其选择背后的推理*

| 任务类型 | 模型 | 原因 |
| ------------------------- | ------ | ------------------------------------------------ |
| 探索/搜索 | Haiku | 快速、经济，足以胜任文件查找 |
| 简单编辑 | Haiku | 单文件修改，指令清晰 |
| 多文件实现 | Sonnet | 编码的最佳平衡 |
| 复杂架构 | Opus | 需要深度推理 |
| PR 审查 | Sonnet | 理解上下文，捕捉细微之处 |
| 安全分析 | Opus | 不能冒险遗漏漏洞 |
| 编写文档 | Haiku | 结构简单 |
| 调试复杂错误 | Opus | 需要在脑中保持整个系统 |

90% 的编码任务默认使用 Sonnet。当首次尝试失败、任务涉及 5 个以上文件、需要进行架构决策或处理安全关键代码时，升级到 Opus。

**价格参考：**

![Claude 模型定价](../../assets/images/longform/05-pricing-table.png)
*来源：<https://platform.claude.com/docs/en/about-claude/pricing>*

**特定工具优化：**

用 mgrep 替换 grep — 与传统 grep 或 ripgrep 相比，平均减少约 50% 的 token：

![mgrep 基准测试](../../assets/images/longform/06-mgrep-benchmark.png)
*在我们的 50 项任务基准测试中，mgrep + Claude Code 使用的 token 比基于 grep 的工作流少约 2 倍，且质量相当或更优。来源：mgrep by @mixedbread-ai*

**模块化代码库的好处：**

拥有更模块化的代码库，核心文件为数百行而非数千行，既有助于降低 token 优化成本，也有助于在首次尝试时正确完成任务。

---

### 验证循环与评估

**基准测试工作流：**

比较带 skill 和不带 skill 时提出相同请求的结果差异：

Fork 对话，在其中一份上启动一个新的 worktree 且不包含该 skill，最后显示 diff，观察记录了什么。

**评估模式类型：**

- **基于检查点的评估**：设置明确的检查点，根据定义的标准进行验证，在继续之前进行修正
- **持续评估**：每 N 分钟或在重大变更后运行一次，完整的测试套件 + lint

**关键指标：**

```
pass@k: k 次尝试中至少有一次成功
        k=1: 70%  k=3: 91%  k=5: 97%

pass^k: 所有 k 次尝试都必须成功
        k=1: 70%  k=3: 34%  k=5: 17%
```

当只需要能运行时使用 **pass@k**。当一致性至关重要时使用 **pass^k**。

---

## 并行化

在多 Claude 终端配置中 fork 对话时，确保 fork 和原对话中操作的范围定义清晰。在处理代码变更时，寻求最小重叠。

**我的首选模式：**

主聊天用于代码变更，fork 用于询问有关代码库及其当前状态的问题，或用于研究外部服务。

**关于任意数量的终端：**

![Boris 关于并行终端](../../assets/images/longform/07-boris-parallel.png)
*Boris (Anthropic) 关于运行多个 Claude 实例*

Boris 对并行化有一些建议。他曾建议在本地运行 5 个 Claude 实例，在上游运行 5 个。我不建议设定任意数量的终端。添加一个终端应源自真正的需求。

你的目标应该是：**用最小可行的并行化数量实现最大成果。**

**用于并行实例的 Git Worktrees：**

```bash
# 创建用于并行工作的 worktrees
git worktree add ../project-feature-a feature-a
git worktree add ../project-feature-b feature-b
git worktree add ../project-refactor refactor-branch

# 每个 worktree 拥有自己的 Claude 实例
cd ../project-feature-a && claude
```

如果你要扩展实例数量，并且有多个 Claude 实例在相互重叠的代码上工作，那么你必须使用 git worktrees，并为每个实例制定非常明确的计划。使用 `/rename <名称>` 为你所有的聊天命名。

![双终端配置](../../assets/images/longform/08-two-terminals.png)
*初始配置：左终端用于编码，右终端用于提问——使用 /rename 和 /fork*

**级联方法：**

运行多个 Claude Code 实例时，采用"级联"模式组织：

- 在右侧的新标签页中打开新任务
- 从左到右、从旧到新依次处理
- 同时专注于最多 3-4 个任务

---

## 前置工作

**双实例启动模式：**

对于我自己的工作流管理，我喜欢用打开 2 个 Claude 实例的方式启动一个空仓库。

**实例 1：脚手架代理**
- 建立脚手架和前置工作
- 创建项目结构
- 配置各项配置（CLAUDE.md、规则、agent）

**实例 2：深度研究代理**
- 连接所有你的服务，进行网络搜索
- 创建详细的 PRD
- 使用 Mermaid 创建架构图
- 编译包含实际文档片段的参考资料

**llms.txt 模式：**

如果可以，许多文档参考资料中都能找到 `llms.txt`——一旦进入它们的文档页面，只需访问 `/llms.txt` 即可。这会为你提供一份干净、针对 LLM 优化的文档版本。

**理念：构建可复用模式**

来自 @omarsar0："起初，我投入时间构建可复用的工作流/模式。构建过程很繁琐，但随着模型和 agent 框架的改进，它产生了巨大的复合效应。"

**值得投入的方向：**

- 子代理
- Skills
- 命令
- 规划模式
- MCP 工具
- 上下文工程模式

---

## 代理与子代理的最佳实践

**子代理的上下文问题：**

子代理的存在意义在于通过返回摘要而非倾倒所有内容来节省上下文。但编排器拥有子代理所不具备的语义上下文。子代理只知道字面上的查询，而不知道请求背后的**目的**。

**迭代检索模式：**

1. 编排器评估每个子代理的响应
2. 在接受前提出后续问题
3. 子代理返回源头，获取答案，返回结果
4. 重复直到满足要求（最多 3 个周期）

**关键：** 传递客观的上下文，而不仅仅是查询。

**带顺序阶段的编排器：**

```markdown
阶段 1：研究（使用 Explore agent）→ research-summary.md
阶段 2：规划（使用 planner agent）→ plan.md
阶段 3：实现（使用 tdd-guide agent）→ 代码变更
阶段 4：审查（使用 code-reviewer agent）→ review-comments.md
阶段 5：验证（必要时使用 build-error-resolver）→ 完成或返回起始
```

**关键规则：**

1. 每个 agent 接收一个明确的输入，产生一个明确的输出
2. 输出成为下一阶段的输入
3. 切勿跳过阶段
4. 在 agent 之间使用 `/clear`
5. 将中间输出存储到文件中

---

## 有趣/非关键内容，纯趣味提示

### 自定义状态行

你可以使用 `/statusline` 进行设置——然后 Claude 会告诉你还没有状态行，但可以为你设置，并询问你想在状态行中显示什么。

另见：ccstatusline（用于自定义 Claude Code 状态行的社区项目）

### 语音转录

用你的声音与 Claude Code 对话。对许多人来说比打字更快。

- superwhisper, MacWhisper（在 Mac 上）
- 即使有转录错误，Claude 也能理解意图

### 终端别名

```bash
alias c='claude'
alias gb='github'
alias co='code'
alias q='cd ~/Desktop/projects'
```

---

## 里程碑

![GitHub 25k+ 星标](../../assets/images/longform/09-25k-stars.png)
*不到一周内在 GitHub 上获得 25,000+ 星标*

---

## 资源

**代理编排：**

- claude-flow — 社区构建的企业级编排平台，拥有 54+ 个专业 agent

**自改进记忆：**

- 参见本仓库中的 `skills/continuous-learning/`
- rlancemartin.github.io/2025/12/01/claude_diary/ — 会话反思模式

**System Prompt 参考：**

- system-prompts-and-models-of-ai-tools — AI system prompts 社区合集（110k+ 星标）

**官方：**

- Anthropic Academy: anthropic.skilljar.com

---

## 参考

- [Anthropic: 揭秘 AI 代理的评估](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [YK: 32 个 Claude Code 技巧](https://agenticcoding.substack.com/p/32-claude-code-tips-from-basics-to)
- [RLanceMartin: 会话反思模式](https://rlancemartin.github.io/2025/12/01/claude_diary/)
- @PerceptualPeak: 子代理上下文协商
- @menhguin: 代理抽象层次分级
- @omarsar0: 复合效应理念

---

*两个指南涵盖的所有内容均可在 GitHub 上的 [everything-claude-code](https://github.com/affaan-m/everything-claude-code) 获取*

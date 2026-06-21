# Everything Claude Code 长文指南

![标题：Everything Claude Code 长文指南](./assets/images/longform/01-header.png)

---

> **前提条件**: 本指南基于 [Everything Claude Code 简明指南](./the-shortform-guide.md) 构建。如果您尚未完成技能、钩子 (hooks)、子代理 (sub-agents)、MCP 和插件的设置，请先阅读那份指南。

![简明指南参考](./assets/images/longform/02-shortform-reference.png)
*简明指南 - 请先阅读此篇*

简明指南涵盖了基础设置：技能与命令、钩子、子代理、MCP、插件，以及构成高效 Claude Code 工作流支柱的配置模式。那是一份设置指南，是基础架构。

本长文指南则深入探讨区分高效会话与徒劳会话的技术。如果您尚未阅读简明指南，请先返回完成设置。以下内容假定技能、代理、钩子和 MCP 均已设置并正常运行。

本文的主题：代币经济学 (Token Economics)、内存持久化 (Memory Persistence)、验证模式 (Validation Patterns)、并行化策略 (Parallelization Strategies)，以及可复用工作流构建的复利效应。这些模式经过 10 个月以上的日常使用打磨而成，决定了您在第一个小时就因上下文退化而寸步难行，还是能够保持数小时的高效会话。

简明指南和长文指南中涉及的所有内容均可在 GitHub 上获取：`github.com/affaan-m/everything-claude-code`

---

## 提示与技巧

### 部分 MCP 是可替代的，可以释放上下文窗口

关于版本管理（GitHub）、数据库（Supabase）、部署（Vercel、Railway）等 MCP —— 这些平台大多已经拥有强大的 CLI，而 MCP 本质上只是对其进行了封装。MCP 是便利的封装器，但需要付出代价。

要使 CLI 像 MCP 一样工作（而无需承受随之而来的上下文窗口缩减），请考虑将功能打包到技能 (skills) 和命令 (commands) 中。提取 MCP 公开的便利工具，将其转换为命令。

例如：不再总是加载 GitHub MCP，而是创建一个包装 `gh pr create` 并附带您偏好选项的 `/gh-pr` 命令。不再让 Supabase MCP 消耗上下文，而是创建一个直接使用 Supabase CLI 的技能。

延迟加载在很大程度上解决了上下文窗口的问题。然而，代币使用量和成本并未以同样的方式得到解决。CLI + 技能方法仍然是一种代币优化手段。

---

## 重要内容

### 上下文与内存管理

要在会话之间共享内存，最佳方案是创建一个技能或命令，用于总结进度并进行检入 (check-in)，将内容保存到 `.claude` 文件夹的 `.tmp` 文件中，并在会话结束前持续追加。第二天将其作为上下文使用，即可从中断处继续。请为每个会话创建新文件，以免旧上下文污染新工作。

![会话存储文件树](./assets/images/longform/03-session-storage.png)
*会话存储示例 -> <https://github.com/affaan-m/everything-claude-code/tree/main/examples/sessions>*

让 Claude 创建一份总结当前状态的文件。进行审阅，必要时要求编辑，然后重新开始。在新的对话中，只需提供文件路径即可。这在达到上下文限制而需要继续复杂工作时尤其有用。这些文件应包含：
- 有效的方案（附可验证的证据）
- 尝试过但无效的方案
- 尚未尝试的方案以及剩余工作

**上下文的策略性清除：**

当计划已设定且上下文已清除后（Claude Code 计划模式的默认选项），即可基于计划开展工作。这在积累了大量与执行不再相关的探索上下文时非常有用。对于策略性压缩，请禁用自动压缩。在逻辑间隔处手动压缩，或创建一个执行此操作的技能。

**进阶：动态系统提示注入**

我掌握的一个模式：不是将一切放入 CLAUDE.md（用户作用域）或 `.claude/rules/`（项目作用域）——这些会在每次会话时加载——而是使用 CLI 标志动态注入上下文。

```bash
claude --system-prompt "$(cat memory.md)"
```

这样可以更精细地控制何时加载哪些上下文。系统提示的内容优先级高于用户消息，而用户消息的优先级高于工具结果。

**实践设置：**

```bash
# 日常开发
alias claude-dev='claude --system-prompt "$(cat ~/.claude/contexts/dev.md)"'

# PR 审查模式
alias claude-review='claude --system-prompt "$(cat ~/.claude/contexts/review.md)"'

# 研究/探索模式
alias claude-research='claude --system-prompt "$(cat ~/.claude/contexts/research.md)"'
```

**进阶：内存持久化钩子**

有几个对内存有用的钩子，大多数人并不了解：

- **PreCompact 钩子**: 在上下文压缩之前，将重要状态保存到文件
- **Stop 钩子（会话结束）**: 在会话结束时将学到内容持久化到文件
- **SessionStart 钩子**: 在新会话中自动加载之前的上下文

这些钩子已构建完成，存放在仓库的 `github.com/affaan-m/everything-claude-code/tree/main/hooks/memory-persistence` 中。

---

### 持续学习 / 内存

如果某个提示需要重复多次，且 Claude 遇到相同问题或返回之前听过的回答 —— 那么该模式应添加到技能中。

**问题：** 浪费代币、浪费上下文、浪费时间。

**解决方案：** 当 Claude Code 发现非显而易见的内容时 —— 如调试技术、变通方案、项目特定模式等 —— 将该知识保存为新技能。下次遇到类似问题时，技能将自动加载。

我们构建了实现此功能的持续学习技能：`github.com/affaan-m/everything-claude-code/tree/main/skills/continuous-learning`

**为何使用 Stop 钩子（而非 UserPromptSubmit）：**

一个关键的设计决策是使用 **Stop 钩子** 而非 UserPromptSubmit。UserPromptSubmit 会在每条消息时执行，为所有提示增加延迟。Stop 仅在会话结束时执行一次 —— 轻量级，不会降低会话中的速度。

---

### 代币优化

**主要策略：子代理架构**

优化所使用的工具，并设计将任务委托给足以完成任务的最廉价模型的子代理架构。

**模型选择快速参考：**

![模型选择表](./assets/images/longform/04-model-selection.png)
*各类常见任务中，子代理的假设设置及选择理由*

| 任务类型 | 模型 | 理由 |
|-------------|--------|------|
| 探索/搜索 | Haiku | 快速、低成本，文件搜索绰绰有余 |
| 简单编辑 | Haiku | 单文件修改，指令明确 |
| 多文件实现 | Sonnet | 编码任务的最佳平衡 |
| 复杂架构 | Opus | 需要深度推理 |
| PR 审查 | Sonnet | 理解上下文，捕捉细微问题 |
| 安全分析 | Opus | 不容错过任何漏洞 |
| 文档编写 | Haiku | 结构简单 |
| 复杂 Bug 调试 | Opus | 需要将整个系统装入脑中 |

90% 的编码任务默认使用 Sonnet。当首次尝试失败、任务涉及 5 个以上文件、需要进行架构决策或涉及安全关键代码时，升级到 Opus。

**价格参考：**

![Claude 模型定价](./assets/images/longform/05-pricing-table.png)
*来源: <https://platform.claude.com/docs/en/about-claude/pricing>*

**工具特定优化：**

用 mgrep 替代 grep —— 与传统 grep 或 ripgrep 相比，平均减少约 50% 的代币消耗：

![mgrep 基准测试](./assets/images/longform/06-mgrep-benchmark.png)
*50 个任务的基准测试显示，mgrep + Claude Code 使用约少 2 倍的代币，达到与基于 grep 的工作流同等或更优的质量。来源：@mixedbread-ai 的 mgrep*

**模块化代码库的优势：**

拥有更模块化的代码库 —— 主文件数百行而非数千行 —— 既有助于代币优化成本，也有助于首次就把任务做对。

---

### 验证循环与评估

**基准测试工作流：**

分别在有技能和无技能的情况下执行相同任务，对比输出差异：

分叉对话，在无技能的一侧启动工作树，最后提取差异，确认记录内容。

**评估模式类型：**

- **基于检查点的评估**: 设置明确的检查点，对照定义的标准进行验证，修正后再推进
- **持续评估**: 每 N 分钟或重大变更后执行，运行完整测试套件 + 代码检查

**主要指标：**

```
pass@k: k 次尝试中至少一次成功
        k=1: 70%  k=3: 91%  k=5: 97%

pass^k: 需要 k 次尝试全部成功
        k=1: 70%  k=3: 34%  k=5: 17%
```

只要能运行就行的场景使用 **pass@k**。一致性至关重要时使用 **pass^k**。

---

## 并行化

在多 Claude 终端设置中分叉对话时，请明确定义分叉与原对话中操作的 scope（作用域）。目标是最小化代码变更的重叠。

**我推荐的模式：**

主聊天用于代码变更，分叉用于查询代码库现状或研究外部服务。

**关于任意终端数量：**

![Boris 谈并行终端](./assets/images/longform/07-boris-parallel.png)
*Boris（Anthropic）关于运行多个 Claude 实例的看法*

Boris 提供了并行化的思路。他提到了类似本地运行 5 个、上游运行 5 个 Claude 实例的做法。不建议任意设定终端数量。增加终端应源于真正的需求。

目标是：**以最少的并行化获得最大的成果。**

**并行实例的 Git 工作树：**

```bash
# 为并行工作创建工作树
git worktree add ../project-feature-a feature-a
git worktree add ../project-feature-b feature-b
git worktree add ../project-refactor refactor-branch

# 每个工作树有独立的 Claude 实例
cd ../project-feature-a && claude
```

当开始扩展实例，多个 Claude 实例处理彼此重叠的代码时，使用 git 工作树并让每个实例拥有非常明确的计划至关重要。使用 `/rename <名称>` 为所有聊天命名。

![双终端设置](./assets/images/longform/08-two-terminals.png)
*初始设置：左终端编码，右终端提问 — 使用 /rename 和 /fork*

**级联方式：**

运行多个 Claude Code 实例时，按"级联"(cascade)模式组织：

- 新任务在右侧的新标签页中打开
- 从左到右，从旧到新依次处理
- 同时专注于最多 3~4 个任务

---

## 基础夯实

**双实例启动模式：**

作为自己的工作流管理，我喜欢在一个空仓库中打开两个 Claude 实例开始工作。

**实例 1：脚手架代理**
- 搭建脚手架和基础
- 创建项目结构
- 设置配置（CLAUDE.md、规则、代理）

**实例 2：深度研究代理**
- 连接所有服务，执行 Web 搜索
- 创建详细 PRD
- 绘制架构 Mermaid 图
- 使用实际文档摘录编译参考资料

**llms.txt 模式：**

在可用的情况下，在包含大量文档参考的文档页面上执行 `/llms.txt`，可以找到 `llms.txt`。这将获得一个适合 LLM 的简洁文档版本。

**理念：构建可复用的模式**

来自 @omarsar0："早期花时间构建可复用的工作流/模式。构建过程虽然繁琐，但随着模型和代理框架的改进，它带来了惊人的复利效应。"

**值得投资的内容：**

- 子代理
- 技能
- 命令
- 计划模式
- MCP 工具
- 上下文工程技术

---

## 代理与子代理的最佳实践

**子代理的上下文问题：**

子代理的存在是为了通过返回摘要而非倾泻所有内容来节省上下文。然而，协调器拥有子代理所不具备的语义上下文。子代理只知道字面查询，不知道请求背后的目的。

**迭代式搜索模式：**

1. 协调器评估所有子代理的回复
2. 在接受前提出跟进问题
3. 子代理返回源文件，获取答案并返回
4. 循环直至满意（最多 3 轮）

**关键：** 不仅传递查询，还要传递目的的上下文。

**具有顺序阶段的协调器：**

```markdown
阶段 1: 研究（使用 Explore 代理） → research-summary.md
阶段 2: 计划（使用 planner 代理） → plan.md
阶段 3: 实现（使用 tdd-guide 代理） → 代码变更
阶段 4: 审查（使用 code-reviewer 代理） → review-comments.md
阶段 5: 验证（必要时使用 build-error-resolver） → 完成或循环回退
```

**主要规则：**

1. 每个代理接收一个明确的输入，产生一个明确的输出
2. 输出将成为下一阶段的输入
3. 不跳过任何阶段
4. 在代理之间使用 `/clear`
5. 将中间输出保存到文件

---

## 有趣的内容 / 非必需但有趣的提示

### 自定义状态行

使用 `/statusline` 进行设置 — Claude 会说"还没有但可以设置"，然后询问您想要什么。

参考：ccstatusline（自定义 Claude Code 状态行的社区项目）

### 语音输入

通过语音与 Claude Code 对话。对许多人来说比打字更快。

- Mac 上使用 superwhisper 或 MacWhisper
- 即使语音识别有误，Claude 也能理解意图

### 终端别名

```bash
alias c='claude'
alias gb='github'
alias co='code'
alias q='cd ~/Desktop/projects'
```

---

## 里程碑

![25k+ GitHub Stars](./assets/images/longform/09-25k-stars.png)
*不到一周获得 GitHub 25,000+ Stars*

---

## 资源

**代理编排：**

- claude-flow — 社区构建的企业级编排平台，拥有 54 个以上专业代理

**自我改进内存：**

- 参见本仓库的 `skills/continuous-learning/`
- rlancemartin.github.io/2025/12/01/claude_diary/ - 会话回顾模式

**系统提示参考：**

- system-prompts-and-models-of-ai-tools — AI 系统提示的社区合集（110k+ Stars）

**官方：**

- Anthropic Academy: anthropic.skilljar.com

---

## 参考文献

- [Anthropic: 解读 AI 代理的评估](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [YK: 32 个 Claude Code 技巧](https://agenticcoding.substack.com/p/32-claude-code-tips-from-basics-to)
- [RLanceMartin: 会话回顾模式](https://rlancemartin.github.io/2025/12/01/claude_diary/)
- @PerceptualPeak: 子代理上下文协商
- @menhguin: 代理抽象层级列表
- @omarsar0: 复利效应的理念

---

*两本指南中涉及的所有内容均可在 GitHub 的 [everything-claude-code](https://github.com/affaan-m/everything-claude-code) 获取*

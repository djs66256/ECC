# Plan-PRD 模式：基于 Markdown 阶段性文件的规划流程

一种轻量级、符合 SDLC（软件开发生命周期）的规划工作流，其中每个生命周期阶段都会生成一个可提交的 Markdown **阶段性文件 (staging file)**，供下一个命令消费。

> 简而言之：`/plan-prd` 编写 PRD，`/plan` 编写计划，`tdd-workflow` skill 实现代码，`/pr` 发布到 GitHub。每一步的衔接基于磁盘上的文件，而非会话内存。

## 功能特性：Markdown 阶段性文件 (Markdown Staging Files)

每个规划产物都是一个存放在 `.claude/` 下的普通 `.md` 文件：

```
.claude/
  prds/      # /plan-prd 生成的产品需求文档 (PRD)
  plans/     # /plan 生成的实现计划
  reviews/   # /code-review 生成的代码审查产物
```

这些文件具备以下特性：

- **纯 Markdown** — 人类可读，可在 PR 中 diff，可在命令行 grep。
- **可提交** — 与代码一同检入版本控制，使设计意图随实现一同保留。
- **可组合** — 每个命令都接受上一阶段的文件作为 `$ARGUMENTS`，因此工具链通过文件路径而非会话上下文状态进行组合。
- **可恢复** — 关闭会话，次日重新打开，传入文件路径即可继续。

## 流程

```
┌───────────────────────────┐
│ /plan-prd "<idea>"        │  需求阶段
│  → .claude/prds/X.prd.md  │   问题 · 用户 · 假设 · 范围
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│ /plan <prd-path>          │  设计阶段
│  → .claude/plans/X.plan.md│   模式 · 文件 · 任务 · 验证
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│ tdd-workflow skill         │  实现阶段
│  → code + tests           │   测试优先，最小化 diff
└─────────────┬─────────────┘
              │
              ▼
┌───────────────────────────┐
│ /pr                        │  交付阶段
│  → GitHub PR              │   链接回 PRD 和计划
└───────────────────────────┘
```

每个框都是一个**关卡 (gate)**。你可以：

- 在关卡之间停下来 — 产物会持久保存。
- 通过产物路径从任何一个关卡重新开始。
- 对于小工作跳过某些关卡 — 直接向 `/plan` 输入自由文本，跳过 `/plan-prd`。
- 独立运行一个关卡 — `/plan "refactor X"` 会生成一个对话式的计划，但不产生产物。

## 为什么 `/plan-prd` 是 `/plan` 的补充而非替代

它们回答不同的问题。混用会导致范围蔓延 (scope creep)。

| 命令 | 回答问题 | SDLC 阶段 | 产物 |
|---|---|---|---|
| `/plan-prd` | *要解决什么问题？为谁解决？如何知道我们完成了？* | 需求 | `.claude/prds/{name}.prd.md` |
| `/plan` | *哪些文件、模式和任务能满足需求？* | 设计 + 实现策略 | `.claude/plans/{name}.plan.md`（PRD 模式）或行内（文本模式） |

### 为什么不合并它们？

- **关注点分离 (Separation of concerns)。** PRD 问的是*为什么*；计划问的是*怎么做*。将它们捆绑在一起会创建一个试图同时做好两件事却两头落空的臃肿命令，正如旧的 `/prp-prd` → `/prp-plan` 组合所表现的那样（8 阶段盘问中混入了实现阶段表格）。
- **不同的受众。** 审阅 PRD 的利益相关者不关心文件路径或类型检查命令。阅读计划的工程师不需要市场调研阶段。
- **不同的生命周期。** PRD 可以保持稳定，而其计划可能因实现假设的变化而被多次重写。
- **可选的步骤。** 许多变更（Bug 修复、小型重构、单文件添加）不需要 PRD。仅靠 `/plan` 就足够了。强制每个变更都编写 PRD 是一种官僚主义。

### 何时使用哪种

在以下情况使用 `/plan-prd`：

- 范围不明确或存在争议。
- 多个利益相关者需要在解决方案之前就问题达成一致。
- 变更足够大，以至于写下假设比在实现过程中重新讨论范围代价更低。

在以下情况直接使用 `/plan`：

- 需求已经明确（Bug 报告、有范围的 refactor、已知的迁移）。
- 工作足够小，对话式计划加确认关卡就已足够。
- 你已经有了一份 PRD — 将其传给 `/plan`，跳过 `/plan-prd`。

## 使用方式

### 完整流程（范围不明确的功能）

```bash
# 1. 起草 PRD
/plan-prd "Per-user rate limits on the public API"

# → .claude/prds/per-user-rate-limits.prd.md 已创建
# 回答框架性问题，提供证据，定义假设和范围。

# 2. 选择下一个待处理的里程碑并生成计划
/plan .claude/prds/per-user-rate-limits.prd.md

# → .claude/plans/per-user-rate-limits.plan.md 已创建
# 计划包含要参照的模式、要变更的文件以及验证命令。
# PRD 的交付里程碑 (Delivery Milestones) 表格会将所选行更新为 `in-progress`。

# 3. 测试优先实现
使用 tdd-workflow skill

# 4. 发起 PR
/pr
# → PR 正文自动引用 .claude/prds/... 和 .claude/plans/...
```

### 快速流程（范围已明确）

```bash
/plan "为通知器添加带指数退避的重试逻辑"
# 对话式规划，不生成产物。
# 确认后，使用 tdd-workflow skill。
```

### 引用来自其他地方的现有 PRD

```bash
# PRD 由其他人编写，存放在你的仓库中
/plan docs/rfcs/0042-rate-limiting.prd.md
```

`/plan` 会检测任何 `.prd.md` 路径并切换到产物模式，解析交付里程碑 (Delivery Milestones) 表格。

## 为什么阶段性文件优于会话上下文状态

- **可传递**：将 PRD 路径丢入一个新会话，你就能立刻跟上进度 — 无需回放冗长的对话。
- **可审计**：PR 审查者可以看到*你打算做什么*与*你实际做了什么*的对比。
- **版本化**：阶段性文件像代码一样在 git 历史中演进。
- **机器可解析**：`/plan` 以编程方式选择下一个待处理的里程碑；`/pr` 以编程方式在 PR 正文中链接产物。无需提示工程。

## 相关命令

- `/plan-prd` — 需求（本模式的入口点）。
- `/plan` — 规划（消费 PRD 或自由文本）。
- `tdd-workflow` skill — 测试优先实现。
- `/pr` — 发起引用 PRD 和计划的 PR。
- `/code-review` — 审查本地 diff 或 PR；自动检测 `.claude/prds/` 和 `.claude/plans/` 作为上下文。

## 兼容性

本模式在现有的 `prp-*` 命令集之上添加了 ECC 原生的阶段性文件命令。旧的 PRP 命令仍然可用，适用于更深入的 PRP 工作流以及已拥有 `.claude/PRPs/` 产物的用户。

- `/plan-prd` 是 `.claude/prds/` 的精简需求入口点。
- `/plan` 可以消费 `.prd.md` 文件并生成 `.claude/plans/` 产物，而不需要旧版 PRP 目录布局。
- `/pr` 是 ECC 原生的 PR 创建命令，可以引用 `.claude/prds/` 和 `.claude/plans/`。
- `/prp-prd`、`/prp-plan`、`/prp-implement`、`/prp-commit` 和 `/prp-pr` 仍然作为旧版/深度工作流命令继续有效。

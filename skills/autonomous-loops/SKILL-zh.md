---
name: autonomous-loops
description: "自主 Claude Code 循环的模式与架构——从简单的顺序流水线到 RFC 驱动的多智能体 DAG 系统。"
metadata:
  origin: ECC
translated_from: autonomous-loops/SKILL.md
translated_at: 2026-06-22
---

# 自主循环技能 (Autonomous Loops Skill)

> 兼容性说明 (v1.8.0)：`autonomous-loops` 保留一个版本。
> 现在规范的技能名称是 `continuous-agent-loop`。新的循环指南
> 应写在那个技能下，而本技能仍然可用，以避免
> 破坏现有工作流。

在循环中自主运行 Claude Code 的模式、架构和参考实现。涵盖从简单的 `claude -p` 流水线 (pipeline) 到完整的 RFC 驱动的多智能体 DAG 编排 (orchestration) 的全部内容。

## 何时使用 (When to Use)

- 搭建无需人工干预的自主开发工作流
- 为你的问题选择合适的循环架构（简单 vs 复杂）
- 构建 CI/CD 风格的持续开发流水线
- 运行带有合并协调的并行智能体 (agent)
- 在循环迭代间实现上下文持久化
- 为自主工作流添加质量门禁 (quality gate) 和清理环节

## 循环模式谱系 (Loop Pattern Spectrum)

从最简单到最复杂：

| 模式 | 复杂度 | 最适合 |
|---------|-----------|----------|
| [顺序流水线](#1-顺序流水线-sequential-pipeline-claude--p) | 低 | 日常开发步骤、脚本化工作流 |
| [NanoClaw REPL](#2-nanoclaw-repl) | 低 | 交互式持久会话 |
| [无限智能体循环](#3-无限智能体循环-infinite-agentic-loop) | 中 | 并行内容生成、规范驱动的工作 |
| [持续 Claude PR 循环](#4-持续-claude-pr-循环-continuous-claude-pr-loop) | 中 | 带 CI 门禁的多日迭代项目 |
| [去冗余模式](#5-去冗余模式-the-de-sloppify-pattern) | 附加 | 任何实现步骤 (Implementer) 后的质量清理 |
| [Ralphinho / RFC 驱动的 DAG](#6-ralphinho--rfc-驱动的-dag-编排-rfc-driven-dag-orchestration) | 高 | 大型功能、带合并队列的多单元并行工作 |

---

## 1. 顺序流水线 (Sequential Pipeline)（`claude -p`）

**最简单的循环。** 将日常开发分解为一系列非交互式的 `claude -p` 调用。每个调用都是一个带有明确提示的聚焦步骤。

### 核心洞察 (Core Insight)

> 如果你连这样的循环都想不出来，那就意味着你连在交互模式下驱动 LLM 修复代码都做不到。

`claude -p` 标志以非交互方式运行 Claude Code，执行提示后退出。链式调用以构建流水线：

```bash
#!/bin/bash
# daily-dev.sh — 功能分支的顺序流水线

set -e

# 步骤 1：实现功能
claude -p "Read the spec in docs/auth-spec.md. Implement OAuth2 login in src/auth/. Write tests first (TDD). Do NOT create any new documentation files."

# 步骤 2：去冗余（清理环节）
claude -p "Review all files changed by the previous commit. Remove any unnecessary type tests, overly defensive checks, or testing of language features (e.g., testing that TypeScript generics work). Keep real business logic tests. Run the test suite after cleanup."

# 步骤 3：验证
claude -p "Run the full build, lint, type check, and test suite. Fix any failures. Do not add new features."

# 步骤 4：提交
claude -p "Create a conventional commit for all staged changes. Use 'feat: add OAuth2 login flow' as the message."
```

### 关键设计原则 (Key Design Principles)

1. **每一步都是独立的** — 每次 `claude -p` 调用都有全新的上下文窗口，步骤之间不会发生上下文泄漏。
2. **顺序很重要** — 步骤按顺序执行。每一步都构建在前一步留下的文件系统状态之上。
3. **负面指令是危险的** — 不要说"不要测试类型系统"。而是添加一个单独的清理步骤（参见[去冗余模式](#5-去冗余模式-the-de-sloppify-pattern)）。
4. **退出码会传递** — `set -e` 在失败时停止流水线。

### 变体 (Variations)

**带模型路由 (model routing)：**
```bash
# 使用 Opus 进行研究（深度推理）
claude -p --model opus "Analyze the codebase architecture and write a plan for adding caching..."

# 使用 Sonnet 实现（快速、能力强）
claude -p "Implement the caching layer according to the plan in docs/caching-plan.md..."

# 使用 Opus 审查（全面）
claude -p --model opus "Review all changes for security issues, race conditions, and edge cases..."
```

**带环境上下文：**
```bash
# 通过文件传递上下文，而不是靠提示长度
echo "Focus areas: auth module, API rate limiting" > .claude-context.md
claude -p "Read .claude-context.md for priorities. Work through them in order."
rm .claude-context.md
```

**带 `--allowedTools` 限制：**
```bash
# 只读分析环节
claude -p --allowedTools "Read,Grep,Glob" "Audit this codebase for security vulnerabilities..."

# 只写实现环节
claude -p --allowedTools "Read,Write,Edit,Bash" "Implement the fixes from security-audit.md..."
```

---

## 2. NanoClaw REPL

**ECC 内置的持久循环。** 一个感知会话的 REPL，同步调用 `claude -p` 并携带完整的对话历史。

```bash
# 启动默认会话
node scripts/claw.js

# 带技能上下文的命名会话
CLAW_SESSION=my-project CLAW_SKILLS=tdd-workflow,security-review node scripts/claw.js
```

### 工作原理 (How It Works)

1. 从 `~/.claude/claw/{session}.md` 加载对话历史
2. 每条用户消息都带着完整历史作为上下文发送给 `claude -p`
3. 响应被追加到会话文件中（以 Markdown 作为数据库）
4. 会话在重启后持续存在

### NanoClaw 与顺序流水线的选择

| 使用场景 | NanoClaw | 顺序流水线 |
|----------|----------|-------------------|
| 交互式探索 | 是 | 否 |
| 脚本化自动化 | 否 | 是 |
| 会话持久化 | 内置 | 手动 |
| 上下文积累 | 每轮递增 | 每步全新 |
| CI/CD 集成 | 较差 | 极好 |

详情请参见 `/claw` 命令文档。

---

## 3. 无限智能体循环 (Infinite Agentic Loop)

**一个双提示系统**，用于编排并行子智能体 (sub-agent) 以完成规范驱动的生成任务。由 disler 开发（致谢：@disler）。

### 架构：双提示系统 (Two-Prompt System)

```
PROMPT 1 (编排器)              PROMPT 2 (子智能体)
┌─────────────────────┐             ┌──────────────────────┐
│ 解析规范文件          │             │ 接收完整上下文        │
│ 扫描输出目录          │  部署      │ 读取分配编号          │
│ 规划迭代              │────────────│ 严格执行规范          │
│ 分配创意方向          │  N 个智能体 │ 生成唯一输出          │
│ 管理波次              │             │ 保存到输出目录        │
└─────────────────────┘             └──────────────────────┘
```

### 模式 (The Pattern)

1. **规范分析 (Spec Analysis)** — 编排器读取定义生成内容的规范文件 (Markdown)
2. **目录侦察 (Directory Recon)** — 扫描现有输出以找到最高的迭代编号
3. **并行部署 (Parallel Deployment)** — 启动 N 个子智能体，每个智能体获得：
   - 完整规范
   - 一个唯一的创意方向
   - 一个特定的迭代编号（无冲突）
   - 现有迭代的快照（以确保唯一性）
4. **波次管理 (Wave Management)** — 在无限模式下，部署 3-5 个智能体的波次，直到上下文耗尽

### 通过 Claude Code 命令实现

创建 `.claude/commands/infinite.md`：

```markdown
Parse the following arguments from $ARGUMENTS:
1. spec_file — path to the specification markdown
2. output_dir — where iterations are saved
3. count — integer 1-N or "infinite"

PHASE 1: Read and deeply understand the specification.
PHASE 2: List output_dir, find highest iteration number. Start at N+1.
PHASE 3: Plan creative directions — each agent gets a DIFFERENT theme/approach.
PHASE 4: Deploy sub-agents in parallel (Task tool). Each receives:
  - Full spec text
  - Current directory snapshot
  - Their assigned iteration number
  - Their unique creative direction
PHASE 5 (infinite mode): Loop in waves of 3-5 until context is low.
```

**调用：**
```bash
/project:infinite specs/component-spec.md src/ 5
/project:infinite specs/component-spec.md src/ infinite
```

### 批处理策略 (Batching Strategy)

| 数量 | 策略 |
|-------|----------|
| 1-5 | 所有智能体同时运行 |
| 6-20 | 每批 5 个 |
| 无限 | 每波 3-5 个，逐步提升复杂度 |

### 关键洞察：通过分配确保唯一性

不要依赖智能体自行区分。编排器**分配**给每个智能体一个特定的创意方向和迭代编号。这样可以防止并行智能体之间产生重复概念。

---

## 4. 持续 Claude PR 循环 (Continuous Claude PR Loop)

**一个生产级别的 shell 脚本**，以持续循环运行 Claude Code，创建 PR、等待 CI 并自动合并。由 AnandChowdhary 创建（致谢：@AnandChowdhary）。

### 核心循环 (Core Loop)

```
┌─────────────────────────────────────────────────────┐
│  持续 CLAUDE 迭代                                    │
│                                                     │
│  1. 创建分支 (continuous-claude/iteration-N)        │
│  2. 运行 claude -p，携带增强提示                      │
│  3. （可选）审查环节——单独的 claude -p                │
│  4. 提交更改（Claude 生成提交信息）                    │
│  5. 推送 + 创建 PR（gh pr create）                    │
│  6. 等待 CI 检查（轮询 gh pr checks）                 │
│  7. CI 失败？→ 自动修复环节（claude -p）              │
│  8. 合并 PR（squash/merge/rebase）                   │
│  9. 回到 main → 重复                                 │
│                                                     │
│  限制方式：--max-runs N | --max-cost $X              │
│            --max-duration 2h | 完成信号               │
└─────────────────────────────────────────────────────┘
```

### 安装 (Installation)

> **警告：** 请从持续 Claude (continuous-claude) 的仓库中审查代码后安装。不要直接将外部脚本通过管道传给 bash。

### 用法 (Usage)

```bash
# 基础用法：10 次迭代
continuous-claude --prompt "Add unit tests for all untested functions" --max-runs 10

# 按成本限制
continuous-claude --prompt "Fix all linter errors" --max-cost 5.00

# 按时间限制
continuous-claude --prompt "Improve test coverage" --max-duration 8h

# 带代码审查环节
continuous-claude \
  --prompt "Add authentication feature" \
  --max-runs 10 \
  --review-prompt "Run npm test && npm run lint, fix any failures"

# 通过工作树 (worktree) 并行执行
continuous-claude --prompt "Add tests" --max-runs 5 --worktree tests-worker &
continuous-claude --prompt "Refactor code" --max-runs 5 --worktree refactor-worker &
wait
```

### 跨迭代上下文：SHARED_TASK_NOTES.md

关键的创新之处：一个 `SHARED_TASK_NOTES.md` 文件在迭代之间持续存在：

```markdown
## Progress
- [x] Added tests for auth module (iteration 1)
- [x] Fixed edge case in token refresh (iteration 2)
- [ ] Still need: rate limiting tests, error boundary tests

## Next Steps
- Focus on rate limiting module next
- The mock setup in tests/helpers.ts can be reused
```

Claude 在迭代开始时读取此文件，并在迭代结束时更新它。这桥接了独立 `claude -p` 调用之间的上下文鸿沟。

### CI 失败恢复 (CI Failure Recovery)

当 PR 检查失败时，持续 Claude (Continuous Claude) 会自动：
1. 通过 `gh run list` 获取失败的运行 ID
2. 启动一个新的 `claude -p`，携带 CI 修复上下文
3. Claude 通过 `gh run view` 检查日志、修复代码、提交并推送
4. 重新等待检查结果（最多 `--ci-retry-max` 次尝试）

### 完成信号 (Completion Signal)

Claude 可以通过输出一条魔幻短语来发出"我完成了"的信号：

```bash
continuous-claude \
  --prompt "Fix all bugs in the issue tracker" \
  --completion-signal "CONTINUOUS_CLAUDE_PROJECT_COMPLETE" \
  --completion-threshold 3  # 连续发出 3 次信号后停止
```

连续三次迭代发出完成信号即停止循环，防止在已完成的任务上浪费运行次数。

### 关键配置 (Key Configuration)

| 标志 | 用途 |
|------|---------|
| `--max-runs N` | 在 N 次成功迭代后停止 |
| `--max-cost $X` | 在花费 $X 后停止 |
| `--max-duration 2h` | 在经过指定时间后停止 |
| `--merge-strategy squash` | squash、merge 或 rebase |
| `--worktree <name>` | 通过 git 工作树并行执行 |
| `--disable-commits` | 空跑模式（无 git 操作） |
| `--review-prompt "..."` | 每次迭代添加审查环节 |
| `--ci-retry-max N` | 自动修复 CI 失败（默认：1） |

---

## 5. 去冗余模式 (The De-Sloppify Pattern)

**任何循环的附加模式。** 在每个实现步骤 (Implementer) 之后添加一个专门的清理/重构步骤。

### 问题 (The Problem)

当你要求 LLM 使用 TDD 实现功能时，它会过于字面地理解"写测试"：
- 测试 TypeScript 类型系统是否工作（测试 `typeof x === 'string'`）
- 对类型系统已经保证的内容添加过度防御性的运行时检查
- 测试框架行为而不是业务逻辑
- 过度错误处理掩盖了实际代码

### 为什么不用负面指令？

在实现器的提示中添加"不要测试类型系统"或"不要添加不必要的检查"会产生下游影响：
- 模型对所有测试都变得犹豫不决
- 它会跳过合法的边界情况测试
- 质量不可预测地下降

### 解决方案：独立环节 (Separate Pass)

与其限制实现器，不如让它全面执行。然后添加一个专注的清理智能体：

```bash
# 步骤 1：实现（让它全面执行）
claude -p "Implement the feature with full TDD. Be thorough with tests."

# 步骤 2：去冗余（独立上下文，专注清理）
claude -p "Review all changes in the working tree. Remove:
- Tests that verify language/framework behavior rather than business logic
- Redundant type checks that the type system already enforces
- Over-defensive error handling for impossible states
- Console.log statements
- Commented-out code

Keep all business logic tests. Run the test suite after cleanup to ensure nothing breaks."
```

### 在循环上下文中

```bash
for feature in "${features[@]}"; do
  # 实现
  claude -p "Implement $feature with TDD."

  # 去冗余
  claude -p "Cleanup pass: review changes, remove test/code slop, run tests."

  # 验证
  claude -p "Run build + lint + tests. Fix any failures."

  # 提交
  claude -p "Commit with message: feat: add $feature"
done
```

### 关键洞察 (Key Insight)

> 与其添加会对下游质量产生影响的负面指令，不如添加一个单独的去冗余环节。两个聚焦的智能体胜过一个受约束的智能体。

---

## 6. Ralphinho / RFC 驱动的 DAG 编排 (RFC-Driven DAG Orchestration)

**最复杂的模式。** 一个 RFC 驱动的多智能体流水线，将规范分解为依赖 DAG (dependency DAG)，通过分层质量流水线运行每个单元，并通过智能体驱动的合并队列 (merge queue) 将其落地。由 enitrat 创建（致谢：@enitrat）。

### 架构概览 (Architecture Overview)

```
RFC/PRD 文档
       │
       ▼
  分解 (AI)
  将 RFC 分解为带有依赖 DAG 的工作单元
       │
       ▼
┌──────────────────────────────────────────────────────┐
│  RALPH 循环（最多 3 轮）                              │
│                                                      │
│  对于每个 DAG 层（按依赖顺序顺序执行）：                │
│                                                      │
│  ┌── 质量流水线（每个单元并行）────────────────────┐  │
│  │  每个单元在自己的工作树中：                      │  │
│  │  研究 → 规划 → 实现 → 测试 → 审查              │  │
│  │  （深度根据复杂度层级变化）                      │  │
│  └────────────────────────────────────────────────┘  │
│                                                      │
│  ┌── 合并队列 ─────────────────────────────────────┐  │
│  │  变基到 main → 运行测试 → 合并或驱逐            │  │
│  │  被驱逐的单元带冲突上下文重新进入                │  │
│  └────────────────────────────────────────────────┘  │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### RFC 分解 (RFC Decomposition)

AI 读取 RFC 并生成工作单元：

```typescript
interface WorkUnit {
  id: string;              // kebab-case 标识符
  name: string;            // 可读名称
  rfcSections: string[];   // 该单元处理的 RFC 章节
  description: string;     // 详细描述
  deps: string[];          // 依赖（其他单元 ID）
  acceptance: string[];    // 具体的验收标准
  tier: "trivial" | "small" | "medium" | "large";
}
```

**分解规则：**
- 偏好更少、内聚的单元（最小化合并风险）
- 最小化跨单元文件重叠（避免冲突）
- 保持测试与实现在一起（永远不要分开"实现 X" + "测试 X"）
- 仅在存在真实代码依赖时设置依赖关系

依赖 DAG 决定执行顺序：
```
层 0: [unit-a, unit-b]     ← 无依赖，并行运行
层 1: [unit-c]             ← 依赖于 unit-a
层 2: [unit-d, unit-e]     ← 依赖于 unit-c
```

### 复杂度层级 (Complexity Tiers)

不同层级获得不同的流水线深度：

| 层级 | 流水线阶段 |
|------|----------------|
| **trivial** | implement → test |
| **small** | implement → test → code-review |
| **medium** | research → plan → implement → test → PRD-review + code-review → review-fix |
| **large** | research → plan → implement → test → PRD-review + code-review → review-fix → final-review |

这样可以防止对简单变更进行昂贵操作，同时确保架构变更得到全面审查。

### 独立的上下文窗口（消除作者偏见）

每个阶段在自己的智能体进程中运行，拥有自己的上下文窗口：

| 阶段 | 模型 | 目的 |
|-------|-------|---------|
| 研究 (Research) | Sonnet | 阅读代码库 + RFC，产生上下文文档 |
| 规划 (Plan) | Opus | 设计实现步骤 |
| 实现 (Implement) | Codex | 按照规划编写代码 |
| 测试 (Test) | Sonnet | 运行构建 + 测试套件 |
| PRD 审查 (PRD Review) | Sonnet | 规范合规性检查 |
| 代码审查 (Code Review) | Opus | 质量 + 安全检查 |
| 审查修复 (Review Fix) | Codex | 处理审查问题 |
| 最终审查 (Final Review) | Opus | 质量门禁（仅 large 层级） |

**关键设计：** 审查者从未编写过它正在审查的代码。这消除了作者偏见——这是自我审查中最常见的遗漏问题来源。

### 带驱逐的合并队列 (Merge Queue with Eviction)

质量流水线完成后，单元进入合并队列：

```
单元分支
    │
    ├─ 变基到 main
    │   └─ 冲突？→ 驱逐（捕获冲突上下文）
    │
    ├─ 运行构建 + 测试
    │   └─ 失败？→ 驱逐（捕获测试输出）
    │
    └─ 通过 → 快进 main，推送，删除分支
```

**文件重叠智能：**
- 不重叠的单元投机性地并行落地
- 重叠的单元逐个落地，每次进行变基

**驱逐恢复：**
被驱逐时，捕获完整上下文（冲突文件、差异、测试输出）并在下一轮 Ralph 中反馈给实现器：

```markdown
## MERGE CONFLICT — RESOLVE BEFORE NEXT LANDING

Your previous implementation conflicted with another unit that landed first.
Restructure your changes to avoid the conflicting files/lines below.

{full eviction context with diffs}
```

### 阶段之间的数据流 (Data Flow Between Stages)

```
research.contextFilePath ──────────────────→ plan
plan.implementationSteps ──────────────────→ implement
implement.{filesCreated, whatWasDone} ─────→ test, reviews
test.failingSummary ───────────────────────→ reviews, implement (next pass)
reviews.{feedback, issues} ────────────────→ review-fix → implement (next pass)
final-review.reasoning ────────────────────→ implement (next pass)
evictionContext ───────────────────────────→ implement (after merge conflict)
```

### 工作树隔离 (Worktree Isolation)

每个单元在隔离的工作树中运行（使用 jj/Jujutsu，而非 git）：
```
/tmp/workflow-wt-{unit-id}/
```

同一单元的流水线阶段**共享**一个工作树，在研究 → 规划 → 实现 → 测试 → 审查过程中保持状态（上下文文件、规划文件、代码变更）。

### 关键设计原则 (Key Design Principles)

1. **确定性执行** — 预先分解锁定了并行性和执行顺序
2. **在杠杆点进行人工审查** — 工作计划是单个杠杆作用最大的干预点
3. **关注点分离** — 每个阶段在独立的上下文窗口中由独立的智能体处理
4. **带上下文的问题恢复** — 完整的驱逐上下文支持智能重跑，而非盲目重试
5. **层级驱动深度** — 琐碎变更跳过研究/审查；大型变更获得最大程度审查
6. **可恢复工作流** — 完整状态持久化到 SQLite；可从任何点恢复

### 何时使用 Ralphinho 与更简单的模式

| 信号 | 使用 Ralphinho | 使用更简单的模式 |
|--------|--------------|-------------------|
| 多个相互依赖的工作单元 | 是 | 否 |
| 需要并行实现 | 是 | 否 |
| 合并冲突可能性高 | 是 | 否（顺序就足够） |
| 单文件变更 | 否 | 是（顺序流水线） |
| 多日项目 | 是 | 可能（continuous-claude） |
| 规范/RFC 已编写好 | 是 | 可能 |
| 快速迭代单一事项 | 否 | 是（NanoClaw 或流水线） |

---

## 选择合适的模式 (Choosing the Right Pattern)

### 决策矩阵 (Decision Matrix)

```
任务是一个单一的聚焦变更吗？
├─ 是 → 顺序流水线 (Sequential Pipeline) 或 NanoClaw
└─ 否 → 是否有书面的规范/RFC？
         ├─ 是 → 是否需要并行实现？
         │        ├─ 是 → Ralphinho（DAG 编排）
         │        └─ 否 → 持续 Claude（迭代 PR 循环）
         └─ 否 → 是否需要同一事物的多种变体？
                  ├─ 是 → 无限智能体循环（规范驱动生成）
                  └─ 否 → 带去冗余的顺序流水线
```

### 组合模式 (Combining Patterns)

这些模式可以很好地组合：

1. **顺序流水线 + 去冗余** — 最常见的组合。每个实现步骤后跟一个清理环节。

2. **持续 Claude + 去冗余** — 每次迭代添加带有去冗余指令的 `--review-prompt`。

3. **任何循环 + 验证** — 使用 ECC 的 `/verify` 命令或 `verification-loop` 技能作为提交前的门禁。

4. **Ralphinho 的分层方法用于更简单的循环** — 即使在顺序流水线中，你也可以将简单任务路由到 Haiku，复杂任务路由到 Opus：
   ```bash
   # 简单格式化修复
   claude -p --model haiku "Fix the import ordering in src/utils.ts"

   # 复杂架构变更
   claude -p --model opus "Refactor the auth module to use the strategy pattern"
   ```

---

## 反模式 (Anti-Patterns)

### 常见错误 (Common Mistakes)

1. **没有退出条件的无限循环** — 始终设置 max-runs、max-cost、max-duration 或完成信号。

2. **迭代之间没有上下文桥接** — 每次 `claude -p` 调用都是全新开始。使用 `SHARED_TASK_NOTES.md` 或文件系统状态来桥接上下文。

3. **重试相同的失败** — 如果一次迭代失败，不要只是重试。捕获错误上下文并将其输入到下一次尝试中。

4. **用负面指令代替清理环节** — 不要说"不要做 X"。添加一个单独移除 X 的环节。

5. **所有智能体在同一个上下文窗口中** — 对于复杂工作流，将关注点分离到不同的智能体进程中。审查者不应是作者。

6. **忽略并行工作中的文件重叠** — 如果两个并行智能体可能编辑同一个文件，你需要一个合并策略（顺序落地、变基或冲突解决）。

---

## 参考 (References)

| 项目 | 作者 | 链接 |
|---------|--------|------|
| Ralphinho | enitrat | credit: @enitrat |
| 无限智能体循环 (Infinite Agentic Loop) | disler | credit: @disler |
| 持续 Claude (Continuous Claude) | AnandChowdhary | credit: @AnandChowdhary |
| NanoClaw | ECC | 本仓库中的 `/claw` 命令 |
| 验证循环 (Verification Loop) | ECC | 本仓库中的 `skills/verification-loop/` |

---
name: dmux-workflows
description: 使用 dmux（面向 AI 代理的 tmux 窗格管理器）进行多代理编排。涵盖跨 Claude Code、Codex、OpenCode 及其他 harness 的并行代理工作流模式。当并行运行多个代理会话或协调多代理开发工作流时使用。
translated_from: SKILL.md
translated_at: 2026-06-22
metadata:
  origin: ECC
---

# dmux 工作流 (dmux Workflows)

使用 dmux（一种面向 agent harness 的 tmux 窗格管理器）编排并行 AI 代理 (AI agent) 会话。

## 何时激活 (When to Activate)

- 并行运行多个代理会话时
- 协调跨 Claude Code、Codex 及其他 harness 的工作时
- 适合分而治之并行处理的复杂任务
- 用户提到"并行运行"、"拆分工作"、"使用 dmux"或"多代理"时

## 什么是 dmux (What is dmux)

dmux 是一个基于 tmux 的编排工具，用于管理 AI 代理窗格：
- 按 `n` 创建新窗格并输入提示词
- 按 `m` 将窗格输出合并回主会话
- 支持：Claude Code、Codex、OpenCode、Cline、Gemini、Qwen

**安装：** 审阅包后从其仓库安装 dmux。参见 [github.com/standardagents/dmux](https://github.com/standardagents/dmux)

## 快速开始 (Quick Start)

```bash
# Start dmux session
dmux

# Create agent panes (press 'n' in dmux, then type prompt)
# Pane 1: "Implement the auth middleware in src/auth/"
# Pane 2: "Write tests for the user service"
# Pane 3: "Update API documentation"

# Each pane runs its own agent session
# Press 'm' to merge results back
```

## 工作流模式 (Workflow Patterns)

### 模式 1：调研 + 实现 (Research + Implement)

将调研和实现拆分到并行轨道：

```
Pane 1 (Research): "Research best practices for rate limiting in Node.js.
  Check current libraries, compare approaches, and write findings to
  /tmp/rate-limit-research.md"

Pane 2 (Implement): "Implement rate limiting middleware for our Express API.
  Start with a basic token bucket, we'll refine after research completes."

# After Pane 1 completes, merge findings into Pane 2's context
```

### 模式 2：多文件功能开发 (Multi-File Feature)

在独立文件之间并行化工作：

```
Pane 1: "Create the database schema and migrations for the billing feature"
Pane 2: "Build the billing API endpoints in src/api/billing/"
Pane 3: "Create the billing dashboard UI components"

# Merge all, then do integration in main pane
```

### 模式 3：测试 + 修复循环 (Test + Fix Loop)

在一个窗格中运行测试，在另一个窗格中修复：

```
Pane 1 (Watcher): "Run the test suite in watch mode. When tests fail,
  summarize the failures."

Pane 2 (Fixer): "Fix failing tests based on the error output from pane 1"
```

### 模式 4：跨工具协作 (Cross-Harness)

针对不同任务使用不同的 AI 工具：

```
Pane 1 (Claude Code): "Review the security of the auth module"
Pane 2 (Codex): "Refactor the utility functions for performance"
Pane 3 (Claude Code): "Write E2E tests for the checkout flow"
```

### 模式 5：代码审查流水线 (Code Review Pipeline)

并行审查视角：

```
Pane 1: "Review src/api/ for security vulnerabilities"
Pane 2: "Review src/api/ for performance issues"
Pane 3: "Review src/api/ for test coverage gaps"

# Merge all reviews into a single report
```

## 最佳实践 (Best Practices)

1. **仅限独立任务。** 不要并行化彼此输出依赖的任务。
2. **明确边界。** 每个窗格应处理不同的文件或关注点。
3. **战略性合并。** 在合并前审查窗格输出以避免冲突。
4. **使用 git worktrees。** 对于容易发生文件冲突的工作，为每个窗格使用单独的 worktree。
5. **资源意识。** 每个窗格消耗 API 令牌 — 保持总窗格数不超过 5-6 个。

## Git Worktree 集成 (Git Worktree Integration)

针对涉及重叠文件的任务：

```bash
# Create worktrees for isolation
git worktree add -b feat/auth ../feature-auth HEAD
git worktree add -b feat/billing ../feature-billing HEAD

# Run agents in separate worktrees
# Pane 1: cd ../feature-auth && claude
# Pane 2: cd ../feature-billing && claude

# Merge branches when done
git merge feat/auth
git merge feat/billing
```

## 互补工具 (Complementary Tools)

| 工具 (Tool) | 作用 (What It Does) | 何时使用 (When to Use) |
|------|-------------|-------------|
| **dmux** | 代理的 tmux 窗格管理 | 并行代理会话 |
| **Superset** | 面向 10+ 并行代理的终端 IDE | 大规模编排 |
| **Claude Code Task 工具** | 进程内子代理生成 | 会话内的程序化并行 |
| **Codex 多代理** | 内置代理角色 | Codex 特定的并行工作 |

## ECC 辅助工具 (ECC Helper)

ECC 现在包含一个辅助工具，用于通过独立的 git worktrees 进行外部 tmux 窗格编排：

```bash
node scripts/orchestrate-worktrees.js plan.json --execute
```

示例 `plan.json`：

```json
{
  "sessionName": "skill-audit",
  "baseRef": "HEAD",
  "launcherCommand": "codex exec --cwd {worktree_path} --task-file {task_file}",
  "workers": [
    { "name": "docs-a", "task": "Fix skills 1-4 and write handoff notes." },
    { "name": "docs-b", "task": "Fix skills 5-8 and write handoff notes." }
  ]
}
```

该辅助工具会：
- 为每个 worker 创建一个带分支的 git worktree
- 可选地将主检出中的选定 `seedPaths` 覆盖到每个 worker 的 worktree 中
- 在每个 worker 的 `.orchestration/<session>/` 目录下写入 `task.md`、`handoff.md` 和 `status.md` 文件
- 启动一个 tmux 会话，每个 worker 一个窗格
- 在每个窗格中启动对应的 worker 命令
- 将主窗格留给编排器使用

当 worker 需要访问尚未包含在 `HEAD` 中的脏文件或未跟踪的本地文件（如本地编排脚本、草稿计划或文档）时，使用 `seedPaths`：

```json
{
  "sessionName": "workflow-e2e",
  "seedPaths": [
    "scripts/orchestrate-worktrees.js",
    "scripts/lib/tmux-worktree-orchestrator.js",
    ".claude/plan/workflow-e2e-test.json"
  ],
  "launcherCommand": "bash {repo_root}/scripts/orchestrate-codex-worker.sh {task_file} {handoff_file} {status_file}",
  "workers": [
    { "name": "seed-check", "task": "Verify seeded files are present before starting work." }
  ]
}
```

## 故障排查 (Troubleshooting)

- **窗格无响应：** 直接切换到该窗格或使用 `tmux capture-pane -pt <session>:0.<pane-index>` 检查。
- **合并冲突：** 使用 git worktrees 隔离每个窗格的文件变更。
- **高令牌消耗：** 减少并行窗格数量。每个窗格都是一个完整的代理会话。
- **tmux 未找到：** 使用 `brew install tmux`（macOS）或 `apt install tmux`（Linux）安装。

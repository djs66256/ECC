---
name: claude-devfleet
description: 通过 Claude DevFleet 编排多智能体（multi-agent）编码任务 — 规划项目、在隔离的工作树（worktree）中调度并行智能体（agent）、监控进度并读取结构化报告。
translated_from: claude-devfleet/SKILL.md
translated_at: 2026-06-22
metadata:
  origin: community
---

# Claude DevFleet 多智能体编排（Multi-Agent Orchestration）

## 何时使用（When to Use）

当您需要派发多个 Claude Code 智能体（agent）并行处理编码任务时，请使用此技能。每个智能体在隔离的 git 工作树（worktree）中运行，拥有完整的工具支持。

## 设置（Setup）

DevFleet 服务器是一个独立的项目，不随 ECC 捆绑。请先从它的仓库安装并运行：

<https://github.com/LEC-AI/claude-devfleet>

然后通过 MCP（Model Context Protocol）连接运行中的实例：

```bash
claude mcp add devfleet --transport http http://localhost:18801/mcp
```

首次使用前，请验证监听 18801 端口的进程是您安装的 DevFleet 二进制文件（有关 localhost MCP 服务器的说明请参见 SECURITY.md）。

## 工作原理（How It Works）

```
User → "Build a REST API with auth and tests"
  ↓
plan_project(prompt) → project_id + mission DAG
  ↓
Show plan to user → get approval
  ↓
dispatch_mission(M1) → Agent 1 spawns in worktree
  ↓
M1 completes → auto-merge → auto-dispatch M2 (depends_on M1)
  ↓
M2 completes → auto-merge
  ↓
get_report(M2) → files_changed, what_done, errors, next_steps
  ↓
Report back to user
```

### 工具（Tools）

| 工具（Tool） | 用途（Purpose） |
|------|---------|
| `plan_project(prompt)` | AI 将描述分解为具有链式任务（mission）的项目 |
| `create_project(name, path?, description?)` | 手动创建项目，返回 `project_id` |
| `create_mission(project_id, title, prompt, depends_on?, auto_dispatch?)` | 添加任务。`depends_on` 是任务 ID 的字符串列表（例如 `["abc-123"]`）。设置 `auto_dispatch=true` 可在依赖条件满足时自动派发。 |
| `dispatch_mission(mission_id, model?, max_turns?)` | 启动智能体执行任务 |
| `cancel_mission(mission_id)` | 停止正在运行的智能体 |
| `wait_for_mission(mission_id, timeout_seconds?)` | 阻塞直到任务完成（见下方说明） |
| `get_mission_status(mission_id)` | 检查任务进度（不阻塞） |
| `get_report(mission_id)` | 读取结构化报告（变更文件、测试情况、错误、后续步骤） |
| `get_dashboard()` | 系统概览：运行中的智能体、统计数据、近期活动 |
| `list_projects()` | 浏览所有项目 |
| `list_missions(project_id, status?)` | 列出项目中的任务 |

> **关于 `wait_for_mission` 的说明：** 此方法会阻塞对话，最长持续 `timeout_seconds` 秒（默认 600）。对于长时间运行的任务，建议改用 `get_mission_status` 每 30-60 秒轮询一次，这样用户可以看到进度更新。

### 工作流：规划 → 派发 → 监控 → 报告（Plan → Dispatch → Monitor → Report）

1. **规划（Plan）**：调用 `plan_project(prompt="...")` → 返回 `project_id` 以及带有 `depends_on` 依赖链和 `auto_dispatch=true` 的任务列表。
2. **展示计划（Show plan）**：向用户展示任务标题、类型和依赖链。
3. **派发（Dispatch）**：对根任务（`depends_on` 为空的任务）调用 `dispatch_mission(mission_id=<first_mission_id>)`。其余任务在其依赖完成时自动派发（因为 `plan_project` 为它们设置了 `auto_dispatch=true`）。
4. **监控（Monitor）**：调用 `get_mission_status(mission_id=...)` 或 `get_dashboard()` 检查进度。
5. **报告（Report）**：任务完成后调用 `get_report(mission_id=...)`，向用户汇报关键结果。

### 并发（Concurrency）

DevFleet 默认最多同时运行 3 个智能体（可通过 `DEVFLEET_MAX_AGENTS` 配置）。当所有槽位（slot）占满时，设置了 `auto_dispatch=true` 的任务会在任务监视器中排队，待槽位释放后自动派发。查看 `get_dashboard()` 可了解当前槽位使用情况。

## 示例（Examples）

### 全自动：规划并启动（Full auto: plan and launch）

1. `plan_project(prompt="...")` → 显示包含任务和依赖的计划。
2. 派发第一个任务（`depends_on` 为空的那个）。
3. 其余任务在依赖解决后自动派发（它们设置了 `auto_dispatch=true`）。
4. 向用户报告项目 ID 和任务数量，让用户知道已启动了什么。
5. 定期调用 `get_mission_status` 或 `get_dashboard()` 轮询，直到所有任务达到终态（`completed`、`failed` 或 `cancelled`）。
6. 对每个达到终态的任务调用 `get_report(mission_id=...)` — 汇总成功信息，指出失败及其错误和后续步骤。

### 手动：分步控制（Manual: step-by-step control）

1. `create_project(name="My Project")` → 返回 `project_id`。
2. 为第一个（根）任务调用 `create_mission(project_id=project_id, title="...", prompt="...", auto_dispatch=true)` → 记录 `root_mission_id`。
   为每个后续任务调用 `create_mission(project_id=project_id, title="...", prompt="...", auto_dispatch=true, depends_on=["<root_mission_id>"])`。
3. 对第一个任务调用 `dispatch_mission(mission_id=...)` 启动链条。
4. 完成后调用 `get_report(mission_id=...)`。

### 带审查的顺序执行（Sequential with review）

1. `create_project(name="...")` → 获取 `project_id`。
2. `create_mission(project_id=project_id, title="Implement feature", prompt="...")` → 获取 `impl_mission_id`。
3. `dispatch_mission(mission_id=impl_mission_id)`，然后使用 `get_mission_status` 轮询直到完成。
4. `get_report(mission_id=impl_mission_id)` 审查结果。
5. `create_mission(project_id=project_id, title="Review", prompt="...", depends_on=[impl_mission_id], auto_dispatch=true)` — 由于依赖已满足，自动启动。

## 指南（Guidelines）

- 在派发之前，始终先向用户确认计划，除非用户已明确表示直接进行。
- 报告状态时包含任务标题和 ID。
- 如果任务失败，先读取其报告再重试。
- 批量派发之前，先检查 `get_dashboard()` 了解智能体槽位可用情况。
- 任务依赖形成有向无环图（DAG）— 不要创建循环依赖。
- 每个智能体在隔离的 git 工作树中运行，完成后自动合并。如果发生合并冲突，变更保留在智能体的工作树分支上，供手动解决。
- 手动创建任务时，如果希望依赖完成后自动触发，务必设置 `auto_dispatch=true`。未设置此标志时，任务将保持 `draft`（草稿）状态。

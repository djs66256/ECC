---
description: 使用 Claude DevFleet 编排并行 Claude Code 智能体 — 用自然语言规划项目，将智能体派发到隔离的工作树（worktree），监控进度，并读取结构化报告。
translated_from: devfleet.md
translated_at: 2026-06-21
---

# DevFleet — 多智能体编排 (Multi-Agent Orchestration)

使用 Claude DevFleet 编排并行的 Claude Code 智能体。每个智能体在隔离的 git worktree 内运行，拥有完整的工具链。

需要 DevFleet MCP 服务器：`claude mcp add devfleet --transport http http://localhost:18801/mcp`

## 流程

```
用户描述项目
  → plan_project(prompt) → 任务 DAG 与依赖关系
  → 展示计划，获取批准
  → dispatch_mission(M1) → 智能体在工作区生成
  → M1 完成 → 自动合并 → M2 自动派发（依赖于 M1）
  → M2 完成 → 自动合并
  → get_report(M2) → 文件变更、完成内容、错误、后续步骤
  → 向用户报告摘要
```

## 工作流

1. **根据用户的描述规划项目**：

```
mcp__devfleet__plan_project(prompt="<ユーザーの説明>")
```

这将返回一个包含链式任务的项目。向用户展示以下内容：

* 项目名称和 ID
* 每个任务：标题、类型、依赖关系
* 依赖关系 DAG（哪些任务阻塞了哪些任务）

2. **在派发前等待用户批准**。清晰展示计划。

3. **派发第一个任务**（`depends_on` 为空的任务）：

```
mcp__devfleet__dispatch_mission(mission_id="<first_mission_id>")
```

其余任务在依赖关系完成后会自动派发（因为 `plan_project` 以 `auto_dispatch=true` 创建任务）。如果使用 `create_mission` 手动创建任务，需要显式设置 `auto_dispatch=true` 以启用此行为。

4. **监控进度** — 查看正在执行的内容：

```
mcp__devfleet__get_dashboard()
```

或查看特定任务：

```
mcp__devfleet__get_mission_status(mission_id="<id>")
```

对于长时间运行的任务，优先使用 `get_mission_status` 轮询而非 `wait_for_mission`，以便用户能查看进度更新。

5. **读取每个已完成任务的报告**：

```
mcp__devfleet__get_report(mission_id="<mission_id>")
```

对每个达到结束状态的任务调用此工具。报告包含 files\_changed、what\_done、what\_open、what\_tested、what\_untested、next\_steps、errors\_encountered。

## 所有可用工具

| 工具 | 用途 |
|------|---------|
| `plan_project(prompt)` | AI 将描述分解为 `auto_dispatch=true` 的链式任务 |
| `create_project(name, path?, description?)` | 手动创建项目，返回 `project_id` |
| `create_mission(project_id, title, prompt, depends_on?, auto_dispatch?)` | 添加任务。`depends_on` 是任务 ID 字符串列表 |
| `dispatch_mission(mission_id, model?, max_turns?)` | 启动智能体 |
| `cancel_mission(mission_id)` | 停止正在运行的智能体 |
| `wait_for_mission(mission_id, timeout_seconds?)` | 阻塞直到完成（长任务优先使用轮询） |
| `get_mission_status(mission_id)` | 非阻塞检查进度 |
| `get_report(mission_id)` | 读取结构化报告 |
| `get_dashboard()` | 系统概览 |
| `list_projects()` | 浏览项目 |
| `list_missions(project_id, status?)` | 列出任务 |

## 指南

* 除非用户明确说"请开始"，否则在派发前务必确认计划
* 报告状态时包含任务的标题和 ID
* 如果任务失败，在重试前先读取其报告以了解错误
* 智能体的并发执行数可配置（默认：3）。超出限制的任务将排队，当有空闲槽位时自动派发。可通过 `get_dashboard()` 查看槽位可用性
* 依赖关系形成 DAG — 绝不能创建循环依赖
* 每个智能体在完成时自动合并 worktree。如果发生合并冲突，更改将保留在 worktree 分支上以供手动解决

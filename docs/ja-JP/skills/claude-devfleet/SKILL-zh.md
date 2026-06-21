---
name: claude-devfleet
description: 通过 Claude DevFleet 编排多智能体编码任务 — 规划项目，在隔离的工作树中派遣并行智能体，监控进度，阅读结构化报告。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Claude DevFleet 多智能体编排

## 使用时机

当需要派遣多个 Claude Code 智能体并行处理编码任务时使用此技能。每个智能体在独立的 git 工作树中运行，拥有完整的工具功能。

需要运行中的 Claude DevFleet 实例，并通过 MCP 连接：
```bash
claude mcp add devfleet --transport http http://localhost:18801/mcp
```

## 工作原理

```
User → "构建带认证和测试的 REST API"
  ↓
plan_project(prompt) → project_id + mission DAG
  ↓
向用户显示计划 → 获取批准
  ↓
dispatch_mission(M1) → 智能体 1 在工作树中生成
  ↓
M1 完成 → 自动合并 → M2 自动派遣（依赖于 M1）
  ↓
M2 完成 → 自动合并
  ↓
get_report(M2) → files_changed、what_done、errors、next_steps
  ↓
向用户报告
```

### 工具

| Tool | Purpose |
|------|---------|
| `plan_project(prompt)` | AI 将描述拆分为带任务链的项目 |
| `create_project(name, path?, description?)` | 手动创建项目，返回 `project_id` |
| `create_mission(project_id, title, prompt, depends_on?, auto_dispatch?)` | 添加任务。`depends_on` 是任务 ID 字符串列表。`auto_dispatch=true` 时依赖满足后自动启动。 |
| `dispatch_mission(mission_id, model?, max_turns?)` | 在任务上启动智能体 |
| `cancel_mission(mission_id)` | 停止正在运行的智能体 |
| `wait_for_mission(mission_id, timeout_seconds?)` | 阻塞直到任务完成 |
| `get_mission_status(mission_id)` | 非阻塞检查任务进度 |
| `get_report(mission_id)` | 读取结构化报告 |
| `get_dashboard()` | 系统概览：运行中的智能体、统计信息 |
| `list_projects()` | 浏览所有项目 |
| `list_missions(project_id, status?)` | 列出项目内的任务 |

## 工作流

1. **规划**：调用 `plan_project(prompt="...")` → 获取 `project_id` + 任务列表
2. **展示**：向用户展示任务计划
3. **派遣**：在第一个任务上调用 `dispatch_mission()`
4. **监控**：使用 `get_mission_status()` 检查进度
5. **报告**：完成时使用 `get_report()` 获取报告

## 示例

### 全自动：规划与启动

1. 调用 `plan_project(prompt="...")`
2. 派遣第一个任务
3. 剩余任务根据依赖关系自动派遣
4. 完成后向用户报告

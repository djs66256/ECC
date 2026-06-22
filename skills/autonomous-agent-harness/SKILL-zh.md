---
name: autonomous-agent-harness
description: 将 Claude Code 转变为一个具有持久化记忆、定时操作、计算机使用和任务队列的完全自主代理系统。通过利用 Claude Code 的原生定时任务、派发、MCP 工具和记忆功能，替代独立代理框架（Hermes、AutoGPT）。当用户需要持续自主运行、定时任务或自我指导的代理循环时使用。
metadata:
  origin: ECC
translated_from: autonomous-agent-harness/SKILL.md
translated_at: 2026-06-22
---

# 自主代理工具集 (Autonomous Agent Harness)

仅使用原生功能和 MCP 服务器，将 Claude Code 转变为一个持久化、自我指导的代理系统。

## 同意与安全边界 (Consent and Safety Boundaries)

自主操作必须由用户明确请求并划定范围。未经用户批准该功能及当前设置的目标工作空间，不得创建定时任务、派发远程代理、写入持久化记忆、使用计算机控制、对外发布、修改第三方资源或对私人通信进行操作。

在启用周期性或事件驱动操作前，优先使用预演方案 (dry-run plans) 和本地队列文件。确保凭证、私有工作空间导出、个人数据集和特定账户的自动化内容不纳入可复用的 ECC 制品中。

## 何时激活 (When to Activate)

- 用户需要一个持续运行或按计划运行的代理
- 设置定期触发的自动化工作流
- 构建跨会话保留上下文的个人 AI 助手
- 用户说"每天运行这个"、"定期检查这个"、"持续监控"
- 希望复现 Hermes、AutoGPT 或类似自主代理框架的功能
- 需要将计算机使用 (computer use) 与定时执行相结合

## 架构 (Architecture)

```
┌──────────────────────────────────────────────────────────────┐
│                    Claude Code Runtime                        │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────────┐ │
│  │  Crons   │  │ Dispatch │  │ Memory   │  │ Computer    │ │
│  │ Schedule │  │ Remote   │  │ Store    │  │ Use         │ │
│  │  Tasks   │  │ Agents   │  │          │  │             │ │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └──────┬──────┘ │
│       │              │             │                │        │
│       ▼              ▼             ▼                ▼        │
│  ┌──────────────────────────────────────────────────────┐    │
│  │              ECC Skill + Agent Layer                  │    │
│  │                                                      │    │
│  │  skills/     agents/     commands/     hooks/        │    │
│  └──────────────────────────────────────────────────────┘    │
│       │              │             │                │        │
│       ▼              ▼             ▼                ▼        │
│  ┌──────────────────────────────────────────────────────┐    │
│  │              MCP Server Layer                        │    │
│  │                                                      │    │
│  │  memory    github    exa    supabase    browser-use  │    │
│  └──────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

## 核心组件 (Core Components)

### 1. 持久化记忆 (Persistent Memory)

使用 Claude Code 内置的记忆系统，并结合 MCP 记忆服务器处理结构化数据。

**内置记忆 (Built-in memory)** (`~/.claude/projects/*/memory/`):
- 用户偏好、反馈、项目上下文
- 存储为带 frontmatter 的 Markdown 文件
- 在会话启动时自动加载

**MCP 记忆服务器 (MCP memory server)**（结构化知识图谱）:
- 实体、关系、观察
- 可查询的图结构
- 跨会话持久化

**记忆模式 (Memory patterns):**

```
# Short-term: current session context
Use TodoWrite for in-session task tracking

# Medium-term: project memory files
Write to ~/.claude/projects/*/memory/ for cross-session recall

# Long-term: MCP knowledge graph
Use mcp__memory__create_entities for permanent structured data
Use mcp__memory__create_relations for relationship mapping
Use mcp__memory__add_observations for new facts about known entities
```

### 2. 定时操作 - 定时任务 (Scheduled Operations / Crons)

使用 Claude Code 的定时任务功能创建周期性代理操作。

**设置定时任务 (Setting up a cron):**

```
# Via MCP tool
mcp__scheduled-tasks__create_scheduled_task({
  name: "daily-pr-review",
  schedule: "0 9 * * 1-5",  # 9 AM weekdays
  prompt: "Review all open PRs in affaan-m/everything-claude-code. For each: check CI status, review changes, flag issues. Post summary to memory.",
  project_dir: "/path/to/repo"
})

# Via claude -p (programmatic mode)
echo "Review open PRs and summarize" | claude -p --project /path/to/repo
```

**常用定时任务模式 (Useful cron patterns):**

| 模式 | 调度表达式 | 使用场景 |
|---------|----------|----------|
| 每日站会 | `0 9 * * 1-5` | 审查 PR、问题、部署状态 |
| 每周回顾 | `0 10 * * 1` | 代码质量指标、测试覆盖率 |
| 每小时监控 | `0 * * * *` | 生产环境健康度、错误率检查 |
| 夜间构建 | `0 2 * * *` | 运行完整测试套件、安全扫描 |
| 会前准备 | `*/30 * * * *` | 为即将召开的会议准备上下文 |

### 3. 派发与远程代理 (Dispatch / Remote Agents)

远程触发 Claude Code 代理以执行事件驱动的工作流。

**派发模式 (Dispatch patterns):**

```bash
# Trigger from CI/CD
curl -X POST "https://api.anthropic.com/dispatch" \
  -H "Authorization: Bearer $ANTHROPIC_API_KEY" \
  -d '{"prompt": "Build failed on main. Diagnose and fix.", "project": "/repo"}'

# Trigger from webhook
# GitHub webhook → dispatch → Claude agent → fix → PR

# Trigger from another agent
claude -p "Analyze the output of the security scan and create issues for findings"
```

### 4. 计算机使用 (Computer Use)

利用 Claude 的 computer-use MCP 进行物理世界的交互。

**能力 (Capabilities):**
- 浏览器自动化（导航、点击、填写表单、截图）
- 桌面控制（打开应用、输入、鼠标控制）
- 超越 CLI 的文件系统操作

**在工具集中的应用场景 (Use cases within the harness):**
- Web UI 的自动化测试
- 表单填写和数据录入
- 基于截图的监控
- 多应用工作流

### 5. 任务队列 (Task Queue)

管理一个持久化的任务队列，跨越会话边界仍然有效。

**实现 (Implementation):**

```
# Task persistence via memory
Write task queue to ~/.claude/projects/*/memory/task-queue.md

# Task format
---
name: task-queue
type: project
description: Persistent task queue for autonomous operation
---

## Active Tasks
- [ ] PR #123: Review and approve if CI green
- [ ] Monitor deploy: check /health every 30 min for 2 hours
- [ ] Research: Find 5 leads in AI tooling space

## Completed
- [x] Daily standup: reviewed 3 PRs, 2 issues
```

## 替换 Hermes (Replacing Hermes)

| Hermes 组件 | ECC 等效组件 | 实现方式 |
|------------------|---------------|-----|
| 网关/路由器 (Gateway/Router) | Claude Code 派发 + 定时任务 | 定时任务触发代理会话 |
| 记忆系统 (Memory System) | Claude 记忆 + MCP 记忆服务器 | 内置持久化 + 知识图谱 |
| 工具注册表 (Tool Registry) | MCP 服务器 | 动态加载的工具提供者 |
| 编排 (Orchestration) | ECC 技能 + 代理 | 技能定义指导代理行为 |
| 计算机使用 (Computer Use) | computer-use MCP | 原生浏览器和桌面控制 |
| 上下文管理器 (Context Manager) | 会话管理 + 记忆 | ECC 2.0 会话生命周期 |
| 任务队列 (Task Queue) | 记忆持久化的任务列表 | TodoWrite + 记忆文件 |

## 设置指南 (Setup Guide)

### 第一步：配置 MCP 服务器 (Configure MCP Servers)

确保以下配置在 `~/.claude.json` 中：

```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "@anthropic/memory-mcp-server"]
    },
    "scheduled-tasks": {
      "command": "npx",
      "args": ["-y", "@anthropic/scheduled-tasks-mcp-server"]
    },
    "computer-use": {
      "command": "npx",
      "args": ["-y", "@anthropic/computer-use-mcp-server"]
    }
  }
}
```

### 第二步：创建基础定时任务 (Create Base Crons)

```bash
# Daily morning briefing
claude -p "Create a scheduled task: every weekday at 9am, review my GitHub notifications, open PRs, and calendar. Write a morning briefing to memory."

# Continuous learning
claude -p "Create a scheduled task: every Sunday at 8pm, extract patterns from this week's sessions and update the learned skills."
```

### 第三步：初始化记忆图谱 (Initialize Memory Graph)

```bash
# Bootstrap your identity and context
claude -p "Create memory entities for: me (user profile), my projects, my key contacts. Add observations about current priorities."
```

### 第四步：启用计算机使用 - 可选 (Enable Computer Use - Optional)

授予 computer-use MCP 浏览器和桌面控制所需的权限。

## 示例工作流 (Example Workflows)

### 自动 PR 审查器 (Autonomous PR Reviewer)
```
Cron: every 30 min during work hours
1. Check for new PRs on watched repos
2. For each new PR:
   - Pull branch locally
   - Run tests
   - Review changes with code-reviewer agent
   - Post review comments via GitHub MCP
3. Update memory with review status
```

### 个人研究代理 (Personal Research Agent)
```
Cron: daily at 6 AM
1. Check saved search queries in memory
2. Run Exa searches for each query
3. Summarize new findings
4. Compare against yesterday's results
5. Write digest to memory
6. Flag high-priority items for morning review
```

### 会议准备代理 (Meeting Prep Agent)
```
Trigger: 30 min before each calendar event
1. Read calendar event details
2. Search memory for context on attendees
3. Pull recent email/Slack threads with attendees
4. Prepare talking points and agenda suggestions
5. Write prep doc to memory
```

## 约束条件 (Constraints)

- 定时任务在独立的会话中运行 —— 它们不与交互式会话共享上下文，除非通过记忆。
- 计算机使用需要明确的权限授予。不要假定拥有访问权限。
- 远程派发可能存在速率限制。设计定时任务时请使用适当的间隔。
- 记忆文件应保持简洁。归档旧数据，而不是让文件无限增长。
- 始终验证定时任务是否成功完成。在定时任务提示中添加错误处理。

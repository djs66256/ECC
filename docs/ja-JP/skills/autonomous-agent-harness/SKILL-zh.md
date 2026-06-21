---
name: autonomous-agent-harness
description: 将 Claude Code 转换为一个具有持久记忆、计划任务、计算机使用和任务队列功能的完全自主代理系统。取代独立的代理框架（如 Hermes、AutoGPT），充分利用 Claude Code 原生支持的 crons、dispatch、MCP 工具和记忆功能。当用户需要持续自动化操作、计划任务或自我指令代理循环时使用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 自主代理框架 (Autonomous Agent Harness)

仅使用原生功能和 MCP 服务器，将 Claude Code 转换为持久的自我指令代理系统。

## 同意与安全边界

自动操作必须由用户明确请求并限定范围。除非用户已批准相应功能及目标工作空间，否则不得执行以下操作：计划任务、派遣远程代理、写入持久记忆、使用计算机控制、对外发布、修改第三方资源，或影响当前设置的私有通信。

在将凭据、私有工作空间导出内容、个人数据集以及账户特定的自动化纳入可复用的 ECC 产物之前，优先使用预演计划和本地队列文件。

## 激活时机

- 用户希望代理持续运行或按计划运行
- 设置定期触发的自动化工作流
- 构建能够跨会话记忆上下文的个人 AI 助手
- 用户提出"每天执行这个"、"定期检查这个"、"持续监控"等需求
- 希望复制 Hermes、AutoGPT 或类似自主代理框架的功能
- 需要计算机使用与计划任务相结合

## 架构

```
┌──────────────────────────────────────────────────────────────┐
│                    Claude Code Runtime                        │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────────┐ │
│  │  Crons   │  │ Dispatch │  │ Memory   │  │ Computer    │ │
│  │  Schedule │  │ Remote   │  │ Store    │  │ Use         │ │
│  │  Tasks    │  │ Agents   │  │          │  │             │ │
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

## 核心组件

### 1. 持久记忆 (Persistent Memory)

使用为结构化数据提供的 MCP 记忆服务器来扩展 Claude Code 的内置记忆系统。

**内置记忆** (`~/.claude/projects/*/memory/`):
- 用户的偏好设置、反馈和项目上下文
- 以带 frontmatter 的 Markdown 文件形式存储
- 在会话启动时自动加载

**MCP 记忆服务器** (结构化知识图谱):
- 实体、关系和观察
- 可查询的图谱结构
- 跨会话持久性

**记忆模式：**

```
# 短期：当前会话上下文
使用 TodoWrite 进行会话内任务追踪

# 中期：项目记忆文件
跨会话回溯时写入 ~/.claude/projects/*/memory/

# 长期：MCP 知识图谱
使用 mcp__memory__create_entities 存储持久化结构化数据
使用 mcp__memory__create_relations 进行关系映射
使用 mcp__memory__add_observations 记录已知实体的新事实
```

### 2. 计划任务 (Crons)

使用 Claude Code 的计划任务功能创建定期代理操作。

**设置 cron：**

```
# 通过 MCP 工具
mcp__scheduled-tasks__create_scheduled_task({
  name: "daily-pr-review",
  schedule: "0 9 * * 1-5",  # 工作日早上 9 点
  prompt: "审查 affaan-m/everything-claude-code 中所有开放的 PR。针对每个 PR：检查 CI 状态、审查变更、标记问题。将摘要发布到记忆存储中。",
  project_dir: "/path/to/repo"
})
```

## 完整配置示例

关于如何配置一个能够跨会话记忆上下文并执行多个定期任务的完全自动化代理，请参阅高级配置部分。

---
description: 面向多 agent (智能体) 工作流的串行与 tmux/worktree 编排指南。
translated_from: orchestrate.md
translated_at: 2026-06-22
---

# Orchestrate (编排) 命令

面向复杂任务的串行 agent (智能体) 工作流。

## 用法

`/orchestrate [workflow-type] [task-description]`

## Workflow (工作流) 类型

### feature (功能)
完整功能实现工作流：
```
planner -> tdd-guide -> code-reviewer -> security-reviewer
```

### bugfix (缺陷修复)
缺陷调查与修复工作流：
```
planner -> tdd-guide -> code-reviewer
```

### refactor (重构)
安全重构工作流：
```
architect -> code-reviewer -> tdd-guide
```

### security (安全)
安全导向的审查：
```
security-reviewer -> code-reviewer -> architect
```

## 执行模式

对于工作流中的每个 agent (智能体)：

1. **调用 Agent**，携带来自上一个 agent 的 context (上下文)
2. **收集输出**，作为结构化的 handoff (交接) 文档
3. **传递给链条中的下一个 Agent**
4. **汇总结果**，形成最终报告

## Handoff (交接) 文档格式

在 agent 之间，创建 handoff (交接) 文档：

```markdown
## HANDOFF: [previous-agent] -> [next-agent]

### Context
[已完成工作的摘要]

### Findings
[关键发现或决策]

### Files Modified
[涉及的文件列表]

### Open Questions
[供下一个 agent 解决的未决事项]

### Recommendations
[建议的后续步骤]
```

## 示例：Feature (功能) Workflow

```
/orchestrate feature "Add user authentication"
```

执行：

1. **Planner Agent (规划器智能体)**
   - 分析需求
   - 创建实现计划
   - 定义依赖关系
   - 输出：`HANDOFF: planner -> tdd-guide`

2. **TDD Guide Agent (TDD 引导器智能体)**
   - 读取 planner 的 handoff
   - 先编写测试
   - 实现以通过测试
   - 输出：`HANDOFF: tdd-guide -> code-reviewer`

3. **Code Reviewer Agent (代码审查器智能体)**
   - 审查实现
   - 检查问题
   - 建议改进
   - 输出：`HANDOFF: code-reviewer -> security-reviewer`

4. **Security Reviewer Agent (安全审查器智能体)**
   - 安全审计
   - 安全漏洞检查
   - 最终批准
   - 输出：Final Report (最终报告)

## 最终报告格式

```
ORCHESTRATION REPORT
====================
Workflow: feature
Task: Add user authentication
Agents: planner -> tdd-guide -> code-reviewer -> security-reviewer

SUMMARY
-------
[一段摘要]

AGENT OUTPUTS
-------------
Planner: [摘要]
TDD Guide: [摘要]
Code Reviewer: [摘要]
Security Reviewer: [摘要]

FILES CHANGED
-------------
[所有已修改文件的列表]

TEST RESULTS
------------
[测试通过/失败摘要]

SECURITY STATUS
---------------
[安全发现]

RECOMMENDATION
--------------
[SHIP / NEEDS WORK / BLOCKED]
```

## 并行执行

对于独立检查，并行运行 agent (智能体)：

```markdown
### Parallel Phase
同时运行：
- code-reviewer (代码审查器) - 质量
- security-reviewer (安全审查器) - 安全
- architect (架构师) - 设计

### Merge Results
将输出合并为单一报告
```

对于使用独立 git worktree (工作树) 的外部 tmux-pane worker (窗格工作器)，使用 `node scripts/orchestrate-worktrees.js plan.json --execute`。内置编排模式保持进程内运行；helper 用于长时间运行或跨 harness 的 session (会话)。

当 worker (工作器) 需要从主 checkout 中看到脏的或未跟踪的本地文件时，在计划文件中添加 `seedPaths`。ECC 仅在 `git worktree add` 之后将选定的这些路径叠加到每个 worker worktree 中；这使分支保持隔离，同时暴露正在进行的本地脚本、计划或文档。

```json
{
  "sessionName": "workflow-e2e",
  "seedPaths": [
    "scripts/orchestrate-worktrees.js",
    "scripts/lib/tmux-worktree-orchestrator.js",
    ".claude/plan/workflow-e2e-test.json"
  ],
  "workers": [
    { "name": "docs", "task": "更新编排文档。" }
  ]
}
```

要为活动的 tmux/worktree session (会话) 导出控制平面 snapshot (快照)，请运行：

```bash
node scripts/orchestration-status.js .claude/plan/workflow-visual-proof.json
```

Snapshot 包含 session 活动、tmux pane metadata (窗格元数据)、worker state (工作器状态)、目标、seed overlay (种子叠加层) 以及最终的 handoff (交接) 摘要，格式为 JSON。

## 操作员 Command-Center Handoff (命令中心交接)

当工作流跨越多个 session (会话)、worktree (工作树) 或 tmux pane (窗格) 时，在最终 handoff (交接) 中添加一个控制平面块：

```markdown
CONTROL PLANE
-------------
Sessions:
- 活动 session ID 或别名
- 每个活动 worker 的 branch + worktree 路径
- 适用情况下的 tmux pane 或 detached session 名称

Diffs:
- git status 摘要
- 所涉及文件的 git diff --stat
- merge/冲突风险备注

Approvals:
- 待处理的用户批准
- 等待批准的阻塞步骤

Telemetry:
- 最近活动时间戳或空闲信号
- 预估 token 或 cost drift
- 由 hook 或 reviewer 报告的 policy 事件
```

这使 planner (规划器)、implementer (实现器)、reviewer (审查器) 和 loop worker (循环工作器) 能从操作员界面清晰理解。

## 参数

$ARGUMENTS:
- `feature <description>` - 完整功能工作流
- `bugfix <description>` - 缺陷修复工作流
- `refactor <description>` - 重构工作流
- `security <description>` - 安全审查工作流
- `custom <agents> <description>` - 自定义 agent (智能体) 序列

## 自定义 Workflow 示例

```
/orchestrate custom "architect,tdd-guide,code-reviewer" "重新设计缓存层"
```

## 提示

1. **复杂功能从 planner 开始**
2. **合并前始终包含 code-reviewer**
3. **涉及认证/支付/PII 时使用 security-reviewer**
4. **保持 handoff (交接) 简短** - 专注于下一个 agent 所需的内容
5. **必要时在 agent 之间运行验证**

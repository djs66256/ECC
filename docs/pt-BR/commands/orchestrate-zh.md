---
description: 面向多智能体流程的顺序编排与 tmux/worktree 指南。
translated_from: orchestrate.md
translated_at: 2026-06-21
---

# Orchestrate 命令

面向复杂任务的顺序智能体流程。

## 用法

`/orchestrate [workflow-type] [task-description]`

## 工作流类型

### feature
完整的功能实现工作流：
```
planner -> tdd-guide -> code-reviewer -> security-reviewer
```

### bugfix
缺陷调查与修复工作流：
```
planner -> tdd-guide -> code-reviewer
```

### refactor
安全重构工作流：
```
architect -> code-reviewer -> tdd-guide
```

### security
专注于安全性的审查：
```
security-reviewer -> code-reviewer -> architect
```

## 执行模式

对于工作流中的每个智能体：

1. **调用智能体**，携带前一个智能体的上下文
2. **收集输出**，作为结构化的交接文档
3. **传递给链中的下一个智能体**
4. **汇总结果**，生成最终报告

## 交接文档格式

在智能体之间创建交接文档：

```markdown
## HANDOFF: [previous-agent] -> [next-agent]

### Context
[Summary of what was done]

### Findings
[Key discoveries or decisions]

### Files Modified
[List of files touched]

### Open Questions
[Unresolved items for next agent]

### Recommendations
[Suggested next steps]
```

## 示例：功能工作流

```
/orchestrate feature "Add user authentication"
```

执行步骤：

1. **规划智能体 (Planner Agent)**
   - 分析需求
   - 创建实施计划
   - 识别依赖关系
   - 输出：`HANDOFF: planner -> tdd-guide`

2. **TDD 指南智能体 (TDD Guide Agent)**
   - 读取规划器的交接文档
   - 先编写测试
   - 实现功能以通过测试
   - 输出：`HANDOFF: tdd-guide -> code-reviewer`

3. **代码审查智能体 (Code Reviewer Agent)**
   - 审查实现
   - 检查问题
   - 提出改进建议
   - 输出：`HANDOFF: code-reviewer -> security-reviewer`

4. **安全审查智能体 (Security Reviewer Agent)**
   - 安全审计
   - 漏洞检查
   - 最终批准
   - 输出：最终报告

## 最终报告格式

```
ORCHESTRATION REPORT
====================
Workflow: feature
Task: Add user authentication
Agents: planner -> tdd-guide -> code-reviewer -> security-reviewer

SUMMARY
-------
[One paragraph summary]

AGENT OUTPUTS
-------------
Planner: [summary]
TDD Guide: [summary]
Code Reviewer: [summary]
Security Reviewer: [summary]

FILES CHANGED
-------------
[List all files modified]

TEST RESULTS
------------
[Test pass/fail summary]

SECURITY STATUS
---------------
[Security findings]

RECOMMENDATION
--------------
[SHIP / NEEDS WORK / BLOCKED]
```

## 并行执行

对于独立的检查项，可以并行运行智能体：

```markdown
### 并行阶段
同时执行：
- code-reviewer（代码质量）
- security-reviewer（安全性）
- architect（设计）

### 合并结果
将输出合并为单一报告

对于在独立 tmux 窗格中使用独立 git worktree 的外部工作进程，使用 `node scripts/orchestrate-worktrees.js plan.json --execute`。内置的编排模式保留在当前进程中；辅助脚本用于长时间会话或跨测试框架的场景。

当工作进程需要查看主检出目录中未跟踪或已修改的本地文件时，在计划文件中添加 `seedPaths`。ECC 仅在每个工作进程的 worktree 中（通过 `git worktree add` 之后）叠加这些选定的路径，保持分支隔离的同时仍暴露正在进行的脚本、计划或文档。

```json
{
  "sessionName": "workflow-e2e",
  "seedPaths": [
    "scripts/orchestrate-worktrees.js",
    "scripts/lib/tmux-worktree-orchestrator.js",
    ".claude/plan/workflow-e2e-test.json"
  ],
  "workers": [
    { "name": "docs", "task": "Update orchestration docs." }
  ]
}
```

要将控制平面的快照导出到活跃的 tmux/worktree 会话，运行：

```bash
node scripts/orchestration-status.js .claude/plan/workflow-visual-proof.json
```

快照包含会话活动、tmux 窗格元数据、工作进程状态、目标、已叠加的种子文件以及最近的交接摘要，格式为 JSON。

## 操作员的命令中心交接 (Handoff)

当工作流跨越多会话、多个 worktree 或多个 tmux 窗格时，在最终交接文档中添加一个控制平面区块：

```markdown
CONTROL PLANE
-------------
Sessions:
- active session ID or alias
- branch + worktree path for each active worker
- tmux pane or detached session name when applicable

Diffs:
- git status summary
- git diff --stat for touched files
- merge/conflict risk notes

Approvals:
- pending user approvals
- blocked steps awaiting confirmation

Telemetry:
- last activity timestamp or idle signal
- estimated token or cost drift
- policy events raised by hooks or reviewers
```

这确保了规划器、实现者、审查者和循环工作进程对操作管理层保持可读性。

## 参数

$ARGUMENTS:
- `feature <description>` - 完整的功能工作流
- `bugfix <description>` - 缺陷修复工作流
- `refactor <description>` - 重构工作流
- `security <description>` - 安全性审查工作流
- `custom <agents> <description>` - 自定义智能体序列

## 自定义工作流示例

```
/orchestrate custom "architect,tdd-guide,code-reviewer" "Redesign caching layer"
```

## 提示

1. **从规划器开始** - 适用于复杂功能
2. **始终包含代码审查者** - 合入前必须执行
3. **使用安全审查者** - 适用于身份验证/支付/PII 场景
4. **保持交接文档简洁** - 聚焦于下一个智能体需要的内容
5. **在必要时运行验证** - 在智能体之间执行检查

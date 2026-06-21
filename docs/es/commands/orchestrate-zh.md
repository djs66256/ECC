---
description: 多智能体工作流的顺序编排与 tmux/worktree 指南
translated_from: orchestrate.md
translated_at: 2026-06-21
---

# Orchestrate 命令 (Orchestrate Command)

用于复杂任务的顺序智能体工作流。

## 用法 (Usage)

`/orchestrate [工作流类型] [任务描述]`

## 工作流类型 (Workflow Types)

### feature
完整的功能实现工作流：
```
planner -> tdd-guide -> code-reviewer -> security-reviewer
```

### bugfix
Bug 调查与修复工作流：
```
planner -> tdd-guide -> code-reviewer
```

### refactor
安全的重构工作流：
```
architect -> code-reviewer -> tdd-guide
```

### security
专注于安全审查：
```
security-reviewer -> code-reviewer -> architect
```

## 执行模式 (Execution Pattern)

对于工作流中的每个智能体：

1. **调用智能体**，携带上一智能体的上下文
2. **收集输出**，作为结构化的交接文档
3. **传递给链中的下一个智能体**
4. **整合结果**，形成最终报告

## 交接文档格式 (Handoff Document Format)

在智能体之间，创建交接文档：

```markdown
## HANDOFF: [上一智能体] -> [下一智能体]

### Context
[所做工作的摘要]

### Findings
[关键发现或决策]

### Files Modified
[接触过的文件列表]

### Open Questions
[留给下一智能体的未解决问题]

### Recommendations
[建议的后续步骤]
```

## 示例：Feature 工作流

```
/orchestrate feature "添加用户认证"
```

执行：

1. **Planner 智能体**
   - 分析需求
   - 创建实现计划
   - 识别依赖关系
   - 输出：`HANDOFF: planner -> tdd-guide`

2. **TDD Guide 智能体**
   - 阅读 planner 的交接文档
   - 先编写测试
   - 实现使测试通过
   - 输出：`HANDOFF: tdd-guide -> code-reviewer`

3. **Code Reviewer 智能体**
   - 审查实现
   - 验证问题
   - 建议改进
   - 输出：`HANDOFF: code-reviewer -> security-reviewer`

4. **Security Reviewer 智能体**
   - 安全审计
   - 漏洞验证
   - 最终批准
   - 输出：最终报告

## 最终报告格式 (Final Report Format)

```
ORCHESTRATION REPORT
====================
Workflow: feature
Task: 添加用户认证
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
[所有修改过的文件列表]

TEST RESULTS
------------
[通过/失败测试摘要]

SECURITY STATUS
---------------
[安全发现]

RECOMMENDATION
--------------
[SHIP / NEEDS WORK / BLOCKED]
```

## 并行执行 (Parallel Execution)

对于独立的检查项，并行执行智能体：

```markdown
### 并行阶段 (Parallel Phase)
同时执行：
- code-reviewer（质量）
- security-reviewer（安全）
- architect（设计）

### 合并结果 (Combine Results)
将输出合并为单一报告
```

对于 tmux pane 中带有独立 git worktree 的外部 worker，使用 `node scripts/orchestrate-worktrees.js plan.json --execute`。内置编排模式保持在进程内运行；该辅助脚本用于长时间运行或跨 harness 的会话。

当 worker 需要查看主 checkout 中未跟踪或脏状态的本地文件时，在计划文件中添加 `seedPaths`。ECC 会在每个 worker worktree 执行 `git worktree add` 后叠加这些选定的路径；这样可以在保持分支隔离的同时，展示本地未完成的脚本、计划或文档。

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

要导出活动 tmux/worktree 会话的控制平面快照，执行：

```bash
node scripts/orchestration-status.js .claude/plan/workflow-visual-proof.json
```

该快照包含会话活动、tmux pane 元数据、worker 状态、目标、seed 覆盖层以及最近的交接摘要，格式为 JSON。

## 交接至操作员控制中心 (Handoff to Operator Control Center)

当工作流跨越多个会话、worktree 或 tmux pane 时，在最终交接中添加控制平面块：

```markdown
CONTROL PLANE
-------------
Sessions:
- 活动会话 ID 或别名
- 每个活动 worker 的 branch + worktree 路径
- 适用的 tmux pane 名称或 detached 会话

Diffs:
- git status 摘要
- 接触文件的 git diff --stat
- 合并/冲突风险说明

Approvals:
- 待处理的用户批准
- 等待批准的阻塞步骤

Telemetry:
- 最后活动时间戳或空闲信号
- 预估令牌或成本消耗
- 钩子或审查员报告的策略事件
```

这使 planner、实现者、审查者和循环中的 worker 都能从操作员界面清晰可见。

## 参数 (Arguments)

$ARGUMENTS:
- `feature <描述>` - 完整的 feature 工作流
- `bugfix <描述>` - Bug 修复工作流
- `refactor <描述>` - 重构工作流
- `security <描述>` - 安全审查工作流
- `custom <智能体列表> <描述>` - 自定义智能体序列

## 自定义工作流示例

```
/orchestrate custom "architect,tdd-guide,code-reviewer" "重新设计缓存层"
```

## 建议 (Tips)

1. **对于复杂 feature，从 planner 开始**
2. **在合并前始终包含 code-reviewer**
3. **对 auth/支付/PII 使用 security-reviewer**
4. **保持交接文档简洁** - 聚焦于下一智能体需要的内容
5. **必要时在智能体之间执行验证**

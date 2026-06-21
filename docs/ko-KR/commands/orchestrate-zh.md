---
translated_from: orchestrate.md
translated_at: 2026-06-21
---

# Orchestrate 命令

用于复杂任务的顺序代理（Agent）工作流。

## 用法

`/orchestrate [workflow-type] [task-description]`

## 工作流类型

### feature
完整功能实现工作流：
```
planner -> tdd-guide -> code-reviewer -> security-reviewer
```

### bugfix
错误调查与修复工作流：
```
planner -> tdd-guide -> code-reviewer
```

### refactor
安全重构工作流：
```
architect -> code-reviewer -> tdd-guide
```

### security
安全中心审查：
```
security-reviewer -> code-reviewer -> architect
```

## 执行模式

针对工作流中的每个代理（Agent）：

1. 使用前一代理的上下文**调用代理**
2. 通过结构化的交接文档**收集输出**
3. **传递给**链中的**下一代理**
4. **汇总结果**，生成最终报告

## 交接文档格式

在代理之间生成交接文档（Handoff Document）：

```markdown
## HANDOFF: [前一代理] -> [下一代理]

### Context
[已完成工作的摘要]

### Findings
[主要发现或决策事项]

### Files Modified
[修改的文件列表]

### Open Questions
[留给下一代理的未决事项]

### Recommendations
[建议的后续步骤]
```

## 示例：Feature 工作流

```
/orchestrate feature "Add user authentication"
```

执行顺序：

1. **Planner 代理（规划器）**
   - 分析需求
   - 制定实现计划
   - 识别依赖关系
   - 输出：`HANDOFF: planner -> tdd-guide`

2. **TDD Guide 代理（TDD 指南）**
   - 读取 planner 的交接文档
   - 先编写测试
   - 实现代码使测试通过
   - 输出：`HANDOFF: tdd-guide -> code-reviewer`

3. **Code Reviewer 代理（代码审查器）**
   - 审查实现
   - 确认问题
   - 提出改进建议
   - 输出：`HANDOFF: code-reviewer -> security-reviewer`

4. **Security Reviewer 代理（安全审查器）**
   - 安全审计
   - 检查漏洞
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
[一段摘要]

AGENT OUTPUTS
-------------
Planner: [摘要]
TDD Guide: [摘要]
Code Reviewer: [摘要]
Security Reviewer: [摘要]

FILES CHANGED
-------------
[所有修改的文件列表]

TEST RESULTS
------------
[测试通过/失败摘要]

SECURITY STATUS
---------------
[安全发现事项]

RECOMMENDATION
--------------
[SHIP / NEEDS WORK / BLOCKED]
```

## 并行执行

对于独立的检查任务，可并行运行代理：

```markdown
### Parallel Phase
同时执行：
- code-reviewer（质量）
- security-reviewer（安全）
- architect（设计）

### Merge Results
将输出整合为单一报告
```

## 参数

$ARGUMENTS:
- `feature <description>` - 完整功能工作流
- `bugfix <description>` - 错误修复工作流
- `refactor <description>` - 重构工作流
- `security <description>` - 安全审查工作流
- `custom <agents> <description>` - 自定义代理顺序

## 自定义工作流示例

```
/orchestrate custom "architect,tdd-guide,code-reviewer" "Redesign caching layer"
```

## 提示

1. 复杂功能请**从 planner 开始**
2. 合并前**始终包含 code-reviewer**
3. 处理认证/支付/个人信息时**请使用 security-reviewer**
4. **保持交接文档简洁**——聚焦于下一代理所需的内容
5. 必要时在代理之间**执行验证**

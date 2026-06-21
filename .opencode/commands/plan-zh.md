---
description: 创建带风险评估的实施计划
agent: everything-claude-code:planner
subtask: true
translated_from: plan.md
translated_at: 2026-06-21
---

# 计划命令 (Plan Command)

为 $ARGUMENTS 创建详细的实施计划

## 你的任务 (Your Task)

1. **重述需求 (Restate Requirements)** - 阐明需要构建的内容
2. **识别风险 (Identify Risks)** - 揭示潜在问题、阻碍因素和依赖项
3. **制定分步计划 (Create Step Plan)** - 将实施分解为多个阶段
4. **等待确认 (Wait for Confirmation)** - 必须获得用户批准后才能继续

## 输出格式 (Output Format)

### 需求重述 (Requirements Restatement)
[清晰、简洁地重述将要构建的内容]

### 实施阶段 (Implementation Phases)
[阶段 1：描述]
- 步骤 1.1
- 步骤 1.2
...

[阶段 2：描述]
- 步骤 2.1
- 步骤 2.2
...

### 依赖项 (Dependencies)
[列出所需的外部依赖项、API 和服务]

### 风险 (Risks)
- 高 (HIGH)：[可能阻碍实施的关键风险]
- 中 (MEDIUM)：[需要应对的中等风险]
- 低 (LOW)：[次要问题]

### 预估复杂度 (Estimated Complexity)
[高/中/低（含时间预估）]

**等待确认 (WAITING FOR CONFIRMATION)**：是否继续执行此计划？（是/否/修改）

---

**关键 (CRITICAL)**：在用户明确确认"是"、"继续"或类似肯定回复之前，不得编写任何代码。

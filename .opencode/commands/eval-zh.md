---
description: 根据验收标准运行评估
agent: everything-claude-code:build
translated_from: eval.md
translated_at: 2026-06-21
---

# Eval 命令（Eval Command）

根据验收标准评估实现效果：$ARGUMENTS

## 你的任务（Your Task）

运行结构化评估，以验证实现是否满足需求。

## 评估框架（Evaluation Framework）

### 评分器类型（Grader Types）

1. **二元评分器（Binary Grader）** - 通过/未通过
   - 是否有效？是/否
   - 适用于：功能完成度、错误修复

2. **标量评分器（Scalar Grader）** - 0-100 分
   - 效果有多好？
   - 适用于：性能、质量指标

3. **量规评分器（Rubric Grader）** - 分类评分
   - 多个维度的评估
   - 适用于：全面审查

## 评估流程（Evaluation Process）

### 步骤 1：定义标准

```
Acceptance Criteria:
1. [Criterion 1] - [weight]
2. [Criterion 2] - [weight]
3. [Criterion 3] - [weight]
```

### 步骤 2：运行测试

对于每个标准：
- 执行相关测试
- 收集证据
- 对结果评分

### 步骤 3：计算分数

```
Final Score = Σ (criterion_score × weight) / total_weight
```

### 步骤 4：报告

## 评估报告（Evaluation Report）

### 总体结果：[通过/未通过]（分数：X/100）

### 标准明细

| 标准 | 分数 | 权重 | 加权得分 |
|-----------|-------|--------|----------|
| [标准 1] | X/10 | 30% | X |
| [标准 2] | X/10 | 40% | X |
| [标准 3] | X/10 | 30% | X |

### 证据

**标准 1：[名称]**
- 测试：[测试内容]
- 结果：[测试结果]
- 证据：[截图、日志、输出]

### 建议

[如果未通过，需要做出哪些更改]

## Pass@K 指标（Pass@K Metrics）

针对非确定性评估：
- 运行 K 次
- 计算通过率
- 报告： "Pass@K = X/K"

---

**提示**：在将功能标记为完成之前，使用 eval 进行验收测试。

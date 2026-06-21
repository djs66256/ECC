---
description: 根据复杂度、风险和预算，推荐当前任务的最佳模型层级。
translated_from: model-route.md
translated_at: 2026-06-21
---

# 模型路由命令

根据复杂度和预算，推荐当前任务的最佳模型层级。

## 使用方法

`/model-route [task-description] [--budget low|med|high]`

## 路由启发式

- `haiku`: 确定性、低风险的机械性变更
- `sonnet`: 实现和重构的默认选择
- `opus`: 架构、深度审查、模糊需求

## 必需输出

- 推荐模型
- 置信度级别
- 该模型适合的理由
- 首次尝试失败时的备用模型

## 参数

$ARGUMENTS:
- `[task-description]` 可选的自由文本
- `--budget low|med|high` 可选

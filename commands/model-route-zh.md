---
description: 根据复杂性、风险和预算，为当前任务推荐最佳的模型层级。
translated_from: model-route.md
translated_at: 2026-06-21
---

# 模型路由命令 (Model Route Command)

根据任务复杂度和预算推荐最佳的模型层级。

## 用法 (Usage)

`/model-route [task-description] [--budget low|med|high]`

## 路由启发式规则 (Routing Heuristic)

- `haiku`：确定性、低风险的机械性变更
- `sonnet`：实现和重构的默认选择
- `opus`：架构设计、深度审查、模糊需求

## 必需输出 (Required Output)

- 推荐的模型 (recommended model)
- 置信度 (confidence level)
- 该模型为何适合
- 如果首次尝试失败的回退模型 (fallback model)

## 参数 (Arguments)

$ARGUMENTS:
- `[task-description]` 可选的自由文本
- `--budget low|med|high` 可选

---
translated_from: model-route.md
translated_at: 2026-06-21
---

# 模型路由命令 (Model Route Command)

根据复杂度和预算为当前任务推荐最佳模型层级。

## 用法 (Usage)

`/model-route [task-description] [--budget low|med|high]`

## 路由启发规则 (Routing Heuristic)

- `haiku`：确定性、低风险的机械性变更
- `sonnet`：实现和重构的默认选择
- `opus`：架构设计、深度审查、模糊需求

## 必需输出 (Required Output)

- 推荐模型
- 置信度
- 选择该模型的理由
- 首次尝试失败时的备用模型

## 参数 (Arguments)

$ARGUMENTS:
- `[task-description]` 可选自由文本
- `--budget low|med|high` 可选

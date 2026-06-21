---
description: 启动具有安全默认值和显式停止条件的受控自主循环模式。
translated_from: loop-start.md
translated_at: 2026-06-21
---

# 循环启动命令

启动具有安全默认值的受控自主循环模式。

## 使用方法

`/loop-start [pattern] [--mode safe|fast]`

- `pattern`: `sequential`、`continuous-pr`、`rfc-dag`、`infinite`
- `--mode`:
  - `safe`（默认值）: 严格的质量门禁和检查点
  - `fast`: 注重速度，减少门禁

## 流程

1. 确认仓库状态和分支策略。
2. 选择循环模式和模型层级策略。
3. 启用所选模式所需的钩子/配置文件。
4. 创建循环计划，并将操作手册写入 `.claude/plans/`。
5. 显示用于启动和监控循环的命令。

## 必需的安全检查

- 验证在第一个循环迭代之前测试能够通过。
- 确认 `ECC_HOOK_PROFILE` 未被全局禁用。
- 确认循环具有显式的停止条件。

## 参数

$ARGUMENTS:
- `<pattern>` 可选（`sequential|continuous-pr|rfc-dag|infinite`）
- `--mode safe|fast` 可选

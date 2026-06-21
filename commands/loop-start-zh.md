---
description: 以安全默认值和显式停止条件启动托管式自主循环模式。
translated_from: loop-start.md
translated_at: 2026-06-21
---

# 循环启动命令 (Loop Start Command)

以安全默认值启动托管式自主循环模式。

## 用法 (Usage)

`/loop-start [pattern] [--mode safe|fast]`

- `pattern`：`sequential`（顺序）、`continuous-pr`（持续PR）、`rfc-dag`（RFC有向无环图）、`infinite`（无限）
- `--mode`：
  - `safe`（默认）：严格的质量门禁和检查点
  - `fast`：减少门禁以提升速度

## 流程 (Flow)

1. 确认仓库状态和分支策略。
2. 选择循环模式和模型层级策略。
3. 为所选模式启用所需的钩子/配置文件。
4. 创建循环计划并在 `.claude/plans/` 下编写运行手册。
5. 打印用于启动和监控循环的命令。

## 必需的安全检查 (Required Safety Checks)

- 验证测试在首次循环迭代前通过。
- 确保 `ECC_HOOK_PROFILE` 未在全局范围内禁用。
- 确保循环具有显式的停止条件。

## 参数 (Arguments)

$ARGUMENTS:
- `<pattern>` 可选（`sequential|continuous-pr|rfc-dag|infinite`）
- `--mode safe|fast` 可选

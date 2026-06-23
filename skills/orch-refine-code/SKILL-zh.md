---
name: orch-refine-code
description: 编排一次行为保持的重构 —— 确认测试通过，重组结构但不改变行为，保持测试通过，进行审查，以及带门控的提交。当需要改进结构但行为不能改变时使用。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# orch-refine-code

参与者 · 动作 · 目标：**orch · refine · code**。对 [`orch-pipeline`](../orch-pipeline/SKILL.md) 中共享引擎的轻量封装。

## 使用场景 (When to Use)

- **相同行为，更好的结构**：提取模块、消除重复、删除死代码、减少嵌套、重命名以提升清晰度。
- 与同类技能区分：如果行为**有任何**改变，则不应使用此技能（应使用 `orch-change-feature` / `orch-fix-defect`）。

## 操作设置 (Operation settings)

- **默认规模下限：** 标准 —— 重构涉及多个文件。
- **阶段掩码：** 0 → 2（规划重构）→ 4（保持测试通过）→ 5 → 6。不编写新的行为测试 —— 现有测试套件就是安全网。
- **第一步（阶段 4）：** 确认相关测试存在且在改动代码前**测试通过**；如果覆盖率不足，先添加特征测试（characterization tests）。然后以小步骤进行重构，每一步后重新运行测试。

## 工作原理 (How It Works)

1. 使用上述设置运行 `orch-pipeline` 引擎。
2. 对于死代码/重复清理，委托给 `refactor-cleaner` agent（它会运行 knip / depcheck / ts-prune 并安全移除）。
3. 在**门控 1**（重构计划）和**门控 2**（提交前）停止。
4. 以 `refactor:` 格式提交 —— diff 必须行为中立。

## 示例 (Example)

```
orch-refine-code: extract the NWS HTTP client out of poller.py
→ confirm tests green → plan extraction  [GATE 1: approve]
→ move in small steps, tests green throughout → code-review
→ commit refactor:  [GATE 2: confirm]
```

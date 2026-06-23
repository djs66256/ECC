---
name: orch-change-feature
description: 编排修改现有功能以达成新的预期行为 —— 根据新规约更新其测试，修改实现使其匹配，进行审查，并通过门控提交。适用于功能行为未损坏但需要变更的场景。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# orch-change-feature

执行者 · 操作 · 目标：**orch · change · feature**。对 [`orch-pipeline`](../orch-pipeline/SKILL.md) 中共享引擎的轻量封装。

## 何时使用 (When to Use)

- 现有功能**可以工作**，但预期行为需要变更（"更改"、"调整"、"让它也……"、"不要 X 而要 Y"）。
- 与同类场景的区别：
  - **非**故障 —— 不使用 `orch-fix-defect`（没有需要复现的缺陷）。
  - **非**新增 —— 不使用 `orch-add-feature`（功能已存在）。

## 操作设置 (Operation settings)

- **默认规模下限：** 小 —— 大多数调整只涉及一两个函数。
- **阶段掩码：** 0 →（仅在新行为需要调研时执行阶段 1）→ 简化的阶段 2 → 4 → 5 → 6。
- **第一步（阶段 4）：** 更新*现有*测试以表达新的预期行为，然后修改实现直至测试通过。先修改测试，这是区分调整与修复的关键。

## 工作原理 (How It Works)

1. 使用上述设置运行 `orch-pipeline` 引擎。
2. 保持计划简洁 —— 只有 `standard`+ 规模才需要完整的 `planner` 流程。
3. 在**关卡 1**（计划/变更测试审批）和**关卡 2**（预提交）处暂停。
4. 如果变更涉及安全触发器，添加 `security-reviewer`。

## 示例 (Example)

```
orch-change-feature: make nws-poller alert at 2 warnings instead of 3
→ update threshold tests to new spec → change impl to green
→ code-review → commit  [GATE 2: confirm]
```

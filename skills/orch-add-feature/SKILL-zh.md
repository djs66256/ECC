---
name: orch-add-feature
description: 编排端到端构建全新功能 — 调研、规划、TDD 实现、审查和有门控的提交 — 通过将每个阶段委托给对应的 ECC 智能体。在需要添加尚不存在的能力时使用。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# orch-add-feature

参与者 · 动作 · 目标：**orch · add · feature**。是 [`orch-pipeline`](../orch-pipeline/SKILL.md) 中共享引擎的轻量包装器。

## 何时使用

- 用户需要一个尚**不存在**的能力（"添加"、"构建"、"实现"、"支持……"）。
- 这是全新的行为 — 不是修正（`orch-fix-defect`），也不是对现有行为的改动（`orch-change-feature`）。

## 操作设置

- **默认规模下限：** standard — 除非明显很小，否则执行 Research + Plan。
- **阶段掩码：** 0 → 1 → 2 → 4 → 5 → 6（跳过 3 Scaffold；仅限 MVP 使用）。
- **第一步（阶段 4）：** 为新行为编写*新的*失败测试，然后实现直至通过。

## 工作原理

1.  使用上述设置运行 `orch-pipeline` 引擎。
2.  首先进行规模分类；小型/琐碎功能会缩减为 4 → 5 → 6。
3.  在**门控 1**（计划审批）和**门控 2**（提交前）处暂停。
4.  如果功能触及安全触发器，则添加 `security-reviewer`。

> 相关说明：`/feature-dev` 是该流程的独立版本。`orch-add-feature` 的不同之处在于它与系列中的其他流程共享 `orch-pipeline` 引擎（规模分类器和两个门控），从而将琐碎功能合理缩小为 4 → 5 → 6。

## 示例

```
orch-add-feature: add OAuth2 login to nws-poller
→ research existing auth libs → plan task_list  [GATE 1: approve]
→ TDD each task → code-review (+ security-reviewer: auth path)
→ commit  [GATE 2: confirm]
```

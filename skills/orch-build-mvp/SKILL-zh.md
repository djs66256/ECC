---
name: orch-build-mvp
description: 根据设计或规格文档编排可运行 MVP 的引导过程 — 摄入文档，规划薄垂直切片，搭建首个端到端切片，然后通过 TDD 实现、审查和门控提交。用于将 SDD/PRD 转化为可运行的起点。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# orch-build-mvp

参与者 · 动作 · 目标：**orch · build · mvp（编排 · 构建 · MVP）**。对 [`orch-pipeline`](../orch-pipeline/SKILL.md) 中共享引擎的薄封装。

## 何时使用

- 用户拥有**设计/规格文档**（SDD、PRD、system_design），希望从中引导出一个可工作的垂直切片。
- 接受文档路径作为参数，例如 `civicpulse/docs/SDD-v0.6.md`。

## 操作设置

- **默认规模下限：** large（大型）— 包含 Scaffold（脚手架）在内的完整流水线。
- **阶段掩码：** 0（读取规格）→ 1 → 2（重型）→ 3（脚手架）→ 4 → 5 → 6。
- **第一步（阶段 0 → 2）：** 读取文档；提取范围、已确定决策和功能列表；将其排序为**薄垂直切片**（先走一条端到端路径，而不是所有模型再所有视图）。阶段 3 搭建第一个切片。

## 工作原理

1. 使用上述设置运行 `orch-pipeline` 引擎。
2. **重用现有的 GAN 测试框架 (GAN harness)**，而不是手动编写迭代循环：
   - 将 SDD 转换为 `gan-harness/spec.md` + `gan-harness/eval-rubric.md`
     （这替代了 `gan-planner` 本应生成的内容 — 你已经有了规格）。
   - 使用 `/gan-build "<一行简述>" --skip-planner` 驱动构建
     （默认值：`--max-iterations 15`，`--pass-threshold 7.0`，
     `--eval-mode playwright`；对于非 UI 切片使用 `--eval-mode code-only`）。
   - 该命令运行 `gan-generator` → `gan-evaluator` 循环，并写入
     `gan-harness/feedback/feedback-NNN.md`，直到评分通过或趋于平稳。
3. 在**门控 1 (Gate 1)**（切片计划）和**门控 2 (Gate 2)**（提交前）停止。将脚手架和每个切片作为独立的 `feat:` 提交。
4. 为任何触及安全触发器的切片添加 `security-reviewer`。

## 示例

```
orch-build-mvp: civicpulse/docs/SDD-v0.6.md
→ read SDD → slice list (vertical) → scaffold slice 1  [GATE 1: approve]
→ /gan-build --skip-planner (generator → evaluator loop) scores vs spec → review
→ commit feat:  [GATE 2: confirm] → next slice
```

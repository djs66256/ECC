---
name: orch-fix-defect
description: 编排修复缺陷的流程 — 将缺陷重现为失败的回归测试、修复至通过、代码审查以及有门控的提交 — 通过将每个阶段委托给相应的 ECC Agent 来执行。当现有行为出现损坏或错误时使用。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# orch-fix-defect

Actor · action · target: **orch · fix · defect**。对 [`orch-pipeline`](../orch-pipeline/SKILL.md) 中共享引擎的轻量封装。

## 何时使用

- 某些功能**出现损坏**：输出错误、报错、崩溃、回归问题。
- 与同类场景的区别：
  - 行为正确但希望改变 → `orch-change-feature`。
  - 功能尚不存在 → `orch-add-feature`。

## 操作设置

- **默认规模下限：** 较小（通常较为简单）。
- **阶段掩码：** 0 → （仅在根因不明显或标准以上时使用轻度阶段 2）→ 4 → 5 → 6。研究阶段（1）通常跳过。
- **第一步（阶段 4）：** 将缺陷重现为**新的失败**测试（回归测试），然后修复直至测试通过。先证明缺陷存在，这是修复与随意调整的区别所在。

## 工作原理

1. 使用上述设置运行 `orch-pipeline` 引擎。
2. 如果根因不明确，在红灯测试之前使用 `code-explorer` 确定范围；将构建失败升级至 `build-error-resolver` / `/build-fix`。
3. 在**门控 1**（仅在生成了计划时）和**门控 2**（提交前）处停止。
4. 如果缺陷位于安全敏感的路径上，添加 `security-reviewer`。

## 示例

```
orch-fix-defect: poller crashes on empty NWS response
→ write failing test reproducing the crash → fix to green
→ code-review → commit  [GATE 2: confirm]   (commit: fix:)
```

---
name: continuous-agent-loop
description: 面向持续自主 Agent 循环的模式，包含质量门禁（quality gates）、评估（evals）和恢复控制（recovery controls）。
metadata:
  origin: ECC
translated_from: continuous-agent-loop/SKILL.md
translated_at: 2026-06-22
---

# 持续 Agent 循环 (Continuous Agent Loop)

这是 v1.8+ 的规范循环技能名称。它取代了 `autonomous-loops`，同时在本次发布中保持向后兼容。

## 循环选择流程 (Loop Selection Flow)

```text
Start
  |
  +-- Need strict CI/PR control? -- yes --> continuous-pr
  |
  +-- Need RFC decomposition? -- yes --> rfc-dag
  |
  +-- Need exploratory parallel generation? -- yes --> infinite
  |
  +-- default --> sequential
```

## 组合模式 (Combined Pattern)

推荐的生产环境技术栈：
1. RFC 分解（`ralphinho-rfc-pipeline`）
2. 质量门禁（`plankton-code-quality` + `/quality-gate`）
3. 评估循环（`eval-harness`）
4. 会话持久化（`nanoclaw-repl`）

## 故障模式 (Failure Modes)

- 循环空转而无可衡量的进展
- 重复重试但根因相同
- 合并队列（merge queue）停滞
- 无限升级导致的成本漂移（cost drift）

## 恢复 (Recovery)

- 冻结循环
- 运行 `/harness-audit`
- 将范围缩小到失败的单元
- 使用明确的验收标准重放

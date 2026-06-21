---
name: continuous-agent-loop
description: 配备质量门禁、评估和恢复控制的持续自主智能体循环模式。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 持续智能体循环

这是 v1.8+ 的标准循环技能名称。将在一个发布周期内与 `autonomous-loops` 保持兼容，逐步完成替换。

## 循环选择流程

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

## 组合模式

推荐的生产环境栈：
1. RFC 分解（`ralphinho-rfc-pipeline`）
2. 质量门禁（`plankton-code-quality` + `/quality-gate`）
3. 评估循环（`eval-harness`）
4. 会话持久化（`nanoclaw-repl`）

## 故障模式

- 无可衡量进展的循环空转
- 针对同一根本原因的重复重试
- 合并队列阻塞
- 无限升级导致的成本失控

## 恢复

- 冻结循环
- 运行 `/harness-audit`
- 将范围缩小到失败的单元
- 使用明确的验收标准重放

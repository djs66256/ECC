# Agent 自我评估报告模板

复制此模板并在完成任务后填写。格式与 `scripts/evaluate.py` 输出保持一致。

```
============================================================
AGENT SELF-EVALUATION REPORT
============================================================
Summary: Overall score X.X/5 across 5 quality axes.

  Accuracy         █████ 5/5    or    ███░░ 3/5
    + [Evidence: passing tests, verified claims]
    - [Gaps: unverified claims, hedging language]
    → [Improvement if score < 5]

  Completeness      █████ 5/5
    + [What's covered: all requirements + edge cases]
    - [What's missing: explicitly acknowledge gaps]
    → [Improvement if score < 5]

  Clarity           █████ 5/5
    + [Structure: headings, code blocks, bullet points]
    - [Issues: undefined terms, wall of text, no summary]
    → [Improvement if score < 5]

  Actionability     █████ 5/5
    + [User can: merge PR, run command, review file]
    - [Blockers: missing steps, vague suggestions]
    → [Improvement if score < 5]

  Conciseness       █████ 5/5
    + [Tight: no repetition, high information density]
    - [Bloat: filler, meta-commentary, repeated points]
    → [Improvement if score < 5]

  OVERALL           X.X/5

CRITICAL ISSUES (axes ≤ 2):
  [Axis] Score N/5 — specific fix needed
  (or "None" if no axis ≤ 2)

Self-check: Would the user agree with this assessment? [Yes/No + brief justification]

TOP IMPROVEMENTS:
  1. [Highest impact fix]
  2. [Second highest]
  (Only list axes scoring < 4, ranked by user impact)

VERDICT: [Deliver as-is / Fix N issues then deliver / Redo from scratch]
```

## 快速参考：评分触发条件

| 如果出现以下情况... | 准确性 (Accuracy) | 完整性 (Completeness) | 清晰度 (Clarity) | 可操作性 (Actionability) | 简洁性 (Conciseness) |
|---|---|---|---|---|---|
| "应该可以 (should work)" / "可能没问题 (probably fine)" | ≤4 | — | — | — | — |
| "我认为 (I think)" / "我相信 (I believe)" | ≤4 | — | — | — | — |
| 未引用测试输出 | ≤4 | — | — | — | — |
| 遗留了"TODO" / "FIXME" | ≤3 | ≤3 | — | ≤3 | — |
| 缺少错误处理 | — | ≤3 | — | — | — |
| 仅覆盖了正常路径 | — | ≤3 | — | — | — |
| 大段文字段落（超过 200 词） | — | — | ≤3 | — | — |
| 没有标题或结构 | — | — | ≤3 | — | — |
| "你应该..."但没有具体说明 | — | — | — | ≤3 | — |
| 未创建 PR 或文件 | — | — | — | ≤3 | — |
| 用户需要自行推断下一步 | — | — | — | ≤2 | — |
| 重复观点（3 次以上） | — | — | — | — | ≤3 |
| "让我解释..." / "总结一下..." 出现 3 次以上 | — | — | — | — | ≤3 |
| 输出比任务本身长 15 倍以上 | — | — | — | — | ≤3 |

## 何时跳过评估

在以下情况下跳过评估：
- 任务仅为单次工具调用（例如"读取此文件"——无内容可评估）
- 用户明确表示"不要评估"或"直接做就好"
- 任务纯属对话性质（问候、闲聊）
- 你正处于工作流中间阶段，用户将评判最终输出而非中间步骤

## 评估后操作

| 总体评分 | 操作 |
|---|---|
| ≥4.5 | 按原样交付。无需修改。 |
| 3.5–4.4 | 指出最主要改进点但仍可交付。如果修复耗时不到 30 秒则进行修复。 |
| 2.5–3.4 | 说明你会修改的内容。询问用户："我应该重做 [维度]，还是按原样交付？" |
| <2.5 | 不要交付。说明："此项评分为 [分数]，原因是 [依据]。让我使用 [具体修复方案] 重做此项。"然后重做。 |

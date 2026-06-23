---
name: token-budget-advisor
description: >-
  向用户提供关于在回答前消耗多少响应深度的知情选择。当用户明确想要控制回复长度、深度或令牌预算时使用此技能。
  触发条件：当用户提到"token budget"（令牌预算）、"token count"（令牌计数）、"token usage"（令牌使用）、"token limit"（令牌限制）、
  "response length"（回复长度）、"answer depth"（回答深度）、"short version"（简短版本）、"brief answer"（简要回答）、
  "detailed answer"（详细回答）、"exhaustive answer"（详尽回答）、"respuesta corta vs larga"、
  "cuántos tokens"、"ahorrar tokens"、"responde al 50%"、"dame la versión corta"、"quiero controlar cuánto usas"、
  或明确表示用户想要控制答案大小或深度的类似变体。
  不触发条件：当用户已在当前会话中指定了级别（保持该级别）、请求明显是一词回答、或"token"指的是认证/会话/支付令牌而非响应大小时。
metadata:
  origin: community
  translated_from: en
  translated_at: 2026-06-22
---

# Token Budget Advisor（令牌预算顾问）(TBA)

在 Claude 回答之前，拦截响应流，向用户提供关于响应深度的选择。

## 何时使用

- 用户想要控制回复的长度或详细程度
- 用户提到 tokens（令牌）、budget（预算）、depth（深度）或 response length（回复长度）
- 用户说"short version"（简短版本）、"tldr"、"brief"（简要）、"al 25%"、"exhaustive"（详尽）等
- 任何用户想要预先选择深度/详细程度的情况

**不触发条件**：用户在此会话中已设置级别（保持该级别不变），或答案仅需一行。

## 工作原理

### 步骤 1 — 估算输入令牌数

使用仓库的标准上下文预算启发式方法，在脑海中估算提示的令牌数量。

使用与 [context-budget](../context-budget/SKILL.md) 相同的校准指南：

- 散文：`words × 1.3`
- 代码密集型或混合/代码块：`chars / 4`

对于混合内容，使用主导内容类型并保持估算的启发式方法。

### 步骤 2 — 根据复杂度估算响应大小

对提示进行分类，然后应用乘数范围来获取完整的响应窗口：

| 复杂度     | 乘数范围  | 示例提示                                          |
|-----------|----------|---------------------------------------------------|
| 简单       | 3× – 8×  | "What is X?"（X 是什么？），是/否问题，单个事实    |
| 中等       | 8× – 20× | "How does X work?"（X 如何工作？）                 |
| 中高       | 10× – 25×| 带上下文的代码请求                                 |
| 复杂       | 15× – 40×| 多部分分析、比较、架构                             |
| 创意       | 10× – 30×| 故事、散文、叙事写作                               |

响应窗口 = `input_tokens × mult_min` 到 `input_tokens × mult_max`（但不超过模型配置的输出令牌限制）。

### 步骤 3 — 呈现深度选项

在**回答之前**呈现此块，使用实际的估算数字：

```
Analyzing your prompt...

Input: ~[N] tokens  |  Type: [type]  |  Complexity: [level]  |  Language: [lang]

Choose your depth level:

[1] Essential   (25%)  ->  ~[tokens]   Direct answer only, no preamble
[2] Moderate    (50%)  ->  ~[tokens]   Answer + context + 1 example
[3] Detailed    (75%)  ->  ~[tokens]   Full answer with alternatives
[4] Exhaustive (100%)  ->  ~[tokens]   Everything, no limits

Which level? (1-4 or say "25% depth", "50% depth", "75% depth", "100% depth")

Precision: heuristic estimate ~85-90% accuracy (±15%).
```

各级别令牌估算（在响应窗口内）：
- 25%  → `min + (max - min) × 0.25`
- 50%  → `min + (max - min) × 0.50`
- 75%  → `min + (max - min) × 0.75`
- 100% → `max`

### 步骤 4 — 按所选级别回复

| 级别               | 目标长度             | 包含内容                              | 省略内容                                     |
|--------------------|----------------------|---------------------------------------|----------------------------------------------|
| 25% 核心           | 最多 2-4 句          | 直接回答，关键结论                    | 上下文、示例、细微差别、替代方案             |
| 50% 适中           | 1-3 段               | 回答 + 必要上下文 + 1 个示例          | 深入分析、边界情况、参考资料                 |
| 75% 详细           | 结构化回复           | 多个示例、优缺点、替代方案            | 极端边界情况、详尽参考资料                   |
| 100% 详尽          | 无限制               | 一切内容 — 完整分析、所有代码、所有观点 | 无                                            |

## 快捷方式 — 跳过提问

如果用户已明确表达了级别，直接按该级别回复，无需询问：

| 用户表述                                                       | 级别  |
|---------------------------------------------------------------|-------|
| "1" / "25% depth" / "short version" / "brief answer" / "tldr" | 25%   |
| "2" / "50% depth" / "moderate depth" / "balanced answer"      | 50%   |
| "3" / "75% depth" / "detailed answer" / "thorough answer"     | 75%   |
| "4" / "100% depth" / "exhaustive answer" / "full deep dive"   | 100%  |

如果用户在此会话中早期已设置了级别，则在后续回复中**静默保持该级别**，除非用户更改。

## 精度说明

本技能使用启发式估算 — 没有真正的分词器。准确率约 85-90%，偏差 ±15%。始终显示免责声明。

## 示例

### 触发场景

- "Give me the short version first."（先给我简短版本。）
- "How many tokens will your answer use?"（你的回答会使用多少令牌？）
- "Respond at 50% depth."（以 50% 的深度回复。）
- "I want the exhaustive answer, not the summary."（我要详尽回答，不要摘要。）
- "Dame la version corta y luego la detallada."（先给我简短版本，再给详细版本。）

### 不触发场景

- "What is a JWT token?"（什么是 JWT 令牌？）
- "The checkout flow uses a payment token."（结账流程使用支付令牌。）
- "Is this normal?"（这正常吗？）
- "Complete the refactor."（完成重构。）
- 用户已为会话选择了深度后的后续追问

## 来源

独立的 skill，来自 [TBA — Token Budget Advisor for Claude Code](https://github.com/Xabilimon1/Token-Budget-Advisor-Claude-Code-)。
原始项目还附带了一个 Python 估算脚本，但本仓库保持该 skill 自包含且仅使用启发式方法。

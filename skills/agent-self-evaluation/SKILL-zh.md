---
name: agent-self-evaluation
description: 在完成任何非平凡任务后使用。Agent 依据 5 个维度（准确性、完整性、清晰性、可操作性、简洁性）对自身输出进行评分，每个维度附具体证据。生成结构化的 1-5 分评估卡，并附带具体的改进建议。
origin: ECC
translated_from: en
translated_at: 2026-06-22
---

# 自我评估 (Agent Self-Evaluation)

在完成复杂任务后，Agent 暂停并根据结构化的 5 轴评估标准对自己的输出进行评分。这不是一个通过/不通过的检查点，而是一个有意识的反思步骤，用于在用户发现之前捕捉遗漏、标记过度自信并揭示改进空间。

## 何时激活 (When to Activate)

- 编写跨越 3 个以上文件或 50 行以上代码之后
- 完成多步骤工作流之后（实现 测试 审查）
- 经历 3 次以上尝试的调试会话之后
- 生成设计文档、架构决策或书面分析之后
- 当用户询问"做得怎么样？"或"给自己打分"时
- 在任何会话的 Stop 钩子（hook）结束时（如果已配置，参见 `references/hook-integration.md`）

## 核心概念 (Core Concepts)

### 5 个评估维度 (The 5 Evaluation Axes)

| 维度 (Axis) | 问题 | 它能捕捉什么 |
|---|---|---|
| **准确性 (Accuracy)** | 事实、声明和输出是否正确？ | 幻觉、错误的 API 名称、不正确的语法、虚假陈述 |
| **完整性 (Completeness)** | 是否覆盖了用户要求的所有内容？ | 遗漏的边缘情况、未处理的错误路径、被遗忘的需求、跳过的子任务 |
| **清晰性 (Clarity)** | 解释是否易于理解且结构良好？ | 令人困惑的解释、未定义的术语、缺少上下文、冗长啰嗦 |
| **可操作性 (Actionability)** | 用户能否立即根据输出采取行动？ | 模糊的建议、缺失的步骤、只说不做、没有验证路径 |
| **简洁性 (Conciseness)** | 是否使用了最少的字词/令牌？ | 冗余、过度解释、逐字重复用户问题、填充内容 |

### 评分标准 (Scoring Scale)

```
5 — 卓越 (Exceptional): 没有合理的改进空间
4 — 良好 (Good): 仅存在细微问题，无实质性缺陷
3 — 合格 (Adequate): 满足要求，但至少在一个维度上存在明显不足
2 — 薄弱 (Weak): 存在明显缺陷，影响可用性或正确性
1 — 差 (Poor): 基本未满足要求，或包含重大错误
```

### 证据规则 (The Evidence Rule)

任何低于 5 分的评分都必须引用具体证据。评分 3 分不能只说"可以更好"——必须明确指出缺失或错误的具体内容。核心理念：**"展示差距，而不仅仅是命名它。"**

## 工作流 (Workflow)

### 步骤 1：收集原始素材 (Collect the Raw Material)

收集你需要评估的内容：

```
- 用户的原始请求（从对话中回溯读取）
- 你的最终响应/输出（交付物）
- 任何验证正确性的工具输出（测试结果、退出码、lint 输出）
- 任务期间收到的任何用户反馈（纠正、"再试一次"、"这不对"）
```

### 步骤 2：独立评分每个维度 (Score Each Axis Independently)

逐一处理 5 个维度。对每个维度：

1. 阅读该维度的问题
2. 在输出中寻找证据（或证据缺失）
3. 给出 1-5 分的评分
4. 如果评分低于 5 分，写一句话的改进说明，指出差距所在

不要先在脑中计算平均分，然后再反向推导。每个维度都要独立评分。

### 步骤 3：生成评估报告 (Produce the Evaluation Report)

使用 `templates/evaluation-report.md` 中的模板。报告必须包含：

```
- 一行摘要
- 5 维度评分卡（每个维度的评分 + 证据）
- 总分（简单平均，保留一位小数）
- 按影响排序的 1-3 条具体改进建议
- 自我检查："用户会同意这个评估吗？"
```

### 步骤 4：实施改进 (Apply the Improvement)

如果任一维度评分在 3 分或以下：

1. 说明你会采取什么不同的做法
2. 如果问题可在 30 秒内修复（缺失的链接、含糊的措辞），立即修复
3. 如果问题需要返工，明确标注："该维度评分为 [分数]，原因是 [证据]。重新运行并应用 [具体修复]，可能会提升至 [分数]。"

## 代码示例 (Code Examples)

### 示例：良好评估（评分 4+）

```
Task: Add retry logic to HTTP client

Scorecard:
  Accuracy:    5 — All API calls correct. Verified: retries use
                  exponential backoff. No hallucinated methods.
  Completeness: 4 — Covered happy path + 3 error cases. Missing:
                  timeout handling for hung connections.
  Clarity:      5 — Code comments explain backoff formula.
                  PR description links to incident that motivated this.
  Actionability:5 — Single merge. No follow-up tasks. Tests pass.
  Conciseness:  4 — 47 lines total. The retry loop could be extracted
                  into a helper to drop ~8 lines.

Overall: 4.6 — One gap (timeout handling). Fix before merging.
```

### 示例：薄弱评估（评分 2-3）

```
Task: Add retry logic to HTTP client

Scorecard:
  Accuracy:    2 — Used urllib3 which doesn't match our
                  httpx-based codebase. Wrong library.
  Completeness: 3 — Works for GET. POST/PUT not handled (user
                  said "all HTTP requests").
  Clarity:      4 — Code is readable. Good variable names.
  Actionability:2 — "Add tests" mentioned but no test file created.
                  User has to write tests before merging.
  Conciseness:  3 — 120 lines. The retry config is duplicated in
                  3 places instead of one shared RetryConfig object.

Overall: 2.8 — Wrong library used. Needs httpx rewrite.
  Fix accuracy first (switch to httpx), then extend to all
  HTTP methods, then consolidate config.
```

## 反模式 (Anti-Patterns)

### "所有维度都是 5 分"

```
FAIL: Accuracy:    5 — All good.
   Completeness: 5 — Everything covered.
   Clarity:      5 — Clear.
```

没有引用任何证据。这是自我恭维，而不是评估。真正的 5 分需要证明没有可以改进的地方。

### 因范围蔓延而过度扣分

```
FAIL: Completeness: 2 — Didn't handle WebSocket connections or
   gRPC streaming (user didn't ask for these)
```

只评估用户实际要求的内容，而不是你本可以额外构建的内容。

### 利用评估重新争论

```
FAIL: "As I said earlier, this approach is wrong. Score: 1"
```

评估是关于交付的输出，而不是重新争论已经做出的设计决策。如果方法错了，应该在交付之前就发现。

### 将个人偏好与客观缺陷混为一谈

```
FAIL: "Score: 3. I don't like Python decorators."
```

"不喜欢"不是证据。请引用具体的可读性、可测试性或正确性问题，否则请将评分保持在 4+。

## 最佳实践 (Best Practices)

- **评估输出，而非过程。** 用户关心的是你交付了什么，而不是你经历了多少次迭代。
- **每个薄弱维度只提一条改进建议。** 不要为单个维度列出 5 条建议——选择影响最大的那个差距。
- **将改进与用户影响挂钩。** "缺少错误处理意味着用户的 API 调用会在无提示的情况下崩溃"比"添加错误处理"更有效。
- **具体说明"修复后"的样子。** "重新运行并配置 httpx 传输以支持重试"比"修复库的问题"更有效。
- **使用工具输出作为证据。** 如果测试通过了，就引用它。如果 lint 通过了，就引用它。不要猜测——搜索证据。
- **如果你找不到任何差距，再加把劲。** 所有 5 个维度都拿到满分的情况很少见。问问自己："如果我是用户，这个输出的什么地方会让我不爽？"

## 相关技能 (Related Skills)

- `agent-eval` — 不同编码 Agent 在基准任务上的逐一对比
- `verification-loop` — 根据预期结果对输出进行系统性验证
- `security-review` — 以安全为重点的代码审查清单

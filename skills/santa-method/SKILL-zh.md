---
name: santa-method
description: "具有汇聚循环的多智能体对抗验证框架。两个独立的审核智能体必须均通过，输出才能发布。"
metadata:
  origin: "Ronald Skelton - Founder, RapportScore.ai"
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# Santa 方法 (Santa Method)

多智能体对抗验证框架。列一份清单，检查两遍。如果不过关，就修复直到达标。

核心洞察：单个智能体审核自己的输出，会继承产生该输出时的相同偏见、知识盲点和系统性错误。两个彼此独立、没有共享上下文的审核者可以打破这种失效模式。

## 何时激活 (When to Activate)

在以下情况下调用此技能：
- 输出将发布、部署或被最终用户消费
- 必须强制执行合规、监管或品牌约束
- 代码在没有人工审核的情况下发布到生产环境
- 内容准确性至关重要（技术文档、教育材料、面向客户的文案）
- 大规模批量生成，抽查无法发现系统性问题
- 幻觉风险较高（声明、统计数据、API 引用、法律用语）

请勿用于内部草稿、探索性研究或具有确定性验证的任务（这些请使用构建/测试/代码检查流水线）。

## 架构 (Architecture)

```
┌─────────────┐
│  GENERATOR   │  Phase 1: Make a List
│  (Agent A)   │  Produce the deliverable
└──────┬───────┘
       │ output
       ▼
┌──────────────────────────────┐
│     DUAL INDEPENDENT REVIEW   │  Phase 2: Check It Twice
│                                │
│  ┌───────────┐ ┌───────────┐  │  Two agents, same rubric,
│  │ Reviewer B │ │ Reviewer C │  │  no shared context
│  └─────┬─────┘ └─────┬─────┘  │
│        │              │        │
└────────┼──────────────┼────────┘
         │              │
         ▼              ▼
┌──────────────────────────────┐
│        VERDICT GATE           │  Phase 3: Naughty or Nice
│                                │
│  B passes AND C passes → NICE  │  Both must pass.
│  Otherwise → NAUGHTY           │  No exceptions.
└──────┬──────────────┬─────────┘
       │              │
    NICE           NAUGHTY
       │              │
       ▼              ▼
   [ SHIP ]    ┌─────────────┐
               │  FIX CYCLE   │  Phase 4: Fix Until Nice
               │              │
               │ iteration++  │  Collect all flags.
               │ if i > MAX:  │  Fix all issues.
               │   escalate   │  Re-run both reviewers.
               │ else:        │  Loop until convergence.
               │   goto Ph.2  │
               └──────────────┘
```

## 阶段详情 (Phase Details)

### 第一阶段：列清单——生成 (Phase 1: Make a List - Generate)

执行主要任务。不需要改变你正常的生成工作流。Santa 方法 (Santa Method) 是一个生成后的验证层，而非生成策略。

```python
# The generator runs as normal
output = generate(task_spec)
```

### 第二阶段：检查两遍——独立双审核 (Phase 2: Check It Twice - Independent Dual Review)

并行启动两个审核智能体。关键不变量：

1. **上下文隔离 (Context isolation)** — 两个审核者互相看不到对方的评估
2. **相同的评估标准 (Identical rubric)** — 双方收到相同的评估标准
3. **相同的输入 (Same inputs)** — 双方都收到原始规格说明和生成的输出
4. **结构化输出 (Structured output)** — 每一方返回类型化的裁决，而非散文式描述

```python
REVIEWER_PROMPT = """
You are an independent quality reviewer. You have NOT seen any other review of this output.

## Task Specification
{task_spec}

## Output Under Review
{output}

## Evaluation Rubric
{rubric}

## Instructions
Evaluate the output against EACH rubric criterion. For each:
- PASS: criterion fully met, no issues
- FAIL: specific issue found (cite the exact problem)

Return your assessment as structured JSON:
{
  "verdict": "PASS" | "FAIL",
  "checks": [
    {"criterion": "...", "result": "PASS|FAIL", "detail": "..."}
  ],
  "critical_issues": ["..."],   // blockers that must be fixed
  "suggestions": ["..."]         // non-blocking improvements
}

Be rigorous. Your job is to find problems, not to approve.
"""
```

```python
# Spawn reviewers in parallel (Claude Code subagents)
review_b = Agent(prompt=REVIEWER_PROMPT.format(...), description="Santa Reviewer B")
review_c = Agent(prompt=REVIEWER_PROMPT.format(...), description="Santa Reviewer C")

# Both run concurrently — neither sees the other
```

### 评估标准设计 (Rubric Design)

评估标准 (Rubric) 是最重要的输入。模糊的评估标准会产生模糊的审核结果。每个标准都必须有客观的通过/失败条件。

| Criterion (评估标准) | Pass Condition (通过条件) | Failure Signal (失败信号) |
|-----------|---------------|----------------|
| 事实准确性 (Factual accuracy) | 所有声明均可从原始资料或常识中验证 | 编造的统计数据、错误的版本号、不存在的 API |
| 无幻觉 (Hallucination-free) | 没有虚构的实体、引用、URL 或参考文献 | 链接到不存在的页面、声称有来源但实际上没有出处的引用 |
| 完整性 (Completeness) | 规格说明中的每个要求都已被处理 | 缺失章节、跳过的边界情况、覆盖不完整 |
| 合规性 (Compliance) | 通过所有项目特定的约束条件 | 使用了禁用术语、语气违规、违反监管要求 |
| 内部一致性 (Internal consistency) | 输出内部没有矛盾 | 章节 A 说 X，章节 B 说非 X |
| 技术正确性 (Technical correctness) | 代码可编译/运行，算法合理 | 语法错误、逻辑错误、错误的复杂度声明 |

#### 领域特定的评估标准扩展 (Domain-Specific Rubric Extensions)

**内容/营销 (Content/Marketing):**
- 品牌语调一致性
- 满足 SEO 要求（关键词密度、元标签、结构）
- 无竞争对手商标滥用
- 行动号召 (CTA) 存在且链接正确

**代码 (Code):**
- 类型安全（没有 `any` 泄漏，正确的空值处理）
- 错误处理覆盖
- 安全（代码中无秘密，输入验证，注入防护）
- 新路径的测试覆盖

**合规敏感领域（受监管、法律、金融）(Compliance-Sensitive - regulated, legal, financial):**
- 没有结果保证或未经证实的声明
- 必需的免责声明已存在
- 仅使用批准的术语
- 符合司法管辖区的语言

### 第三阶段：过还是不过——裁决门 (Phase 3: Naughty or Nice - Verdict Gate)

```python
def santa_verdict(review_b, review_c):
    """Both reviewers must pass. No partial credit."""
    if review_b.verdict == "PASS" and review_c.verdict == "PASS":
        return "NICE"  # Ship it

    # Merge flags from both reviewers, deduplicate
    all_issues = dedupe(review_b.critical_issues + review_c.critical_issues)
    all_suggestions = dedupe(review_b.suggestions + review_c.suggestions)

    return "NAUGHTY", all_issues, all_suggestions
```

为什么两个都必须通过：如果只有一个审核者发现了问题，那个问题就是真实存在的。另一个审核者的盲点恰恰是 Santa 方法 (Santa Method) 想要消除的失效模式。

### 第四阶段：修复到达标——汇聚循环 (Phase 4: Fix Until Nice - Convergence Loop)

```python
MAX_ITERATIONS = 3

for iteration in range(MAX_ITERATIONS):
    verdict, issues, suggestions = santa_verdict(review_b, review_c)

    if verdict == "NICE":
        log_santa_result(output, iteration, "passed")
        return ship(output)

    # Fix all critical issues (suggestions are optional)
    output = fix_agent.execute(
        output=output,
        issues=issues,
        instruction="Fix ONLY the flagged issues. Do not refactor or add unrequested changes."
    )

    # Re-run BOTH reviewers on fixed output (fresh agents, no memory of previous round)
    review_b = Agent(prompt=REVIEWER_PROMPT.format(output=output, ...))
    review_c = Agent(prompt=REVIEWER_PROMPT.format(output=output, ...))

# Exhausted iterations — escalate
log_santa_result(output, MAX_ITERATIONS, "escalated")
escalate_to_human(output, issues)
```

关键：每轮审核使用**全新的智能体 (fresh agents)**。审核者不得携带上一轮的记忆，因为之前的上下文会产生锚定偏差 (anchoring bias)。

## 实现模式 (Implementation Patterns)

### 模式 A：Claude Code 子智能体（推荐）(Pattern A: Claude Code Subagents - Recommended)

子智能体 (Subagents) 提供了真正的上下文隔离。每个审核者是一个独立的进程，没有共享状态。

```bash
# In a Claude Code session, use the Agent tool to spawn reviewers
# Both agents run in parallel for speed
```

```python
# Pseudocode for Agent tool invocation
reviewer_b = Agent(
    description="Santa Review B",
    prompt=f"Review this output for quality...\n\nRUBRIC:\n{rubric}\n\nOUTPUT:\n{output}"
)
reviewer_c = Agent(
    description="Santa Review C",
    prompt=f"Review this output for quality...\n\nRUBRIC:\n{rubric}\n\nOUTPUT:\n{output}"
)
```

### 模式 B：顺序内联（备选）(Pattern B: Sequential Inline - Fallback)

当子智能体不可用时，通过显式上下文重置来模拟隔离：

1. 生成输出
2. 新上下文："你是审核者 1。仅针对此评估标准进行评估。找出问题。"
3. 原样记录发现
4. 完全清除上下文
5. 新上下文："你是审核者 2。仅针对此评估标准进行评估。找出问题。"
6. 比较两个审核结果，修复，重复

子智能体模式严格更优——内联模拟存在审核者之间上下文泄露的风险。

### 模式 C：批量采样 (Pattern C: Batch Sampling)

对于大批量（100+ 项），对每项都运行完整的 Santa 方法成本过高。使用分层采样 (stratified sampling)：

1. 对随机样本运行 Santa 方法（批量的 10-15%，最少 5 项）
2. 按类型对失败进行分类（幻觉、合规性、完整性等）
3. 如果发现系统性模式，对整批应用针对性修复
4. 重新采样并重新验证修复后的批次
5. 持续直到干净样本通过

```python
import random

def santa_batch(items, rubric, sample_rate=0.15):
    sample = random.sample(items, max(5, int(len(items) * sample_rate)))

    for item in sample:
        result = santa_full(item, rubric)
        if result.verdict == "NAUGHTY":
            pattern = classify_failure(result.issues)
            items = batch_fix(items, pattern)  # Fix all items matching pattern
            return santa_batch(items, rubric)   # Re-sample

    return items  # Clean sample → ship batch
```

## 失效模式与缓解措施 (Failure Modes and Mitigations)

| Failure Mode (失效模式) | Symptom (症状) | Mitigation (缓解措施) |
|-------------|---------|------------|
| 无限循环 (Infinite loop) | 修复后审核者不断发现新问题 | 最大迭代次数上限 (3)。升级处理。 |
| 橡皮图章 (Rubber stamping) | 两个审核者都通过所有内容 | 对抗性提示："你的工作是找出问题，而不是批准。" |
| 主观偏差 (Subjective drift) | 审核者标记的是风格偏好，而非错误 | 严格评估标准，仅包含客观通过/失败条件 |
| 修复回退 (Fix regression) | 修复问题 A 引入了问题 B | 每轮使用全新审核者可以发现回退 |
| 审核者一致性偏差 (Reviewer agreement bias) | 两个审核者都遗漏了同一问题 | 独立性可缓解但无法消除。对于关键输出，添加第三位审核者或人工抽查。 |
| 成本爆炸 (Cost explosion) | 大输出上迭代次数过多 | 批量采样模式。每个验证周期设置预算上限。 |

## 与其他技能的集成 (Integration with Other Skills)

| Skill (技能) | Relationship (关系) |
|-------|-------------|
| 验证循环 (Verification Loop) | 用于确定性检查（构建、代码检查、测试）。Santa 方法用于语义检查（准确性、幻觉）。先运行验证循环，再运行 Santa。 |
| 评估工具 (Eval Harness) | Santa 方法的结果作为评估指标输入。追踪 Santa 运行的 pass@k 值，以衡量生成器质量随时间的变化。 |
| 持续学习 v2 (Continuous Learning v2) | Santa 方法的发现可以转化为本能。同一标准上的反复失败可以转化为避免该模式的学习行为。 |
| 战略契约 (Strategic Compact) | 在契约化之前先运行 Santa。不要在验证中途丢失审核上下文。 |

## 度量指标 (Metrics)

追踪以下指标来衡量 Santa 方法 (Santa Method) 的有效性：

- **首次通过率 (First-pass rate)**：第一轮就通过 Santa 的输出百分比（目标：>70%）
- **平均汇聚迭代次数 (Mean iterations to convergence)**：达到 NICE 所需的平均轮数（目标：<1.5）
- **问题分类 (Issue taxonomy)**：失败类型的分布（幻觉 vs. 完整性 vs. 合规性）
- **审核者一致性 (Reviewer agreement)**：被两个审核者同时标记的问题占比 vs. 仅一方标记（一致性低 = 需要收紧评估标准）
- **逃逸率 (Escape rate)**：发布后发现但 Santa 本应捕获的问题（目标：0）

## 成本分析 (Cost Analysis)

Santa 方法 (Santa Method) 每验证周期的代币成本大约是单独生成成本的 2-3 倍。对于大多数高风险的输出来说，这仍然划算：

```
Cost of Santa = (generation tokens) + 2×(review tokens per round) × (avg rounds)
Cost of NOT Santa = (reputation damage) + (correction effort) + (trust erosion)
```

对于批量操作，采样模式可将成本降低到完整验证的约 15-20%，同时捕获超过 90% 的系统性问题。

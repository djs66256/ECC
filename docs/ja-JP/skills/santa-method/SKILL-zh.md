---
name: santa-method
description: "带收敛循环的多智能体对抗性验证。需要两个独立的审查智能体都通过，才能交付输出。"
origin: "Ronald Skelton - Founder, RapportScore.ai"
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Santa Method (圣诞老人方法)

多智能体对抗性验证框架。列出清单，双重检查。如有问题，不断修正直至完善。

核心洞见：由单一智能体审查自己的输出，会共享产生该输出时相同的偏见、知识缺口和系统性错误。而两个没有共享上下文的独立审查者，可以消除这种故障模式。

## 何时调用

在以下情况下调用此技能：
- 输出将被公开发布、部署或交付给最终用户
- 需要满足合规、监管或品牌约束
- 代码在没有人工审查的情况下部署到生产环境
- 内容准确性至关重要（技术文档、教育资料、面向客户的文案）
- 大规模批量生成，抽检可能遗漏系统性模式
- 幻觉（Hallucination）风险较高时（论断、统计数据、API 参考、法律用语）

内部草稿、探索性研究，或已有确定性验证手段的情况（应使用构建/测试/Lint 管道），请勿使用。

## 架构

```
┌─────────────┐
│  GENERATOR   │  阶段1: 列出清单 (List)
│  (Agent A)   │  生成产物
└──────┬───────┘
       │ output
       ▼
┌──────────────────────────────┐
│     DUAL INDEPENDENT REVIEW   │  阶段2: 双重检查 (Check Twice)
│                                │
│  ┌───────────┐ ┌───────────┐  │  两个智能体，同一评审标准，
│  │ Reviewer B │ │ Reviewer C │  │  无共享上下文
│  └─────┬─────┘ └─────┬─────┘  │
│        │              │        │
└────────┼──────────────┼────────┘
         │              │
         ▼              ▼
┌──────────────────────────────┐
│        VERDICT GATE           │  阶段3: 好坏判定 (Nice or Naughty)
│                                │
│  B passes AND C passes → NICE │  两者都必须通过。
│  Otherwise → NAUGHTY          │  无例外。
└──────┬──────────────┬─────────┘
       │              │
    NICE           NAUGHTY
       │              │
       ▼              ▼
   [ SHIP ]    ┌─────────────┐
               │  FIX CYCLE   │  阶段4: 修正直至完善 (Fix Until Nice)
               │              │
               │ iteration++  │  收集所有标记。
               │ if i > MAX:  │  修复所有问题。
               │   escalate   │  重新运行两位审查者。
               │ else:        │  循环直至收敛。
               │   goto Ph.2  │
               └──────────────┘
```

## 阶段详解

### 阶段1：列出清单（生成）

执行主要任务。常规生成流程不变。Santa Method 是生成后的验证层，而非生成策略。

```python
# 生成器照常运行
output = generate(task_spec)
```

### 阶段2：双重检查（独立双审）

并行启动两个审查智能体。关键不变量：

1. **上下文隔离** — 任一审查者均看不到对方的评估
2. **同一评审标准** — 双方收到相同的评估准则
3. **相同输入** — 双方收到原始规格说明和生成的输出
4. **结构化输出** — 各自返回类型化判定，而非散文式描述

```python
REVIEWER_PROMPT = """
你是一名独立的质量审查者。你没有看到过针对此输出的其他审查意见。

## 任务规格说明
{task_spec}

## 待审查的输出
{output}

## 评估标准（Rubric）
{rubric}

## 指示
请根据每条评估标准对输出进行评审。对每条标准：
- PASS: 标准完全满足，无问题
- FAIL: 发现具体问题（引用具体问题）

请将评估结果以结构化 JSON 形式返回：
{
  "verdict": "PASS" | "FAIL",
  "checks": [
    {"criterion": "...", "result": "PASS|FAIL", "detail": "..."}
  ],
  "critical_issues": ["..."],   // 必须修复的阻塞问题
  "suggestions": ["..."]         // 不阻塞的改进建议
}

请严格评审。你的工作是发现问题，而不是批准。
"""
```

```python
# 并行启动审查者（Claude Code 子智能体）
review_b = Agent(prompt=REVIEWER_PROMPT.format(...), description="Santa Reviewer B")
review_c = Agent(prompt=REVIEWER_PROMPT.format(...), description="Santa Reviewer C")

# 两者同时运行 — 彼此不可见
```

### 评审标准（Rubric）的设计

评审标准是最重要的输入。模糊的评审标准会产生模糊的审查结果。所有标准都需要有客观的通过/不通过条件。

| 标准 | 通过条件 | 失败信号 |
|-----------|---------------|----------------|
| 事实准确性 | 所有论断均可从源材料或常识验证 | 编造的统计数据、错误的版本号、不存在的 API |
| 无幻觉 (No Hallucination) | 没有编造的实体、引用、URL 或参考文献 | 指向不存在页面的链接、无出处的引用 |
| 完整性 | 规格说明中的所有需求均已满足 | 缺失的章节、跳过的边界情况、不完整的覆盖 |
| 合规性 | 通过所有项目特定的约束 | 使用违禁词、语气违规、不符合监管要求 |
| 内部一致性 | 输出内部无矛盾 | 章节 A 说 X，章节 B 说非 X |
| 技术正确性 | 代码可编译/运行，算法正确 | 语法错误、逻辑缺陷、错误的时间复杂度声明 |

#### 领域特定评审标准扩展

**内容/营销：**
- 品牌调性一致性
- SEO 要求满足（关键词密度、元标签、结构）
- 无竞品商标误用
- CTA 存在且链接正确

**代码：**
- 类型安全（无 `any` 泄漏、适当的 null 处理）
- 错误处理覆盖
- 安全性（代码中无密钥、输入验证、注入防护）
- 新路径的测试覆盖

**合规敏感场景（监管、法律、财务）：**
- 无结果保证或无依据的主张
- 必要的免责声明存在
- 仅使用已批准的术语
- 适用于管辖区域的语言

### 阶段3：好坏判定（Verdict Gate）

```python
def santa_verdict(review_b, review_c):
    """两位审查者都必须通过。无部分通过。"""
    if review_b.verdict == "PASS" and review_c.verdict == "PASS":
        return "NICE"  # 可以交付

    # 合并两位审查者的标记，去重
    all_issues = dedupe(review_b.critical_issues + review_c.critical_issues)
    all_suggestions = dedupe(review_b.suggestions + review_c.suggestions)

    return "NAUGHTY", all_issues, all_suggestions
```

为什么必须两者都通过：如果只有一位审查者检测到问题，那么该问题是真实存在的。另一位审查者的盲点正是 Santa Method 要消除的故障模式。

### 阶段4：修正直至完善（收敛循环）

```python
MAX_ITERATIONS = 3

for iteration in range(MAX_ITERATIONS):
    verdict, issues, suggestions = santa_verdict(review_b, review_c)

    if verdict == "NICE":
        log_santa_result(output, iteration, "passed")
        return ship(output)

    # 修复所有关键问题（建议为可选项）
    output = fix_agent.execute(
        output=output,
        issues=issues,
        instruction="只修复被标记的问题。不要重构或做未要求的变更。"
    )

    # 用修复后的输出重新运行两位审查者（新智能体，不记忆上一轮）
    review_b = Agent(prompt=REVIEWER_PROMPT.format(output=output, ...))
    review_c = Agent(prompt=REVIEWER_PROMPT.format(output=output, ...))

# 超过迭代次数上限 — 升级处理
log_santa_result(output, MAX_ITERATIONS, "escalated")
escalate_to_human(output, issues)
```

重要提示：每轮审查使用**全新的智能体**。审查者不得记住上一轮的内容。之前的上下文会产生锚定偏差（Anchoring Bias）。

## 实现模式

### 模式A：Claude Code 子智能体（推荐）

子智能体提供真正的上下文隔离。每个审查者都是独立的进程，没有共享状态。

```bash
# 在 Claude Code 会话中使用 Agent 工具启动审查者
# 为加快速度，两个智能体并行运行
```

```python
# Agent 工具调用的伪代码
reviewer_b = Agent(
    description="Santa Review B",
    prompt=f"请审查此输出的质量...\n\n评审标准:\n{rubric}\n\n输出:\n{output}"
)
reviewer_c = Agent(
    description="Santa Review C",
    prompt=f"请审查此输出的质量...\n\n评审标准:\n{rubric}\n\n输出:\n{output}"
)
```

### 模式B：顺序内联（回退方案）

当子智能体不可用时，通过显式重置上下文来模拟隔离：

1. 生成输出
2. 新上下文："你是审查者1。仅依据此评审标准进行评估。找出问题。"
3. 逐字记录发现
4. 完全清除上下文
5. 新上下文："你是审查者2。仅依据此评审标准进行评估。找出问题。"
6. 比较两份审查，修复后重复

子智能体模式严格优于内联模拟 — 内联模拟存在审查者之间上下文泄露的风险。

### 模式C：批量采样

对于大批量（100件以上），对所有项目完整应用 Santa 方法在成本上不现实。使用分层采样：

1. 对随机样本运行 Santa（批量的 10~15%，至少 5 件）
2. 按类型分类失败（幻觉、合规、完整性等）
3. 若出现系统性模式，对整个批量进行有针对性的修复
4. 重新采样修复后的批量重新验证
5. 持续到样本全部通过

```python
import random

def santa_batch(items, rubric, sample_rate=0.15):
    sample = random.sample(items, max(5, int(len(items) * sample_rate)))

    for item in sample:
        result = santa_full(item, rubric)
        if result.verdict == "NAUGHTY":
            pattern = classify_failure(result.issues)
            items = batch_fix(items, pattern)  # 修复匹配该模式的所有项目
            return santa_batch(items, rubric)   # 重新采样

    return items  # 样本全部干净 → 批量可交付
```

## 故障模式与缓解措施

| 故障模式 | 症状 | 缓解措施 |
|-------------|---------|------------|
| 无限循环 | 审查者在修复后不断发现新问题 | 设置最大迭代上限（3次）。升级处理。 |
| 盖章式批准 | 两位审查者放行所有内容 | 对抗性提示："你的工作是发现问题，而不是批准。" |
| 主观漂移 | 审查者对风格偏好而非错误进行标记 | 仅包含客观通过/不通过条件的严格评审标准 |
| 修复导致回归 | 修复问题A引发问题B | 每轮使用全新审查者，可检测回归 |
| 审查者共识偏差 | 两位审查者都漏掉同一个问题 | 独立性可缓解但无法消除。对关键输出增加第三位审查者或人工抽检 |
| 成本爆炸 | 对大体积输出迭代过多 | 批量采样模式。每个验证周期设置预算上限。 |

## 与其他技能的集成

| 技能 | 关系 |
|-------|-------------|
| Verification Loop (验证循环) | 用于确定性检查（构建、Lint、测试）。Santa 用于语义检查（准确性、幻觉）。先执行验证循环，再执行 Santa。 |
| Eval 框架 (Eval Harness) | Santa Method 的结果反映在 Eval 指标中。跟踪所有 Santa 运行中的 pass@k 以衡量生成器质量随时间的变化。 |
| Continuous Learning v2 (持续学习) | Santa 的发现转化为本能。同一标准下重复失败 → 避开该模式的学习行为。 |
| Strategic Compact (战略契约) | 在 compact 之前运行 Santa。避免在验证过程中丢失审查上下文。 |

## 指标

跟踪以下指标以衡量 Santa Method 的效果：

- **首次通过率**: 首轮通过 Santa 的输出百分比（目标: >70%）
- **平均收敛迭代次数**: 达到 NICE 的平均轮数（目标: <1.5）
- **问题分类**: 失败类型的分布（幻觉 vs. 完整性 vs. 合规性）
- **审查者一致性**: 两位审查者均标记的问题 vs. 仅一方的比例（低一致性 = 需要改进评审标准）
- **逃逸率**: Santa 本应检测到但在交付后才发现的问题（目标: 0）

## 成本分析

Santa Method 每个验证周期大约需要生成本身 token 成本的 2~3 倍。对于大多数高风险输出来说，这是划算的：

```
Santa 的成本 = (生成 token) + 2×(每轮审查 token) × (平均轮数)
不使用 Santa 的成本 = (声誉损害) + (修复工作量) + (信任侵蚀)
```

在批量操作中，通过采样模式，可以在检测到超过 90% 的系统性问题时，将成本控制在完全验证的约 15~20%。

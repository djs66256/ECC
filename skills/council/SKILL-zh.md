---
name: council
description: 在模糊决策、权衡取舍和通过/不通过决策中召集四声部议事会（four-voice council）。当存在多条有效路径且需要结构化分歧时使用。
metadata:
  origin: ECC
translated_from: council/SKILL.md
translated_at: 2026-06-22
---

# 议事会（Council）

召集四位顾问（advisor）处理模糊决策：
- 当前对话的 Claude 声音（in-context Claude voice）
- 怀疑者（Skeptic）子代理
- 务实者（Pragmatist）子代理
- 批评者（Critic）子代理

这适用于**模糊情境下的决策制定**，而非代码审查、实现规划或架构设计。

## 何时使用

在以下情况使用议事会（Council）：
- 决策存在多条可信路径且没有明显优胜者
- 需要明确展示权衡取舍（tradeoff）
- 用户要求第二意见、异议或多视角分析
- 存在对话锚定（conversational anchoring）的现实风险
- 通过/不通过决策（go/no-go call）将从对抗性质疑中受益

示例：
- 单仓库（monorepo） vs 多仓库（polyrepo）
- 现在发布 vs 打磨后再发布
- 功能开关（feature flag） vs 全面上线
- 简化范围 vs 保持战略广度

## 何时不宜使用

| 不宜使用议事会的情况 | 改用 |
| --- | --- |
| 验证输出是否正确 | `santa-method` |
| 将功能拆解为实现步骤 | `planner` |
| 设计系统架构 | `architect` |
| 审查代码中的 bug 或安全问题 | `code-reviewer` 或 `santa-method` |
| 直截了当的事实性问题 | 直接回答 |
| 明确的执行任务 | 直接执行 |

## 角色

| 声音（Voice） | 视角（Lens） |
| --- | --- |
| 架构师（Architect） | 正确性、可维护性、长期影响 |
| 怀疑者（Skeptic） | 前提质疑、简化、打破假设 |
| 务实者（Pragmatist） | 交付速度、用户影响、运营现实 |
| 批评者（Critic） | 边界情况、下行风险、失败模式 |

这三个外部声音应以全新子代理（subagent）方式启动，**仅提供问题和相关上下文**，而非完整的对话历史。这就是反锚定（anti-anchoring）机制。

## 工作流

### 1. 提炼真正的问题

将决策缩减为一个明确的提示：
- 我们正在决定什么？
- 哪些约束条件重要？
- 怎样才算成功？

如果问题模糊，在召集议事会前先提出一个澄清性问题。

### 2. 仅收集必要的上下文

如果决策与特定代码库相关：
- 收集相关文件、代码片段、议题文本或指标
- 保持紧凑
- 仅包含决策所需的情境信息

如果决策是战略/通用层面：
- 除非代码片段会实质性地改变答案，否则跳过

### 3. 先形成架构师的立场

在阅读其他声音之前，先写下：
- 你的初始立场
- 支持该立场的三个最强理由
- 你偏好路径的主要风险

先做这一步，以确保综合意见不会简单镜像外部声音。

### 4. 并行启动三个独立声音

每个子代理获得：
- 决策问题
- 紧凑的上下文（如需要）
- 严格的角色定义
- 无关的对话历史不传入

提示模板：

```text
You are the [ROLE] on a four-voice decision council.

Question:
[decision question]

Context:
[only the relevant snippets or constraints]

Respond with:
1. Position — 1-2 sentences
2. Reasoning — 3 concise bullets
3. Risk — biggest risk in your recommendation
4. Surprise — one thing the other voices may miss

Be direct. No hedging. Keep it under 300 words.
```

角色强调：
- 怀疑者（Skeptic）：挑战框架、质疑假设、提出最简单的可信替代方案
- 务实者（Pragmatist）：以速度、简单性和实际执行为优化目标
- 批评者（Critic）：揭示下行风险、边界情况以及计划可能失败的原因

### 5. 带有偏差防护（Bias Guardrails）的综合

你既是参与者也是综合者，因此请遵循以下规则：
- 若不解释原因，不得忽视外部观点
- 如果某个外部声音改变了你的建议，请明确说明
- 始终包含最强烈的异议，即使你最终拒绝它
- 如果两个声音与你初始立场相左，将其视为真实信号
- 在结论之前保持原始观点可见

### 6. 呈现紧凑的裁决

使用此输出格式：

```markdown
## Council: [short decision title]

**Architect:** [1-2 sentence position]
[1 line on why]

**Skeptic:** [1-2 sentence position]
[1 line on why]

**Pragmatist:** [1-2 sentence position]
[1 line on why]

**Critic:** [1-2 sentence position]
[1 line on why]

### Verdict
- **Consensus:** [where they align]
- **Strongest dissent:** [most important disagreement]
- **Premise check:** [did the Skeptic challenge the question itself?]
- **Recommendation:** [the synthesized path]
```

保持在手机屏幕上可快速浏览。

## 持久化规则

**不要**通过此技能向 `~/.claude/notes` 或其他隐蔽路径写入临时笔记。

如果议事会显著改变了建议：
- 使用 `knowledge-ops` 将经验教训存储到正确的持久化位置
- 或使用 `/save-session`（如果结果属于会话记忆）
- 或直接在相关的 GitHub / Linear 议题中更新（如果决策改变了实际的执行走向）

仅在决策改变了切实存在的事物时才进行持久化。

## 多轮跟进

默认为一轮。

如果用户想要再开一轮：
- 保持新问题的聚焦
- 仅在必要时包含上一轮的裁决
- 尽量保持怀疑者（Skeptic）的"洁净"状态，以维持反锚定（anti-anchoring）的价值

## 反模式

- 将议事会用于代码审查
- 在任务仅仅是实现工作时使用议事会
- 将完整的对话记录喂给子代理
- 在最终裁决中隐藏分歧
- 无论重要性如何都持久化每一条决策

## 相关技能

- `santa-method` — 对抗性验证（adversarial verification）
- `knowledge-ops` — 正确持久化有长期价值的决策变更
- `search-first` — 在召集议事会前先收集外部参考资料
- `architecture-decision-records` — 当决策成为长期系统策略时正式化结果

## 示例

问题：

```text
Should we ship ECC 2.0 as alpha now, or hold until the control-plane UI is more complete?
```

可能的议事会形态：
- 架构师（Architect）推动结构完整性，避免产生混乱的用户界面
- 怀疑者（Skeptic）质疑 UI 是否真的是制约因素
- 务实者（Pragmatist）询问当前在不损害信任的前提下可以交付什么
- 批评者（Critic）关注支持负担、预期债务（expectation debt）和上线混乱

价值不在于达成一致。价值在于在做出选择之前让分歧清晰可见。

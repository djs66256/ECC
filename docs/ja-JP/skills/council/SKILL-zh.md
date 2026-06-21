---
name: council
description: 为模糊决策、权衡和通行/终止判断召集四种声音的委员会。当存在多个有效路径、需要在选择前进行结构化异议时使用。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 委员会 (Council)

为模糊决策召集四位顾问：
- 上下文中的 Claude 之声
- 怀疑论者子代理
- 现实主义者子代理
- 批评家子代理

这是用于**不确定性下的决策**，而非代码审查、实施规划或架构设计。

## 使用时机

在以下情况下使用委员会：
- 决策存在多个可信路径且无明显胜出者
- 需要明确呈现权衡取舍
- 用户希望获得不同意见、反对观点或多个视角
- 对话锚定 (Conversation Anchoring) 是实际风险时
- 通行/终止判断将从对抗性挑战中获益时

示例：
- 单体仓库 (Monorepo) vs 多仓库 (Polyrepo)
- 立即发布 vs 打磨后保留
- 功能标记 (Feature Flag) vs 全面部署
- 简化范围 vs 保持战略广度

## 不应使用的情况

| 委员会替代方案 | 使用工具 |
| --- | --- |
| 验证输出是否正确 | `santa-method` |
| 将功能分解为实现步骤 | `planner` |
| 设计系统架构 | `architect` |
| 审查 Bug 或安全代码 | `code-reviewer` 或 `santa-method` |
| 直接的事实性问题 | 直接回答 |
| 明显的执行任务 | 执行任务 |

## 角色

| 声音 | 视角 |
| --- | --- |
| 架构师 (Architect) | 准确性、可维护性、长期影响 |
| 怀疑论者 (Skeptic) | 挑战前提、简化、打破假设 |
| 现实主义者 (Pragmatist) | 发布速度、用户影响、运营现实 |
| 批评家 (Critic) | 边界情况、下行风险、失败模式 |

三个外部之声作为**仅接收问题和相关上下文**的全新子代理启动，而非整个对话历史。这就是反锚定 (Anti-anchoring) 机制。

## 工作流

### 1. 提取真正的问题

将决策缩小为一个明确的提示：
- 正在决定什么？
- 哪些约束条件重要？
- 什么被视为成功？

如果问题本身模糊不清，在召集委员会之前先提一个澄清性问题。

### 2. 仅收集必要的上下文

如果决策与代码库相关：
- 收集相关文件、代码片段、议题文本或指标
- 保持紧凑
- 仅包含做出决策所需的上下文

如果决策是战略性的或通用性的：
- 除非会实质性改变答案，否则跳过代码库片段

### 3. 首先形成架构师的立场

在阅读其他声音之前，记录以下内容：
- 初始立场
- 支持该立场的三个最强理由
- 首选路径的主要风险

先做这一步，防止综合结果仅仅是外部声音的镜像。

### 4. 并行启动三个独立的声音

每个子代理接收以下内容：
- 决策问题
- 紧凑上下文（如果需要）
- 严格角色定义
- 无需不必要的对话历史

提示格式：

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
- 怀疑论者：挑战框架、质疑假设、提出最简单的可信替代方案
- 现实主义者：优化速度、简洁性和现实世界执行
- 批评家：发现下行风险、边界情况、计划可能失败的原因

### 5. 使用偏见护栏进行综合

你既是参与者也是综合者，因此请使用以下规则：
- 不得无理由地驳回外部观点
- 如果外部声音改变了推荐，需明确说明
- 即使拒绝了某些意见，也要始终包含最强的反对观点
- 如果两个声音反对初始立场，将其视为真实信号
- 在做出判决前保持原始立场可见

### 6. 呈现紧凑判决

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

便于在手机屏幕上扫描阅读。

## 持久化规则

不要从本技能向 `~/.claude/notes` 或其他影子路径写入临时笔记。

如果委员会实质性改变了推荐：
- 使用 `knowledge-ops` 将经验教训保存到适当的持久位置
- 或者如果结果属于会话记忆，使用 `/save-session`
- 或者如果决策改变了当前执行的事实依据，直接更新相关的 GitHub/Linear 议题

仅在决策改变了实际事物时才进行持久化。

## 多轮跟进

默认为一轮。

如果用户希望进行后续轮次：
- 保持新问题聚焦
- 仅在需要时包含之前的判决
- 尽可能保持怀疑论者的清洁度，以保留反锚定价值

## 反模式 (Anti-patterns)

- 将委员会用于代码审查
- 在任务仅为实施工作时使用委员会
- 向子代理传递完整的对话记录
- 在最终判决中隐藏分歧
- 无论重要性如何，将所有决策记录为笔记

## 相关技能

- `santa-method` — 对抗性验证
- `knowledge-ops` — 正确保存持久性决策增量
- `search-first` — 在委员会之前根据需要收集外部参考资料
- `architecture-decision-records` — 当决策成为长期系统策略时，将成果正式化

## 示例

问题：

```text
Should we ship ECC 2.0 as alpha now, or hold until the control-plane UI is more complete?
```

委员会可能的形式：
- 架构师主张结构完整性并避免混乱的表层
- 怀疑论者质疑 UI 是否真的是制约因素
- 现实主义者询问在当前不损害信任的前提下可以发布什么
- 批评家关注支持负担、期望负债和发布混乱

价值不在于达成一致。价值在于在选择之前清晰呈现分歧。

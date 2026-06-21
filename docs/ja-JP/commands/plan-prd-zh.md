---
description: "生成精益、以问题为导向的 PRD，并移交给 /plan 以制定实施计划。"
argument-hint: "[产品/功能创意]（留空 = 从提问开始）"
translated_from: plan-prd.md
translated_at: 2026-06-21
---

# PRD 命令

**生成产品需求文档** — SDLC 需求阶段的产物。记录成功需要*什么*为真以及*为什么*，在*如何*之前停下来。实现的分解工作交由 `/plan` 处理。

**输入**: `$ARGUMENTS`

## 此命令的范围

| 此命令做的事情 | 此命令不做的事情 |
|---|---|
| 定义问题与用户 | 设计架构 |
| 记录成功标准与范围 | 描述文件选择或模式 |
| 列出未解决的问题与风险 | 列举实现任务 |
| 写入 `.claude/prds/{name}.prd.md` | 制定实施计划 — 那是 `/plan` |

如果发现自己正在编写实现细节，请停下来并删除。这些属于 `/plan`。

**反臆测规则**: 当信息不足时，填写 `TBD — 需要通过{方法}验证`。不要编造听起来合理的需求。

## 工作流

4 个阶段。每个阶段是单个门控 — 提问，等待用户，然后继续。没有嵌套循环，也没有并行研究的仪式。

### 阶段 1 — FRAME

如果 `$ARGUMENTS` 为空，提问：

> 你想要构建什么？用 1-2 句话描述。

如果已提供，用一句话复述并提问：

> 理解释：*{复述}*。是否正确，需要调整吗？

然后一次性展示框架问题：

> 1. **谁**遇到了这个问题？（具体的角色或细分群体）
> 2. **什么**是可观察到的痛点？（描述行为，而非假设的需求）
> 3. **为什么**现有方案无法解决？
> 4. **为什么是现在？** — 发生了什么变化使其值得投入？

等待用户。在没有得到回答（或明确的"跳过"）之前不要继续。

### 阶段 2 — GROUND

寻求证据。这是最短的阶段，也是最重要的：

> 有什么证据表明这个问题真实存在且值得解决？（用户引用、支持工单、指标、观察到的行为、失败的变通方案 — 任何具体的都可以）

如果用户没有证据，则在 PRD 的 Evidence 部分记录为 `假设 — 需要通过{用户研究 | 分析 | 原型}验证`。这样可以保持 PRD 的诚实度。

### 阶段 3 — DECIDE

一次性确定范围和假设：

> 1. **假设** — 请完成这句话：*我们相信**{能力}**能够**{解决}****{用户}**的**{问题}**。当**{可衡量的成果}**实现时，我们就知道这是正确的。*
> 2. **MVP** — 验证假设所需的最小方案是什么？
> 3. **范围外** — 用户要求了但明确**不构建**的内容是什么？
> 4. **未解决的问题** — 可能改变方法的不确定性是什么？

等待回答。

### 阶段 4 — GENERATE & HAND OFF

根据需要创建目录，写入 PRD，并报告。

```bash
mkdir -p .claude/prds
```

**输出路径**: `.claude/prds/{kebab-case-name}.prd.md`

#### PRD 模板

```markdown
# {产品 / 功能名称}

## Problem
{2-3 句话: 谁遇到了什么问题，未解决的成本是什么？}

## Evidence
- {用户引用、数据点或观察}
- {或: "假设 — 需要通过{方法}验证"}

## Users
- **Primary**: {角色、上下文、需求触发条件}
- **Not for**: {明确排除的对象}

## Hypothesis
我们相信**{能力}**能够**{解决}****{用户}**的**{问题}**。
当**{可衡量的成果}**实现时，我们就知道这是正确的。

## Success Metrics
| Metric | Target | How measured |
|---|---|---|
| {主要指标} | {数值} | {方法} |

## Scope
**MVP** — {验证假设所需的最小方案}

**Out of scope**
- {条目} — {延期的理由}

## Delivery Milestones
<!-- 这是业务成果，而非工程任务。由 /plan 将每个里程碑转化为计划。 -->
<!-- Status: pending | in-progress | complete -->

| # | Milestone | Outcome | Status | Plan |
|---|---|---|---|---|
| 1 | {名称} | {用户可见的变化} | pending | — |
| 2 | {名称} | {用户可见的变化} | pending | — |

## Open Questions
- [ ] {可能改变范围或方法的问题}

## Risks
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|

---
*Status: DRAFT — 仅包含需求。实施计划待 /plan 处理。*
```

#### 向用户报告

```
PRD created: .claude/prds/{name}.prd.md

Problem:    {一行}
Hypothesis: {一行}
MVP:        {一行}

Validation status:
  Problem  {validated | assumption}
  Users    {concrete | generic — refine}
  Metrics  {defined | TBD}

Open questions: {count}

Next step: /plan .claude/prds/{name}.prd.md
  → /plan 将选择下一个待办的里程碑并生成实施计划。
```

## 集成

- `/plan <prd-path>` — 消费 PRD，为下一个待办里程碑生成实施计划。
- `tdd-workflow` 技能 — 以测试优先的方式实施计划。
- `/pr` — 创建引用 PRD 和计划的 PR。

## 成功标准

- **PROBLEM_CLEAR**: 问题具体且有证据支持（或标记为假设）。
- **USER_CONCRETE**: 主要用户是具体角色，而非"用户"。
- **HYPOTHESIS_TESTABLE**: 包含可衡量的成果。
- **SCOPE_BOUNDED**: 有明确的 MVP 和明确的范围外内容。
- **NO_IMPLEMENTATION_DETAIL**: 不包含文件路径、库、任务分解 — 如果包含，请移到 `/plan` 步骤。

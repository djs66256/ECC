---
name: product-capability
description: 将 PRD 意图、路线图需求或产品讨论转化为可供实现的 capability 计划，在多服务工作开始前暴露出约束条件、不变量、接口和未决决策。当用户需要 ECC 原生的 PRD-to-SRS 通道，而非模糊的规划文案时使用。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Product Capability (产品能力)

本 skill 将产品意图转化为明确的工程约束条件。

当差距不在于"我们应该构建什么？"，而在于"在开始实现之前，究竟必须满足什么条件？"时使用。

## 何时使用 (When to Use)

- 存在 PRD、路线图条目、讨论或创始人笔记，但实现约束条件仍不明确
- 某个功能跨越多个服务、仓库或团队，在编码前需要一份 capability contract（能力契约）
- 产品意图明确，但架构、数据、生命周期或策略影响仍不清晰
- 高级工程师在审查时反复重申相同的隐性假设
- 你需要一份可在不同 harness 和会话中持久化的可复用制品

## 规范制品 (Canonical Artifact)

如果仓库中存在持久化的产品上下文文件，例如 `PRODUCT.md`、`docs/product/` 或 program-spec 目录，则在那里更新。

如果尚不存在 capability manifest（能力清单），则使用以下位置的模板创建一个：

- `docs/examples/product-capability-template.md`

目标不是创建另一套规划栈。目标是让隐性的能力约束变得持久且可复用。

## 不可妥协的规则 (Non-Negotiable Rules)

- 不要编造产品事实。明确标记未解决的问题。
- 将用户可见的承诺与实现细节分开。
- 明确指出哪些是固定策略、哪些是架构偏好、哪些仍然待定。
- 如果请求与现有仓库约束冲突，要清晰说明，而不是敷衍了事。
- 倾向于一份可复用的能力制品，而非零散的临时笔记。

## 输入 (Inputs)

仅读取所需内容：

1. 产品意图 (Product intent)
   - issue、讨论、PRD、路线图笔记、创始人消息
2. 当前架构 (Current architecture)
   - 相关的仓库文档、契约、schema、路由、现有工作流
3. 现有能力上下文 (Existing capability context)
   - `PRODUCT.md`、设计文档、RFC、迁移笔记、运营模式文档
4. 交付约束 (Delivery constraints)
   - 认证、计费、合规、发布、向后兼容性、性能、审查策略

## 核心工作流 (Core Workflow)

### 1. 重述能力 (Restate the capability)

将需求压缩为一个精确的陈述：

- 用户或操作者是谁
- 此功能上线后新增了什么能力
- 因此带来了什么结果变化

如果这个陈述不够有力，实现将会偏离方向。

### 2. 解析能力约束 (Resolve capability constraints)

提取在实现前必须成立的约束条件：

- 业务规则 (business rules)
- 范围边界 (scope boundaries)
- 不变量 (invariants)
- 信任边界 (trust boundaries)
- 数据所有权 (data ownership)
- 生命周期转换 (lifecycle transitions)
- 发布/迁移要求 (rollout / migration requirements)
- 故障与恢复预期 (failure and recovery expectations)

这些往往是只存在于高级工程师记忆中的东西。

### 3. 定义面向实现的契约 (Define the implementation-facing contract)

生成一份 SRS 风格的能力计划，包含：

- 能力摘要 (capability summary)
- 明确的非目标 (explicit non-goals)
- 角色与界面 (actors and surfaces)
- 所需状态与转换 (required states and transitions)
- 接口/输入/输出 (interfaces / inputs / outputs)
- 数据模型影响 (data model implications)
- 安全/计费/策略约束 (security / billing / policy constraints)
- 可观测性与运营要求 (observability and operator requirements)
- 阻碍实现的开放问题 (open questions blocking implementation)

### 4. 转化为执行 (Translate into execution)

以精确的交接说明收尾：

- 已准备好直接实现
- 需要先进行架构评审
- 需要先进行产品澄清

如果有用，指向下一个 ECC 原生通道：

- `project-flow-ops`
- `workspace-surface-audit`
- `api-connector-builder`
- `dashboard-builder`
- `tdd-workflow`
- `verification-loop`

## 输出格式 (Output Format)

按以下顺序返回结果：

```text
CAPABILITY
- one-paragraph restatement

CONSTRAINTS
- fixed rules, invariants, and boundaries

IMPLEMENTATION CONTRACT
- actors
- surfaces
- states and transitions
- interface/data implications

NON-GOALS
- what this lane explicitly does not own

OPEN QUESTIONS
- blockers or product decisions still required

HANDOFF
- what should happen next and which ECC lane should take it
```

## 良好结果 (Good Outcomes)

- 产品意图现在足够具体，可以在不于 PR 中途重新发现隐藏约束的情况下进行实现。
- 工程评审拥有一份持久化的制品，而非依赖记忆或 Slack 上下文。
- 生成的计划可在 Claude Code、Codex、Cursor、OpenCode 以及 ECC 2.0 的规划面上复用。

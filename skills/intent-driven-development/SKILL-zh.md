---
name: intent-driven-development
description: 在实施之前或实施过程中，将模糊或高影响的产品和工程变更转化为范围明确、可验证的验收标准（acceptance criteria）。当用户要求澄清功能、定义验收标准、降低安全/数据/迁移/集成变更的风险、为另一个代理（agent）准备实施需求，或使复杂请求可测试时使用。不要为琐碎的编辑、直截了当的修复、进行中的调试、代码审查或验收条件已经明确的实施请求触发，除非用户明确调用此技能。
translated_from: "community"
translated_at: "2026-06-22"
---

# 意图驱动开发 (Intent-Driven Development)

生成有用的验收标准（acceptance criteria），而不将规范变成繁文缛节。首先检查可用的上下文，揭示真正的模糊之处，并选择适合工作及其风险的验证方法（verification method）。

## 何时激活 (When to Activate)

- 用户要求澄清功能、定义验收标准或在实施前降低变更风险
- 请求涉及安全、认证、持久化数据、迁移、外部 API 或合规性
- 用户希望为另一个代理或团队准备交接（handoff）工件
- 请求足够模糊，以至于预期结果尚不可观测或不可测试
- 用户通过 `/intent-driven-development` 明确调用此技能

对于琐碎的编辑、直截了当的单行修复、进行中的调试会话、代码审查请求或验收条件已经明确的实施请求，不要激活此技能。

## 工作原理 (How It Works)

1. **首先检查上下文** — 在提出任何问题之前，先读取仓库、文档、模式（schema）和测试基础设施以获取技术事实，同时将产品/业务约束视为只有用户或产品工件才能提供的内容
2. **选择深度** — 根据风险概况（risk profile）选择快速捕获（Quick Capture）（3-7条标准，低/中风险）或完整验收简报（Full Acceptance Brief）（安全、数据、迁移、跨系统变更）
3. **最小化提问** — 只问那些无法推断且会实质性地改变范围或行为的问题
4. **编写可观测的标准** — 每条 AC-NNN 描述一个起始条件、触发器、预期结果、禁止的副作用、验证方法和优先级；不使用模糊的词语如"正确地"或"安全地"而无证据支持
5. **继续或交接** — 对于明确且无阻塞风险的请求，记录标准后继续执行；对于有风险的变更，呈现阻塞点并等待确认
6. **处理修订** — 如果在实施过程中因架构约束（architectural constraints）导致某条验收标准无法满足，将其标记为 `[revised]`，更新范围或验证方法，递增修订号，并仅重新呈现已变更的标准

## 示例 (Examples)

**快速捕获 — "为仪表盘添加 CSV 导出"**

```
Goal: Authenticated users can download dashboard data as a CSV file.
In scope: Export of currently filtered rows; filename includes date.
Out of scope: Scheduled exports, email delivery, Excel format.
Assumptions: Max row count is under 10k; no PII in exported fields.

AC-001: Export generates file with correct headers
- Scenario: authenticated user, at least one data row visible
- Action: click "Export CSV"
- Expected: browser downloads file with columns [id, name, created_at]
- Must not: expose internal fields or rows belonging to other users
- Verification: automated integration test + manual schema spot-check
- Priority: Required
```

**完整验收简报触发 — "将用户认证迁移到 OAuth"**

认证变更 + 外部依赖 + 现有会话数据 → 触发完整简报，包含风险审查（Risk Review）表、关于会话失效策略的阻塞决策，以及明确的回滚验收标准（AC）。

**现有规范审查 — 用户粘贴了产品需求文档（PRD）**

该技能审查其是否存在缺失的范围边界、不可验证的需求（"系统应足够快"）和隐含假设，然后返回修正或补充的标准，无需重新开始发现过程。

## 操作规则 (Operating Rules)

1. 在询问可通过本地发现的技术事实之前，先检查可用的仓库、文档、问题、设计和测试上下文。
2. 不要从代码推断产品或业务约束。业务规则、合规和监管义务、合同 SLA、定价、数据保留策略、优先级排序和目标用户无法从仓库中读取。在用户提供或权威产品工件（PRD、合同、政策文件）声明之前，将其视为未知。将其记录为待确认的假设，绝不要作为已发现的事实。仓库告诉你系统当前的行为方式，而不是业务要求它做什么。
3. 只问那些必须回答且无法安全推断的问题。在节省不必要的往返时，将简短的相关问题组合在一起。
4. 默认不要阻塞实施。当用户要求实施一个足够清晰的变更时，简要记录关键假设和验收标准，然后继续或将它们交给实施工作流。
5. 仅在未解决的决策可能造成实质性安全暴露、数据丢失、不可逆迁移、合同/API 破坏、重大成本或破坏性外部操作时，才要求用户明确确认后才能继续。
6. 除非用户要求或当前仓库工作流明确要求，否则不要将验收文档写入仓库、修改项目文件、创建分支、提交或调用其他技能。
7. 将自动化测试视为证据而非真理。在可靠且相称的情况下优先使用自动化；在自动化无法确定结果的情况下，允许人工 UX、可访问性、安全、法律或运营验证。
8. 绝不在验收标准、固定装置（fixture）、示例或保存的工件中包含真实的机密、凭证、令牌、私钥、个人数据或敏感的生产负载。使用经过编辑或合成的值。
9. 未经明确授权和确定安全环境，不得运行破坏性测试、迁移、安全探测、负载测试、付费外部调用或针对生产/实时数据的操作。
10. 当由于实施过程中发现的架构、平台或外部约束而无法满足某条验收标准时，不得静默丢弃或绕过它。更新受影响的标准（标记为 `[revised]`，说明约束条件，并调整范围或验证方法），递增修订号，并在继续之前仅向用户重新呈现已变更的标准。仅当修订改变了阻塞决策或实质上降低了安全性或正确性保证时，才要求明确确认。

## 选择深度 (Choose The Depth)

使用最小的有用输出。

### 快速捕获 (Quick Capture)

用于清晰但非琐碎且风险低或中的变更。产出：

- 目标（Goal）
- 范围内 / 范围外（In scope / Out of scope）
- 假设（Assumptions）
- 3-7 条验收标准及验证方法
- 阻塞问题（如有）

除非存在操作规则中的阻塞风险，或用户特别要求先进行规范说明，否则不要为审批延迟实施。

### 完整验收简报 (Full Acceptance Brief)

用于模糊、跨系统、安全敏感、数据变更、迁移、合规或高成本的变更，或当用户要求交接工件时。产出以下完整模板，并在风险实施前对未解决的阻塞决策请求确认。

### 现有规范审查 (Existing Specification Review)

当用户已经提供了产品需求文档（PRD）、问题、计划或验收标准时：

1. 对其进行审查而非重新启动发现过程。
2. 识别缺失的范围边界、不安全的假设、矛盾以及不可验证的需求。
3. 返回修正或补充的标准。

## 工作流 (Workflow)

### 1. 确定目标和风险 (Establish Goal And Risk)

提取或询问：

- 用户或系统的可观测结果。
- 受影响的参与者（actor）。
- 主要的失败后果。
- 实际适用的风险维度：安全/隐私、持久化数据、兼容性/API、迁移、外部依赖、成本、并发、性能、可用性/可访问性。

避免就无关风险提出泛泛的问题。

### 2. 发现上下文 (Discover Context)

当本地或关联的工件可用时，只检查需要的内容：

- 现有行为及直接相关的文件或接口。
- 仓库约定、产品文档、API 合约、数据模式或迁移历史。
- 现有的验证基础设施和可行的命令。
- 外部依赖及其是否可隔离测试。

将发现的事实与用户提供的假设分开记录。如果无法检查上下文，说明未知内容并提出有针对性的问题。

仓库揭示的是技术事实——系统当前的行为方式、其约定和合约。它不会揭示产品或业务约束：业务规则、合规和监管义务、合同 SLA、定价、数据保留策略、优先级排序和目标用户。永远不要从代码或命名中重构这些信息。只能从用户或权威产品工件中获取，并在确认之前将其列为待验证的假设。

### 3. 定义范围 (Define Scope)

说明：

- 目标（Goal）：一句话描述预期结果。
- 范围内（In scope）：此变更必须交付的行为。
- 范围外（Out of scope）：明确排除的诱人邻接工作。
- 假设（Assumptions）：尚未证实的声明。
- 阻塞决策（Blocking decisions）：实质性影响安全或行为的未解决选择。

### 4. 编写验收标准 (Write Acceptance Criteria)

使用 `AC-001`、`AC-002` 等格式。每条标准必须描述可观测的行为和适当的验证方法；标准与测试不一定一一对应。

每条适用标准包括：

- 场景（Scenario）或起始条件。
- 操作（Action）或触发器。
- 预期的可观测行为。
- 有意义的禁止副作用（Prohibited side effect）。
- 验证方法（Verification method）：自动化测试、集成检查、人工 UX 审查、可访问性检查、安全审查、运营检查或利益相关者验收。
- 环境/安全约束（当验证可能影响数据、服务、成本或机密时）。
- 优先级：必需（Required）、重要（Important）或可选（Optional）。

不要使用诸如"正确地"、"安全地"、"快速"、"直观"或"健壮"等词语而不定义可观测的证据，或将其记录为人工审查判断。

### 5. 仅覆盖相关边界 (Cover Only Relevant Boundaries)

考虑以下类别，但只包含实际适用的类别：

| 类别 | 何时包含 | 典型证据 |
| --- | --- | --- |
| 快乐路径 (Happy path) | 新的或变更的用户可见行为 | 成功的工作流或状态转换 |
| 验证 (Validation) | 变更接受输入 | 拒绝格式错误或边界值且无修改 |
| 授权/隐私 (Authorization/Privacy) | 数据或操作有访问边界 | 访问被拒绝且无敏感信息泄露 |
| 持久化/迁移 (Persistence/Migration) | 存储的数据或模式发生变化 | 向后读取、迁移、回滚或备份行为 |
| 兼容性 (Compatibility) | 公共 API、文件、事件或客户端可能被破坏 | 现有合约或固定装置保持有效 |
| 故障恢复 (Failure recovery) | 存在网络、服务或异步故障 | 无部分状态或明确的重试/降级行为 |
| 幂等性/并发 (Idempotency/Concurrency) | 重复或同时写入是可能的 | 无重复副作用或无效最终状态 |
| 性能 (Performance) | 存在用户或服务阈值 | 定义的测量条件和阈值 |
| 用户体验/可访问性 (UX/Accessibility) | 用户与结果交互 | 键盘操作、反馈、错误恢复、视觉/人工审查 |

### 6. 呈现并继续 (Present And Continue)

- 对于澄清/规范请求：呈现简报，仅就列出的阻塞点请求决策。
- 对于无阻塞的实施请求：以紧凑的标准摘要形式呈现作为工作的一部分，然后继续实施。
- 对于交接给另一个代理或团队：包含足够的上下文和验证细节，使其无需凭空创建需求即可行动。
- 仅在被要求时才将简报保存到文件。使用仓库认可的路径（如存在）；否则在写入前询问或说明所选目标位置。

## 输出模板 (Output Template)

使用此模板生成完整验收简报（Full Acceptance Brief）。对于快速捕获（Quick Capture），省略不相关的部分。

```markdown
# Acceptance Brief: <Change Name>

**Status:** Draft | Approved | Implemented | Verified
**Revision:** <number>
**Prepared for:** <user/team/agent, when known>
**Approval required before risky work:** Yes | No - <reason>

## Revision Log

| Rev | Date | Changed criteria | Reason |
| --- | --- | --- | --- |
| 1 | <date> | — | Initial draft |

## Goal

<One observable outcome sentence.>

## Scope

**In scope**
- <behavior included>

**Out of scope**
- <adjacent work excluded>

## Context

**Discovered facts** (technical, verified from repository or artifact)
- <how the system behaves today, conventions, contracts>

**Product/business constraints** (supplied by user or product artifact, never inferred from code)
- <business rule, compliance/SLA obligation, retention policy, priority, target user — or "none supplied yet">

**Assumptions**
- <unverified claim to confirm or validate>

**Dependencies and constraints**
- <external service, local convention, compatibility obligation, environment limit>

## Risk Review

| Risk area | Applies? | Required handling |
| --- | --- | --- |
| Security/privacy | Yes/No | <redaction, authorization, review, etc.> |
| Persistent data/migration | Yes/No | <compatibility, backup, rollback, etc.> |
| External effects/cost | Yes/No | <sandbox/test environment/authorization> |
| Compatibility/API | Yes/No | <contract to preserve or version> |
| UX/accessibility | Yes/No | <manual or automated evidence> |

## Acceptance Criteria

### AC-001: <observable behavior>
- **Scenario:** <starting condition>
- **Action:** <single trigger>
- **Expected:** <observable result>
- **Must not:** <prohibited side effect, if applicable>
- **Verification:** <method and intended evidence>
- **Environment/safety:** <constraints, if applicable>
- **Priority:** Required | Important | Optional

## Blocking Decisions

- [ ] <only decisions that prevent safe or correct progress>

## Verification Plan

| Criterion | Verification evidence | Status |
| --- | --- | --- |
| AC-001 | <test/check/review command or evidence type> | Pending |
```

## 通过/失败示例 (Pass/Fail Examples)

使用这些示例来判断技能是否实际生成了可验证的简报，而非规划性文字。

**一条失败的验收标准**

```
AC-001: The export works correctly and is secure.
```

失败——"正确工作"和"安全"不可观测，没有场景、触发器、预期结果或验证方法，也没有说明什么不允许发生。读者无法判断实施是否满足了它。

**一条通过的验收标准**

```
AC-001: Export generates file with correct headers
- Scenario: authenticated user, at least one data row visible
- Action: click "Export CSV"
- Expected: browser downloads file with columns [id, name, created_at]
- Must not: expose internal fields or rows belonging to other users
- Verification: automated integration test + manual schema spot-check
- Priority: Required
```

通过——具体可观测的结果、禁止的副作用和指定的验证方法。两个人会对它是否被满足达成一致。

**一条失败的上下文条目**

```
Discovered facts: Users on the free tier are limited to 100 exports per month.
```

失败——按层级限制是业务规则。它不能出现在从代码推断的"已发现的事实"下；它应属于产品/业务约束（Product/business constraints），由用户提供，或列为待确认的假设。

### 通过/失败评分标准 (Pass/Fail Rubric)

只有当每个问题的答案都是"是"时，简报才通过。任何"否"意味着在返回之前需要修订。

- [ ] 每条必需的标准是否都有场景、可观测的预期结果和指定的验证方法？
- [ ] 所有模糊术语（"正确地"、"安全地"、"快速"、"健壮"）是否要么被可观测的证据替代，要么被标记为人工判断？
- [ ] 产品/业务约束是否列为已提供/假设，没有从代码静默推断？
- [ ] 范围是否明确，范围外的项目是否已命名？
- [ ] 阻塞决策是否仅限于那些实际影响安全或正确性的选择，而非偏好？

## 质量检查 (Quality Check)

在返回简报之前，检查：

- 目标描述的是结果而非实施选择。
- 范围边界和假设是明确的。
- 每条必需的标准都是可观测的，或明确标记为人工判断。
- 安全、隐私、数据、兼容性、外部影响和用户体验风险仅在相关时被考虑，并未静默忽略。
- 验证方法为风险操作标明安全环境。
- 没有机密或生产敏感信息被复制到输出中。
- 没有在无理由或请求的情况下施加仓库修改或实施阻塞。

## 交接 (Handoff)

当有其他规划或实施工作流可用时，将验收简报或标准 ID 传递给它。当没有专门的工作流时，直接提供简报作为实施参考。不要假设任何已命名的技能或工具已安装。

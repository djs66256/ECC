---
name: architecture-decision-records
description: 在编码会话期间将架构决策记录为结构化的 ADR，自动检测决策时刻，并记录上下文、考虑的备选方案和理由。维护 ADR 日志，帮助未来的开发者理解代码库的形成原因。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 架构决策记录 (Architecture Decision Records)

在编码会话期间将架构决策记录为结构化文档。与其让决策仅存在于 Slack 讨论串、PR 评论或某人的记忆中，此技能会生成与代码并行的结构化 ADR 文档。

## 激活时机

- 用户明确说"我们来记录这个决定"或"我们来创建这个 ADR"
- 重要的备选方案选择（框架、库、模式、数据库、API 设计）
- 用户说"我们选择了..."或"我们之所以用 X 而不是 Y，是因为..."
- 用户问"为什么选择了 X"（阅读现有的 ADR）
- 考虑架构权衡的计划阶段

## ADR 格式

采用 Michael Nygard 提出的 ADR 格式，并针对 AI 辅助开发进行了调整：

```markdown
# ADR-NNNN: [决定标题]

**Date**: YYYY-MM-DD
**Status**: proposed | accepted | deprecated | superseded by ADR-NNNN
**Deciders**: [相关方]

## Context

是什么样的背景问题或情况促使了这个决定或变更？

[用 2-5 句话描述背景、约束条件、作用力]

## Decision

提议或实施的变更是怎样的？

[用 1-3 句话清晰陈述决定]

## Alternatives Considered（考虑的备选方案）

### Alternative 1: [名称]
- **Pros**: [优点]
- **Cons**: [缺点]
- **Why not**: [该选项被拒绝的具体原因]

### Alternative 2: [名称]
- **Pros**: [优点]
- **Cons**: [缺点]
- **Why not**: [该选项被拒绝的具体原因]

## Consequences（结果）

这一变更使什么变得更简单，什么变得更困难？

### Positive
- [优点 1]
- [优点 2]

### Negative
- [权衡 1]
- [权衡 2]

### Risks
- [风险与缓解措施]
```

## 工作流程

### 捕获新的 ADR

当检测到决策时刻时：

1. **初始化（仅首次）** — 如果 `docs/adr/` 不存在，在获得用户确认后创建目录、包含索引表头预填充的 `README.md`（参见下方的 ADR 索引格式），以及供手动使用的空白 `template.md`。未经明确同意不得创建文件。
2. **识别决定** — 提取正在做出的核心架构选择
3. **收集上下文** — 是什么背景导致了这一问题？存在哪些约束条件？
4. **记录备选方案** — 考虑了哪些其他选项？为什么被拒绝？
5. **说明结果** — 权衡是什么？什么变得更简单/更困难？
6. **分配编号** — 扫描 `docs/adr/` 中现有 ADR 并递增编号
7. **确认并写入** — 向用户展示供审阅的 ADR 草稿。仅在获得明确批准后才写入 `docs/adr/NNNN-decision-title.md`。如果用户拒绝，则丢弃草稿，不写入文件。
8. **更新索引** — 追加到 `docs/adr/README.md`

### 阅读现有 ADR

当用户问"为什么选择了 X"时：

1. 检查 `docs/adr/` 是否存在 — 如果不存在，回复"该项目中未找到 ADR。是否要开始记录架构决策？"
2. 如果存在，扫描 `docs/adr/README.md` 索引以查找相关条目
3. 读取匹配的 ADR 文件，显示 Context 和 Decision 部分
4. 如果未找到匹配项，回复"未找到关于该决定的 ADR。是否要立即记录？"

### ADR 目录结构

```
docs/
└── adr/
    ├── README.md              ← 所有 ADR 的索引
    ├── 0001-use-nextjs.md
    ├── 0002-postgres-over-mongo.md
    ├── 0003-rest-over-graphql.md
    └── template.md            ← 供手动使用的空白模板
```

### ADR 索引格式

```markdown
# Architecture Decision Records

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-nextjs.md) | Use Next.js as frontend framework | accepted | 2026-01-15 |
| [0002](0002-postgres-over-mongo.md) | PostgreSQL over MongoDB for primary datastore | accepted | 2026-01-20 |
| [0003](0003-rest-over-graphql.md) | REST API over GraphQL | accepted | 2026-02-01 |
```

## 决策检测信号

注意对话中表明架构决策的以下模式：

**显式信号**
- "就用 X 吧"
- "应该用 X 而不是 Y"
- "权衡是...所以值得"
- "把这个记录为 ADR"

**隐式信号**（建议记录 ADR — 未经用户确认不得自动创建）
- 比较两个框架或库后得出结论
- 基于所陈述的理由做出数据库模式设计选择
- 在架构模式之间做出选择（单体 vs 微服务、REST vs GraphQL）
- 确定身份验证/授权策略
- 在评估备选方案后选择部署基础设施

## 好的 ADR 要点

### 应做事项
- **具体明确** — 不要说"用 ORM"，而要说"用 Prisma ORM"
- **记录理由** — 理由比任何东西都重要
- **包含被拒绝的备选方案** — 未来的开发者需要知道考虑过什么
- **如实说明结果** — 每个决定都有权衡
- **保持简洁** — ADR 应在 2 分钟内读完
- **使用现在时** — 说"我们使用 X"，而不是"将使用 X"

### 不应做事项
- 记录琐碎的决定 — 变量名或格式选择不需要 ADR
- 写论文 — 如果 Context 部分超过 10 行，那就太长了
- 省略备选方案 — "就是选了它"不是有效的理由
- 不加标记地回溯补记 — 记录过去的决定时需注明原始日期
- 让 ADR 过时却不处理 — 被取代的决定应引用取代它的 ADR

## ADR 生命周期

```
proposed → accepted → [deprecated | superseded by ADR-NNNN]
```

- **proposed**: 决定正在考虑中，尚未确定
- **accepted**: 决定已生效并正在遵循
- **deprecated**: 决定已不再相关（例如功能已被移除）
- **superseded**: 新的 ADR 取代了此 ADR（始终链接到取代者）

## 值得记录的决策类别

| Category | Examples |
|----------|---------|
| **Technology choices** | 框架、语言、数据库、云服务提供商 |
| **Architecture patterns** | 单体 vs 微服务、事件驱动、CQRS |
| **API design** | REST vs GraphQL、版本管理策略、认证机制 |
| **Data modeling** | 模式设计、规范化决策、缓存策略 |
| **Infrastructure** | 部署模型、CI/CD 流水线、监控技术栈 |
| **Security** | 认证策略、加密方法、机密管理 |
| **Testing** | 测试框架、覆盖率目标、E2E 与集成测试的平衡 |
| **Process** | 分支策略、审查流程、发布节奏 |

## 与其他技能的集成

- **Planner 代理**: 当规划者建议架构变更时，提议创建 ADR
- **Code reviewer 代理**: 对引入架构变更但缺乏对应 ADR 的 PR 进行标记

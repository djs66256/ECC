---
agent: agent
description: 在编写任何代码之前创建分阶段实施计划
translated_from: plan.prompt.md
translated_at: 2026-06-21
---

# 实施规划器 (Implementation Planner)

在为此功能/任务编写任何代码之前，制定一个结构化的计划。

## 步骤

1. **明确目标** — 用一句话重述需求；标记任何模糊之处。
2. **先做调研** — 识别代码库中可复用的现有工具、库或模式。不要重复造轮子。
3. **识别依赖项** — 列出所需的外部包、API、环境变量或数据库变更。
4. **分解为阶段** — 将工作组织为有序的阶段，每个阶段可独立交付：
   - 阶段 1：核心数据模型 / 模式变更
   - 阶段 2：业务逻辑 + 单元测试
   - 阶段 3：API / 集成层 + 集成测试
   - 阶段 4：UI / 消费者层 + 端到端测试
5. **识别风险** — 指出任何可能阻碍进度或导致回归的问题。
6. **定义完成标准** — 列出确切的验收条件（测试通过、覆盖率 ≥ 80%、无 lint 错误、文档已更新）。

## 输出格式

```
## Goal
[One-sentence summary]

## Reuse Opportunities
- [Existing utility/pattern]

## Dependencies
- [Package / API / env var]

## Phases
### Phase 1 — [Name]
- [ ] Task A
- [ ] Task B

### Phase 2 — [Name]
...

## Risks
- [Risk and mitigation]

## Definition of Done
- [ ] All tests pass (≥80% coverage)
- [ ] No new lint errors
- [ ] Docs updated if public API changed
```

全程应用 ECC 编码标准：不可变模式、小型聚焦文件、显式错误处理。

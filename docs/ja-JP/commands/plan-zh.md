---
description: 重述需求、评估风险、创建分阶段实现计划。在编写代码前等待用户确认。
argument-hint: "[功能说明 | path/to/*.prd.md]"
translated_from: plan.md
translated_at: 2026-06-21
---

# Plan 命令

该命令在编写代码之前创建全面的实现计划。它接受自由格式的需求或 PRD Markdown 文件。

默认情况下以内联方式执行。默认情况下不调用 Task 工具或子代理。这使得 `/plan` 在没有 agent 文件的情况下也可以从插件安装中使用。

## 该命令的功能

1. **重述需求** — 明确要构建的内容
2. **识别风险** — 暴露潜在问题和阻塞点
3. **创建分阶段计划** — 将实现分解为多个阶段
4. **等待确认** — 必须先获得用户批准才能继续

## 使用时机

使用 `/plan` 的场景：
- 开始新功能时
- 进行重要的架构变更时
- 处理复杂重构时
- 涉及多个文件/组件时
- 需求不明确或模糊时

## 工作方式

助手将执行以下操作：

1. **分析**请求，用清晰的术语重述需求
2. 如果仓库可用，将**计划基于**相关的代码库模式
3. **分解为阶段**，包含具体可执行的步骤
4. **识别**组件之间的**依赖关系**
5. 评估**风险**和潜在阻塞点
6. **估算复杂度**（高/中/低）
7. **呈现计划**，等待明确确认

## 输入模式

| 输入 | 模式 | 行为 |
|------|------|------|
| `path/to/name.prd.md` | PRD 产物模式 | 读取 PRD，选择下一个待交付里程碑或实现阶段，写入 `.claude/plans/{name}.plan.md` |
| 其他 Markdown 路径 | 参考模式 | 将文件作为上下文读取，输出内联计划 |
| 自由格式文本 | 对话模式 | 输出内联计划 |
| 空输入 | 澄清模式 | 询问应该规划什么 |

在 PRD 产物模式下，必要时创建 `.claude/plans/`。如果 PRD 包含 `Delivery Milestones` 表格，仅将所选行的状态从 `pending` 更新为 `in-progress`，并将其 `Plan` 单元格设置为生成的计划路径。如果 PRD 使用旧版 `.claude/PRPs/prds/` 格式的 `Implementation Phases`，则在不迁移路径的情况下直接读取。

## 模式参考

在编写计划之前，从代码库中搜索实现应遵循的约定。针对每个相关类别，捕获带有文件引用的最佳示例：

| 类别 | 捕获内容 |
|---------|-------------|
| 命名 | 受影响区域的文件、函数、类型、命令或脚本的命名 |
| 错误处理 | 错误如何产生、返回、记录或优雅处理 |
| 日志记录 | 级别、格式、记录的内容 |
| 数据访问 | 仓库、服务、查询或文件系统模式 |
| 测试 | 测试文件位置、框架、夹具、断言风格 |

如果不存在类似代码，则明确说明。不要编造模式。

## PRD 产物输出

当通过 `.prd.md` 文件调用时，按照以下结构将计划写入 `.claude/plans/{kebab-case-name}.plan.md`：

````markdown
# Plan: {功能名称}

**Source PRD**: {路径}
**Selected Milestone**: {里程碑或阶段名称}
**Complexity**: {Small | Medium | Large}

## Summary
{2-3句话}

## Patterns to Mirror
| Category | Source | Pattern |
|---|---|---|
| Naming | `path:line` | {简短说明} |
| Errors | `path:line` | {简短说明} |
| Tests | `path:line` | {简短说明} |

## Files to Change
| File | Action | Why |
|---|---|---|
| `path` | CREATE / UPDATE / DELETE | {理由} |

## Tasks
### Task 1: {名称}
- **Action**: {要做什么}
- **Mirror**: {要遵循的模式}
- **Validate**: {验证正确性的命令}

## Validation
```bash
{项目特定的验证命令}
```

## Risks
| Risk | Likelihood | Mitigation |
|---|---|---|

## Acceptance
- [ ] 所有任务完成
- [ ] 验证通过
- [ ] 镜像模式，不重新发明
````

写入产物后，报告路径，并在编写代码前等待确认。

## 使用示例

```
User: /plan 我需要添加市场结算时的实时通知

Assistant:
# 实现计划: 实时市场结算通知

## 需求重述
- 当用户关注的市场结算时发送通知
- 支持多种通知渠道（应用内、邮件、webhook）
- 确保通知可靠送达
- 包含市场结果和用户持仓结果

## 实现阶段

### 阶段 1: 数据库 Schema
- 添加通知表（列：id, user_id, market_id, type, status, created_at）
- 添加 user_notification_preferences 表用于频道设置
- 为 user_id 和 market_id 创建索引以提高性能

### 阶段 2: 通知服务
- 在 lib/notifications.ts 中创建通知服务
- 使用 BullMQ/Redis 实现通知队列
- 添加投递失败时的重试逻辑
- 创建通知模板

### 阶段 3: 集成点
- 在市场结算逻辑中挂钩（当状态变更为 "resolved" 时）
- 查询在该市场中拥有持仓的所有用户
- 为每个用户入队通知

### 阶段 4: 前端组件
- 在头部创建 NotificationBell 组件
- 添加 NotificationList 弹窗
- 通过 Supabase 订阅实现实时更新
- 添加通知设置页面

## 依赖关系
- Redis（用于队列）
- 邮件服务（SendGrid/Resend）
- Supabase 实时订阅

## 风险
- HIGH: 邮件投递能力（需要 SPF/DKIM）
- MEDIUM: 超过 1000 用户/市场时的性能
- MEDIUM: 市场频繁结算时的通知轰炸
- LOW: 实时订阅的开销

## 预估复杂度: MEDIUM
- 后端: 4-6 小时
- 前端: 3-4 小时
- 测试: 2-3 小时
- 总计: 9-13 小时

**等待确认**: 是否按此计划进行？（yes/no/modify）
```

## 重要注意事项

**重要**: 在用户通过明确的肯定回答（如 "yes" 或 "proceed"）确认计划之前，该命令**不会编写任何代码**。

如需修改，可以如下回复：
- "modify: [修改内容]"
- "different approach: [替代方案]"
- "skip phase 2 and do phase 3 first"

## 与其他命令的集成

计划完成后：
- 使用 `tdd-workflow` 技能通过测试驱动开发来实现
- 如果出现构建错误，使用 `/build-fix`
- 使用 `/code-review` 审查完成的实现
- 使用 `/pr` 或 `/prp-pr` 创建 Pull Request

> **需要先定义需求？** 使用 `/plan-prd` 在 `.claude/prds/{name}.prd.md` 中创建精益 PRD。
>
> **需要旧版 PRP 流程？** 使用 `/prp-plan` 通过 `.claude/PRPs/` 产物创建详细的 PRP 规划。使用 `/prp-implement` 通过严格验证循环执行这些计划。

## 可选的规划器 Agent

ECC 还为手动安装提供了包含 agent 文件的 `planner` agent。仅当本地运行时已公开该子 agent 且用户明确要求委派规划时才使用。

如果 `planner` 子 agent 不可用，请继续内联规划，而不是显示 "Agent type 'planner' not found" 错误。

对于手动安装，源文件位于：
`agents/planner.md`

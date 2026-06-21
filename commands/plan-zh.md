---
description: 重述需求、评估风险，并制定分步实施方案。在编写任何代码前必须等待用户确认。
argument-hint: "[feature description | path/to/*.prd.md]"
translated_from: plan.md
translated_at: 2026-06-21
---

# Plan 命令

该命令在编写任何代码之前创建全面的实施方案。它接受自由形式的需求或 PRD 标记文件。

默认以内联方式运行。不要默认调用 Task 工具或任何子代理。这确保 `/plan` 可以在不附带代理文件的插件安装中使用。

## 功能说明

1. **重述需求** - 阐明需要构建的内容
2. **识别风险** - 揭示潜在问题和阻碍
3. **创建步骤计划** - 将实施分解为多个阶段
4. **等待确认** - 必须在获得用户批准后才能继续

## 何时使用

在以下情况下使用 `/plan`：
- 开始新功能
- 进行重大架构变更
- 处理复杂重构
- 将涉及多个文件或组件
- 需求不清晰或存在歧义

## 工作原理

助手将：

1. **分析请求**并以清晰的措辞重述需求
2. **将计划锚定**到相关代码库模式中（当仓库可用时）
3. **分解为多个阶段**，包含具体、可操作的步骤
4. **识别依赖关系**（组件之间）
5. **评估风险**和潜在阻碍
6. **估算复杂度**（高/中/低）
7. **呈现计划**并等待您的明确确认

## 输入模式

| 输入 | 模式 | 行为 |
|---|---|---|
| `path/to/name.prd.md` | PRD 产物模式 | 读取 PRD，选取下一个待交付里程碑或实施阶段，并写入 `.claude/plans/{name}.plan.md` |
| 其他任何标记文件路径 | 参考模式 | 读取文件作为上下文，生成内联计划 |
| 自由文本 | 对话模式 | 生成内联计划 |
| 空输入 | 澄清模式 | 询问需要计划什么 |

在 PRD 产物模式下，如有需要则创建 `.claude/plans/` 目录。如果 PRD 包含"交付里程碑 (Delivery Milestones)"表格，仅将所选行从 `pending` 更新为 `in-progress`，并将其"计划 (Plan)"单元格设置为生成的计划路径。如果 PRD 使用带有"实施阶段 (Implementation Phases)"的旧版 `.claude/PRPs/prds/` 格式，直接读取而不迁移路径。

## 模式锚定

在编写计划之前，搜索代码库中实施应遵循的惯例。为每个相关类别捕获最佳示例并附上文件引用：

| 类别 | 需要捕获的内容 |
|---|---|
| 命名 (Naming) | 受影响区域内的文件、函数、类型、命令或脚本命名 |
| 错误处理 (Error handling) | 失败如何被抛出、返回、记录或优雅处理 |
| 日志记录 (Logging) | 级别、格式以及记录内容 |
| 数据访问 (Data access) | 仓库、服务、查询或文件系统模式 |
| 测试 (Tests) | 测试文件位置、框架、测试夹具和断言风格 |

如果不存在类似代码，请明确说明。不要凭空编造模式。

## PRD 产物输出

当使用 `.prd.md` 文件调用时，将计划写入 `.claude/plans/{kebab-case-name}.plan.md`，使用以下结构：

````markdown
# Plan: {Feature Name}

**Source PRD**: {path}
**Selected Milestone**: {milestone or phase name}
**Complexity**: {Small | Medium | Large}

## Summary
{2-3 sentences}

## Patterns to Mirror
| Category | Source | Pattern |
|---|---|---|
| Naming | `path:line` | {short description} |
| Errors | `path:line` | {short description} |
| Tests | `path:line` | {short description} |

## Files to Change
| File | Action | Why |
|---|---|---|
| `path` | CREATE / UPDATE / DELETE | {reason} |

## Tasks
### Task 1: {name}
- **Action**: {what to do}
- **Mirror**: {pattern to follow}
- **Validate**: {command that proves correctness}

## Validation
```bash
{project-specific validation commands}
```

## Risks
| Risk | Likelihood | Mitigation |
|---|---|---|

## Acceptance
- [ ] All tasks complete
- [ ] Validation passes
- [ ] Patterns mirrored, not reinvented
````

写入产物后，报告其路径并等待确认，然后再编写代码。

## 使用示例

```
User: /plan I need to add real-time notifications when markets resolve

Assistant:
# Implementation Plan: Real-Time Market Resolution Notifications

## Requirements Restatement
- Send notifications to users when markets they're watching resolve
- Support multiple notification channels (in-app, email, webhook)
- Ensure notifications are delivered reliably
- Include market outcome and user's position result

## Implementation Phases

### Phase 1: Database Schema
- Add notifications table with columns: id, user_id, market_id, type, status, created_at
- Add user_notification_preferences table for channel preferences
- Create indexes on user_id and market_id for performance

### Phase 2: Notification Service
- Create notification service in lib/notifications.ts
- Implement notification queue using BullMQ/Redis
- Add retry logic for failed deliveries
- Create notification templates

### Phase 3: Integration Points
- Hook into market resolution logic (when status changes to "resolved")
- Query all users with positions in market
- Enqueue notifications for each user

### Phase 4: Frontend Components
- Create NotificationBell component in header
- Add NotificationList modal
- Implement real-time updates via Supabase subscriptions
- Add notification preferences page

## Dependencies
- Redis (for queue)
- Email service (SendGrid/Resend)
- Supabase real-time subscriptions

## Risks
- HIGH: Email deliverability (SPF/DKIM required)
- MEDIUM: Performance with 1000+ users per market
- MEDIUM: Notification spam if markets resolve frequently
- LOW: Real-time subscription overhead

## Estimated Complexity: MEDIUM
- Backend: 4-6 hours
- Frontend: 3-4 hours
- Testing: 2-3 hours
- Total: 9-13 hours

**WAITING FOR CONFIRMATION**: Proceed with this plan? (yes/no/modify)
```

## 重要说明

**关键**：在您明确使用 "yes"、"proceed" 或类似肯定回复确认计划之前，该命令**不会**编写任何代码。

如果您需要修改，请回复：
- "modify: [您的修改内容]"
- "different approach: [替代方案]"
- "skip phase 2 and do phase 3 first"

## 与其他命令的集成

计划完成后：
- 使用 `tdd-workflow` 技能进行测试驱动开发实施
- 如果出现构建错误，使用 `/build-fix`
- 使用 `/code-review` 审查完成的实施
- 使用 `/pr` 或 `/prp-pr` 创建拉取请求

> **需要先确定需求？** 使用 `/plan-prd` 在 `.claude/prds/{name}.prd.md` 中创建精简 PRD。
>
> **需要旧版 PRP 流程？** 使用 `/prp-plan` 进行深层 PRP 规划，产物位于 `.claude/PRPs/`。使用 `/prp-implement` 执行这些计划，并附带严格的验证循环。

## 可选 Planner 代理

ECC 还提供了一个 `planner` 代理，适用于包含代理文件的手动安装。仅当本地运行时已暴露该子代理且用户明确要求您委派规划任务时使用。

如果 `planner` 子代理不可用，继续以内联方式规划，而不是显示"未找到 'planner' 代理类型"的错误。

对于手动安装，源文件位于：
`agents/planner.md`

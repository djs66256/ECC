---
description: 重新确认需求、评估风险并创建逐步实施方案。在接触任何代码前必须等待用户确认。
translated_from: plan.md
translated_at: 2026-06-21
---

# Plan 命令

此命令调用 **planner** 代理（agent），在编写任何代码之前创建全面的实施方案。

## 此命令的功能

1. **重新确认需求** - 明确需要构建的内容
2. **识别风险** - 发现潜在问题和障碍
3. **创建分步计划** - 将实施拆分为多个阶段
4. **等待确认** - 在继续之前必须获得用户批准

## 何时使用

在以下情况下使用 `/plan`：
- 正在开始一个新功能（feature）
- 需要进行重大的架构变更
- 正在处理复杂的重构
- 将影响多个文件/组件
- 需求不够清晰或存在歧义

## 工作原理

planner 代理将：

1. **分析请求**并清晰地重新确认需求
2. **拆分为阶段**，包含具体、可执行的步骤
3. **识别依赖关系**，理清组件之间的关联
4. **评估风险**以及可能的阻碍因素
5. **预估复杂度**（高/中/低）
6. **呈现计划**并等待您的明确确认

## 使用示例

```
User: /plan I need to add real-time notifications when markets resolve

Agent (planner):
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

**关键**：planner 代理在您明确使用"yes"、"proceed"或类似肯定答复确认计划之前，**不会**编写任何代码。

如果您想要修改，请回复：
- "modificar: [您的变更]"
- "abordagem diferente: [替代方案]"
- "pular fase 2 e fazer fase 3 primeiro"（跳过阶段 2 先做阶段 3）

规划完成后：
- 使用 `/tdd` 以测试驱动开发（test-driven development）方式实施
- 如果出现构建错误，使用 `/build-fix`
- 使用 `/code-review` 审查已完成的实现

## 相关代理

此命令调用 ECC 提供的 `planner` 代理。

手动安装时，源文件位于：
`agents/planner.md`

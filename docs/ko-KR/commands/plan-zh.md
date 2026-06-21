---
description: 重新确认需求、评估风险并制定分步实施计划。在编写代码前等待用户确认。
translated_from: plan.md
translated_at: 2026-06-21
---

# Plan 命令 (Plan Command)

此命令调用 **planner** 代理，在编写代码前制定全面的实施计划。

## 此命令的功能

1. **重新确认需求** - 明确需要构建什么
2. **识别风险** - 发现潜在问题与阻碍因素
3. **制定分步计划** - 将实施分解为多个步骤
4. **等待确认** - 在继续之前必须获得用户批准

## 使用时机

应在以下情况使用 `/plan`：
- 开始新功能时
- 进行重要的架构变更时
- 执行复杂的重构任务时
- 涉及多个文件/组件时
- 需求不明确或存在歧义时

## 工作方式

planner 代理执行以下操作：

1. **分析**请求并用清晰的术语重新确认需求
2. **分解**为具体可执行的步骤
3. **识别**组件间的依赖关系
4. **评估风险**并发现潜在的阻碍因素
5. **估算复杂度**（高/中/低）
6. **呈现**计划并**等待**明确确认

## 使用示例

```
User: /plan 添加市场结算时的实时通知

Agent (planner):
# 实施计划：实时市场结算通知

## 需求确认
- 当用户关注的市场结算时发送通知
- 支持多渠道通知（应用内、邮件、Webhook）
- 确保通知可靠送达
- 包含市场结果和用户的持仓结果

## 实施步骤

### 第 1 步：数据库模式
- 添加 notifications 表，包含 id、user_id、market_id、type、status、created_at 字段
- 添加 user_notification_preferences 表用于频道设置
- 为 user_id 和 market_id 创建索引以提升性能

### 第 2 步：通知服务
- 在 lib/notifications.ts 中创建通知服务
- 使用 BullMQ/Redis 实现通知队列
- 添加发送失败时的重试逻辑
- 创建通知模板

### 第 3 步：集成接入点
- 连接到市场结算逻辑（当 status 变为 "resolved" 时）
- 查询在该市场拥有持仓的所有用户
- 为每个用户添加到通知队列

### 第 4 步：前端组件
- 在头部区域创建 NotificationBell 组件
- 添加 NotificationList 模态框
- 通过 Supabase subscriptions 实现实时更新
- 添加通知设置页面

## 依赖关系
- Redis（用于队列）
- 邮件服务（SendGrid/Resend）
- Supabase 实时 subscriptions

## 风险
- HIGH：邮件送达率（需要 SPF/DKIM）
- MEDIUM：当每个市场超过 1000 名用户时的性能
- MEDIUM：市场频繁结算时的通知泛滥
- LOW：实时 subscription 的开销

## 预估复杂度：中等 (MEDIUM)
- 后端：4-6 小时
- 前端：3-4 小时
- 测试：2-3 小时
- 总计：9-13 小时

**等待确认中**：是否按此计划进行？(yes/no/modify)
```

## 重要注意事项

**核心原则**：在通过 "yes" 或 "proceed" 等肯定性回复明确确认计划之前，planner 代理**绝不编写代码**。

如需更改，请按以下方式回复：
- "modify: [变更内容]"
- "different approach: [替代方案]"
- "skip phase 2 and do phase 3 first"

## 与其他命令的配合

制定计划后：
- 使用 `/tdd` 以测试驱动开发方式实施
- 出现构建错误时使用 `/build-fix`
- 完成实施后通过 `/code-review` 进行审查

## 相关代理

此命令调用位于以下路径的 `planner` 代理：
`~/.claude/agents/planner.md`

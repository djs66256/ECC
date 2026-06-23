---
name: messages-ops
description: ECC 的以证据为先的即时消息工作流 (Evidence-first live messaging workflow)。当用户想要阅读文本或私信、找回近期一次性验证码、在回复前检查会话线程，或证明实际检查了哪个消息来源时使用。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# Messages Ops（消息运维）

当任务涉及即时消息检索 (live-message retrieval) 时使用此技能：iMessage、私信 (DMs)、近期一次性验证码，或在跟进回复前检查会话线程。

这不属于邮件工作。如果主要工作场景是邮箱，请使用 `email-ops`。

## Skill Stack（技能栈）

在相关时将这些 ECC 原生技能引入工作流：

- `email-ops` — 当消息任务实际上是邮箱工作时
- `connections-optimizer` — 当私信会话线程属于对外拓展工作时
- `lead-intelligence` — 当实时线程信息应指导目标定位或预热触达时
- `knowledge-ops` — 当线程内容需要被捕获到持久化上下文 (durable context) 中时

## When to Use（使用时机）

- 用户说"读我的消息"、"查看短信"、"看看私信"或"找到验证码"
- 任务依赖于实时线程或发送到本地消息界面的近期验证码
- 用户想要证明检查了哪个来源或线程

## Guardrails（防护准则）

- 首先确定消息来源：
  - 本地消息
  - X / 社交媒体私信
  - 其他浏览器受限的消息界面
- 未指明来源时，不得声称已检查某个线程
- 如果存在已验证的辅助工具或标准路径，不得自行使用原始数据库访问
- 如果认证或多因素认证 (MFA) 阻止了消息界面，需报告确切阻因

## Workflow（工作流）

### 1. 确定具体线程 (Resolve the exact thread)

在开始任何操作之前，先明确：

- 消息界面
- 发送者 / 接收者 / 服务
- 时间窗口
- 任务是检索 (retrieval)、检查 (inspection) 还是为回复做准备

### 2. 先读后写 (Read before drafting)

如果任务可能转变为对外跟进回复：

- 阅读最新的入站消息
- 识别未闭环的问题
- 然后，如有必要，移交给正确的外向技能

### 3. 将验证码作为聚焦检索任务处理 (Handle codes as a focused retrieval task)

对于一次性验证码 (one-time codes)：

- 先搜索近期的本地消息窗口
- 尽可能按服务或发送者缩小范围
- 找到验证码或聚焦搜索已穷尽时立即停止

### 4. 报告确切证据 (Report exact evidence)

返回内容：

- 使用的来源
- 尽可能提供线程或发送者
- 时间窗口
- 确切状态：
  - 已读取 (read)
  - 已找到验证码 (code-found)
  - 被阻止 (blocked)
  - 等待回复草稿 (awaiting reply draft)

## Output Format（输出格式）

```text
SOURCE
- message surface
- sender / thread / service

RESULT
- message summary or code
- time window

STATUS
- read / code-found / blocked / awaiting reply draft
```

## Pitfalls（常见陷阱）

- 不要混淆邮箱工作和私信/短信工作
- 未指明来源时，不得声称完成了检索
- 当任务是查找近期验证码时，不要在大范围搜索上浪费时间
- 不要在未报告阻因的情况下反复重试被阻止的认证路径

## Verification（验证）

- 响应中指明了消息来源
- 响应中包含发送者、服务、线程或明确的阻因
- 最终状态明确且有边界

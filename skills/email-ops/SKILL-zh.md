---
name: email-ops
description: 基于证据的邮箱分类、草稿撰写、发送验证以及已发邮件安全跟进工作流（适用于 ECC）。当用户想要整理邮件、起草或通过真实邮件界面发送邮件，或验证邮件是否已进入"已发送"文件夹时使用。
metadata:
  origin: ECC
translated_from: email-ops/SKILL.md
translated_at: 2026-06-22
---

# 邮件操作 (Email Ops)

当实际任务涉及邮箱工作时使用：分类（triage）、起草、回复、发送，或验证消息是否已进入"已发送"（Sent）文件夹。

这不是一个通用的写作技能。它是一个围绕实际邮件界面的操作工作流（operator workflow）。

## 技能栈 (Skill Stack)

在相关情况下将以下 ECC 原生技能引入工作流：

- `brand-voice` — 起草任何面向用户的内容之前
- `investor-outreach` — 面向投资者、合作伙伴或赞助方的邮件
- `customer-billing-ops` — 当邮件线程涉及账单/支持事件而非普通通信时
- `knowledge-ops` — 当消息或线程应在事后纳入持久上下文（durable context）时
- `research-ops` — 当回复依赖最新外部信息时

## 使用时机 (When to Use)

- 用户要求整理收件箱或归档低价值邮件
- 用户需要草稿、回复或新的外发邮件
- 用户想知道某封邮件是否已发送
- 用户需要确认使用了哪个账户、哪个线程或哪条"已发送"记录

## 防护准则 (Guardrails)

- 除非用户明确要求实时发送，否则先草拟（draft）
- 未经真实的"已发送"文件夹或客户端确认，不得声称消息已发送
- 不得随意切换发件人账户；选择与项目和收件人匹配的账户
- 清理时不得删除不确定的业务邮件
- 如果任务实际上是 DM（私信）或 iMessage 工作，移交给 `messages-ops`

## 工作流 (Workflow)

### 1. 确定确切的操作界面 (Resolve the exact surface)

在行动之前，明确以下内容：

- 哪个邮箱账户
- 哪个线程或收件人
- 任务是分类、起草、回复还是发送
- 用户需要仅草稿还是实时发送

### 2. 在撰写前阅读线程 (Read the thread before composing)

如果是回复：

- 阅读现有线程
- 识别最后一次外发联系
- 识别任何承诺、截止日期或未解答的问题

如果是新建外发邮件：

- 确定亲密度等级（warmth level）
- 选择正确的渠道和发件人账户
- 在起草前引入 `brand-voice` 技能

### 3. 起草，然后验证 (Draft, then verify)

对于仅草稿的工作：

- 生成最终稿件
- 说明发件人、收件人、主题和目的

对于实时发送的工作：

- 先验证最终的精确正文
- 通过选定的邮件界面发送
- 确认消息已落入"已发送"文件夹或对应的已发副本存储

### 4. 报告确切状态 (Report exact state)

使用精确的状态词汇：

- 已起草 (drafted)
- 待审批 (approval-pending)
- 已发送 (sent)
- 已阻塞 (blocked)
- 等待验证 (awaiting verification)

如果发送界面被阻塞，保留草稿并报告确切的阻塞原因，而不是在未说明的情况下自行改用其他传输方式。

## 输出格式 (Output Format)

```text
MAIL SURFACE
- account
- thread / recipient
- requested action

DRAFT
- subject
- body

STATUS
- drafted / sent / blocked
- proof of Sent when applicable

NEXT STEP
- send
- follow up
- archive / move
```

## 常见陷阱 (Pitfalls)

- 未经已发副本检查不得声称发送成功
- 不得忽略线程历史而撰写无上下文的回复
- 不得将邮箱工作与 DM 或短信工作流混用
- 不得泄露密钥、身份验证信息或不必要的消息元数据

## 验证 (Verification)

- 回复中指明了账户和线程或收件人
- 任何发送声明均包含"已发送"证明或明确的客户端确认
- 最终状态为以下之一：已起草 (drafted) / 已发送 (sent) / 已阻塞 (blocked) / 等待验证 (awaiting verification)

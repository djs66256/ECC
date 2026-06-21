---
name: connections-optimizer
description: 通过优先审核整理、关注/添加推荐、以及用用户真实口吻撰写的各渠道暖启动外联草稿，重新组织用户在 X 和 LinkedIn 上的社交网络。适用于用户希望整理关注列表、围绕当前优先事项扩展网络、或围绕高质量关系重新平衡社交图谱的场景。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 人脉优化器 (Connections Optimizer)

将外联从单向的潜在客户列表重新组织为用户的人脉网络。

本技能涵盖以下内容：

- X 关注整理与扩展
- LinkedIn 关注与人脉分析
- 优先审核整理队列
- 添加与关注推荐
- 暖路径识别
- 以用户真实口吻生成 Apple Mail、X DM、LinkedIn 草稿

## 启动条件

- 用户想要整理 X 关注列表时
- 用户想要重新平衡关注或人脉关系时
- 用户提到"想整理人脉""应该取消关注谁""应该关注谁""应该重新联系谁"时
- 外联质量不仅取决于冷名单生成，更取决于人脉网络结构时

## 所需输入

收集或推断以下信息：

- 当前优先事项与进行中的工作
- 目标角色、行业、地区或生态圈
- 平台选择：X、LinkedIn 或两者
- 不动名单（不要操作的对象）
- 模式：`light-pass`、`default` 或 `aggressive`

若用户未指定模式，则使用 `default`。

## 工具要求

### 推荐

- `x-api`：检查 X 社交图谱与近期动态
- `lead-intelligence`：目标发现与暖路径排序
- `social-graph-ranker`：当用户希望独立于更广泛的线索工作流来评估人脉桥梁价值时使用
- Exa / 深度研究：人员与企业信息丰富化
- `brand-voice`：在外联起草前使用

### 降级方案

- 浏览器控制用于 LinkedIn 分析与草稿撰写
- 浏览器控制用于 X（当 API 覆盖有限时）
- 若邮件为合适渠道，通过桌面自动化在 Apple Mail 或 Mail.app 中撰写草稿

## 安全默认设置

- 默认采用审核优先，不进行盲目自动整理
- X：仅整理用户关注的账户，不动粉丝
- LinkedIn：首次解除一度人脉时按手动审核优先处理
- 不自动发送 DM、邀请或邮件
- 在执行步骤前输出排序后的行动计划与草稿

## 平台规则

### X

- 互相关注比单向关注粘性更高
- 未回关的账户可以更积极地整理
- 不活跃或已消失的账户应迅速浮出
- 互动、信号质量与桥梁价值比原始粉丝数更重要

### LinkedIn

- API 优先（当用户确实拥有 LinkedIn API 访问权限时）
- 无 API 访问时，浏览器工作流必须可用
- 区分外联关注与已批准的一度人脉
- 外联关注可以更自由地整理
- 已批准的一度人脉默认采用审核方式，不自动删除

## 模式

### `light-pass`

- 仅整理高置信度、低价值的单向关注
- 其余显示供审核
- 生成少量添加/关注列表

### `default`

- 均衡的整理队列
- 均衡的保留列表
- 排序后的添加/关注队列
- 在合适的地方生成暖介绍或直联外联草稿

### `aggressive`

- 较大的整理队列
- 对旧的无回关容忍度较低
- 执行前仍保留审核关卡

## 评分模型

使用以下正向信号：

- 互惠性
- 近期活跃度
- 与当前优先事项的匹配度
- 人脉桥梁价值
- 角色相关性
- 实际互动历史
- 近期存在感与响应度

使用以下负向信号：

- 已消失或废弃的账户
- 过时的单向关注
- 与优先事项无关的话题簇
- 低价值噪音
- 反复无响应
- 存在大量更优替代时仍无回关

互相关注和实际暖路径桥梁不应比单向关注受到更积极的惩罚。

## 工作流

1. 收集优先事项、不动约束条件和所选平台。
2. 获取当前关注/人脉清单。
3. 对整理候选对象进行评分，并附上明确理由。
4. 对保留候选对象进行评分，并附上明确理由。
5. 使用 `lead-intelligence` 和研究资料对扩展候选对象进行排序。
6. 匹配合适的渠道：
   - 暖且快速的社交触点使用 X DM
   - 专业社交图谱邻近度使用 LinkedIn 消息
   - 需要更高上下文背景的介绍或外联使用 Apple Mail 草稿
7. 在起草消息前执行 `brand-voice`。
8. 在执行步骤前返回审核包。

## 审核包格式

```text
CONNECTIONS OPTIMIZER REPORT
============================

Mode:
Platforms:
Priority Set:

Prune Queue
- handle / profile
  reason:
  confidence:
  action:

Review Queue
- handle / profile
  reason:
  risk:

Keep / Protect
- handle / profile
  bridge value:

Add / Follow Targets
- person
  why now:
  warm path:
  preferred channel:

Drafts
- X DM:
- LinkedIn:
- Apple Mail:
```

## 外联规则

- 默认邮件路径为 Apple Mail / Mail.app 草稿。
- 不自动发送。
- 根据温暖度、相关性和上下文深度选择渠道。
- 当不应发送邮件或外联时，不强推 DM。
- 草稿应听起来像用户本人，而非自动化的销售文案。

## 相关技能

- `brand-voice`：可复用的语气风格配置文件
- `social-graph-ranker`：独立的桥梁评分与暖路径计算
- `lead-intelligence`：加权目标与暖路径发现
- `x-api`：X 社交图谱访问、草稿和可选执行流程
- `content-engine`：当用户还需要围绕人脉拓展发布公开启动内容时使用

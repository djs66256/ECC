---
name: connections-optimizer
description: 以审查优先的方式重组用户的 X 和 LinkedIn 网络，包括清理关注、添加/关注建议，以及用用户真实语气起草针对特定渠道的主动联系消息。当用户想要清理关注列表、根据当前优先级扩展网络，或围绕更高质量的社交关系重新平衡社交图谱时使用。
translated_from: connections-optimizer/SKILL.md
translated_at: 2026-06-22
metadata:
  origin: ECC
---

# 连接优化器 (Connections Optimizer)

将用户的网络重组，而非将对外联系视为单向的潜在客户名单。

本 skill 处理：

- X 关注清理与扩展
- LinkedIn 关注与连接分析
- 审查优先的清理队列
- 添加与关注建议
- 暖路径 (warm-path) 识别
- 以用户真实语气生成 Apple Mail、X DM 和 LinkedIn 草稿

## 何时激活 (When to Activate)

- 用户想要清理他们的 X 关注列表
- 用户想要重新平衡关注或保持联系的对象
- 用户说"清理我的网络"、"我应该取消关注谁"、"我应该关注谁"、"我应该与谁重新建立联系"
- 对外联络质量取决于网络结构，而不仅仅是冷名单生成

## 必需的输入 (Required Inputs)

收集或推断：

- 当前优先事项和活跃工作
- 目标角色、行业、地区或生态系统
- 平台选择：X、LinkedIn，或两者
- 不触碰名单 (do-not-touch list)
- 模式 (mode)：`light-pass`（轻度处理）、`default`（默认）或 `aggressive`（激进）

如果用户未指定模式，使用 `default`。

## 工具要求 (Tool Requirements)

### 推荐使用 (Preferred)

- `x-api`：用于 X 图谱检查和近期活动
- `lead-intelligence`：用于目标发现和暖路径排名
- `social-graph-ranker`：当用户想要独立于更广泛的潜在客户工作流对桥接价值 (bridge value) 进行评分时
- Exa / 深度研究：用于人物和公司信息丰富
- `brand-voice`：在起草对外消息之前使用

### 备用方案 (Fallbacks)

- 浏览器控制：用于 LinkedIn 分析和起草
- 浏览器控制：当 API 覆盖受限时用于 X
- 通过桌面自动化在 Apple Mail 或 Mail.app 中起草（当电子邮件是合适渠道时）

## 安全默认值 (Safety Defaults)

- 默认是审查优先，绝不盲目自动清理
- X：仅清理用户关注的账户，绝不清理粉丝
- LinkedIn：将已建立的一度连接 (1st-degree connection) 移除设为手动审查优先
- 不自动发送私信、邀请或邮件
- 在执行任何操作之前，输出一个排序的行动计划和草稿

## 平台规则 (Platform Rules)

### X

- 互关关系 (mutuals) 比单向关注的粘性更强
- 未回关 (non-follow-back) 的账户可以更激进地清理
- 长期不活跃或已消失的账户应快速浮现
- 互动率、信号质量和桥接价值比原始粉丝数更重要

### LinkedIn

- 如果用户确实有 LinkedIn API 访问权限，优先使用 API
- 当 API 访问不可用时，浏览器工作流必须能够正常工作
- 区分对外关注和已接受的一度连接
- 对外关注可以更自由地清理
- 已接受的一度连接应默认设置为审查，而非自动移除

## 模式 (Modes)

### `light-pass`（轻度处理）

- 仅清理高置信度、低价值的单向关注
- 其余条目浮现供审查
- 生成一个较小的添加/关注列表

### `default`（默认）

- 平衡的清理队列
- 平衡的保留列表
- 排序的添加/关注队列
- 在有价值处起草暖介绍或直接联系消息

### `aggressive`（激进）

- 更大的清理队列
- 对过时的未回关账户容忍度更低
- 执行前仍须经过审查

## 评分模型 (Scoring Model)

使用以下正面信号：

- 互惠性 (reciprocity)
- 近期活跃度
- 与当前优先事项的匹配度
- 网络桥接价值 (network bridge value)
- 角色相关性
- 真实互动历史
- 近期活跃度和响应性

使用以下负面信号：

- 已消失或废弃的账户
- 过时的单向关注
- 偏离优先主题的领域
- 低价值噪音
- 反复无回应
- 存在更好替代品时仍未回关

互关关系和真实的暖路径桥接的惩罚应比单向关注更轻。

## 工作流 (Workflow)

1. 捕获优先事项、不触碰约束和选定平台。
2. 拉取当前的关注/连接存量。
3. 对清理候选进行评分并给出明确理由。
4. 对保留候选进行评分并给出明确理由。
5. 使用 `lead-intelligence` 配合研究信息对扩展候选进行排序。
6. 匹配正确的渠道：
   - X DM：用于温暖、快速的社交触点
   - LinkedIn 消息：用于职业图谱邻接关系
   - Apple Mail 草稿：用于更高上下文的介绍或联系
7. 在起草消息之前运行 `brand-voice`。
8. 在进入执行步骤之前返回一个审查包 (review pack)。

## 审查包格式 (Review Pack Format)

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

## 对外消息规则 (Outbound Rules)

- 默认邮件路径是 Apple Mail / Mail.app 草稿创建。
- 不自动发送。
- 根据温度、相关性和上下文深度选择渠道。
- 当电子邮件或不发送联系消息是更合适的选择时，不要强行使用私信。
- 草稿应听起来像用户的风格，而非自动化的销售文案。

## 相关技能 (Related Skills)

- `brand-voice`：可复用的语气配置
- `social-graph-ranker`：独立的桥接评分和暖路径计算
- `lead-intelligence`：加权目标和暖路径发现
- `x-api`：X 图谱访问、起草和可选执行流程
- `content-engine`：当用户还希望在网络变动时发布公开启动内容时使用

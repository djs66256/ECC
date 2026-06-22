---
name: content-engine
description: 为 X、LinkedIn、TikTok、YouTube、newsletter（新闻简报）以及跨平台复用活动创建原生内容体系。当用户需要社交帖子、线程帖、脚本、内容日历，或需要将一份源素材干净地适配到多个平台时使用。
metadata:
  origin: ECC
translated_from: content-engine/SKILL.md
translated_at: 2026-06-22
---

# Content Engine（内容引擎）

构建平台原生（platform-native）内容，而不将作者的真实声音扁平化为千篇一律的平台套话。

## 启动时机（When to Activate）

- 撰写 X 帖子或线程帖（thread）
- 起草 LinkedIn 帖子或发布更新
- 编写短视频或 YouTube 解说脚本
- 将文章、播客、演示、文档或内部笔记重新利用为公开内容
- 围绕产品、洞察或叙事构建发布序列或持续内容体系

## 不可妥协的原则（Non-Negotiables）

1. 从源素材出发，而非通用发帖模板。
2. 根据平台调整格式，而非改变人格（persona）。
3. 一条帖子应只传达一个真实主张。
4. 具体胜过形容词。
5. 除非用户明确要求，否则不使用互动诱饵（engagement bait）。

## 源优先工作流（Source-First Workflow）

在起草之前，先确定源素材集合：
- 已发表的文章
- 笔记或内部备忘录
- 产品演示
- 文档或更新日志（changelog）
- 转录稿
- 截图
- 同一作者之前的帖子

如果用户希望使用特定的写作风格，在动笔之前先从真实示例构建声音画像（voice profile）。当多篇输出需要保持声音一致性时，使用 `brand-voice` 作为规范工作流（canonical workflow）。

## 声音处理（Voice Handling）

`brand-voice` 是规范化的声音层（canonical voice layer）。

在以下情况下优先运行它：

- 存在多个下游输出
- 用户明确关心写作风格
- 内容是发布、外联或声誉敏感型的

复用已生成的 `VOICE PROFILE`，而不是重新构建第二个声音模型。如果用户特别要求 Affaan / ECC 风格，仍以 `brand-voice` 为真理来源，并向其提供最佳的可用的实时或源素材派生资料。

## 硬性禁止（Hard Bans）

出现以下内容一律删除并重写：
- "在当今快速变化的环境中（In today's rapidly evolving landscape）"
- "游戏规则改变者（game-changer）"、"革命性（revolutionary）"、"前沿（cutting-edge）"
- "这就是为什么这很重要（here's why this matters）"——除非后文紧跟具体内容
- 以 LinkedIn 风格的提问结尾以收割回复
- 在 LinkedIn 上刻意装随意
- 源素材中本不存在的虚假互动填充

## 平台适配规则（Platform Adaptation Rules）

### X

- 以最强的主张、成品或矛盾点开篇
- 如果源声音本就精炼，则保持精炼
- 如果写线程帖，每条帖子必须推进论点
- 不要填充读者不需要的上下文

### LinkedIn

- 仅展开到让圈外人也能够理解的程度
- 除非源素材本身确实是反思性的，否则不要将其变成编造的经验教训帖
- 不要使用企业励志语气
- 不要堆砌赞美，不要写"旅程"式的填充内容

### 短视频（Short Video）

- 围绕视觉序列和证据点撰写脚本
- 前几秒应展示结果、问题或冲击点
- 不要写出听起来书面化但上口效果差的旁白

### YouTube

- 尽早展示结果或矛盾点
- 按论点或递进关系组织，而非填充段落
- 仅在有助于清晰表达时才使用章节划分

### Newsletter（新闻简报）

- 以观点、冲突或素材开篇
- 不要在首段做热身铺垫
- 每个部分必须提供新的内容

## 复用流程（Repurposing Flow）

1. 选定锚定素材（anchor asset）。
2. 提取 3 到 7 个原子化主张或场景。
3. 按尖锐度、新颖性和证据充分性排序。
4. 每条输出分配一个强观点。
5. 针对每个平台调整结构。
6. 去除平台化的填充内容。
7. 执行质量检查（quality gate）。

## 交付物（Deliverables）

当被要求提供一场活动（campaign）时，返回：
- 如果声音匹配至关重要，则提供一份简短的声音画像
- 核心角度（core angle）
- 平台原生草稿
- 仅在有助于执行时提供发布顺序
- 发布前必须填补的缺口

## 质量检查（Quality Gate）

在交付之前：
- 每篇草稿听起来像目标作者本人，而非平台的刻板印象
- 每篇草稿包含真实的主张、证据点或具体观察
- 无通用炒作语言残留
- 无虚假互动诱饵残留
- 除非用户要求，否则不同平台间不重复复制内容
- 任何行动号召（CTA）都是有依据的且经用户批准

## 相关技能（Related Skills）

- `brand-voice` — 用于从源素材构建声音画像
- `crosspost` — 用于针对特定平台的分发
- `x-api` — 用于获取近期帖子及发布已批准的 X 输出

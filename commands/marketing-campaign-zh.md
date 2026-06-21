---
description: 规划并执行完整的营销活动。接受产品简报，返回市场定位、着陆页文案、邮件序列、社交媒体帖子、广告变体、视频脚本以及内容日历。还可对现有文案进行转化质量审查。
allowed_tools: ["Read", "Grep", "Glob", "WebSearch", "WebFetch", "Write"]
translated_from: marketing-campaign.md
translated_at: 2026-06-21
---

# /marketing-campaign

规划并执行从简报阶段到完整内容套件的营销活动 (marketing campaign)。

## 使用方法 (Usage)

```
/marketing-campaign                          # 交互式提示输入简报
/marketing-campaign [product brief]          # 内联简报生成完整活动方案
/marketing-campaign copy [type]              # 仅生成单个可交付物
/marketing-campaign review [file-or-brief]   # 对文案进行转化率和品牌一致性审核
```

## 功能说明 (What It Does)

1. **调研 (Research)** — 在撰写任何内容之前，先分析目标受众 (target audience) 并绘制竞争对手图谱
2. **定位 (Positioning)** — 首先锁定活动切入角度和语气调性 (tone profile)
3. **文案生产 (Copy production)** — 按正确顺序生成完整内容套件（着陆页 → 邮件 → 社交媒体 → 广告 → 视频脚本 → 日历）
4. **审核 (Review)** — 所有输出均需通过转化率和品牌一致性检查清单

## 模式 (Modes)

### 完整活动模式 (Full Campaign Mode)

提供包含以下内容的产品简报 (product brief)：
- 产品名称与描述
- 目标受众（具体，而非泛泛）
- 产品解决的核心问题
- 核心收益 / 成果
- 语气指导建议
- 所需渠道
- 发布目标或时间线

Agent 将按顺序返回所有活动可交付物，末尾附有文案审核摘要。

### 单个可交付物模式 (Single Deliverable Mode)

```
/marketing-campaign copy landing-page
/marketing-campaign copy email-sequence
/marketing-campaign copy social-posts
/marketing-campaign copy ads
/marketing-campaign copy video-scripts
```

需要先定义定位策略。请先运行完整模式或提供切入角度，再请求单个可交付物。

### 文案审核模式 (Copy Review Mode)

```
/marketing-campaign review path/to/copy.md
/marketing-campaign review "paste copy here"
```

返回针对以下维度的结构化审核报告：
- 5 秒清晰度测试（折叠区以上文案）
- CTA 质量（具体、有说服力、每篇一个）
- 品牌语气一致性
- 声明具体性与可支撑性
- 平台原生适配度
- 跨渠道一致性

## 简报模板 (Brief Template)

```markdown
Product: [name]
Description: [1-3 sentences on what it does]
Audience: [who, specifically]
Problem: [the specific pain the product solves]
Benefit: [the outcome the user gets]
Tone: [adjectives + what to avoid]
Channels: [landing page, email, LinkedIn, X, ads, video]
Goal: [launch, waitlist, signups, awareness — and timeline]
```

## 输出位置 (Output Location)

保存活动资产时，约定目录为 `.claude/campaigns/{campaign-name}/`：

```
.claude/campaigns/product-launch/
├── positioning.md
├── landing-page.md
├── email-sequence.md
├── social-posts.md
├── ad-copy.md
├── video-scripts.md
└── content-calendar.md
```

在写入文件前请确认保存位置。

## 示例 (Examples)

```
/marketing-campaign Build a 7-day launch campaign for an AI career platform for UK university students.
```

```
/marketing-campaign copy landing-page
```

```
/marketing-campaign review .claude/campaigns/the-key/landing-page.md
```

## Agent 委托 (Agent Delegation)

此命令会调用以下 Agent：
- `marketing-agent` — 活动规划与文案生产
- `brand-voice` — 在多个输出间需要锁定语气时的品牌声音捕捉
- `content-engine` — 平台原生社交媒体内容生产
- `crosspost` — 多平台分发
- `market-research` — 深度受众或竞争情报分析

## 相关命令 (Related Commands)

- `/plan` — 活动前的战略规划
- `/plan-prd` — 活动简报前的产品需求文档
- `/code-review` — 审核着陆页实现的代码

---

*属于 [Everything Claude Code](https://github.com/affaan-m/everything-claude-code) 的一部分*

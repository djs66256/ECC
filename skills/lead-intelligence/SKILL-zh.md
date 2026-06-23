---
name: lead-intelligence
description: AI原生的线索智能与外联管道。用智能体驱动的信号评分、互关排名、热路径发现、来源衍生声音建模以及跨邮箱、LinkedIn和X的渠道特定外联，取代Apollo、Clay和ZoomInfo。当用户想要寻找、筛选并联系高价值联系人时使用。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# Lead Intelligence（线索智能）

由智能体驱动的线索智能管道，通过社交图谱分析和热路径发现，寻找、评分并联系高价值联系人。

## 何时激活

- 用户想要在特定行业中寻找 leads（线索）或 prospects（潜在客户）
- 为合作、销售或融资构建 outreach list（外联列表）
- 研究应该联系谁以及联系他们的最佳路径
- 用户说"找线索"、"外联列表"、"我应该联系谁"、"warm intros（热推荐）"
- 需要按相关性对联系人列表进行评分或排名
- 想要映射共同连接以找到 warm introduction（热推荐）路径

## 工具需求

### 必需

- **Exa（网络搜索工具）MCP（模型上下文协议）** — 对人物、公司和信号进行深度网络搜索（`web_search_exa`）
- **X API（X平台接口）** — 关注/粉丝图谱、互关分析、近期活跃度（`X_BEARER_TOKEN`，以及写上下文凭证如 `X_CONSUMER_KEY`、`X_CONSUMER_SECRET`、`X_ACCESS_TOKEN`、`X_ACCESS_TOKEN_SECRET`）

### 可选（增强结果）

- **LinkedIn（领英）** — 如可用则直接 API，否则通过 browser control（浏览器控制）进行搜索、档案浏览和草拟
- **Apollo/Clay API** — 如用户有权访问，用于 enrichment（数据丰富）交叉引用
- **GitHub MCP（模型上下文协议）** — 用于面向开发者的线索资格评估
- **Apple Mail / Mail.app（苹果邮件）** — 草拟 cold（冷）或 warm（热）邮件，不自动发送
- **Browser control（浏览器控制）** — 在 API 覆盖不足或受限时用于 LinkedIn 和 X

## 管道概览

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐     ┌──────────────┐     ┌─────────────────┐
│ 1. Signal   │────>│ 2. Mutual    │────>│ 3. Warm Path    │────>│ 4. Enrich    │────>│ 5. Outreach     │
│    Scoring  │     │    Ranking   │     │    Discovery    │     │              │     │    Draft        │
└─────────────┘     └──────────────┘     └─────────────────┘     └──────────────┘     └─────────────────┘
```

## 外联前的声音调性

不要使用通用的销售文案来撰写外联内容。

在用户的 voice（声音调性）重要时，先运行 `brand-voice`。复用其 `VOICE PROFILE`，而不是在此技能内临时重新推导风格。

如果实时的 X 访问可用，在草拟前拉取近期原创帖。如果不可用，则使用提供的示例或仓库/网站上最好的素材。

## 阶段一：信号评分

在目标垂直领域中搜索高信号人物。根据以下维度为每个人分配权重：

| 信号 | 权重 | 来源 |
|------|------|------|
| 职位/头衔匹配度 | 30% | Exa, LinkedIn |
| 行业匹配度 | 25% | Exa 公司搜索 |
| 近期相关话题活跃度 | 20% | X API 搜索, Exa |
| 粉丝数/影响力 | 10% | X API |
| 地理位置接近度 | 10% | Exa, LinkedIn |
| 与你内容的互动情况 | 5% | X API 互动 |

### 信号搜索方法

```python
# Step 1: Define target parameters
target_verticals = ["prediction markets", "AI tooling", "developer tools"]
target_roles = ["founder", "CEO", "CTO", "VP Engineering", "investor", "partner"]
target_locations = ["San Francisco", "New York", "London", "remote"]

# Step 2: Exa deep search for people
for vertical in target_verticals:
    results = web_search_exa(
        query=f"{vertical} {role} founder CEO",
        category="company",
        numResults=20
    )
    # Score each result

# Step 3: X API search for active voices
x_search = search_recent_tweets(
    query="prediction markets OR AI tooling OR developer tools",
    max_results=100
)
# Extract and score unique authors
```

## 阶段二：互关排名

对每个评分后的目标，分析用户的社交图谱以找到最热路径。

### 排名模型

1. 拉取用户的 X 关注列表和 LinkedIn 连接
2. 对每个高信号目标，检查共同连接
3. 应用 `social-graph-ranker` 模型以评分 bridge（桥梁）价值
4. 按以下因素对互关进行排名：

| 因素 | 权重 |
|------|------|
| 与目标的连接数量 | 40% — 最高权重，连接越多排名越高 |
| 互关的当前职位/公司 | 20% — 决策者 vs 个人贡献者 |
| 互关所在地 | 15% — 同城 = 更易引荐 |
| 行业契合度 | 15% — 同行业 = 自然引荐 |
| 互关的 X 账号 / LinkedIn | 10% — 可识别性用于外联 |

规范规则：

```text
Use social-graph-ranker when the user wants the graph math itself,
the bridge ranking as a standalone report, or explicit decay-model tuning.
```

在此技能内部，使用相同的加权桥梁模型：

```text
B(m) = Σ_{t ∈ T} w(t) · λ^(d(m,t) - 1)
R(m) = B_ext(m) · (1 + β · engagement(m))
```

解读：
- 第一层：高 `R(m)` 且有直接桥梁路径 → 请求热推荐
- 第二层：中等 `R(m)` 且有单跳桥梁路径 → 条件性请求热推荐
- 第三层：无可行的桥梁 → 使用相同的线索记录进行直接冷外联

### 输出格式

```

If the user explicitly wants the ranking engine broken out, the math visualized, or the network scored outside the full lead workflow, run `social-graph-ranker` as a standalone pass first and feed the result back into this pipeline.
MUTUAL RANKING REPORT
=====================

#1  @mutual_handle (Score: 92)
    Name: Jane Smith
    Role: Partner @ Acme Ventures
    Location: San Francisco
    Connections to targets: 7
    Connected to: @target1, @target2, @target3, @target4, @target5, @target6, @target7
    Best intro path: Jane invested in Target1's company

#2  @mutual_handle2 (Score: 85)
    ...
```

## 阶段三：热路径发现

对每个目标，找到最短的引荐链：

```
You ──[follows]──> Mutual A ──[invested in]──> Target Company
You ──[follows]──> Mutual B ──[co-founded with]──> Target Person
You ──[met at]──> Event ──[also attended]──> Target Person
```

### 路径类型（按热度排序）
1. **直接互关** — 你们都关注/认识同一个人
2. **投资组合连接** — 互关投资于或担任目标公司的顾问
3. **同事/校友** — 互关曾在同一公司工作或就读同一学校
4. **活动重叠** — 双方都参加了同一会议/项目
5. **内容互动** — 目标与互关的内容有互动，反之亦然

## 阶段四：数据丰富

对每个合格的 lead（线索），拉取：

- 全名、当前职位、公司
- 公司规模、融资阶段、近期新闻
- 近期 X 帖子（最近30天）— 话题、语气、兴趣
- 与用户的共同兴趣（共享关注、相似内容）
- 近期公司动态（产品发布、融资轮次、招聘）

### 数据丰富来源
- Exa：公司数据、新闻、博客文章
- X API：近期推文、个人简介、粉丝
- GitHub：开源贡献（面向开发者的线索）
- LinkedIn（通过 browser-use）：完整档案、经历、教育背景

## 阶段五：外联草稿

为每个线索生成个性化的 outreach（外联）。草稿应与来源衍生的声音调性（voice profile）和目标渠道相匹配。

### 渠道规则

#### 邮箱

- 用于最高价值的冷外联、热推荐、投资者外联和合作请求
- 默认在 Apple Mail / Mail.app 中草拟（当本地桌面控制可用时）
- 先创建草稿，不要自动发送，除非用户明确要求
- 主题行应简洁具体，而非花哨

#### LinkedIn（领英）

- 当目标在 LinkedIn 上活跃时、当互关图谱在 LinkedIn 上更强时、或对邮箱准确性不自信时使用
- 优先使用 API 访问（如可用）
- 否则使用 browser control（浏览器控制）查看档案、近期活动和草拟消息
- 保持比邮箱更短，避免虚假的职业化热情

#### X

- 用于高语境的操作者、建设者或投资者外联，其中公开发帖行为很重要
- 优先使用 API 访问进行搜索、时间线和互动分析
- 必要时回退到 browser control（浏览器控制）
- DM 和公开回复应比邮箱更紧凑，并应引用目标时间线中的真实内容

#### 渠道选择启发式

按此顺序选择一个主渠道：

1. 通过邮箱的热推荐
2. 直接邮箱
3. LinkedIn DM
4. X DM 或回复

只有在有充分理由且频率不会显得像垃圾信息时，才使用多渠道。

### 热推荐请求（对互关）

目标：

- 一个清晰的请求
- 一个具体的理由说明为何此推荐合理
- 如果需要，一个易于转发的简介

避免：

- 过度解释你的公司
- 社交证明堆叠
- 听起来像筹款模板

### 直接冷外联（对目标）

目标：

- 从具体且近期的事情开场
- 解释为何契合度真实
- 提出一个低门槛的请求

避免：

- 泛泛的赞美
- 功能倾倒
- 宽泛的请求如"很乐意联系"
- 生硬的反问

### 执行模式

对每个目标，产出：

1. 推荐渠道
2. 该渠道最佳的理据
3. 消息草稿
4. 可选的跟进草稿
5. 如果邮箱是选定渠道且 Apple Mail 可用，创建草稿而不仅返回文本

如果 browser control（浏览器控制）可用：

- LinkedIn：查看目标档案、近期活动和互关背景，然后草拟或准备消息
- X：查看近期帖子或回复，然后草拟 DM 或公开回复文案

如果桌面自动化可用：

- Apple Mail：创建包含主题、正文和收件人的草稿邮件

未经用户明确批准，不要自动发送消息。

### 反模式

- 无个性化内容的通用模板
- 解释你整个公司的长段落
- 一条消息中包含多个请求
- 没有具体内容的虚假熟悉感
- 可见合并字段的批量发送消息
- 邮箱、LinkedIn 和 X 使用完全相同的文案
- 平台化的套路文案而非作者真实的声音

## 配置

用户应设置以下环境变量：

```bash
# Required
export X_BEARER_TOKEN="..."
export X_ACCESS_TOKEN="..."
export X_ACCESS_TOKEN_SECRET="..."
export X_CONSUMER_KEY="..."
export X_CONSUMER_SECRET="..."
export EXA_API_KEY="..."

# Optional
export LINKEDIN_COOKIE="..." # For browser-use LinkedIn access
export APOLLO_API_KEY="..."  # For Apollo enrichment
```

## 智能体

此技能包含 `agents/` 子目录中的专用智能体：

- **signal-scorer（信号评分器）** — 按相关性信号搜索和排名潜在客户
- **mutual-mapper（互关映射器）** — 映射社交图谱连接并寻找热路径
- **enrichment-agent（数据丰富智能体）** — 拉取详细的档案和公司数据
- **outreach-drafter（外联草拟智能体）** — 生成个性化消息

## 使用示例

```
User: find me the top 20 people in prediction markets I should reach out to

Agent workflow:
1. signal-scorer searches Exa and X for prediction market leaders
2. mutual-mapper checks user's X graph for shared connections
3. enrichment-agent pulls company data and recent activity
4. outreach-drafter generates personalized messages for top ranked leads

Output: Ranked list with warm paths, voice profile summary, and channel-specific outreach drafts or drafts-in-app
```

## 相关技能

- `brand-voice` 用于规范化的声音调性捕获
- `connections-optimizer` 用于外联前的先审后剪网络优化

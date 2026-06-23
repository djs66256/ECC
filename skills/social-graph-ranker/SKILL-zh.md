---
name: social-graph-ranker
description: 用于在 X 和 LinkedIn 上进行加权社交图谱排名，以发现热介绍（warm intro）、计算桥梁评分（bridge scoring）和分析网络缺口（network gap）。当用户需要可复用的图谱排名引擎本身，而非其上层更广泛的拓展或网络维护工作流程时使用。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# 社交图谱排名器 (Social Graph Ranker)

面向网络感知拓展的规范加权图谱排名层。

当用户需要以下操作时使用此技能：

- 根据介绍价值（intro value）对现有共同联系人（mutuals）或人脉进行排名
- 绘制通往目标列表的温暖路径（warm paths）
- 衡量一阶和二阶人脉的桥梁价值（bridge value）
- 判断哪些目标适合通过温暖介绍（warm intro）触达，哪些适合直接冷接触（cold outreach）
- 独立于 `lead-intelligence` 或 `connections-optimizer` 理解图谱数学逻辑

## 何时单独使用

当用户主要需要排名引擎时选择此技能：

- "我的网络中谁最适合引荐我？"
- "对我的共同联系人进行排名，看谁能帮我接触到这些人"
- "根据理想客户画像（ICP）映射我的图谱"
- "向我展示桥梁数学逻辑"

当用户真正需要以下内容时，不要单独使用此技能：

- 完整的潜在客户生成与外向序列编排 -> 使用 `lead-intelligence`
- 修剪、重新平衡和扩展网络 -> 使用 `connections-optimizer`

## 输入

收集或推断以下信息：

- 目标人物、公司或理想客户画像（ICP）定义
- 用户在 X、LinkedIn 或两者上的当前图谱
- 权重优先级，如角色、行业、地理位置和响应度
- 遍历深度和衰减容忍度

## 核心模型

给定：

- `T` = 加权目标集合
- `M` = 你当前的共同联系人/直接人脉
- `d(m, t)` = 从共同联系人 `m` 到目标 `t` 的最短跳数距离
- `w(t)` = 通过信号评分得到的目标权重

基础桥梁评分（bridge score）：

```text
B(m) = Σ_{t ∈ T} w(t) · λ^(d(m,t) - 1)
```

其中：

- `λ` 是衰减因子（decay factor），通常为 `0.5`
- 直接路径贡献完整价值
- 每增加一跳，贡献减半

二阶扩展：

```text
B_ext(m) = B(m) + α · Σ_{m' ∈ N(m) \\ M} Σ_{t ∈ T} w(t) · λ^(d(m',t))
```

其中：

- `N(m) \\ M` 是共同联系人认识但你并不认识的人群集合
- `α` 是二阶可达性的折扣因子，通常为 `0.3`

响应调整后的最终排名：

```text
R(m) = B_ext(m) · (1 + β · engagement(m))
```

其中：

- `engagement(m)` 是归一化的响应度或关系强度
- `β` 是参与度加成（engagement bonus），通常为 `0.2`

解读：

- 第一梯队：高 `R(m)` 且存在直接桥梁路径 -> 可请求温暖介绍
- 第二梯队：中等 `R(m)` 且存在一跳桥梁路径 -> 有条件地请求介绍
- 第三梯队：低 `R(m)` 或无可行桥梁 -> 直接拓展或填补关注缺口

## 评分信号

在图谱遍历之前，根据当前优先级集合对目标进行加权：

- 角色或职位匹配度
- 公司或行业契合度
- 当前活跃度和近期动态
- 地理相关性
- 影响力或覆盖范围
- 回复可能性

在遍历之后对共同联系人进行加权：

- 通往目标集合的加权路径数量
- 这些路径的直接程度
- 响应度或先前的互动历史
- 进行引荐的情境契合度

## 工作流程

1. 构建加权目标集合。
2. 从 X、LinkedIn 或两者拉取用户的图谱。
3. 计算直接桥梁评分。
4. 为最有价值的共同联系人扩展二阶候选人。
5. 按 `R(m)` 进行排名。
6. 返回：
   - 最佳的温暖介绍请求
   - 有条件的桥梁路径
   - 不存在温暖路径的图谱缺口

## 输出格式

```text
SOCIAL GRAPH RANKING
====================

Priority Set:
Platforms:
Decay Model:

Top Bridges
- mutual / connection
  base_score:
  extended_score:
  best_targets:
  path_summary:
  recommended_action:

Conditional Paths
- mutual / connection
  reason:
  extra hop cost:

No Warm Path
- target
  recommendation: direct outreach / fill graph gap
```

## 相关技能

- `lead-intelligence` 在更广泛的目标发现和拓展流程中使用此排名模型
- `connections-optimizer` 在决定保留、修剪或添加人脉时使用相同的桥梁逻辑
- `brand-voice` 应在撰写任何介绍请求或直接拓展内容之前运行
- `x-api` 提供 X 图谱访问及可选执行路径

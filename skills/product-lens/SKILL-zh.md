---
name: product-lens
description: 在开始构建前，使用此技能验证"为什么"要构建，运行产品诊断，并在请求变成实现合同之前对产品方向进行压力测试。
metadata:
  origin: ECC
translated_from: en
translated_at: 2026-06-22
---

# Product Lens（产品视角）—— 先思考再构建

这条路径负责产品诊断（product diagnosis），而不是编写可供实现的规格说明。

如果用户需要一个从产品需求文档（PRD）到软件需求规格（SRS）的持久化产物或能力合同（capability-contract），请移交给 `product-capability`。

## 何时使用 (When to Use)

- 在开始任何功能之前——验证"为什么"
- 每周产品评审——我们正在构建正确的东西吗？
- 在多个功能之间难以抉择时
- 在发布之前——对用户旅程（user journey）进行合理性检查
- 在工程规划开始之前，将模糊的想法转化为产品简报（product brief）

## 工作原理 (How It Works)

### 模式 1：产品诊断 (Product Diagnostic)

类似于 YC 办公时间但自动化。它会提出那些尖锐的问题：

```
1. Who is this for? (specific person, not "developers")
2. What's the pain? (quantify: how often, how bad, what do they do today?)
3. Why now? (what changed that makes this possible/necessary?)
4. What's the 10-star version? (if money/time were unlimited)
5. What's the MVP? (smallest thing that proves the thesis)
6. What's the anti-goal? (what are you explicitly NOT building?)
7. How do you know it's working? (metric, not vibes)
```

输出：一份包含答案、风险以及"继续/停止"（go/no-go）建议的 `PRODUCT-BRIEF.md` 文件。

如果结果是"是的，构建这个"，下一路径是 `product-capability`，而不是更多的创始人表演（founder-theater）。

### 模式 2：创始人评审 (Founder Review)

以创始人的视角审视你当前的项目：

```
1. Read README, CLAUDE.md, package.json, recent commits
2. Infer: what is this trying to be?
3. Score: product-market fit signals (0-10)
   - Usage growth trajectory
   - Retention indicators (repeat contributors, return users)
   - Revenue signals (pricing page, billing code, Stripe integration)
   - Competitive moat (what's hard to copy?)
4. Identify: the one thing that would 10x this
5. Flag: things you're building that don't matter
```

### 模式 3：用户旅程审计 (User Journey Audit)

映射实际用户体验：

```
1. Clone/install the product as a new user
2. Document every friction point (confusing steps, errors, missing docs)
3. Time each step
4. Compare to competitor onboarding
5. Score: time-to-value (how long until the user gets their first win?)
6. Recommend: top 3 fixes for onboarding
```

### 模式 4：功能优先级排序 (Feature Prioritization)

当你有 10 个想法但只需要选择 2 个时：

```
1. List all candidate features
2. Score each on: impact (1-5) × confidence (1-5) ÷ effort (1-5)
3. Rank by ICE score
4. Apply constraints: runway, team size, dependencies
5. Output: prioritized roadmap with rationale
```

## 输出 (Output)

所有模式都输出可执行的文档，而非论文。每个建议都有具体的下一步行动。

## 集成 (Integration)

配合使用：

- `/browser-qa`：验证用户旅程审计发现
- `/design-system audit`：进行视觉完善度评估
- `/canary-watch`：用于发布后的监控
- `product-capability`：当产品简报需要变为可供实现的能力计划时

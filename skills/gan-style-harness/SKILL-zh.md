---
name: gan-style-harness
description: "基于 GAN（生成对抗网络，Generative Adversarial Network）的生成器-评估器代理框架，用于自主构建高质量应用。基于 Anthropic 2026 年 3 月的框架设计论文。"
metadata:
  origin: ECC-community
tools: Read, Write, Edit, Bash, Grep, Glob, Task
translated_from: gan-style-harness/SKILL.md
translated_at: 2026-06-22
---

# GAN 风格框架技能 (GAN-Style Harness Skill)

> 灵感来源于 [Anthropic 的长期应用开发框架设计 (Harness Design for Long-Running Application Development)](https://www.anthropic.com/engineering/harness-design-long-running-apps)（2026 年 3 月 24 日）

一个多代理框架，将**生成**与**评估**分离，形成对抗性反馈循环，其质量远超单个代理所能达到的水平。

## 核心洞见 (Core Insight)

> 当被要求评估自身工作时，代理是病态的乐观主义者——它们会赞扬平庸的输出，并用各种理由说服自己忽略真正的问题。但构建一个**独立的评估器**使其严格无情，远比教会生成器自我批评要容易得多。

这与 GAN（生成对抗网络，Generative Adversarial Networks）的机制相同：生成器负责产出，评估器负责批评，而反馈驱动下一轮迭代。

## 何时使用 (When to Use)

- 从一行提示构建完整应用
- 需要高视觉质量的前端设计任务
- 需要可用功能而不仅仅是代码的全栈项目
- 任何不能接受"AI 废料"美学的任务
- 愿意投入 50-200 美元获取生产级质量输出的项目

## 何时不使用 (When NOT to Use)

- 快速的单文件修复（使用标准 `claude -p`）
- 预算紧张的任务（<10 美元）
- 简单重构（改用去劣化模式）
- 已经通过测试充分指定的任务（使用 TDD 工作流）

## 架构 (Architecture)

```
                    ┌─────────────┐
                    │   PLANNER   │
                    │  (Opus 4.6) │
                    └──────┬──────┘
                           │ Product Spec
                           │ (features, sprints, design direction)
                           ▼
              ┌────────────────────────┐
              │                        │
              │   GENERATOR-EVALUATOR  │
              │      FEEDBACK LOOP     │
              │                        │
              │  ┌──────────┐          │
              │  │GENERATOR │--build-->│──┐
              │  │(Opus 4.6)│          │  │
              │  └────▲─────┘          │  │
              │       │                │  │ live app
              │    feedback             │  │
              │       │                │  │
              │  ┌────┴─────┐          │  │
              │  │EVALUATOR │<-test----│──┘
              │  │(Opus 4.6)│          │
              │  │+Playwright│         │
              │  └──────────┘          │
              │                        │
              │   5-15 iterations      │
              └────────────────────────┘
```

## 三个代理 (The Three Agents)

### 1. 规划器代理 (Planner Agent)

**角色：** 产品经理——将简短提示扩展为完整的产品规格说明。

**关键行为：**
- 接收一行提示，生成包含 16 个功能、多个迭代周期（sprint）的规格说明
- 定义用户故事、技术需求和视觉设计方向
- 刻意保持**雄心勃勃**——保守规划往往导致平庸的结果
- 生成评估器后续将使用的评估标准

**模型：** Opus 4.6（需要深度推理能力进行规格展开）

### 2. 生成器代理 (Generator Agent)

**角色：** 开发者——根据规格说明实现功能。

**关键行为：**
- 按结构化迭代周期工作（或在新模型下使用连续模式）
- 在编写代码前与评估器协商"迭代契约（sprint contract）"
- 使用全栈工具：React、FastAPI/Express、数据库、CSS
- 使用 git 管理迭代间的版本控制
- 阅读评估器反馈并在下一轮迭代中纳入改进

**模型：** Opus 4.6（需要强大的编码能力）

### 3. 评估器代理 (Evaluator Agent)

**角色：** 质量保证工程师——测试运行中的实际应用，而非仅检查代码。

**关键行为：**
- 使用 **Playwright MCP** 与实时应用交互
- 点击功能、填写表单、测试 API 端点
- 按四个维度评分（可配置）：
  1. **设计质量 (Design Quality)** ——是否给人整体协调的感觉？
  2. **原创性 (Originality)** ——是自定义决策还是模板/AI 模式？
  3. **工艺 (Craft)** ——排版、间距、动画、微交互如何？
  4. **功能性 (Functionality)** ——所有功能是否确实可用？
- 返回结构化反馈，包含评分和具体问题
- 被设计为**严格无情**——从不赞扬平庸的工作

**模型：** Opus 4.6（需要强大的判断力和工具使用能力）

## 评估标准 (Evaluation Criteria)

默认四个标准，每项评分 1-10：

```markdown
## Evaluation Rubric

### Design Quality (weight: 0.3)
- 1-3: Generic, template-like, "AI slop" aesthetics
- 4-6: Competent but unremarkable, follows conventions
- 7-8: Distinctive, cohesive visual identity
- 9-10: Could pass for a professional designer's work

### Originality (weight: 0.2)
- 1-3: Default colors, stock layouts, no personality
- 4-6: Some custom choices, mostly standard patterns
- 7-8: Clear creative vision, unique approach
- 9-10: Surprising, delightful, genuinely novel

### Craft (weight: 0.3)
- 1-3: Broken layouts, missing states, no animations
- 4-6: Works but feels rough, inconsistent spacing
- 7-8: Polished, smooth transitions, responsive
- 9-10: Pixel-perfect, delightful micro-interactions

### Functionality (weight: 0.2)
- 1-3: Core features broken or missing
- 4-6: Happy path works, edge cases fail
- 7-8: All features work, good error handling
- 9-10: Bulletproof, handles every edge case
```

### 评分 (Scoring)

- **加权得分 (Weighted score)** = 各项（标准得分 * 权重）之和
- **通过阈值 (Pass threshold)** = 7.0（可配置）
- **最大迭代次数 (Max iterations)** = 15（可配置，通常 5-15 次即可）

## 使用方法 (Usage)

### 通过命令 (Via Command)

```bash
# Full three-agent harness
/project:gan-build "Build a project management app with Kanban boards, team collaboration, and dark mode"

# With custom config
/project:gan-build "Build a recipe sharing platform" --max-iterations 10 --pass-threshold 7.5

# Frontend design mode (generator + evaluator only, no planner)
/project:gan-design "Create a landing page for a crypto portfolio tracker"
```

### 通过 Shell 脚本 (Via Shell Script)

```bash
# Basic usage
./scripts/gan-harness.sh "Build a music streaming dashboard"

# With options
GAN_MAX_ITERATIONS=10 \
GAN_PASS_THRESHOLD=7.5 \
GAN_EVAL_CRITERIA="functionality,performance,security" \
./scripts/gan-harness.sh "Build a REST API for task management"
```

### 通过 Claude Code（手动方式）

```bash
# Step 1: Plan
claude -p --model opus "You are a Product Planner. Read PLANNER_PROMPT.md. Expand this brief into a full product spec: 'Build a Kanban board app'. Write spec to spec.md"

# Step 2: Generate (iteration 1)
claude -p --model opus "You are a Generator. Read spec.md. Implement Sprint 1. Start the dev server on port 3000."

# Step 3: Evaluate (iteration 1)
claude -p --model opus --allowedTools "Read,Bash,mcp__playwright__*" "You are an Evaluator. Read EVALUATOR_PROMPT.md. Test the live app at http://localhost:3000. Score against the rubric. Write feedback to feedback-001.md"

# Step 4: Generate (iteration 2 -- reads feedback)
claude -p --model opus "You are a Generator. Read spec.md and feedback-001.md. Address all issues. Improve the scores."

# Repeat steps 3-4 until pass threshold met
```

## 跨模型能力的演进 (Evolution Across Model Capabilities)

该框架应随模型能力提升而简化。遵循 Anthropic 的演进路径：

### 第一阶段——较弱模型（Sonnet 级别）
- 需要完整的迭代周期分解
- 迭代间进行上下文重置（避免上下文焦虑）
- 最少 2 个代理：初始化器 + 编码代理
- 大量脚手架代码弥补模型能力限制

### 第二阶段——能力较强的模型（Opus 4.5 级别）
- 完整的三代理框架：规划器 + 生成器 + 评估器
- 每个实现阶段前签订迭代契约
- 复杂应用分解为 10 个迭代周期
- 上下文重置仍然有用但不再关键

### 第三阶段——前沿模型（Opus 4.6 级别）
- 简化框架：单次规划，连续生成
- 评估简化为单次最终评估（模型更智能）
- 无需迭代周期结构
- 自动压缩机制（automatic compaction）处理上下文增长

> **关键原则：** 框架的每个组件都编码了一个关于"模型独自无法完成什么"的假设。当模型改进时，重新测试这些假设。剥离不再需要的部分。

## 配置 (Configuration)

### 环境变量 (Environment Variables)

| 变量 (Variable) | 默认值 (Default) | 描述 (Description) |
|-----------------|-------------------|--------------------|
| `GAN_MAX_ITERATIONS` | `15` | 最大生成器-评估器循环次数 |
| `GAN_PASS_THRESHOLD` | `7.0` | 通过所需加权得分（1-10） |
| `GAN_PLANNER_MODEL` | `opus` | 规划代理的模型 |
| `GAN_GENERATOR_MODEL` | `opus` | 生成器代理的模型 |
| `GAN_EVALUATOR_MODEL` | `opus` | 评估器代理的模型 |
| `GAN_EVAL_CRITERIA` | `design,originality,craft,functionality` | 逗号分隔的评估标准 |
| `GAN_DEV_SERVER_PORT` | `3000` | 实时应用的端口 |
| `GAN_DEV_SERVER_CMD` | `npm run dev` | 启动开发服务器的命令 |
| `GAN_PROJECT_DIR` | `.` | 项目工作目录 |
| `GAN_SKIP_PLANNER` | `false` | 跳过规划器，直接使用规格 |
| `GAN_EVAL_MODE` | `playwright` | `playwright`、`screenshot` 或 `code-only` |

### 评估模式 (Evaluation Modes)

| 模式 (Mode) | 工具 (Tools) | 最佳适用场景 (Best For) |
|-------------|--------------|--------------------------|
| `playwright` | 浏览器 MCP + 实时交互 (Browser MCP + live interaction) | 带 UI 的全栈应用 (Full-stack apps with UI) |
| `screenshot` | 截图 + 视觉分析 (Screenshot + visual analysis) | 静态站点、纯设计 (Static sites, design-only) |
| `code-only` | 测试 + 代码检查 + 构建 (Tests + linting + build) | API、库、CLI 工具 (APIs, libraries, CLI tools) |

## 反模式 (Anti-Patterns)

1. **评估器过于宽松**——如果评估器在第一次迭代就全部通过，你的评分标准过于宽松了。收紧评分标准，并对常见的 AI 模式添加明确的扣分项。

2. **生成器忽略反馈**——确保反馈以文件形式传递，而非内联方式。生成器应在每次迭代开始时读取 `feedback-NNN.md`。

3. **无限循环**——始终设置 `GAN_MAX_ITERATIONS`。如果生成器连续 3 次迭代后得分无法突破瓶颈，停止并标记为人工审查。

4. **评估器仅做表面测试**——评估器必须使用 Playwright 与实时应用**交互**，而不仅仅是截图。点击按钮、填写表单、测试错误状态。

5. **评估器赞扬自己的修复**——绝不让评估器先提出修复建议再评估自己修复的结果。评估器只负责批评；生成器负责修复。

6. **上下文耗尽**——对于长时间的会话，使用 Claude Agent SDK 的自动压缩机制或在主要阶段之间重置上下文。

## 预期结果 (Results: What to Expect)

基于 Anthropic 发布的结果：

| 指标 (Metric) | 单代理 (Solo Agent) | GAN 框架 (GAN Harness) | 改进 (Improvement) |
|---------------|---------------------|------------------------|--------------------|
| 时间 (Time) | 20 分钟 | 4-6 小时 | 长 12-18 倍 |
| 成本 (Cost) | 9 美元 | 125-200 美元 | 高 14-22 倍 |
| 质量 (Quality) | 勉强可用 | 生产就绪 | 质的飞跃 |
| 核心功能 (Core features) | 有缺陷 | 全部可用 | 不适用 |
| 设计 (Design) | 通用的 AI 废料 | 独特、精致 | 不适用 |

**权衡很清楚：** 约 20 倍的时间和成本换来输出质量的质的飞跃。这适用于质量至关重要的项目。

## 参考 (References)

- [Anthropic: Harness Design for Long-Running Apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) — Prithvi Rajasekaran 的原始论文
- [Epsilla: The GAN-Style Agent Loop](https://www.epsilla.com/blogs/anthropic-harness-engineering-multi-agent-gan-architecture) — 架构解构
- [Martin Fowler: Harness Engineering](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html) — 更广泛的行业背景
- [OpenAI: Harness Engineering](https://openai.com/index/harness-engineering/) — OpenAI 的并行工作

---
name: agent-architecture-audit
description: 针对 agent 和 LLM 应用的全栈诊断。审计 12 层 agent 堆栈，检查包装器回归、内存污染、工具纪律失效、隐藏修复循环以及渲染损坏。生成按严重程度排序的发现项，并提供代码优先的修复方案。对于构建 agent 应用、自主循环或任何基于 LLM 的功能的开发者至关重要。
metadata:
  origin: oh-my-agent-check
tools: Read, Write, Edit, Bash, Grep, Glob
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Agent 架构审计 (Agent Architecture Audit)

一个面向 agent 系统的诊断工作流，用于发现隐藏在包装器层、过期内存、重试循环或传输/渲染变更背后的故障。

## 何时激活

**必须使用于：**
- 将任何 agent 或基于 LLM 的应用发布到生产环境
- 交付包含工具调用、内存或多步骤工作流的功能
- Agent 行为在添加包装器层后出现退化
- 用户报告"agent 越来越差"或"工具不稳定"
- 同一个模型在 playground 中正常工作，但在你的包装器中出问题
- 调试 agent 行为超过 15 分钟仍未找到根本原因

**特别关键的情况：**
- 你添加了新的提示层、工具定义或内存系统
- 系统中的不同 agent 行为不一致
- 模型昨天还好好的，今天开始产生幻觉
- 你怀疑存在静默修复/重试循环在暗中篡改响应

**不要用于：**
- 通用代码调试 — 请使用 `agent-introspection-debugging`
- 代码审查 — 请使用语言特定的审查 agent
- 安全扫描 — 请使用 `security-review` 或 `security-review/scan`
- Agent 性能基准测试 — 请使用 `agent-eval`
- 编写新功能 — 请使用相应的工作流 skill

## 12 层堆栈 (12-Layer Stack)

每个 agent 系统都包含这些层级。其中任何一层都可能破坏答案：

| # | 层级 | 可能出现的问题 |
|---|------|----------------|
| 1 | 系统提示 (System prompt) | 指令冲突、指令膨胀 |
| 2 | 会话历史 (Session history) | 上一轮次残留的过时上下文注入 |
| 3 | 长期记忆 (Long-term memory) | 跨会话污染，旧话题出现在新对话中 |
| 4 | 蒸馏 (Distillation) | 压缩后的产物作为伪事实重新进入系统 |
| 5 | 主动召回 (Active recall) | 冗余的重新摘要层浪费上下文空间 |
| 6 | 工具选择 (Tool selection) | 工具路由错误，模型跳过必需工具 |
| 7 | 工具执行 (Tool execution) | 幻觉执行 — 声称调用了但实际上没有 |
| 8 | 工具解读 (Tool interpretation) | 误读或忽略工具输出 |
| 9 | 答案整形 (Answer shaping) | 最终响应的格式损坏 |
| 10 | 平台渲染 (Platform rendering) | 传输层变更（UI、API、CLI 篡改有效答案） |
| 11 | 隐藏修复循环 (Hidden repair loops) | 静默回退/重试 agent 在幕后运行第二次 LLM 推理 |
| 12 | 持久化 (Persistence) | 过期的状态或缓存的工件被作为实时证据重用 |

## 常见故障模式 (Common Failure Patterns)

### 1. 包装器回归 (Wrapper Regression)

基础模型能给出正确答案，但包装器层使其变差。

**症状：**
- 模型在 playground 或直接 API 调用中正常，但在你的 agent 中出问题
- 添加了新的提示层后，已有行为退化
- Agent 听起来很自信，却自信地犯错
- "上次更新之前还是好的"

### 2. 内存污染 (Memory Contamination)

旧话题通过历史记录、内存检索或蒸馏泄漏到新对话中。

**症状：**
- Agent 提起无关的旧话题
- 用户的纠正不生效（旧内存覆盖新信息）
- 同会话的工件作为伪事实重新进入系统
- 内存无限制增长，回复质量随时间下降

### 3. 工具纪律失效 (Tool Discipline Failure)

工具仅在提示中声明，但未在代码中强制执行。模型跳过它们或幻觉执行。

**症状：**
- 提示中写明"必须使用工具 X"，但模型未调用就直接回答
- 工具结果看起来正确，但实际上从未执行过
- 不同工具争夺同一职责
- 模型在不该使用时使用工具，或在必须使用时跳过工具

### 4. 渲染/传输损坏 (Rendering/Transport Corruption)

Agent 内部生成的答案正确，但平台层在交付过程中篡改了它。

**症状：**
- 日志显示正确答案，用户看到的是损坏的输出
- Markdown 渲染、JSON 解析或流式传输片段损坏有效响应
- 隐藏的回退 agent 在交付前悄悄替换了答案
- 终端和 UI 显示的输出不一致

### 5. 隐藏 Agent 层 (Hidden Agent Layers)

静默的修复、重试、摘要或召回 agent 在没有明确契约的情况下运行。

**症状：**
- 内部生成和用户交付之间的输出不一致
- "自动修复"循环运行了用户不知道的第二次 LLM 推理
- 多个 agent 未经协调就修改同一输出
- 答案被不可见的层"平滑"或"纠正"

## 审计工作流 (Audit Workflow)

### 阶段 1：范围界定 (Phase 1: Scope)

明确你要审计的内容：

- **目标系统** — 哪个 agent 应用？
- **入口点** — 用户如何与之交互？
- **模型栈** — 使用哪些 LLM 和提供商？
- **症状** — 用户报告了什么？
- **时间窗口** — 问题从何时开始？
- **待审计的层级** — 12 层中哪些相关？

### 阶段 2：证据收集 (Phase 2: Evidence Collection)

从代码库中收集证据：

- **源代码** — agent 循环、工具路由器、内存准入、提示组装
- **日志** — 历史会话追踪、工具调用记录
- **配置** — 提示模板、工具 schema、提供商设置
- **内存文件** — SOP、知识库、会话存档

使用 `rg` 搜索反模式：

```bash
# 仅在提示文本中（而非代码中）声明的工具要求
rg "must.*tool|必须.*工具|required.*call" --type md

# 工具执行未经验证
rg "tool_call|toolCall|tool_use" --type py --type ts

# 主 agent 循环之外的隐藏 LLM 调用
rg "completion|chat\.create|messages\.create|llm\.invoke"

# 内存准入未优先处理用户修正
rg "memory.*admit|long.*term.*update|persist.*memory" --type py --type ts

# 运行额外 LLM 调用的回退循环
rg "fallback|retry.*llm|repair.*prompt|re-?prompt" --type py --type ts

# 静默输出篡改
rg "mutate|rewrite.*response|transform.*output|shap" --type py --type ts
```

### 阶段 3：故障映射 (Phase 3: Failure Mapping)

每个发现项需记录：

- **症状** — 用户看到什么
- **机制** — 包装器如何导致该问题
- **源层级** — 对应 12 层中的哪一层
- **根本原因** — 最深层的根源
- **证据** — 文件:行号或日志:行号引用
- **置信度** — 0.0 到 1.0

### 阶段 4：修复策略 (Phase 4: Fix Strategy)

默认修复顺序（代码优先，而非提示优先）：

1. **用代码门控工具要求** — 在代码中强制执行，而非仅靠提示文本
2. **移除或收窄隐藏修复 agent** — 通过明确契约使回退透明化
3. **减少上下文重复** — 同一信息不必同时出现在提示 + 历史 + 内存 + 蒸馏中
4. **收紧内存准入** — 用户修正 > agent 断言
5. **收紧蒸馏触发条件** — 不要压缩不应压缩的内容
6. **减少渲染变异** — 直接透传，不要转换
7. **转换为类型化 JSON 信封** — 结构化内部流转，而非自由格式文本

## 严重程度模型 (Severity Model)

| 级别 | 含义 | 处理方式 |
|-------|---------|--------|
| `critical` | Agent 可能自信地产生错误操作行为 | 在下个版本前修复 |
| `high` | Agent 频繁降低正确性或稳定性 | 在本迭代周期内修复 |
| `medium` | 正确性通常不受影响，但输出脆弱或浪费资源 | 规划到下一周期 |
| `low` | 主要是外观或可维护性问题 | 加入待办列表 |

## 输出格式 (Output Format)

按以下顺序向用户呈现发现项：

1. **按严重程度排序的发现项**（最严重的优先）
2. **架构诊断**（哪一层损坏了什么，以及原因）
3. **有序修复计划**（代码优先，而非提示优先）

不要以称赞或总结开头。如果系统有问题，直接说明。

## 快速诊断问题 (Quick Diagnostic Questions)

审计 agent 系统时，回答以下问题：

| # | 问题 | 如果是 → |
|---|----------|----------|
| 1 | 模型可以跳过必需工具但仍然回答吗？ | 工具未在代码门控 |
| 2 | 旧的对话内容出现在新的轮次中吗？ | 内存污染 |
| 3 | 同一信息同时出现在系统提示 AND 内存 AND 历史中吗？ | 上下文重复 |
| 4 | 平台在交付前会运行第二次 LLM 推理吗？ | 隐藏修复循环 |
| 5 | 内部生成和用户交付之间的输出不一致吗？ | 渲染损坏 |
| 6 | "必须使用工具 X"的规则只在提示文本中吗？ | 工具纪律失效 |
| 7 | Agent 自身的独白会成为持久化内存吗？ | 内存中毒 |

## 应避免的反模式 (Anti-Patterns to Avoid)

- 避免在排除包装器层回归之前就归咎于模型。
- 避免在未展示污染路径的情况下归咎于内存。
- 不要让干净的当前状态抹去存在污点的历史事件。
- 不要将 Markdown 文本视为可信的内部协议。
- 当代码从未强制执行时，不要接受提示文本中的"必须使用工具"。
- 保持发现项直接、有据可查、并按严重程度排序。

## 报告 Schema (Report Schema)

审计应生成遵循以下结构的结构化报告：

```json
{
  "schema_version": "ecc.agent-architecture-audit.report.v1",
  "executive_verdict": {
    "overall_health": "high_risk",
    "primary_failure_mode": "string",
    "most_urgent_fix": "string"
  },
  "scope": {
    "target_name": "string",
    "model_stack": ["string"],
    "layers_to_audit": ["string"]
  },
  "findings": [
    {
      "severity": "critical|high|medium|low",
      "title": "string",
      "mechanism": "string",
      "source_layer": "string",
      "root_cause": "string",
      "evidence_refs": ["file:line"],
      "confidence": 0.0,
      "recommended_fix": "string"
    }
  ],
  "ordered_fix_plan": [
    { "order": 1, "goal": "string", "why_now": "string", "expected_effect": "string" }
  ]
}
```

## 相关 Skill

- `agent-introspection-debugging` — 调试 agent 运行时故障（循环、超时、状态错误）
- `agent-eval` — 横向对比 agent 性能基准
- `security-review` — 代码和配置安全审计
- `autonomous-agent-harness` — 设置自主 agent 运行
- `agent-harness-construction` — 从头构建 agent 框架

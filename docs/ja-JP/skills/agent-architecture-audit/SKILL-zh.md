---
name: agent-architecture-audit
description: 针对代理和 LLM 应用程序的全栈诊断。对 12 层代理堆栈中的包装回归、记忆污染、工具纪律失败、隐藏修复循环和渲染损坏进行审计。按严重程度排序生成发现项和代码优先的修复方案。对于构建代理应用程序、自主循环或利用 LLM 功能的开发人员来说必不可少。
origin: oh-my-agent-check
tools: Read, Write, Edit, Bash, Grep, Glob
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 代理架构审计 (Agent Architecture Audit)

为那些将故障隐藏在包装层、陈旧记忆、重试循环以及传输/渲染变异背后的代理系统设计的诊断工作流。

## 使用时机 (When to Use)

**必须使用时:**
- 在生产环境发布代理或 LLM 驱动的应用程序之前
- 在发布包含工具调用、记忆或多阶段工作流的功能之前
- 在添加包装层后代理行为出现退化时
- 当用户报告"代理变差了"或"工具不稳定"时
- 当同一模型在 Playground 中正常工作但在包装器内出现故障时
- 当花费超过 15 分钟调试代理行为却未找到根本原因时

**尤其重要的情况:**
- 添加了新的提示层、工具定义或记忆系统时
- 系统中不同的代理行为不一致时
- 昨天还正常的模型今天开始产生幻觉时
- 怀疑存在静默变异响应的隐藏修复/重试循环时

**不应使用的情况:**
- 一般代码调试 — 使用 `agent-introspection-debugging`
- 代码审查 — 使用语言特定的审查代理
- 安全扫描 — 使用 `security-review` 或 `security-review/scan`
- 代理性能基准测试 — 使用 `agent-eval`
- 创建新功能 — 使用适当的工作流技能

## 12 层堆栈 (12-Layer Stack)

所有代理系统都拥有这些层。每一层都可能破坏回答：

| # | 层 (Layer) | 可能出现的问题 |
|---|------------|----------------|
| 1 | 系统提示 (System Prompt) | 指令冲突、提示膨胀 |
| 2 | 会话历史 (Session History) | 前一轮的陈旧上下文注入 |
| 3 | 长期记忆 (Long-term Memory) | 会话间污染、旧话题混入新对话 |
| 4 | 蒸馏 (Distillation) | 压缩后的工件作为伪事实重新注入 |
| 5 | 主动召回 (Active Recall) | 浪费上下文的冗余再摘要层 |
| 6 | 工具选择 (Tool Selection) | 错误的工具路由、模型跳过所需工具 |
| 7 | 工具执行 (Tool Execution) | 幻觉式执行 — 声称已调用但实际上并未调用 |
| 8 | 工具解释 (Tool Interpretation) | 误读或忽略工具输出 |
| 9 | 回答格式化 (Answer Formatting) | 最终响应中的格式损坏 |
| 10 | 平台渲染 (Platform Rendering) | 传输层变异（UI、API、CLI 变异有效回答） |
| 11 | 隐藏修复循环 (Hidden Repair Loop) | 静默的回退/重试代理执行第二次 LLM 传递 |
| 12 | 持久化 (Persistence) | 过期的状态或缓存的工件被重复用作实时证据 |

## 常见故障模式 (Common Failure Patterns)

### 1. 包装回归 (Wrapper Regression)

基础模型生成正确的回答，但包装层使其恶化。

**症状:**
- 在 Playground 或直接 API 调用中正常工作，但在代理内部出现故障
- 添加新的提示层后，现有行为出现退化
- 代理表现自信，但自信地给出了错误答案
- "上次更新之前还是好的"

### 2. 记忆污染 (Memory Contamination)

通过历史、记忆检索或蒸馏，旧话题泄漏到新对话中。

**症状:**
- 代理提起无关的过去话题
- 用户的修正无法持久（旧记忆覆盖新记忆）
- 同一会话中的工件作为伪事实被重新注入
- 记忆无限增长，随时间推移回答质量下降

### 3. 工具纪律失败 (Tool Discipline Failure)

工具仅在提示中声明，但未在代码中强制实施。模型跳过这些工具或幻觉式执行。

**症状:**
- 提示中写明"务必使用工具 X"，但模型不调用就直接回答
- 工具结果看似正确，但实际上并未执行
- 不同工具争夺同一职责
- 模型在不该用的时候使用工具，或在该用的时候跳过工具

### 4. 渲染/传输损坏 (Rendering/Transport Corruption)

代理的内部回答是正确的，但平台层在传输过程中将其变异。

**症状:**
- 日志显示正确的回答，但用户看到损坏的输出
- Markdown 渲染、JSON 解析或流式片段破坏了有效的响应
- 隐藏的回退代理在交付前静默替换回答
- 输出在终端和 UI 中显示不同

### 5. 隐藏代理层 (Hidden Agent Layers)

在没有明确契约的情况下运行静默修复、重试、摘要或召回代理。

**症状:**
- 内部生成与用户交付之间的输出发生变化
- "自动修复"循环在用户不知情的情况下执行第二次 LLM 传递
- 多个代理在没有协调的情况下修正同一输出
- 回答被不可见的层"打磨"或"修正"

## 审计工作流 (Audit Workflow)

### 阶段 1: 范围界定 (Phase 1: Scope)

定义审计对象：

- **目标系统** — 哪个代理应用程序？
- **入口点** — 用户如何与之交互？
- **模型堆栈** — 使用哪些 LLM 和提供商？
- **症状** — 用户报告了什么？
- **时间窗口** — 问题何时开始？
- **待审计层** — 12 层中哪些适用？

### 阶段 2: 证据收集 (Phase 2: Evidence Collection)

从代码库收集证据：

- **源代码** — 代理循环、工具路由器、记忆接收、提示组装
- **日志** — 历史会话追踪、工具调用记录
- **配置** — 提示模板、工具模式、提供商设置
- **记忆文件** — SOP、知识库、会话归档

使用 `rg` 搜索反模式：

```bash
# 仅在提示文本中声明而未在代码中强制的工具要求
rg "must.*tool|必须.*工具|required.*call" --type md

# 无验证的工具执行
rg "tool_call|toolCall|tool_use" --type py --type ts

# 主代理循环之外的隐藏 LLM 调用
rg "completion|chat\.create|messages\.create|llm\.invoke"

# 无用户修正优先级的记忆接收
rg "memory.*admit|long.*term.*update|persist.*memory" --type py --type ts

# 执行额外 LLM 调用的回退循环
rg "fallback|retry.*llm|repair.*prompt|re-?prompt" --type py --type ts

# 静默输出变异
rg "mutate|rewrite.*response|transform.*output|shap" --type py --type ts
```

### 阶段 3: 故障映射 (Phase 3: Failure Mapping)

针对每个发现项进行文档记录：

- **症状** — 用户看到的现象
- **机制** — 包装器导致问题的方式
- **来源层** — 属于 12 层中的哪一层
- **根本原因** — 最深层的成因
- **证据** — 文件:行 或 日志:行 的引用
- **置信度** — 0.0 到 1.0

### 阶段 4: 修复策略 (Phase 4: Fix Strategy)

默认修复顺序（代码优先，而非提示优先）：

1. **工具要求的代码门控** — 在代码中而非仅在提示文本中强制实施
2. **删除或缩减隐藏修复代理** — 通过契约使回退行为显式化
3. **减少上下文重复** — 提示、历史、记忆、蒸馏中的重复信息
4. **严格化记忆接收** — 用户修正 > 代理断言
5. **严格化蒸馏触发器** — 不应压缩的内容不予压缩
6. **减少渲染变异** — 直通传输，不进行转换
7. **迁移到类型化 JSON 信封** — 结构化的内部流，而非自由形式的散文

## 严重程度模型 (Severity Model)

| 级别 | 含义 | 操作 |
|-------|---------|--------|
| `critical` | 代理能够自信地生成错误的操作行为 | 下次发布前修复 |
| `high` | 代理频繁降低准确性或稳定性 | 当前迭代中修复 |
| `medium` | 准确性通常保持，但输出脆弱或浪费资源 | 下一周期规划 |
| `low` | 主要是外观或可维护性问题 | 进入待办列表 |

## 输出格式 (Output Format)

按以下顺序向用户呈现发现项：

1. **按严重程度排序的发现项**（最重要的优先）
2. **架构诊断**（哪些层损坏了什么以及原因）
3. **优先级修复计划**（代码优先，而非提示优先）

不要以奉承或摘要开头。如果系统已损坏，直接指出。

## 快速诊断问题 (Quick Diagnostic Questions)

审计代理系统时，回答以下问题：

| # | 问题 | 回答"是" → |
|---|----------|----------|
| 1 | 模型能否跳过所需工具直接回答？ | 工具未进行代码门控 |
| 2 | 旧对话内容是否出现在新对话轮次中？ | 记忆污染 |
| 3 | 相同信息是否同时存在于系统提示、记忆和历史中？ | 上下文重复 |
| 4 | 平台是否在交付前执行第二次 LLM 传递？ | 隐藏修复循环 |
| 5 | 内部生成与用户交付的输出是否不同？ | 渲染损坏 |
| 6 | "务必使用工具 X"的规则是否仅限于提示文本？ | 工具纪律失败 |
| 7 | 代理自身的独白能否成为持久记忆？ | 记忆中毒 (Memory Poisoning) |

## 应避免的反模式 (Anti-patterns to Avoid)

- 在否认包装层回归之前不要责备模型。
- 不要在没有显示污染路径的情况下责备记忆。
- 不要让当前的干净状态抹去被污染的过去事件。
- 不要将 Markdown 散文视为可靠的内部协议。
- 不要接受提示文本中的"务必使用工具"，而代码并未强制实施。
- 保持发现项直接、基于证据、并按严重程度排序。

## 报告模式 (Report Schema)

审计应生成遵循以下形状的结构化报告：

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

## 相关技能 (Related Skills)

- `agent-introspection-debugging` — 调试代理运行时故障（循环、超时、状态错误）
- `agent-eval` — 代理性能的对照基准测试
- `security-review` — 代码和配置的安全审计
- `autonomous-agent-harness` — 自主代理操作的设置
- `agent-harness-construction` — 从零开始构建代理框架

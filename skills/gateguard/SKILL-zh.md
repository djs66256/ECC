---
name: gateguard
description: 事实强制门控（Fact-Forcing Gate），在允许编辑/写入/Bash（含 MultiEdit）操作之前，阻断操作并要求进行具体调查（导入关系、数据模式、用户指令）。与无门控的 Agent 相比，可测量地将输出质量提升 +2.25 分。
metadata:
  origin: community
translated_from: gateguard/SKILL.md
translated_at: 2026-06-22
---

# GateGuard — 事实强制操作前门控（Fact-Forcing Pre-Action Gate）

一个 PreToolUse 钩子（PreToolUse hook），强制 Claude 在编辑之前进行调查。它不依赖自我评估（"你确定吗？"），而是要求提供具体事实。调查这一行为本身就能带来自我评估永远无法达成的认知。

## 何时启用

- 在文件编辑会影响多个模块的任何代码库上工作
- 项目包含具有特定模式（schema）或日期格式的数据文件
- 团队要求 AI 生成的代码必须匹配现有模式（pattern）
- 任何 Claude 倾向于猜测而非调查的工作流

## 核心概念

大语言模型（LLM）的自我评估不起作用。问"你是否违反了任何策略？"答案永远是"否"。这一点已通过实验验证。

但是，问"列出所有导入此模块的文件"会迫使 LLM 运行 Grep 和 Read。调查本身创造出的上下文会改变输出结果。

**三阶段门控（Three-stage gate）：**

```
1. DENY  — 阻止第一次 Edit/Write/Bash 尝试
2. FORCE — 明确告知模型需要收集哪些事实
3. ALLOW — 在事实呈现后允许重试
```

没有竞品能同时做到这三步。大多数只停留在拒绝阶段。

## 证据

两次独立的 A/B 测试，使用相同的 Agent 和相同的任务：

| 任务 | 有门控 | 无门控 | 差距 |
| --- | --- | --- | --- |
| 分析模块 | 8.0/10 | 6.5/10 | +1.5 |
| Webhook 验证器 | 10.0/10 | 7.0/10 | +3.0 |
| **平均** | **9.0** | **6.75** | **+2.25** |

两个 Agent 都能生成可运行且通过测试的代码。区别在于设计深度。

## 门控类型

### Edit / MultiEdit 门控（每个文件首次编辑）

MultiEdit 的处理方式相同——批量中的每个文件都会被单独门控。

```
Before editing {file_path}, present these facts:

1. List ALL files that import/require this file (use Grep)
2. List the public functions/classes affected by this change
3. If this file reads/writes data files, show field names, structure,
   and date format (use redacted or synthetic values, not raw production data)
4. Quote the user's current instruction verbatim
```

### Write 门控（首次创建新文件）

```
Before creating {file_path}, present these facts:

1. Name the file(s) and line(s) that will call this new file
2. Confirm no existing file serves the same purpose (use Glob)
3. If this file reads/writes data files, show field names, structure,
   and date format (use redacted or synthetic values, not raw production data)
4. Quote the user's current instruction verbatim
```

### 破坏性 Bash 门控（每次破坏性命令）

触发条件：`rm -rf`、`git reset --hard`、`git push --force`、`drop table` 等。

```
1. List all files/data this command will modify or delete
2. Write a one-line rollback procedure
3. Quote the user's current instruction verbatim
```

### 常规 Bash 门控（每个会话一次）

```
1. The current user request in one sentence
2. What this specific command verifies or produces
```

## 快速开始

### 方式 A：使用 ECC 钩子（零安装）

位于 `scripts/hooks/gateguard-fact-force.js` 的钩子已包含在此插件中。通过 hooks.json 启用它。

如果 GateGuard 阻塞了设置或修复工作，请以 `ECC_GATEGUARD=off` 启动会话。对于钩子级别的控制，可继续使用 `ECC_DISABLED_HOOKS` 并指定 GateGuard 钩子 ID。

在长时间会话中，仅前 `GATEGUARD_FACT_FORCE_FULL_DENIALS` 次事实强制拒绝（默认 3 次）会发出完整的四项事实阻断；之后的拒绝会被压缩为一条包含拒绝序数的单行内容，从而避免近乎相同的阻断块在上下文窗口中累积并加剧模型重复循环（参见 #2142）。在呈现事实后重试同一文件或命令不会再次触发门控。

### 方式 B：带配置的完整包

```bash
pip install gateguard-ai
gateguard init
```

这将添加 `.gateguard.yml` 用于每个项目的配置（自定义消息、忽略路径、门控开关）。

## 反模式（Anti-Patterns）

- **不要用自我评估替代。** "你确定吗？"永远得到"确定。"这一点已通过实验验证。
- **不要跳过数据模式检查。** 两次 A/B 测试的 Agent 都假设了 ISO-8601 日期格式，而实际数据使用的是 `%Y/%m/%d %H:%M`。检查数据结构（使用脱敏值）可以防止整类 bug。
- **不要对每条 Bash 命令都进行门控。** 常规 Bash 门控每个会话仅触发一次。破坏性 Bash 门控每次都会触发。这种平衡既能避免拖慢速度，又能捕获真正的风险。

## 最佳实践

- 让门控自然触发。不要试图预先回答门控问题——调查本身才是提升质量的关键。
- 针对你的领域自定义门控消息。如果你的项目有特定约定，请将其添加到门控提示中。
- 使用 `.gateguard.yml` 忽略诸如 `.venv/`、`node_modules/`、`.git/` 等路径。

## 相关技能（Skills）

- `safety-guard` — 运行时安全检查（互补，不重叠）
- `code-reviewer` — 编辑后审查（GateGuard 是编辑前调查）

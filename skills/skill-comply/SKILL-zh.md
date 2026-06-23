---
name: skill-comply
description: 可视化技能、规则和代理定义是否实际被遵循——自动生成3种提示严格级别的情景，运行代理，分类行为序列，并报告带有完整工具调用时间线的合规率
metadata:
  origin: ECC
tools: Read, Bash
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# skill-comply：自动化合规度量

通过以下方式衡量编码代理（coding agent）是否实际遵循技能、规则或代理定义：
1. 从任何 .md 文件自动生成预期的行为序列（specs）
2. 自动生成提示严格度递减的情景（支持性 → 中性 → 竞争性）
3. 运行 `claude -p` 并通过 stream-json 捕获工具调用轨迹（tool call traces）
4. 使用 LLM（而非正则表达式）对工具调用进行分类，对照规范步骤
5. 确定性检查时间顺序（temporal ordering）
6. 生成包含规范、提示和时间线的自包含报告

## 支持的目标

- **技能**（`skills/*/SKILL.md`）：如 search-first 等工作流技能、TDD 指南
- **规则**（`rules/common/*.md`）：如 testing.md、security.md、git-workflow.md 等强制性规则
- **代理定义**（`agents/*.md`）：代理是否在预期时被调用（内部工作流验证尚不支持）

## 何时激活

- 用户运行 `/skill-comply <path>`
- 用户询问"这个规则是否真的在被遵循？"
- 在添加新规则/技能后，验证代理合规性
- 作为质量维护的一部分定期执行

## 用法

```bash
# Full run
uv run python -m scripts.run ~/.claude/rules/common/testing.md

# Dry run (no cost, spec + scenarios only)
uv run python -m scripts.run --dry-run ~/.claude/skills/search-first/SKILL.md

# Custom models
uv run python -m scripts.run --gen-model haiku --model sonnet <path>
```

## 关键概念：提示独立性

衡量即使提示未明确支持时，技能/规则是否仍被遵循。

## 报告内容

报告是自包含的，包括：
1. 预期的行为序列（自动生成的规范）
2. 情景提示（在每个严格级别下提出的要求）
3. 每个情景的合规分数
4. 带有 LLM 分类标签的工具调用时间线

### 高级（可选）

对于熟悉钩子的用户，报告还包括对合规性较低的步骤的钩子提升建议（hook promotion recommendations）。这是信息性的——主要价值在于合规性可见性本身。

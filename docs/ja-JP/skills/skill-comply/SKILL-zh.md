---
name: skill-comply
description: 可视化技能、规则和代理定义是否被实际遵循——自动生成三种提示词严格度级别的场景，执行代理、分类操作序列，并报告完整工具调用时间线的遵循率
origin: ECC
tools: Read, Bash
translated_from: SKILL.md
translated_at: 2026-06-21
---

# skill-comply：自动化的遵循度测量

通过以下方法测量编码代理是否实际遵循了技能（skill）、规则（rule）或代理（agent）定义：

1. 从任意 `.md` 文件自动生成期望的操作序列（规范）
2. 自动生成提示词严格度逐步降低的场景（支持的 → 中立的 → 对抗的）
3. 执行 `claude -p`，通过 stream-json 获取工具调用（tool call）追踪
4. 使用LLM（而非正则表达式）将工具调用分类到规范步骤
5. 确定性地验证时间顺序
6. 生成包含规范、提示词和时间线的自包含报告

## 支持的目标

* **技能**（`skills/*/SKILL.md`）：搜索优先、TDD指南等工作流技能
* **规则**（`rules/common/*.md`）：testing.md、security.md、git-workflow.md 等强制性规则
* **代理定义**（`agents/*.md`）：代理是否在预期场景中被调用（内部工作流验证暂不支持）

## 启动条件

* 用户执行 `/skill-comply <path>`
* 用户询问"这个规则真的被遵循了吗？"
* 添加新规则或技能后，确认代理的遵循情况
* 作为质量维护的一部分定期执行

## 使用方法

```bash
# 完整运行
uv run python -m scripts.run ~/.claude/rules/common/testing.md

# 试运行（无成本，仅生成规范和场景）
uv run python -m scripts.run --dry-run ~/.claude/skills/search-first/SKILL.md

# 自定义模型
uv run python -m scripts.run --gen-model haiku --model sonnet <path>
```

## 重要概念：提示词独立性

即使提示词没有明确支持，也测量技能或规则是否被遵循。

## 报告内容

报告是自包含的，包含以下内容：

1. 期望的操作序列（自动生成的规范）
2. 场景提示词（每个严格度级别的询问内容）
3. 每个场景的遵循度评分
4. 带有LLM分类标签的工具调用时间线

### 高级内容（可选）

对于熟悉钩子（hook）的用户，报告还包含针对遵循率较低的步骤的钩子增强建议。此为参考信息——主要价值在于遵循性本身的可视化。

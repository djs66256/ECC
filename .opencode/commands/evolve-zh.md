---
description: 分析本能并建议或生成演进后的结构
agent: everything-claude-code:build
translated_from: evolve.md
translated_at: 2026-06-21
---

# Evolve 命令 (Evolve Command)

在 continuous-learning-v2 中分析并演进本能：$ARGUMENTS

## 你的任务

运行以下命令：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" evolve $ARGUMENTS
```

如果 `CLAUDE_PLUGIN_ROOT` 不可用，则使用：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py evolve $ARGUMENTS
```

## 支持的参数（v2.1 版本）

- 无参数：仅进行分析
- `--generate`：同时在 `evolved/{skills,commands,agents}` 下生成文件

## 行为说明

- 使用项目级和全局本能进行分析。
- 显示从触发器和领域聚类中得出的技能/命令/代理候选项。
- 显示项目到全局的升级候选项。
- 使用 `--generate` 时，输出路径为：
  - 项目上下文：`~/.claude/homunculus/projects/<project-id>/evolved/`
  - 全局回退：`~/.claude/homunculus/evolved/`

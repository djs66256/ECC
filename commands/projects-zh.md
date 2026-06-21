---
name: projects
description: 列出已知项目及其 instinct 统计数据
command: true
translated_from: projects.md
translated_at: 2026-06-21
---

# Projects 命令

列出项目注册表中的条目以及每个项目在 continuous-learning-v2 中的 instinct（直觉）和 observation（观察）计数。

## 实现原理

使用插件根路径运行 instinct CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" projects
```

如果 `CLAUDE_PLUGIN_ROOT` 未设置（手动安装）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py projects
```

## 使用方法

```bash
/projects
```

## 操作说明

1. 读取 `~/.claude/homunculus/projects.json`
2. 对于每个项目，显示：
   - 项目名称（project name）、ID、根路径（root）、远程地址（remote）
   - 个人及继承的 instinct 计数
   - Observation 事件计数
   - 最后出现时间戳（last seen timestamp）
3. 同时显示全局 instinct 总计

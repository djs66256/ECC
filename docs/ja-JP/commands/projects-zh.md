---
name: projects
description: 列出已知项目及其本能统计数据
command: true
translated_from: projects.md
translated_at: 2026-06-21
---

# 项目命令

列出 continuous-learning-v2 的项目注册条目以及每个项目的本能/观察计数。

## 实现

使用插件根路径运行本能 CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" projects
```

或者当 `CLAUDE_PLUGIN_ROOT` 未设置时（手动安装）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py projects
```

## 使用方法

```bash
/projects
```

## 操作步骤

1. 读取 `~/.claude/homunculus/projects.json`
2. 对于每个项目显示以下内容：
   * 项目名称、ID、根目录、远程地址
   * 个人及继承的本能计数
   * 观察事件计数
   * 最后确认时间戳
3. 同时显示全局本能的总计

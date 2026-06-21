---
name: promote
description: 将项目作用域的 instinct 提升为全局作用域
command: true
translated_from: promote.md
translated_at: 2026-06-21
---

# 提升命令

将 continuous-learning-v2 的 instinct 从项目作用域提升到全局作用域。

## 实现

使用插件根路径运行 instinct CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" promote [instinct-id] [--force] [--dry-run]
```

或者当 `CLAUDE_PLUGIN_ROOT` 未设置时（手动安装）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py promote [instinct-id] [--force] [--dry-run]
```

## 使用方法

```bash
/promote                      # 自动检测提升候选
/promote --dry-run            # 预览自动提升候选
/promote --force              # 无需提示，提升所有符合条件的候选
/promote grep-before-edit     # 从当前项目中提升一个特定的 instinct
```

## 工作原理

1. 检测当前项目
2. 如果提供了 `instinct-id`，则仅提升该 instinct（如果存在于当前项目中）
3. 否则，检测满足以下条件的跨项目候选：
   - 至少存在于 2 个项目中
   - 满足可信度阈值
4. 将提升后的 instinct 以 `scope: global` 写入 `~/.claude/homunculus/instincts/personal/`

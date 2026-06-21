---
name: prune
description: 删除未被提升的、超过30天的待处理 instinct
command: true
translated_from: prune.md
translated_at: 2026-06-21
---

# 清理待处理 instinct

删除自动生成但未经过审核或提升的过期待处理 instinct。

## 实现

使用插件根路径运行 instinct CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" prune
```

或者当 `CLAUDE_PLUGIN_ROOT` 未设置时（手动安装）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py prune
```

## 使用方法

```
/prune                    # 删除超过30天的 instinct
/prune --max-age 60      # 自定义过期阈值（天数）
/prune --dry-run         # 预览但不删除
```

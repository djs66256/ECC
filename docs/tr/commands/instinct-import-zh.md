---
name: instinct-import
description: 从文件或 URL 将 instinct (直觉/本能) 导入到项目或全局作用域
command: true
translated_from: instinct-import.md
translated_at: 2026-06-22
---

# Instinct Import 命令

## 使用方式

使用插件根路径调用 instinct CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" import <file-or-url> [--dry-run] [--force] [--min-confidence 0.7] [--scope project|global]
```

如果 `CLAUDE_PLUGIN_ROOT` 未设置（手动安装时）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py import <file-or-url>
```

从本地文件路径或 HTTP(S) URL 导入 instinct。

## 用法

```
/instinct-import team-instincts.yaml
/instinct-import https://raw.githubusercontent.com/org/repo/main/instincts.yaml
/instinct-import team-instincts.yaml --dry-run
/instinct-import team-instincts.yaml --scope global --force
```

## 操作步骤

1. 获取 instinct 文件（本地路径或 URL）
2. 验证并解析格式
3. 检查与现有 instinct 的重复情况
4. 合并或添加新的 instinct
5. 将 instinct 保存到 inherited (继承) 目录：
   - 项目作用域 (project scope)：`~/.claude/homunculus/projects/<project-id>/instincts/inherited/`
   - 全局作用域 (global scope)：`~/.claude/homunculus/instincts/inherited/`

## 导入过程

```
 Importing instincts from: team-instincts.yaml
================================================

Found 12 instincts to import.

Analyzing conflicts...

## New Instincts (8)
These will be added:
  ✓ use-zod-validation (confidence: 0.7)
  ✓ prefer-named-exports (confidence: 0.65)
  ✓ test-async-functions (confidence: 0.8)
  ...

## Duplicate Instincts (3)
Already have similar instincts:
  WARNING: prefer-functional-style
     Local: 0.8 confidence, 12 observations
     Import: 0.7 confidence
     → Keep local (higher confidence)

  WARNING: test-first-workflow
     Local: 0.75 confidence
     Import: 0.9 confidence
     → Update to import (higher confidence)

Import 8 new, update 1?
```

## 合并行为

导入具有现有 ID 的 instinct 时：
- 置信度 (confidence) 更高的导入将成为更新候选
- 置信度相等或更低的导入将被跳过
- 除非使用 `--force` (强制)，否则需要用户确认

## 来源追踪

导入的 instinct 会标记如下：

```yaml
source: inherited
scope: project
imported_from: "team-instincts.yaml"
project_id: "a1b2c3d4e5f6"
project_name: "my-project"
```

## 标志参数

- `--dry-run`：在导入前进行预览
- `--force`：跳过确认提示
- `--min-confidence <n>`：仅导入置信度 (confidence) 超过阈值的 instinct
- `--scope <project|global>`：选择目标作用域 (scope)（默认：`project`）

## 输出

导入完成后：

```
PASS: Import complete!

Added: 8 instincts
Updated: 1 instinct
Skipped: 3 instincts (equal/higher confidence already exists)

New instincts saved to: ~/.claude/homunculus/instincts/inherited/

Run /instinct-status to see all instincts.
```

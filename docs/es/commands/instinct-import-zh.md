---
name: instinct-import
description: 从文件或 URL 导入本能（instinct）到项目/全局范围
command: true
translated_from: instinct-import.md
translated_at: 2026-06-21
---

# Instinct Import 命令

## 实现

使用插件根路径运行本能 CLI：

```bash
python3 "${CLAUDE_PLUGIN_ROOT}/skills/continuous-learning-v2/scripts/instinct-cli.py" import <文件或URL> [--dry-run] [--force] [--min-confidence 0.7] [--scope project|global]
```

或者如果 `CLAUDE_PLUGIN_ROOT` 未配置（手动安装）：

```bash
python3 ~/.claude/skills/continuous-learning-v2/scripts/instinct-cli.py import <文件或URL>
```

从本地文件路径或 HTTP(S) URL 导入本能（instincts）。

## 用法

```
/instinct-import team-instincts.yaml
/instinct-import https://github.com/org/repo/instincts.yaml
/instinct-import team-instincts.yaml --dry-run
/instinct-import team-instincts.yaml --scope global --force
```

## 操作步骤

1. 获取本能文件（本地路径或 URL）
2. 解析并验证格式
3. 检查与现有本能的重复项
4. 合并或添加新的本能
5. 保存到继承本能目录：
   - 项目范围：`~/.claude/homunculus/projects/<project-id>/instincts/inherited/`
   - 全局范围：`~/.claude/homunculus/instincts/inherited/`

## 导入流程

```
 正在从以下位置导入本能：team-instincts.yaml
================================================

找到 12 个可导入的本能。

分析冲突中...

## 新本能 (8)
将添加以下内容：
  ✓ use-zod-validation (置信度: 0.7)
  ✓ prefer-named-exports (置信度: 0.65)
  ✓ test-async-functions (置信度: 0.8)
  ...

## 重复本能 (3)
已存在类似的本能：
  警告: prefer-functional-style
     本地: 置信度 0.8, 12 次观测
     导入: 置信度 0.7
     → 保留本地（置信度更高）

  警告: test-first-workflow
     本地: 置信度 0.75
     导入: 置信度 0.9
     → 更新为导入项（置信度更高）

是否导入 8 个新本能，更新 1 个？
```

## 合并行为

当导入具有现有 ID 的本能时：
- 置信度较高的导入项成为更新候选
- 置信度相同或较低的导入项被跳过
- 除非使用 `--force`，否则需要用户确认

## 来源跟踪

导入的本能会标记以下信息：
```yaml
source: inherited
scope: project
imported_from: "team-instincts.yaml"
project_id: "a1b2c3d4e5f6"
project_name: "my-project"
```

## 标志

- `--dry-run`: 预览而不实际导入
- `--force`: 跳过确认提示
- `--min-confidence <n>`: 仅导入超过阈值置信度的本能
- `--scope <project|global>`: 选择目标范围（默认：`project`）

## 输出

导入完成后：
```
导入完成！

已添加：8 个本能
已更新：1 个本能
已跳过：3 个本能（已存在相同或更高置信度）

新本能已保存至：~/.claude/homunculus/instincts/inherited/

运行 /instinct-status 查看所有本能。
```

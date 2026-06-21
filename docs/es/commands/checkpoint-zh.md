---
description: 在执行检查后创建、验证或列出工作流检查点（checkpoint）。
translated_from: checkpoint.md
translated_at: 2026-06-21
---

# Checkpoint 命令

在你的工作流中创建或验证一个检查点（checkpoint）。

## 使用方法

`/checkpoint [create|verify|list] [nombre]`

## 创建检查点

创建检查点时：

1. 运行 `/verify quick` 以确保当前状态是干净的
2. 使用检查点名称创建 git stash 或 commit
3. 在 `.claude/checkpoints.log` 中记录检查点：

```bash
echo "$(date +%Y-%m-%d-%H:%M) | $CHECKPOINT_NAME | $(git rev-parse --short HEAD)" >> .claude/checkpoints.log
```

4. 报告检查点已创建

## 验证检查点

在对照检查点进行验证时：

1. 从日志中读取检查点
2. 将当前状态与检查点进行比较：
   - 自检查点以来添加的文件
   - 自检查点以来修改的文件
   - 当前与之前通过的测试率
   - 当前与之前的覆盖率

3. 报告：
```
COMPARACIÓN DE CHECKPOINT: $NAME
============================
Archivos cambiados: X
Pruebas: +Y pasaron / -Z fallaron
Cobertura: +X% / -Y%
Build: [PASS/FAIL]
```

## 列出检查点

显示所有检查点，包含：
- 名称
- 时间戳
- Git SHA
- 状态（当前、落后、领先）

## 工作流

典型的检查点流程：

```
[Inicio] --> /checkpoint create "feature-start"
   |
[Implementar] --> /checkpoint create "core-done"
   |
[Probar] --> /checkpoint verify "core-done"
   |
[Refactorizar] --> /checkpoint create "refactor-done"
   |
[PR] --> /checkpoint verify "feature-start"
```

## 参数

$ARGUMENTS:
- `create <nombre>` - 创建命名检查点
- `verify <nombre>` - 对照命名检查点进行验证
- `list` - 显示所有检查点
- `clear` - 删除旧检查点（保留最近 5 个）

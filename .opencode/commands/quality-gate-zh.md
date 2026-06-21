---
translated_from: quality-gate.md
translated_at: 2026-06-21
---

# Quality Gate 命令

按需对文件或项目范围运行 ECC 质量流水线。

## 用法

`/quality-gate [path|.] [--fix] [--strict]`

- 默认目标：当前目录 (`.`)
- `--fix`：在已配置的情况下允许自动格式化/修复
- `--strict`：在支持的情况下对警告视为失败

## 流水线

1. 检测目标的语言/工具链。
2. 运行格式化检查。
3. 在可用时运行代码检查/类型检查。
4. 生成简洁的修复清单。

## 说明

本命令镜像 hook 的行为，但由操作员主动调用。

## 参数

$ARGUMENTS：
- `[path|.]` 可选的目标路径
- `--fix` 可选
- `--strict` 可选

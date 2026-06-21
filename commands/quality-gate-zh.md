---
description: 针对单个文件运行 ECC 格式化器质量门禁，并报告修复步骤。
translated_from: quality-gate.md
translated_at: 2026-06-21
---

# 质量门禁命令 (Quality Gate Command)

格式化器质量门禁的操作入口点，该门禁通常作为 `post:quality-gate` PostToolUse 钩子
（`scripts/hooks/quality-gate.js`）运行。

## 实际工作原理

该门禁是基于钩子输入驱动的单文件格式化器检查，而非通过 CLI 标志：

- 脚本从钩子的标准输入 JSON（`tool_input.file_path`）读取目标文件；它不接受路径参数。
- 行为切换通过环境变量控制：
  - `ECC_QUALITY_GATE_FIX=true` - 应用格式化修复而非仅检查
  - `ECC_QUALITY_GATE_STRICT=true` - 将格式化失败记录为门禁失败
- 按文件类型的覆盖范围：
  - `.ts/.tsx/.js/.jsx/.json/.md` - 使用 Biome `check` 或 Prettier `--check`，取决于项目配置（JS/TS 下的 Biome 在此处被跳过，因为 `post-edit-format` 已经运行了 `biome check --write`）
  - `.go` - `gofmt`
  - `.py` - `ruff format`
- 代码检查和类型检查不属于此门禁。请使用 `verification-loop`（验证循环）技能或语言验证技能来处理代码检查/类型检查/测试流程。

## 使用方法

要手动针对单个文件运行门禁，将钩子风格的 JSON 通过管道传入脚本（如果需要修复或严格行为，请先设置环境变量开关）：

```bash
echo '{"tool_input":{"file_path":"src/example.ts"}}' \
  | ECC_QUALITY_GATE_FIX=true node scripts/hooks/quality-gate.js
```

然后报告格式化器发现的问题和具体的修复步骤。

## 备注

钩子的配置位于 `hooks/hooks.json`（`post:quality-gate`，通过 `run-with-flags.js` 提供 `standard`/`strict` 配置）。

## 参数

$ARGUMENTS:

- `[path]` 可选的要检查的文件。脚本本身不接受 CLI 参数——当提供路径时，将其替换为上述标准输入 JSON 中的 `tool_input.file_path`，然后运行命令

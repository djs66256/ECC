---
translated_from: QWEN.md
translated_at: 2026-06-21
---

# Qwen CLI 配置

本目录包含 ECC 的 Qwen CLI 安装模板。

## 运行时位置

该仓库中的源 `.qwen/` 目录在执行以下命令时会被复制到用户的用户级 `~/.qwen/` 安装根目录：

```bash
./install.sh --target qwen --profile minimal
```

托管安装还会写入 `~/.qwen/ecc-install-state.json`，以便未来的 ECC 更新和卸载能够区分 ECC 拥有的文件与用户自有的 Qwen 配置。

## 安装覆盖范围

Qwen 目标安装与其他适配器 (harness adapter) 使用的相同托管清单模块：

- `rules/`
- `agents/`
- `commands/`
- `skills/`
- `mcp-configs/`

在 Qwen 的钩子/事件合约得到验证之前，钩子运行时文件有意不纳入 Qwen 的安装选择。

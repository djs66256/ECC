# Qwen CLI 适配器指南

ECC 可以将其管理的命令、代理（agent）、技能（skill）、规则（rule）和 MCP 配置安装到 Qwen CLI 的主目录中。

## 安装

在 ECC 仓库根目录下执行：

```bash
./install.sh --target qwen --profile minimal
```

在正式复制文件之前，预览更大的安装内容：

```bash
./install.sh --target qwen --profile full --dry-run
```

Qwen 适配器会将文件写入 `~/.qwen/`，并在 `~/.qwen/ecc-install-state.json` 中记录受管文件的所有权信息。

## 安装布局

受管安装可以填充以下目录结构：

```text
~/.qwen/
  QWEN.md
  agents/
  commands/
  mcp-configs/
  rules/
  skills/
  ecc-install-state.json
```

安装程序会保留规则的源目录布局，因此语言规则集会被放置在 `~/.qwen/rules/common/` 和 `~/.qwen/rules/typescript/` 等路径下。

## 更新

拉取 ECC 更新后，重新运行相同的安装命令即可。安装程序会利用 install-state 文件更新 ECC 管理的文件，而不会影响 `~/.qwen/` 中其他无关的用户文件。

## 卸载

请使用受管卸载方式，而非直接删除整个 Qwen 目录：

```bash
node scripts/uninstall.js --target qwen
```

该命令会移除 `~/.qwen/ecc-install-state.json` 中记录的文件，并保留 Qwen 的其他无关配置不变。

## 范围

此目标的范围有意比已废弃的 PR #1352 更窄。它将可维护的 Qwen 安装目标意图移植到当前的选择性安装器上，并在 Qwen 的钩子/事件契约得到确认之前，避免使用未经验证的钩子运行时声明。

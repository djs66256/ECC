---
translated_from: README.md
translated_at: 2026-06-22
---

**语言 (Language):** [English](../../README.md) | [Português (Brasil)](../pt-BR/README.md) | [简体中文](../../README.zh-CN.md) | [繁體中文](../zh-TW/README.md) | [日本語](../ja-JP/README.md) | [한국어](../ko-KR/README.md) | [Türkçe](../tr/README.md) | [Русский](../ru/README.md) | **Tiếng Việt** | [ไทย](../th/README.md) | [Deutsch](../de-DE/README.md)

# Everything Claude Code

![Everything Claude Code - AI agent harness 的高性能系统](../../assets/hero.png)

[![Stars](https://img.shields.io/github/stars/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/stargazers)
[![Forks](https://img.shields.io/github/forks/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/network/members)
[![Contributors](https://img.shields.io/github/contributors/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/graphs/contributors)
[![npm ecc-universal](https://img.shields.io/npm/dw/ecc-universal?label=ecc-universal%20weekly%20downloads&logo=npm)](https://www.npmjs.com/package/ecc-universal)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](../../LICENSE)

> **140K+ 星标 (Stars)** | **21K+ 复刻 (Forks)** | **170+ 贡献者 (Contributors)** | **12+ 语言生态系统** | **Anthropic Hackathon 获奖作品**

---

<div align="center">

**语言 / Language / 语言 / 語言 / Dil / Язык**

[English](../../README.md) | [Português (Brasil)](../pt-BR/README.md) | [简体中文](../../README.zh-CN.md) | [繁體中文](../zh-TW/README.md) | [日本語](../ja-JP/README.md) | [한국어](../ko-KR/README.md) | [Türkçe](../tr/README.md) | [Русский](../ru/README.md) | **Tiếng Việt** | [ไทย](../th/README.md) | [Deutsch](../de-DE/README.md)

</div>

---

**Everything Claude Code (ECC) 是一个面向 AI agent harness 的高性能优化系统。**

ECC 不仅仅是一套配置文件。该仓库为 Claude Code、Codex、Cursor、OpenCode、Gemini 及其他 agent harness 封装了 agents（代理）、skills（技能）、hooks（钩子）、rules（规则）、MCP 配置、选择性安装、安全检查以及运维工作流。

本越南语页面是一份精简的入门指南，基于 PR [#1322](https://github.com/affaan-m/everything-claude-code/pull/1322) 的社区贡献恢复而来，并已更新以匹配当前安装面貌。英文版 README 仍是最完整的标准参考源。

---

## 快速开始 (Quick Start)

### 选择唯一的安装路径

使用 Claude Code 时，大多数用户应从以下两条路径中**选择一条**：

- **推荐方案：** 安装 Claude Code 插件 (Plugin)，然后手动复制你真正需要的 `rules/` 目录。
- **使用手动安装程序 (Installer)**：如果你希望更精细的控制、希望避免使用插件，或者你的 Claude Code 无法解析自托管 marketplace。
- **不要叠加多种安装方式。** 最容易出错的配置是：先运行 `/plugin install`，然后再运行 `install.sh --profile full` 或 `npx ecc-install --profile full`。

如果你已经多次叠加安装并发现 skill/hook 重复，请参阅 [重置 / 卸载 ECC](#重置--卸载-ecc)。

### 安装 Claude Code 插件

```bash
# 添加 marketplace
/plugin marketplace add https://github.com/affaan-m/ECC

# 安装插件
/plugin install ecc@ecc
```

ECC 有三种不同的公开标识符：

- GitHub 仓库：`affaan-m/everything-claude-code`
- Claude marketplace 插件：`ecc@ecc`
- npm 包：`ecc-universal`

这些名称是有意不同的。Claude Code 插件使用 `ecc@ecc`；npm 仍然使用 `ecc-universal`。

### 按需复制规则 (Rules)

Claude Code 插件不会自动分发 `rules/`。如果你已通过插件安装，**不要**再运行完整的安装程序。请复制你需要的规则包：

```bash
git clone https://github.com/affaan-m/everything-claude-code.git
cd everything-claude-code

mkdir -p ~/.claude/rules/ecc
cp -R rules/common ~/.claude/rules/ecc/
cp -R rules/typescript ~/.claude/rules/ecc/
```

```powershell
git clone https://github.com/affaan-m/everything-claude-code.git
cd everything-claude-code

New-Item -ItemType Directory -Force -Path "$HOME/.claude/rules/ecc" | Out-Null
Copy-Item -Recurse rules/common "$HOME/.claude/rules/ecc/"
Copy-Item -Recurse rules/typescript "$HOME/.claude/rules/ecc/"
```

复制整个语言目录，例如 `rules/common` 或 `rules/golang`，而不是逐个复制单个文件。

### 不使用插件时的手动安装

只有在你故意跳过插件的情况下才使用此路径：

```bash
npm install
./install.sh --profile full
```

```powershell
npm install
.\install.ps1 --profile full
# 或
npx ecc-install --profile full
```

如果选择手动安装路径，到此为止。不要再运行 `/plugin install`。

### 低上下文 / 无钩子路径 (Low-Context / No Hooks)

如果你只需要 rules、agents、commands 和核心 workflow skills，请使用最小化 profile：

```bash
./install.sh --profile minimal --target claude
```

```powershell
.\install.ps1 --profile minimal --target claude
# 或
npx ecc-install --profile minimal --target claude
```

此 profile 故意不安装 `hooks-runtime`。

---

## 重置 / 卸载 ECC

如果 ECC 出现重复、过于侵入或行为异常，请不要再继续叠加安装。

- **插件路径：** 在 Claude Code 中卸载插件，然后删除你在 `~/.claude/rules/ecc/` 下手动复制的 rule 文件夹。
- **安装程序/CLI 路径：** 从仓库根目录，先预览：

```bash
node scripts/uninstall.js --dry-run
```

然后卸载 ECC 管理的文件：

```bash
node scripts/uninstall.js
```

你也可以使用生命周期包装器：

```bash
node scripts/ecc.js list-installed
node scripts/ecc.js doctor
node scripts/ecc.js repair
node scripts/ecc.js uninstall --dry-run
```

ECC 只删除其安装状态 (install-state) 中记录的文件，不会删除无关文件。

---

## 重要文档

- [英文版 README](../../README.md) — 最完整的标准参考源
- [Hermes 设置指南 (Hermes Setup)](../HERMES-SETUP.md)
- [v2.0.0-rc.1 发布说明](../releases/2.0.0-rc.1/release-notes.md)
- [跨 harness 架构 (Cross-Harness Architecture)](../architecture/cross-harness.md)
- [故障排除 (Troubleshooting)](../TROUBLESHOOTING.md)
- [Hook 错误解决方案 (Hook Bug Workarounds)](../hook-bug-workarounds.md)

---

## 试用

```bash
# 插件安装使用完整命名空间
/ecc:plan "Thêm xác thực người dùng"

# 手动安装使用短斜杠格式
# /plan "Thêm xác thực người dùng"

# 查看已安装的插件
/plugin list ecc@ecc
```

ECC 目前提供数十个 agent、200 多个 skill 以及用于不同 agent 工作流的传统命令 (legacy command) shim。请查看英文版 README 以获取最详细的列表和指南。

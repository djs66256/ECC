**语言:** [English](../../README.md) | [Português (Brasil)](../pt-BR/README.md) | [简体中文](../../README.zh-CN.md) | [繁體中文](../zh-TW/README.md) | [日本語](../ja-JP/README.md) | [한국어](../ko-KR/README.md) | [Türkçe](../tr/README.md) | [Русский](../ru/README.md) | [Tiếng Việt](../vi-VN/README.md) | **ไทย** | [Deutsch](../de-DE/README.md)

# Everything Claude Code

![Everything Claude Code -- 面向 AI agent harness 的效率增强系统](../../assets/hero.png)

[![Stars](https://img.shields.io/github/stars/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/stargazers)
[![Forks](https://img.shields.io/github/forks/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/network/members)
[![Contributors](https://img.shields.io/github/contributors/affaan-m/everything-claude-code?style=flat)](https://github.com/affaan-m/everything-claude-code/graphs/contributors)
[![npm ecc-universal](https://img.shields.io/npm/dw/ecc-universal?label=ecc-universal%20weekly%20downloads&logo=npm)](https://www.npmjs.com/package/ecc-universal)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](../../LICENSE)

> **182K+ Star** | **28K+ Fork** | **170+ 贡献者** | **12+ 编程语言生态系统** | **Anthropic 黑客松获奖项目**

---

<div align="center">

**语言 / Language / 语言 / 語言 / Dil / Язык / Ngôn ngữ**

[English](../../README.md) | [Português (Brasil)](../pt-BR/README.md) | [简体中文](../../README.zh-CN.md) | [繁體中文](../zh-TW/README.md) | [日本語](../ja-JP/README.md) | [한국어](../ko-KR/README.md) | [Türkçe](../tr/README.md) | [Русский](../ru/README.md) | [Tiếng Việt](../vi-VN/README.md) | **ไทย** | [Deutsch](../de-DE/README.md)

</div>

---

**Everything Claude Code（ECC）是一个面向 AI agent harness 的效率增强系统，源自 Anthropic 黑客松获奖项目。**

ECC 不仅仅是一组配置文件，而是一个完整的生态系统：技能 (skills)、直觉 (instincts)、内存管理 (memory optimization)、持续学习 (continuous learning)、安全扫描 (security scanning) 以及基于真实来源验证的开发流程 (research-first development)。所有这些都经过了 10 个多月实际产品开发中的真实使用检验。

跨 **Claude Code**、**Codex**、**Cursor**、**OpenCode**、**Gemini**、**Zed**、**GitHub Copilot** 及其他 AI agent harness 均可使用。

本页面是泰语版的快速入门指南。如需完整且始终最新的内容，请以 [英文版 README](../../README.md) 为准。

---

## 快速开始

### 选择一种安装方式

对于大多数 Claude Code 用户，请从以下两种方式中**选择一种**：

- **推荐：** 通过 Claude Code plugin 安装，然后手动复制你实际需要的 `rules/` 文件夹
- **使用手动安装程序 (manual installer)**：如果你需要更精细的控制，或者不想使用 plugin，或者你的 Claude Code 无法解析自托管的 marketplace
- **不要叠加安装多种方式** 最常见的问题是先运行了 `/plugin install`，然后又运行了 `install.sh --profile full` 或 `npx ecc-install --profile full`

如果你已经叠加安装并发现 skill/hook 重复，请查看 [重置 / 卸载 ECC](#重置--卸载-ecc)

### 通过 Claude Code plugin 安装

```bash
# 添加 marketplace
/plugin marketplace add https://github.com/affaan-m/ECC

# 安装 plugin
/plugin install ecc@ecc
```

ECC 在三个公共系统中拥有不同的名称：

- GitHub 仓库：`affaan-m/everything-claude-code`
- Claude marketplace plugin：`ecc@ecc`
- npm 包：`ecc-universal`

这些名称是故意不同的。Claude Code 上的 plugin 使用 `ecc@ecc`，而 npm 仍然使用 `ecc-universal`

### 复制额外的 rules 文件（可选）

Claude Code 的 plugin 不会自动安装 `rules/`。如果你通过 plugin 安装，**不要**再运行 full installer，而是只复制你需要的规则集：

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

请复制整个语言文件夹，例如 `rules/common` 或 `rules/golang`，而不是复制单个文件。

### 手动安装（不使用 plugin）

仅在你明确不想使用 plugin 时采用此方法：

```bash
npm install
./install.sh --profile full
```

```powershell
npm install
.\install.ps1 --profile full
# 或者
npx ecc-install --profile full
```

如果选择了手动方式，请到此为止，不要再运行 `/plugin install`。

### 低上下文 / 无 hooks 模式

如果你只需要 rules、agents、commands 和核心 workflow skills，请使用最小化 profile：

```bash
./install.sh --profile minimal --target claude
```

```powershell
.\install.ps1 --profile minimal --target claude
# 或者
npx ecc-install --profile minimal --target claude
```

此 profile 有意不安装 `hooks-runtime`

---

## 重置 / 卸载 ECC

如果 ECC 安装重叠、干扰系统或运行异常，不要再次叠加安装。

- **plugin 方式：** 从 Claude Code 中卸载 plugin，然后删除你手动复制的 `~/.claude/rules/ecc/` 规则文件夹
- **installer/CLI 方式：** 在仓库根目录下先预览：

```bash
node scripts/uninstall.js --dry-run
```

然后卸载 ECC 管理的文件：

```bash
node scripts/uninstall.js
```

或者使用 lifecycle wrapper：

```bash
node scripts/ecc.js list-installed
node scripts/ecc.js doctor
node scripts/ecc.js repair
node scripts/ecc.js uninstall --dry-run
```

ECC 只会删除其 install-state 中记录的文件，不会触碰其他文件。

---

## 主要指南

此处仅为源代码。以下指南提供完整详细信息：

| 指南 | 你将学到什么 |
|--------|-------------------------|
| **Shorthand Guide** | 安装、基础知识和理念 -- 请先阅读 |
| **Longform Guide** | Token 节省、内存持久化、评估 (evals)、并行化 |
| **Security Guide** | Agent 漏洞、沙箱 (sandboxing)、清理 (sanitization)、CVE、AgentShield |

| 主题 | 你将学到什么 |
|-------|-------------------------|
| Token 优化 (Token Optimization) | 模型选择、缩小 system prompt、后台进程 |
| 内存持久化 (Memory Persistence) | 跨会话自动保存/加载上下文 (context) 的 hooks |
| 持续学习 (Continuous Learning) | 从会话中自动提取模式 (pattern) 并生成为新 skill |
| 验证循环 (Verification Loops) | 检查点 (Checkpoint) 与持续评估 (continuous evals)、评分器类型、pass@k 指标 |
| 并行化 (Parallelization) | Git worktrees、级联方法 (cascade method)、实例扩缩时机 |
| 子代理编排 (Subagent Orchestration) | 上下文 (context) 问题、迭代检索 (retrieve) 模式 |

---

## 重要文档

- [英文版 README](../../README.md) -- 始终最新的主要数据源
- [Hermes 安装指南](../HERMES-SETUP.md)
- [v2.0.0-rc.1 发布说明](../releases/2.0.0-rc.1/release-notes.md)
- [跨 harness 架构](../architecture/cross-harness.md)
- [故障排除 (Troubleshooting)](../TROUBLESHOOTING.md)
- [Hook 错误规避](../hook-bug-workarounds.md)
- [Skill 开发指南](../SKILL-DEVELOPMENT-GUIDE.md)

---

## 尝试使用

```bash
# 通过 plugin 安装，使用完整命名空间
/ecc:plan "添加用户身份验证系统"

# 手动安装，可使用简短斜杠命令
# /plan "添加用户身份验证系统"

# 查看已安装的 plugin
/plugin list ecc@ecc
```

常用主要命令：

- `/tdd` -- 测试驱动开发 (Test-Driven Development) 工作流
- `/plan` -- 实现计划
- `/e2e` -- 生成并运行端到端测试 (E2E tests)
- `/code-review` -- 代码质量审查
- `/build-fix` -- 修复构建错误
- `/learn` -- 从会话中提取模式 (pattern)
- `/skill-create` -- 从 git 历史创建 skill

目前 ECC 拥有数十个 agent、200 多个 skill 以及用于各种工作流的 legacy command shim。查看完整列表和最新建议请参考 [英文版 README](../../README.md)

---

## 参与项目开发

欢迎贡献！完整指南请参见 [CONTRIBUTING.md](../../CONTRIBUTING.md)

当前需要贡献的领域：

- **Agents** -- 特定语言的 agent（Python、Go、Rust）、特定框架（Django、Rails、Laravel、Spring）、DevOps（Kubernetes、Terraform）、领域专家（机器学习、数据工程、移动开发）
- **Skills** -- 特定语言的最佳实践、框架模式、测试策略、架构指南
- **Hooks** -- 自动化、代码检查 (linting)、安全检查、验证、通知
- **Commands** -- 用于部署、测试、代码生成的斜杠命令 (slash command)
- **其他语言翻译** -- 查看 `docs/` 中的目录结构（例如 `docs/zh-CN`、`docs/ja-JP`、`docs/th`）

### 快速开始步骤

```bash
# 1. Fork 并克隆
gh repo fork affaan-m/everything-claude-code --clone
cd everything-claude-code

# 2. 创建分支
git checkout -b feat/my-contribution

# 3. 添加你的贡献（参见 CONTRIBUTING.md）

# 4. 本地测试
cp -r skills/my-skill ~/.claude/skills/

# 5. 提交 PR
git add . && git commit -m "feat: add my-skill" && git push -u origin feat/my-contribution
```

---

## 社区与支持

- [GitHub Discussions](https://github.com/affaan-m/everything-claude-code/discussions) -- 问答、作品展示
- [GitHub Sponsors](https://github.com/sponsors/affaan-m) -- 支持开源，起价 $5/月
- [ECC Pro](https://ecc.tools/pricing) -- 私有仓库 + GitHub App（$19/席位/月）
- [ECC Tools GitHub App](https://github.com/marketplace/ecc-tools) -- 安装、PR 审计、提供免费套餐

**OSS 永远免费。** 本仓库永久使用 MIT 许可。ECC Pro 是一个托管的 GitHub App，用于私有仓库。Sponsors 和 Pro 订阅用户支持着唯一的维护者能够每周在 7 个 harness 上持续交付。

---

## 许可协议

[MIT](../../LICENSE)

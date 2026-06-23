---
name: plankton-code-quality
description: "使用 Plankton 在写入时强制执行代码质量 —— 通过钩子在每次文件编辑时自动格式化、代码检查，并利用 Claude 进行修复。"
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: community
---

# Plankton 代码质量技能

Plankton（致谢：@alxfazio）集成参考，这是一个面向 Claude Code 的写入时代码质量强制系统。Plankton 通过 PostToolUse 钩子在每次文件编辑后运行格式化工具和检查器，然后派生出 Claude 子进程来修复 agent 未捕获的违规问题。

## 何时使用

- 你希望在每次文件编辑时（而非仅在提交时）进行自动格式化和代码检查
- 你需要防御 agent 修改检查工具配置以通过检查而非修复代码
- 你需要分层级模型路由来进行修复（Haiku 处理简单风格，Sonnet 处理逻辑，Opus 处理类型）
- 你使用多种语言（Python、TypeScript、Shell、YAML、JSON、TOML、Markdown、Dockerfile）

## 工作原理

### 三阶段架构

每当 Claude Code 编辑或写入文件时，Plankton 的 `multi_linter.sh` PostToolUse 钩子会运行：

```
Phase 1: Auto-Format (Silent)
├─ Runs formatters (ruff format, biome, shfmt, taplo, markdownlint)
├─ Fixes 40-50% of issues silently
└─ No output to main agent

Phase 2: Collect Violations (JSON)
├─ Runs linters and collects unfixable violations
├─ Returns structured JSON: {line, column, code, message, linter}
└─ Still no output to main agent

Phase 3: Delegate + Verify
├─ Spawns claude -p subprocess with violations JSON
├─ Routes to model tier based on violation complexity:
│   ├─ Haiku: formatting, imports, style (E/W/F codes) — 120s timeout
│   ├─ Sonnet: complexity, refactoring (C901, PLR codes) — 300s timeout
│   └─ Opus: type system, deep reasoning (unresolved-attribute) — 600s timeout
├─ Re-runs Phase 1+2 to verify fixes
└─ Exit 0 if clean, Exit 2 if violations remain (reported to main agent)
```

### 主 Agent 看到的内容

| 场景 | Agent 看到 | 钩子退出码 |
|----------|-----------|-----------|
| 无违规 | 无输出 | 0 |
| 子进程已全部修复 | 无输出 | 0 |
| 子进程处理后仍有违规 | `[hook] N violation(s) remain` | 2 |
| 建议（重复、旧工具） | `[hook:advisory] ...` | 0 |

主 agent 只看到子进程无法修复的问题。大多数质量问题都会被透明地解决。

### 配置保护（防御规则规避）

LLM 可能会修改 `.ruff.toml` 或 `biome.json` 来禁用规则，而非修复代码。Plankton 通过三层机制来阻止这种行为：

1. **PreToolUse 钩子** —— `protect_linter_configs.sh` 在所有检查工具配置被修改之前阻止编辑
2. **Stop 钩子** —— `stop_config_guardian.sh` 在会话结束时通过 `git diff` 检测配置更改
3. **受保护文件列表** —— `.ruff.toml`、`biome.json`、`.shellcheckrc`、`.yamllint`、`.hadolint.yaml` 等

### 包管理器强制

一个基于 Bash 的 PreToolUse 钩子会阻止旧版包管理器：

- `pip`、`pip3`、`poetry`、`pipenv` —— 已阻止（请使用 `uv`）
- `npm`、`yarn`、`pnpm` —— 已阻止（请使用 `bun`）
- 允许的例外：`npm audit`、`npm view`、`npm publish`

## 安装

### 快速开始

> **注意：** Plankton 需要从其仓库手动安装。安装前请审阅代码。

```bash
# Install core dependencies
brew install jaq ruff uv

# Install Python linters
uv sync --all-extras

# Start Claude Code — hooks activate automatically
claude
```

无需安装命令，无需插件配置。当你在 Plankton 目录下运行 Claude Code 时，`.claude/settings.json` 中的钩子会被自动加载。

### 按项目集成

要在你自己的项目中使用 Plankton 钩子：

1. 将 `.claude/hooks/` 目录复制到你的项目中
2. 复制 `.claude/settings.json` 钩子配置
3. 复制检查工具配置文件（`.ruff.toml`、`biome.json` 等）
4. 为你的语言安装相应的检查工具

### 语言特定依赖

| 语言 | 必需 | 可选 |
|----------|----------|----------|
| Python | `ruff`、`uv` | `ty`（类型）、`vulture`（死代码）、`bandit`（安全） |
| TypeScript/JS | `biome` | `oxlint`、`semgrep`、`knip`（死导出） |
| Shell | `shellcheck`、`shfmt` | — |
| YAML | `yamllint` | — |
| Markdown | `markdownlint-cli2` | — |
| Dockerfile | `hadolint`（>= 2.12.0） | — |
| TOML | `taplo` | — |
| JSON | `jaq` | — |

## 与 ECC 配合使用

### 互补，而非重叠

| 关注点 | ECC | Plankton |
|---------|-----|----------|
| 代码质量强制 | PostToolUse 钩子（Prettier、tsc） | PostToolUse 钩子（20+ 检查器 + 子进程修复） |
| 安全扫描 | AgentShield、security-reviewer agent | Bandit（Python）、Semgrep（TypeScript） |
| 配置保护 | — | PreToolUse 封锁 + Stop 钩子检测 |
| 包管理器 | 检测 + 安装 | 强制执行（阻止旧版包管理器） |
| CI 集成 | — | Git 预提交钩子 |
| 模型路由 | 手动（`/model opus`） | 自动（违规复杂度 → 层级） |

### 推荐组合

1. 安装 ECC 作为你的插件（agents、skills、commands、rules）
2. 添加 Plankton 钩子用于写入时代码质量强制
3. 使用 AgentShield 进行安全审计
4. 使用 ECC 的验证循环作为 PR 前的最终关卡

### 避免钩子冲突

如果同时运行 ECC 和 Plankton 钩子：
- ECC 的 Prettier 钩子与 Plankton 的 biome 格式化工具可能会在 JS/TS 文件上冲突
- 解决方法：使用 Plankton 时禁用 ECC 的 Prettier PostToolUse 钩子（Plankton 的 biome 更全面）
- 两者可以在不同文件类型上共存（ECC 处理 Plankton 未覆盖的内容）

## 配置参考

Plankton 的 `.claude/hooks/config.json` 控制所有行为：

```json
{
  "languages": {
    "python": true,
    "shell": true,
    "yaml": true,
    "json": true,
    "toml": true,
    "dockerfile": true,
    "markdown": true,
    "typescript": {
      "enabled": true,
      "js_runtime": "auto",
      "biome_nursery": "warn",
      "semgrep": true
    }
  },
  "phases": {
    "auto_format": true,
    "subprocess_delegation": true
  },
  "subprocess": {
    "tiers": {
      "haiku":  { "timeout": 120, "max_turns": 10 },
      "sonnet": { "timeout": 300, "max_turns": 10 },
      "opus":   { "timeout": 600, "max_turns": 15 }
    },
    "volume_threshold": 5
  }
}
```

**关键设置：**
- 禁用你不使用的语言以加速钩子
- `volume_threshold` —— 违规数超过此值时会自动升级到更高的模型层级
- `subprocess_delegation: false` —— 完全跳过阶段三（仅报告违规）

## 环境变量覆盖

| 变量 | 用途 |
|----------|---------|
| `HOOK_SKIP_SUBPROCESS=1` | 跳过阶段三，直接报告违规 |
| `HOOK_SUBPROCESS_TIMEOUT=N` | 覆盖层级超时时间 |
| `HOOK_DEBUG_MODEL=1` | 记录模型选择决策 |
| `HOOK_SKIP_PM=1` | 绕过包管理器强制 |

## 参考

- Plankton（致谢：@alxfazio）
- Plankton REFERENCE.md —— 完整架构文档（致谢：@alxfazio）
- Plankton SETUP.md —— 详细安装指南（致谢：@alxfazio）

## ECC v1.8 新增内容

### 可复制的钩子配置

设置严格的质量行为：

```bash
export ECC_HOOK_PROFILE=strict
export ECC_QUALITY_GATE_FIX=true
export ECC_QUALITY_GATE_STRICT=true
```

### 语言门控表

- TypeScript/JavaScript：首选 Biome，Prettier 作为后备
- Python：Ruff 格式化/检查
- Go：gofmt

### 配置篡改防护

在进行质量强制时，标记同一轮次中对配置文件的更改：

- `biome.json`、`.eslintrc*`、`prettier.config*`、`tsconfig.json`、`pyproject.toml`

如果配置被更改以压制违规，则需要在合并前进行显式审查。

### CI 集成模式

在 CI 中使用与本地钩子相同的命令：

1. 运行格式化检查
2. 运行代码检查/类型检查
3. 严格模式下快速失败
4. 发布修复摘要

### 健康指标

跟踪：
- 被门控标记的编辑次数
- 平均修复时间
- 按类别统计的重复违规
- 由于门控失败导致的合并阻塞

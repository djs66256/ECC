---
name: ecc-guide
description: 通过读取实际仓库文件来回答，引导用户了解 ECC 当前的 agents（代理）、skills（技能）、commands（命令）、hooks（钩子）、rules（规则）、安装配置（install profiles）以及项目新手引导（project onboarding）。
metadata:
  origin: community
translated_from: ecc-guide/SKILL.md
translated_at: 2026-06-22
---

# ECC 指南

当用户需要帮助理解、导航、安装或选择 Everything Claude Code 的各个部分时，使用此 skill（技能）。

## 何时使用

当用户出现以下情况时使用此 skill：

- 询问 ECC 包含哪些内容
- 需要帮助查找某个 skill、command（命令）、agent（代理）、hook（钩子）、rule（规则）或 install profile（安装配置）
- 刚开始接触本仓库，需要引导路径
- 询问"如何用 ECC 做 X？"
- 询问哪些 ECC 组件适合某个项目
- 需要了解 commands、skills、agents、hooks 和 rules 之间关系的简要说明
- 对安装路径、重复安装、重置/卸载或选择性安装选项感到困惑

## 核心原则

基于当前文件而非记忆来回答。ECC 变化很快，因此硬编码的目录数量、功能列表和安装说明会过时。

当 ECC 仓库可用时，在给出具体答案之前检查相关文件：

```bash
node scripts/ci/catalog.js --json
find skills -maxdepth 2 -name SKILL.md | sort
find commands -maxdepth 1 -name '*.md' | sort
find agents -maxdepth 1 -name '*.md' | sort
node scripts/install-plan.js --list-profiles
node scripts/install-plan.js --list-components --json
```

根据用户问题使用最小的读取范围。

## 仓库地图

- `README.md`：安装路径、卸载/重置指南、项目定位、常见问题
- `AGENTS.md`：贡献者指南和项目结构
- `agent.yaml`：导出的 gitagent 接口和命令列表
- `commands/`：受维护的斜杠命令兼容垫片
- `skills/*/SKILL.md`：可复用工作流和领域手册
- `agents/*.md`：委派的子代理角色提示
- `rules/`：语言和框架规则
- `hooks/README.md`、`hooks/hooks.json`、`scripts/hooks/`：钩子行为和安全门控
- `manifests/install-*.json`：选择性安装模块、组件、配置和目标支持
- `docs/`：框架指南、架构说明、翻译文档、发布文档

## 回答风格

先给出答案，再交代下一步行动。大多数用户不需要完整的目录清单。

良好的回答结构示例：

1. 用什么
2. 为什么适合
3. 要查看的具体文件或命令
4. 下一步要执行的一个命令或要问的一个问题

避免：

- 默认列出所有 skill 或 command
- 重复大段的 README 内容
- 在已有 skill-first 路径时推荐已退役的命令垫片
- 不做文件系统检查就断言某个组件存在
- 在受管安装程序支持目标的情况下，用手动复制命令替代安装指南

## 常见任务

### 新用户引导

提供简短菜单：

- 安装或重置 ECC
- 为项目选择合适的 skills
- 理解 commands 与 skills 的区别
- 检查 hooks 和安全行为
- 运行框架审计
- 查找特定工作流

有关安装/重置，请参考 `README.md`；有关项目特定的引导，请参考 `/project-init`。

### 功能发现

对于"做 X 应该用什么？"：

1. 搜索 `skills/`、`commands/` 和 `agents/`。
2. 优先使用 skills 作为主要工作流入口。
3. 仅在命令是受维护的兼容垫片，或用户明确想要斜杠命令行为时，才使用 commands。
4. 当需要委派时提及 agents。

有用的搜索命令：

```bash
rg -n "<query>" skills commands agents docs
find skills -maxdepth 2 -name SKILL.md | sort
```

### 安装指南

使用受管安装路径：

```bash
node scripts/install-plan.js --list-profiles
node scripts/install-plan.js --profile minimal --target claude --json
node scripts/install-apply.js --profile minimal --target claude --dry-run
```

针对特定 skill 的安装：

```bash
node scripts/install-plan.js --skills <skill-id> --target claude --json
node scripts/install-apply.js --skills <skill-id> --target claude --dry-run
```

警告用户不要叠加插件安装和完整的手动/配置文件安装，除非有意需要重复表面。

### 项目引导

当用户希望为目标仓库配置 ECC 时，使用 `/project-init`。预期流程是：

1. 从项目文件检测技术栈
2. 解析预演安装计划
3. 检查现有的 `CLAUDE.md` 和设置文件
4. 应用更改前征求同意
5. 保持生成的引导内容最小化且仅限于仓库

### 问题排查

首先询问目标框架和安装路径，然后检查：

- 插件安装元数据
- `.claude/`、`.cursor/`、`.codex/`、`.gemini/`、`.opencode/`、`.codebuddy/`、`.joycode/` 或 `.qwen/`
- `hooks/hooks.json`
- 安装状态文件
- 相关的 command/skill 文件

对于仓库健康检查，建议：

```bash
npm run harness:audit -- --format text
npm run observability:ready
npm test
```

## 输出模板

### 简短推荐

```text
Use <skill-or-command>. It fits because <reason>.

Canonical file: <path>
Verify with: <command>
Next: <one concrete action>
```

### 搜索结果

```text
Best matches:
- <path>: <why it matters>
- <path>: <why it matters>

Recommendation: <which one to use first and why>
```

### 安装计划摘要

```text
Detected: <stack evidence>
Target: <harness>
Plan: <profile/modules/skills>
Dry run: <command>
Would change: <paths>
Needs approval before apply: <yes/no>
```

## 相关入口

- `/project-init`：面向目标仓库的技术栈感知引导计划
- `/harness-audit`：确定性就绪评分卡
- `/skill-health`：skill 质量审查
- `/skill-create`：从本地 git 历史生成新 skill
- `/security-scan`：检查 Claude/OpenCode 配置安全性

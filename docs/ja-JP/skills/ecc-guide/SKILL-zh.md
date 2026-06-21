---
name: ecc-guide
description: 指导用户了解 ECC 当前的代理（Agent）、技能（Skill）、命令（Command）、钩子（Hook）、规则（Rule）、安装配置文件（Install Profile）以及项目入职（Project Onboarding）。引导用户先读取仓库的实时表面信息再作答。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# ECC Guide

当用户需要了解、导航、安装或选择 Everything Claude Code 的各个组件时，请使用此技能。

## 何时使用

当用户出现以下情况时使用此技能：

- 询问 ECC 包含哪些内容
- 希望帮助寻找某个技能、命令、代理、钩子、规则或安装配置文件
- 刚接触本仓库，需要引导路径
- 询问"如何用 ECC 做 X？"
- 询问哪些 ECC 组件适合某个项目
- 需要轻量级解释命令、技能、代理、钩子和规则之间的关系
- 对安装路径、重复安装、重置/卸载或选择性安装选项感到困惑

## 核心原则

依据当前文件作答，而非记忆。ECC 变化很快，硬编码的目录数量、功能列表和安装说明很快就会过时。

当 ECC 仓库可用时，先检查相关文件再给出具体回答：

```bash
node scripts/ci/catalog.js --json
find skills -maxdepth 2 -name SKILL.md | sort
find commands -maxdepth 1 -name '*.md' | sort
find agents -maxdepth 1 -name '*.md' | sort
node scripts/install-plan.js --list-profiles
node scripts/install-plan.js --list-components --json
```

使用解决用户问题所需的最小读取集合。

## 仓库地图

- `README.md`：安装路径、卸载/重置指南、公开定位、常见问题
- `AGENTS.md`：贡献者指南和项目结构
- `agent.yaml`：导出的 gitagent 表面信息和命令列表
- `commands/`：维护中的斜杠命令（Slash Command）兼容性垫片
- `skills/*/SKILL.md`：可复用的工作流和领域战术手册
- `agents/*.md`：委托子代理的角色提示词
- `rules/`：语言和框架规则
- `hooks/README.md`、`hooks/hooks.json`、`scripts/hooks/`：钩子行为和安防门控
- `manifests/install-*.json`：选择性安装模块、组件、配置文件及目标支持
- `docs/`：框架指南、架构说明、翻译文档、发布文档

## 回答风格

先给出答案，再给出下一步行动。大多数用户不需要完整的目录转储。

良好的首次回答结构：

1. 用什么
2. 为什么适合
3. 要检查的具体文件或命令
4. 一条后续命令或问题

需避免：

- 默认列出所有技能或命令
- 重复大段的 README 内容
- 在存在技能优先路径时推荐已废弃的命令垫片
- 不检查文件系统就断言某个组件存在
- 在托管安装程序支持目标的情况下，用手动复制命令替代安装指南

## 常见任务

### 新用户入职

提供一个简短菜单：

- 安装或重置 ECC
- 为项目挑选技能
- 理解命令与技能的区别
- 检查钩子和安全行为
- 运行框架审计
- 查找特定工作流

安装/重置请参考 `README.md`，项目特定入职请参考 `/project-init`。

### 功能发现

针对"做 X 应该用什么？"的问题：

1. 搜索 `skills/`、`commands/` 和 `agents/`。
2. 优先选择技能作为主要工作流表面。
3. 仅在命令是维护中的兼容性垫片或用户明确想要斜杠命令行为时使用命令。
4. 在需要委托时提及代理。

有用的搜索命令：

```bash
rg -n "<查询关键词>" skills commands agents docs
find skills -maxdepth 2 -name SKILL.md | sort
```

### 安装指南

使用托管安装路径：

```bash
node scripts/install-plan.js --list-profiles
node scripts/install-plan.js --profile minimal --target claude --json
node scripts/install-apply.js --profile minimal --target claude --dry-run
```

针对特定技能安装：

```bash
node scripts/install-plan.js --skills <技能ID> --target claude --json
node scripts/install-apply.js --skills <技能ID> --target claude --dry-run
```

提醒用户不要混合使用插件安装和完整的手动/配置文件安装，除非有意让表面信息重复。

### 项目入职

当用户希望为目标仓库配置 ECC 时，使用 `/project-init`。预期流程是：

1. 从项目文件中检测技术栈
2. 解析一个试运行（Dry-Run）安装计划
3. 检查现有的 `CLAUDE.md` 和设置文件
4. 应用变更前征求用户同意
5. 生成的指南保持精简且针对仓库

### 故障排查

先询问目标框架和安装路径，然后检查：

- 插件安装元数据
- `.claude/`、`.cursor/`、`.codex/`、`.gemini/`、`.opencode/`、`.codebuddy/`、`.joycode/` 或 `.qwen/`
- `hooks/hooks.json`
- 安装状态文件
- 相关的命令/技能文件

对于仓库健康检查，建议：

```bash
npm run harness:audit -- --format text
npm run observability:ready
npm test
```

## 输出模板

### 简短推荐

```text
使用 <技能或命令>。它适合是因为 <原因>。

标准文件：<路径>
验证方式：<命令>
下一步：<一条具体行动>
```

### 搜索结果

```text
最佳匹配：
- <路径>：<为什么重要>
- <路径>：<为什么重要>

推荐：<优先使用哪个及其原因>
```

### 安装计划摘要

```text
检测到：<技术栈证据>
目标：<框架>
计划：<配置文件/模块/技能>
试运行：<命令>
将变更：<路径>
应用前需批准：<是/否>
```

## 相关表面

- `/project-init`：针对目标仓库的感知技术栈的入职计划
- `/harness-audit`：确定性就绪评分卡
- `/skill-health`：技能质量审查
- `/skill-create`：从本地 git 历史生成新技能
- `/security-scan`：检查 Claude/OpenCode 配置安全性

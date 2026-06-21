---
description: 从当前仓库表面浏览 ECC 现有的 agents（代理）、skills（技能）、commands（命令）、hooks（钩子）、install profiles（安装配置）和文档。
translated_from: ecc-guide.md
translated_at: 2026-06-21
---

# /ecc-guide

使用此命令作为 Everything Claude Code 的对话式导航地图。它应帮助用户发现适合其任务的 ECC 表面，而无需倾倒整个 README 或过时的目录计数。

## 用法

```text
/ecc-guide
/ecc-guide setup
/ecc-guide skills
/ecc-guide commands
/ecc-guide hooks
/ecc-guide install
/ecc-guide find: <query>
/ecc-guide <feature-or-file-name>
```

## 操作规则

1. 在回答前，优先读取当前仓库文件（当检出可用时）。
2. 优先使用当前文件系统/目录数据，而非硬编码计数。
3. 第一次回答保持简短，然后提供具体的深入路径。
4. 引导用户查看规范文件，而非复制大段内容。
5. 不要编造不存在的 commands（命令）、skills（技能）、agents（代理）或 install profiles（安装配置）。

## 检查内容

使用以下文件作为规范地图：

- `README.md` 用于安装路径、重置/卸载指南和高层定位
- `AGENTS.md` 用于贡献者和项目结构指南
- `agent.yaml` 用于导出的 agent（代理）和 command（命令）表面
- `commands/` 用于维护的斜杠命令 shim 层
- `skills/*/SKILL.md` 用于可复用的 skill（技能）工作流
- `agents/*.md` 用于委派的 agent（代理）角色
- `hooks/README.md` 和 `hooks/hooks.json` 用于 hook（钩子）行为
- `manifests/install-*.json` 用于可选安装模块、组件和配置
- `scripts/ci/catalog.js --json` 用于在 ECC 内部运行时获取实时目录计数

## 回答模式

### 无参数

给出一个紧凑的菜单：

- setup 和 install
- 选择 skills（技能）
- command（命令）兼容性 shim 层
- agents（代理）与委派
- hooks（钩子）与安全性
- 安装故障排查
- 查找特定功能

然后询问用户下一步想做什么。

### 主题查找

对于诸如 `skills`、`commands`、`hooks`、`install` 或 `agents` 等主题：

1. 用 3-6 条要点总结当前表面。
2. 指向规范目录/文件。
3. 建议一个或两个可用于验证状态的命令。
4. 除非用户明确要求，否则避免完整的列举。

### 搜索模式

对于 `find: <query>`：

1. 使用 `rg` 搜索相关文件。
2. 按表面分组结果：skills（技能）、commands（命令）、agents（代理）、rules（规则）、docs（文档）、hooks（钩子）。
3. 优先返回最相关的匹配结果及其文件路径。
4. 为每个匹配结果推荐下一步操作。

### 功能查找

对于特定的功能名称：

1. 首先检查精确路径，例如 `skills/<name>/SKILL.md`、`commands/<name>.md` 和 `agents/<name>.md`。
2. 如果精确查找失败，使用 `rg` 搜索。
3. 解释该功能的用途、何时使用以及哪个文件是规范文件。
4. 仅在可能引起混淆时才提及相邻功能。

## 相关命令

- `/project-init` 用于为目标项目进行堆栈感知的 ECC 初始化
- `/harness-audit` 用于确定性的仓库就绪度评分
- `/skill-health` 用于 skill（技能）质量检查
- `/skill-create` 用于从本地 git 历史中提取新 skill（技能）
- `/security-scan` 用于 Claude/OpenCode 配置安全审查

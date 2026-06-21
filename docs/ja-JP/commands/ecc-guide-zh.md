---
description: 从实时仓库界面导航 ECC 当前的代理、技能、命令、钩子、安装配置文件和文档。
translated_from: ecc-guide.md
translated_at: 2026-06-21
---

# /ecc-guide

将此命令作为 Everything Claude Code 的交互式地图使用。帮助用户发现适合其任务的 ECC 界面，而无需转储完整的 README 或过时的目录数量。

## 使用方法

```text
/ecc-guide
/ecc-guide setup
/ecc-guide skills
/ecc-guide commands
/ecc-guide hooks
/ecc-guide install
/ecc-guide find: <クエリ>
/ecc-guide <機能名またはファイル名>
```

## 行为规则

1. 如果检出可用，请在回答前读取当前仓库文件。
2. 优先使用当前文件系统/目录数据，而非硬编码的计数。
3. 首次回答应简短，随后提供具体的深入路径。
4. 引导用户访问标准文件的链接，而非复制冗长的章节。
5. 不要编造不存在的命令、技能、代理或安装配置文件。

## 检查对象

使用以下文件作为标准地图：

- `README.md` — 安装路径、重置/卸载指南、高层定位
- `AGENTS.md` — 贡献者和项目结构指南
- `agent.yaml` — 导出的代理和命令界面
- `commands/` — 维护的斜杠命令兼容层
- `skills/*/SKILL.md` — 可复用的技能工作流
- `agents/*.md` — 委派的代理角色
- `hooks/README.md` 和 `hooks/hooks.json` — 钩子的行为
- `manifests/install-*.json` — 选择性安装模块、组件和配置文件
- `scripts/ci/catalog.js --json` — ECC 内部的实时目录计数

## 响应模式

### 无参数

展示简洁菜单：

- 设置与安装
- 技能选择
- 命令兼容层
- 代理与委派
- 钩子与安全性
- 安装故障排除
- 搜索特定功能

询问用户接下来想做什么。

### 主题搜索

对于 `skills`、`commands`、`hooks`、`install`、`agents` 等主题：

1. 用 3-6 个要点总结当前界面。
2. 指向标准目录/文件。
3. 建议 1-2 条可以验证状态的命令。
4. 除非用户要求，否则避免提供详尽列表。

### 搜索模式

对于 `find: <查询>`：

1. 使用 `rg` 搜索相关文件。
2. 按界面分组结果：技能、命令、代理、规则、文档、钩子。
3. 最匹配的结果优先返回，并附带文件路径。
4. 为每个匹配结果推荐后续操作。

### 功能搜索

对于特定功能名称：

1. 首先检查精确路径：`skills/<name>/SKILL.md`、`commands/<name>.md`、`agents/<name>.md`。
2. 如果精确搜索失败，使用 `rg` 搜索。
3. 说明该功能的行为、使用时机和标准文件。
4. 仅在有助于减少混淆时提及相邻功能。

## 相关命令

- `/project-init` — 支持技术栈的 ECC 入职引导
- `/harness-audit` — 确定性仓库就绪度评分
- `/skill-health` — 技能质量检查
- `/skill-create` — 从本地 git 历史提取新技能
- `/security-scan` — Claude/OpenCode 配置的安全审查

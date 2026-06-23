---
name: hermes-imports
description: 将本地 Hermes 操作器工作流转换为经过脱敏处理的 ECC skill 和发布包 (release-pack) 制品。在准备将 Hermes 工作流用于公开的 ECC 复用时使用，避免泄漏私有工作区状态、凭据或仅限本地的路径。
translated_from: SKILL.md
translated_at: 2026-06-22
metadata:
  origin: ECC
---

# Hermes 导入 (Hermes Imports)

当需要将一个重复使用的 Hermes 工作流转变为可在 ECC 中安全发布的内容时，使用本 skill。

Hermes 是操作器 shell (operator shell)。ECC 是可复用工作流层 (reusable workflow layer)。导入工作流时，应将稳定模式从 Hermes 迁移到 ECC，同时不迁移私有状态。

## 何时使用 (When To Use)

- 某个 Hermes 工作流已重复足够多次，变得可复用。
- 某个本地操作器提示词 (operator prompt) 应当成为公开的 ECC skill。
- 某个发布 (launch)、内容 (content)、研究 (research) 或工程 (engineering) 工作流需要经过脱敏处理的交接文档。
- 某个工作流中包含了在发布前必须移除的本地路径、凭据、个人数据集或私有账户名称。

## 导入规则 (Import Rules)

- 将本地路径转换为仓库相对路径 (repo-relative paths) 或占位符。
- 用角色标签（如 `operator`、`default profile`、`workspace owner`）替换真实的账户名称。
- 仅通过提供商名称描述凭据要求。
- 保持示例简洁且可操作。
- 不要发布原始的工作区导出文件、令牌 (tokens)、OAuth 文件、健康数据、CRM 数据或财务数据。
- 如果工作流依赖私有状态才能有意义，则将其保留在本地。

## 脱敏检查清单 (Sanitization Checklist)

在提交导入的工作流之前，扫描以下内容：

- 绝对路径，例如 `/Users/...`
- `~/.hermes` 路径（除非文档明确在解释本地配置）
- API 密钥、令牌、cookies、OAuth 文件或 bearer 字符串
- 电话号码、私人电子邮件地址和个人联系人图谱
- 尚未公开的客户名称、家族名称或账户名称
- 收入、健康或 CRM 详细信息
- 包含私有系统工具输出的原始日志

## 转换模式 (Conversion Pattern)

1. 识别可重复的操作器循环 (operator loop)。
2. 去除私有输入和输出。
3. 将本地路径重写为仓库相对路径示例。
4. 将一次性指令转换为 `何时使用 (When To Use)` 部分和简短流程。
5. 添加具体的输出要求。
6. 在提交 PR 之前运行一次密钥和本地路径扫描。

## 示例：发布交接 (Launch Handoff)

本地 Hermes 提示词：

```text
Read my local workspace files and finalize launch copy.
```

ECC 安全版本：

```text
Use the public release pack under docs/releases/<version>/.
Return one X thread, one LinkedIn post, one recording checklist, and the missing assets list.
```

## 示例：静默时段操作器任务 (Quiet-Hours Operator Job)

本地 Hermes 任务：

```text
Run my private inbox, finance, and content checks overnight.
```

ECC 安全版本：

```text
Describe the scheduler policy, the quiet-hours window, the escalation rules, and the categories of checks. Do not include private data sources or credentials.
```

## 输出约定 (Output Contract)

返回以下内容：

- 候选的 ECC skill 名称
- 经过脱敏处理的工作流摘要
- 所需的公开输入
- 已移除的私有输入
- 剩余风险
- 应创建或更新的文件

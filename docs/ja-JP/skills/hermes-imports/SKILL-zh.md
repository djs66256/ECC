---
name: hermes-imports
description: Hermes 数据导入、映射、转换及数据完整性验证。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Hermes Imports

当需要将重复的 Hermes 工作流转化为可安全交付到 ECC 的内容时，使用本技能。

Hermes 是操作员 Shell。ECC 是可复用的工作流层。导入操作应将稳定模式从 Hermes 迁移到 ECC，而不迁移私有状态。

## 何时使用

- 某个 Hermes 工作流已重复足够多次，值得复用时。
- 某个本地操作员提示应变为公开的 ECC 技能时。
- 某个发布、内容、研究或工程工作流需要经过脱敏处理的交接文档时。
- 某个工作流中提及了本地路径、凭据、个人数据集或在发布前必须移除的私有账户名称时。

## 导入规则

- 将本地路径转换为仓库相对路径或占位符。
- 将真实账户名称替换为角色标签，例如 `operator`（操作员）、`default profile`（默认配置文件）或 `workspace owner`（工作空间所有者）。
- 仅通过提供者名称描述凭据要求。
- 保持示例范围狭窄且可操作。
- 不得交付原始工作空间导出文件、令牌、OAuth 文件、健康数据、CRM 数据或财务数据。
- 如果工作流需要私有状态才能有意义，则将其保留在本地。

## 脱敏检查清单

在提交导入的工作流之前，扫描以下内容：

- 绝对路径，如 `/Users/...`
- `~/.hermes` 路径，除非文档明确说明本地设置
- API 密钥、令牌、cookies、OAuth 文件或 Bearer 字符串
- 电话号码、私人电子邮件地址以及个人联系人图谱
- 尚未公开的客户名称、姓氏或账户名称
- 收入、健康或 CRM 详细信息
- 包含来自私有系统的工具输出的原始日志

## 转换模式

1. 识别可重复的操作员循环。
2. 剥离私有输入和输出。
3. 将本地路径重写为仓库相对路径示例。
4. 将一次性指令转换为 `When To Use`（何时使用）部分和简短流程。
5. 添加具体的输出要求。
6. 在发起 PR 之前运行机密和本地路径扫描。

## 示例：发布交接

本地 Hermes 提示：

```text
Read my local workspace files and finalize launch copy.
```

ECC 安全版本：

```text
Use the public release pack under docs/releases/<version>/.
Return one X thread, one LinkedIn post, one recording checklist, and the missing assets list.
```

## 示例：静默时段操作员任务

本地 Hermes 任务：

```text
Run my private inbox, finance, and content checks overnight.
```

ECC 安全版本：

```text
Describe the scheduler policy, the quiet-hours window, the escalation rules, and the categories of checks. Do not include private data sources or credentials.
```

## 输出约定

返回：

- 候选 ECC 技能名称
- 脱敏后的工作流摘要
- 所需的公开输入
- 已移除的私有输入
- 剩余风险
- 应创建或更新的文件

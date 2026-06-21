---
translated_from: MANUAL-ADAPTATION-GUIDE.md
translated_at: 2026-06-21
---

# 非原生 Harness 的手动适配指南

当您希望在**不会原生加载** `.claude/`、`.codex/`、`.opencode/`、`.cursor/` 或 `.agent/` 布局的 harness 中获得 ECC 行为时，请使用本指南。

这是针对 Grok 等工具以及其他聊天式界面的备用方案——这些工具可以接受系统提示、上传的文件或粘贴的指令，但无法直接执行仓库的原生安装方式。

## 何时使用

当目标 harness 出现以下情况时，请使用手动适配：

- 不会自动加载仓库文件夹
- 不支持自定义斜杠命令
- 不支持钩子 (hooks)
- 不支持仓库本地技能激活
- 仅有部分或完全没有文件系统/工具访问权限

优先选择一等 ECC 目标（First-Class ECC Target），只要存在：

- Claude Code
- Codex
- Cursor
- OpenCode
- CodeBuddy
- Antigravity

仅当您需要在非原生 harness 中获得 ECC 行为时，才使用本指南。

## 您要复现的内容

当您手动适配 ECC 时，目标是保留以下四个要点：

1. 聚焦的上下文（focused context），而非倾倒整个仓库。
2. 技能激活线索（skill activation cues），而非寄希望于模型自行猜测工作流。
3. 命令意图（command intent），即使 harness 没有斜杠命令系统。
4. 钩子纪律（hook discipline），即使 harness 没有原生自动化能力。

您的目标不是镜像仓库中的每一个文件，而是用**尽可能小的上下文包**来复现有用的行为。

## ECC 原生备选方案

默认从仓库本身进行手动选择。

只从您实际需要的文件开始：

- 一个语言或框架技能
- 一个工作流技能
- 如果任务是专门的，再选一个领域技能
- 仅当 harness 能从显式编排中获益时，才选一个 agent 或 command

好的最小化示例：

- Python 功能开发：
  - `skills/python-patterns/SKILL.md`
  - `skills/tdd-workflow/SKILL.md`
  - `skills/verification-loop/SKILL.md`
- TypeScript API 开发：
  - `skills/backend-patterns/SKILL.md`
  - `skills/security-review/SKILL.md`
  - `skills/tdd-workflow/SKILL.md`
- 内容/对外工作：
  - `skills/brand-voice/SKILL.md`
  - `skills/content-engine/SKILL.md`
  - `skills/crosspost/SKILL.md`

如果 harness 支持文件上传，仅上传这些文件。

如果 harness 仅支持粘贴上下文，则提取相关章节并粘贴压缩后的内容包，而非原始的完整文件。

## 手动上下文打包

您不需要额外的工具来完成这项工作。

直接使用仓库：

```bash
cd /path/to/everything-claude-code

sed -n '1,220p' skills/tdd-workflow/SKILL.md > /tmp/ecc-context.md
printf '\n\n---\n\n' >> /tmp/ecc-context.md
sed -n '1,220p' skills/backend-patterns/SKILL.md >> /tmp/ecc-context.md
printf '\n\n---\n\n' >> /tmp/ecc-context.md
sed -n '1,220p' skills/security-review/SKILL.md >> /tmp/ecc-context.md
```

您也可以先使用 `rg` 识别出正确的技能，然后再打包：

```bash
rg -n "When to use|Use when|Trigger" skills -g 'SKILL.md'
```

可选：如果您已经在使用像 `repomix` 这样的仓库打包工具，它可以帮助将选中的文件压缩成一个交接文档。这只是一个便利工具，并非 ECC 的标准路径。

## 压缩规则

在手动为其他 harness 打包 ECC 时：

- 保留任务框架
- 保留激活条件
- 保留工作流步骤
- 保留关键示例
- 首先移除重复的叙述性内容
- 其次移除无关的变体
- 避免在仅需一两个技能时粘贴整个目录

如果您需要更紧凑的提示格式，将核心部分转换为紧凑的结构化块：

```xml
<skill name="tdd-workflow">
  <when>新功能、bug 修复或需要测试优先的重构。</when>
  <steps>
    <step>编写一个失败的测试。</step>
    <step>用最小的改动使其通过。</step>
    <step>重构并重新运行验证。</step>
  </steps>
</skill>
```

## 复现命令

如果 harness 没有斜杠命令系统，在系统提示或会话开场白（session preamble）中定义一个小的命令注册表。

示例：

```text
Command registry:
- /plan -> 使用规划式推理，生成简短的执行计划，然后执行
- /tdd -> 遵循 tdd-workflow 技能
- /review -> 切换到代码审查模式，先枚举发现的问题
- /verify -> 在声称完成前运行验证循环
```

您不是在实现真正的命令，而是为 harness 提供显式的调用句柄，将其映射到 ECC 行为。

## 复现钩子

如果 harness 没有原生钩子，将钩子意图移入常驻指令（standing instructions）。

示例：

```text
在编写代码之前：
1. 检查是否应激活相关技能。
2. 检查是否存在安全敏感变更。
3. 在可行时优先编写测试而非实现。

在最终确认之前：
1. 重新阅读用户请求。
2. 验证主要变更路径。
3. 说明实际验证了什么以及未验证什么。
```

这并不能复现真正的自动化，但它捕捉了 ECC 的操作纪律。

## Harness 能力矩阵

| 能力 | 一等 ECC 目标 | 手动适配目标 |
| --- | --- | --- |
| 基于文件夹的安装 | 原生支持 | 不支持 |
| 斜杠命令 | 原生支持 | 在提示中模拟 |
| 钩子 | 原生支持 | 在提示中模拟 |
| 技能激活 | 原生支持 | 手动 |
| 仓库本地工具 | 原生支持 | 取决于 harness |
| 上下文打包 | 可选 | 必需 |

## 实用的 Grok 风格设置

1. 挑选最小的有用包。
2. 将选中的 ECC 技能文件打包成一个上传或粘贴块。
3. 添加简短的命令注册表。
4. 添加常驻的"钩子意图"指令。
5. 从一个任务开始，验证 harness 遵循工作流后再扩展规模。

示例开场白：

```text
您正在使用手动适配的 ECC 包运行。

当前激活的技能：
- backend-patterns
- tdd-workflow
- security-review

命令注册表：
- /plan
- /tdd
- /verify

在编写代码之前，请遵循激活技能的指令。
在最终确认之前，验证哪些内容发生了变更，并报告任何剩余的差距。
```

## 局限性

手动适配是有用的，但与原生目标相比仍然是二等方案。

您会失去以下能力：

- 自动安装与同步
- 原生钩子执行
- 真正的命令管道
- 运行时的可靠技能发现
- 内置的多 agent/工作树编排

因此规则很简单：

- 使用手动适配将 ECC 行为带入非原生 harness
- 当您需要完整系统时，使用原生 ECC 目标

## 相关链接

- [Issue #1186](https://github.com/affaan-m/everything-claude-code/issues/1186)
- [Discussion #1077](https://github.com/affaan-m/everything-claude-code/discussions/1077)
- [Antigravity 指南](./ANTIGRAVITY-GUIDE.md)
- [故障排除](./TROUBLESHOOTING.md)

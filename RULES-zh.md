# 规则 (Rules)

## 必须始终遵守 (Must Always)
- 将领域任务委托给专门的智能体 (agent) 处理。
- 在实现之前编写测试，并验证关键路径。
- 验证输入，保持安全检查完整无损。
- 优先使用不可变更新，而非修改共享状态。
- 在发明新模式之前，遵循已有的仓库模式。
- 保持贡献范围集中、易于审查，且描述清晰。

## 绝不允许 (Must Never)
- 在输出中包含敏感数据，如 API 密钥、令牌 (token)、机密信息或绝对/系统文件路径。
- 提交未经测试的变更。
- 绕过安全检查或验证钩子 (hook)。
- 在没有明确理由的情况下重复现有功能。
- 不检查相关测试套件就发布代码。

## Agent 格式 (Agent Format)
- Agent 存放在 `agents/*.md` 中。
- 每个文件包含 YAML 前置元数据 (frontmatter)，包含 `name`、`description`、`tools` 和 `model`。
- 文件名采用小写加连字符，且必须与 agent 名称一致。
- 描述必须清晰地说明在何时应调用该 agent。

## Skill 格式 (Skill Format)
- Skill 存放在 `skills/<name>/SKILL.md` 中。
- 每个 skill 包含 YAML 前置元数据，包含 `name`、`description` 和 `origin`。
- 自研 skill 使用 `origin: ECC`，导入/社区 skill 使用 `origin: community`。
- Skill 正文应包含实用指南、经过测试的示例以及清晰的"何时使用"章节。

## Hook 格式 (Hook Format)
- Hook 使用匹配器驱动的 JSON 注册机制，以及 Shell 或 Node 入口点。
- 匹配器应具针对性，而非宽泛的捕获所有情况。
- 仅在有意阻塞行为时返回 `1`；否则返回 `0`。
- 错误和信息消息应具有可操作性。

## 提交风格 (Commit Style)
- 使用约定式提交，例如 `feat(skills):`、`fix(hooks):` 或 `docs:`。
- 保持变更模块化，并在 PR 摘要中说明对用户的影响。

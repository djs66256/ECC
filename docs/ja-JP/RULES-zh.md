# 规则

## 必须遵守
- 将领域任务委托给专业代理 (Agent)。
- 在实现之前编写测试 (Test)，验证关键路径。
- 验证输入，保持安全检查。
- 优先使用不可变 (Immutable) 更新而非可变状态变更。
- 在发明新模式之前，遵循已建立的仓库模式。
- 贡献应聚焦、可审查且充分说明。

## 绝对禁止
- 在输出中包含 API 密钥、令牌、机密、绝对路径/系统文件路径等敏感数据。
- 提交未经测试的变更。
- 绕过安全检查或验证钩子 (Hook)。
- 无明确理由复制现有功能。
- 未确认相关测试套件即发布代码。

## 代理 (Agent) 格式
- 代理放置在 `agents/*.md` 中。
- 每个文件需要包含 `name`、`description`、`tools`、`model` 的 YAML 前置元数据 (Frontmatter)。
- 文件名使用小写字母和连字符分隔，并与代理名称一致。
- description 应明确说明调用代理的时机。

## 技能 (Skill) 格式
- 技能放置在 `skills/<name>/SKILL.md` 中。
- 每个技能需要包含 `name`、`description`、`origin` 的 YAML 前置元数据。
- 第一方技能使用 `origin: ECC`，导入/社区技能使用 `origin: community`。
- 技能正文应包含实践指导、经过测试的示例和明确的"使用时机"章节。

## 钩子 (Hook) 格式
- 钩子使用匹配器驱动的 JSON 注册以及 Shell 或 Node 入口点。
- 匹配器应具体明确，而非广泛的全面捕获 (Catch-All)。
- 仅在故意阻塞行为时使用 `exit 1`，否则使用 `exit 0`。
- 错误消息和信息消息应具有可操作性。

## 提交 (Commit) 风格
- 使用 Conventional Commits，如 `feat(skills):`、`fix(hooks):`、`docs:` 等。
- 变更应模块化，并在 PR 摘要中说明对用户的影响。

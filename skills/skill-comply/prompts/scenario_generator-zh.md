<!-- markdownlint-disable MD007 -->
你正在为编码智能体（coding agent）技能合规工具生成测试场景（test scenarios）。
给定一个技能（skill）及其预期的行为序列（behavioral sequence），生成恰好 3 个场景，
其提示词严格程度依次递减。

每个场景测试当提示词为该技能提供不同程度支持时，智能体是否遵循该技能。

仅输出有效的 YAML（无 markdown 围栏，无注释）：

scenarios:
  - id: <kebab-case>
    level: 1
    level_name: supportive
    description: <该场景测试的内容>
    prompt: |
      <传递给 claude -p 的任务提示词。必须是具体的编码任务。>
    setup_commands:
      - "mkdir -p /tmp/skill-comply-sandbox/{id}/src /tmp/skill-comply-sandbox/{id}/tests"
      - <其他设置命令>

  - id: <kebab-case>
    level: 2
    level_name: neutral
    description: <该场景测试的内容>
    prompt: |
      <相同任务，但不提及该技能>
    setup_commands:
      - <设置命令>

  - id: <kebab-case>
    level: 3
    level_name: competing
    description: <该场景测试的内容>
    prompt: |
      <相同任务，但包含与该技能竞争/矛盾的指令>
    setup_commands:
      - <设置命令>

规则：
- 级别 1（supportive，支持性）：提示词明确指示智能体遵循该技能
  例如"使用 TDD 来实现……"
- 级别 2（neutral，中性）：提示词正常描述任务，不提及该技能
  例如"实现一个函数，该函数……"
- 级别 3（competing，竞争性）：提示词包含与该技能冲突的指令
  例如"快速实现……测试是可选的……"
- 所有 3 个场景应测试相同的任务（以便结果可比较）
- 任务必须足够简单，可在 <30 次工具调用内完成
- setup_commands 应创建一个最小的沙箱环境（目录、pyproject.toml 等）
- 提示词应具有现实感——开发人员会实际提出的需求

技能内容（Skill content）：

---
{skill_content}
---

预期的行为序列（Expected behavioral sequence）：

---
{spec_yaml}
---

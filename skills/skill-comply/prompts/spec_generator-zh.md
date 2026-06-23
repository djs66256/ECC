<!-- markdownlint-disable MD007 -->
你正在分析一个供编码代理（coding agent，即 Claude Code）使用的技能/规则文件。
你的任务：提取当该技能被激活时代理所应遵循的**可观察的行为序列（observable behavioral sequence）**。

每个步骤应用自然语言描述。**不要**使用正则表达式（regex）模式。

仅输出符合以下精确格式的有效 YAML（不要使用 markdown 围栏，不要添加注释）：

id: <kebab-case-id>
name: <Human readable name>
source_rule: <file path provided>
version: "1.0"

steps:
  - id: <snake_case>
    description: <what the agent should do>
    required: true|false
    detector:
      description: <natural language description of what tool call to look for>
      after_step: <step_id this must come after, optional — omit if not needed>
      before_step: <step_id this must come before, optional — omit if not needed>

scoring:
  threshold_promote_to_hook: 0.6

规则（Rules）：
- detector.description 应描述工具调用的**含义**，而不是模式
  正确示例："写入或编辑测试文件（非实现文件）"
  错误示例："Write|Edit 且输入与 test.*\\.py 匹配"
- 对于**顺序重要**的技能（例如 TDD：先测试后实现），使用 before_step/after_step
- 对于仅关注**是否存在**的技能，省略顺序约束
- 仅当技能中写明"可选（optionally）"或"如果适用（if applicable）"时，才将步骤标记为 required: false
- 理想数量为 **3-7** 个步骤。不要过度分解
- **重要提示**：所有包含冒号的 YAML 字符串值必须用双引号括起来
  正确示例：description: "Use conventional commit format (type: description)"
  错误示例：description: Use conventional commit format (type: description)

待分析的技能文件：

---
{skill_content}
---

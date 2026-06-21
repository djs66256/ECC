# 架构改进建议 (Architecture Improvement Recommendations)

本文档记录了 Everything Claude Code (ECC) 项目的架构级改进建议。从 Claude Code 编码架构师的角度出发，旨在提高可维护性、一致性和长期质量。

---

## 1. 文档与单一可信源 (Documentation and Single Source of Truth)

### 1.1 Agent / Command / Skill 数量同步

**问题：** `AGENTS.md` 声称"13 个 specialized agents、50+ skills、33 个 commands"，而仓库实际有 **16 个 agents**、**65+ skills** 和 **40 个 commands**。`README` 和其他文档也存在差异。这给贡献者和用户带来困惑。

**建议：**

- **单一可信源：** 从文件系统或小型清单（manifest）中推导数量（及可选的表格）。方案：
  - **方案 A：** 新增一个脚本（如 `scripts/ci/catalog.js`），扫描 `agents/*.md`、`commands/*.md` 和 `skills/*/SKILL.md`，输出 JSON/Markdown。CI 和文档可使用此输出。
  - **方案 B：** 维护一个 `docs/catalog.json`（或 YAML），列出 agents、commands 和 skills 及其元数据；脚本和文档从此读取。新增或删除时需要手动更新。
- **短期措施：** 手动同步 `AGENTS.md`、`README.md` 和 `CLAUDE.md` 的实际数量，并在 agent 表格中列出所有新增的 agent（如 chief-of-staff、loop-operator、harness-optimizer）。

**影响：** 高——影响第一印象和贡献者信任度。

---

### 1.2 Command 到 Agent / Skill 的映射

**问题：** 缺乏一个机器可读或人工可读的映射，说明"哪个 command 使用了哪些 agent 或 skill"。目前这些信息分散在 `README` 表格和各个 command 的 `.md` 文件中，容易产生偏差。

**建议：**

- 新增一个 **command 注册表 (command registry)**（例如放在 `docs/` 目录下或作为 command 文件的前置元数据），为每个 command 记录：名称、描述、主要 agent、引用的 skill。可从 command 文件内容自动生成或手动维护。
- 在文档中公开一个"映射"文件（如 `docs/COMMAND-AGENT-MAP.md`），或将其纳入生成的目录，以提高可发现性并为工具提供支持（例如"哪些 command 使用了 tdd-guide？"）。

**影响：** 中——提高可发现性和重构安全性。

---

## 2. 测试与质量 (Testing and Quality)

### 2.1 测试发现与硬编码列表

**问题：** `tests/run-all.js` 使用**硬编码列表**来指定测试文件。新的测试文件只有手动更新 `run-all.js` 后才会被运行，因此覆盖率可能因遗漏而不完整。

**建议：**

- **基于 Glob 的发现：** 通过模式匹配（如 `tests/` 目录下的 `**/*.test.js`）自动发现测试文件并运行，同时为特殊情况提供可选的允许列表/禁止列表。这使新测试自动纳入测试套件。
- 保留单一入口（`tests/run-all.js`），负责运行发现的测试并汇总结果。

**影响：** 高——防止新增测试存在但从未被执行的回退问题。

---

### 2.2 测试覆盖率指标

**问题：** 项目没有覆盖率工具（如 nyc/c8/istanbul）。无法声明其自身脚本达到"80%+ 覆盖率"；覆盖率是隐性的。

**建议：**

- 为 Node 脚本引入覆盖率工具（如 `c8` 或 `nyc`），并在 CI 中运行。先设定一个基线（如 60%），逐步提升；或者至少在 CI 中报告覆盖率而不阻断构建，以便团队观察趋势。
- 将 `scripts/`（lib + hooks + ci）作为主要目标；如有需要可排除一次性脚本。

**影响：** 中——使项目与其自身 `AGENTS.md` 中的指导原则（80%+ 覆盖率）保持一致，并暴露未被测试覆盖的路径。

---

## 3. 模式与校验 (Schema and Validation)

### 3.1 在 CI 中使用 Hooks JSON Schema

**问题：** `schemas/hooks.schema.json` 已存在并定义了 hook 配置的结构，但 `scripts/ci/validate-hooks.js` **没有**使用它。校验逻辑（`VALID_EVENTS`、结构检查）存在重复，可能与该 schema 产生偏差。

**建议：**

- 在 `validate-hooks.js` 中使用 JSON Schema 校验器（如 `ajv`），根据 `schemas/hooks.schema.json` 对 `hooks/hooks.json` 进行校验。将校验器作为结构方面的单一可信源；脚本中只保留 hook 特有的检查（如内联 JS 语法）。
- 确保 schema 和校验器保持一致，并允许通过 `hooks.json` 中的 `$schema` 在 IDE/编辑器中进行校验。

**影响：** 中——减少偏差，改善贡献者编辑 hooks 时的体验。

---

## 4. 跨 Harness 与国际化 (Cross-Harness and i18n)

### 4.1 Skill/Agent 子集同步 (.agents/skills, .cursor/skills)

**问题：** `.agents/skills/`（Codex）和 `.cursor/skills/` 是 `skills/` 的子集。在主仓库中新增或删除一个 skill 需要手动更新这些子集，这项工作容易被遗忘。

**建议：**

- 在 `CONTRIBUTING.md` 中记录：新增 skill 可能需要同时更新 `.agents/skills` 和 `.cursor/skills`（以及操作方法）。
- 可选方案：新增 CI 检查或脚本，对比 `skills/` 与各子集，当某个 skill 应该同时存在于两者但实际缺失时发出失败或警告（例如通过约定或小型清单来控制）。

**影响：** 低到中——减少跨 harness 的偏差。

---

### 4.2 翻译偏差 (docs/ zh-CN、zh-TW、ja-JP)

**问题：** `docs/` 目录中的翻译是对 agents、commands、skills 的重复。随着英文源文件不断演进，翻译可能变得过时，而目前缺乏清晰的流程或工具来处理这一问题。

**建议：**

- 记录**翻译流程**：何时更新（如发布时）、每个语言区域的负责人、以及如何检测过期内容（如对比文件列表或关键章节的差异）。
- 考虑：创建翻译状态文件（如 `docs/i18n-status.md`），或添加 CI 检查翻译文件的存在性/时间戳，若英文源文件更新时间晚于翻译文件则发出警告。
- 长期方案：考虑使用提取/占位符格式（如 i18n keys），使翻译与英文源文件引用相同的结构。

**影响：** 中——改善非英语用户的体验，减少因翻译过时造成的困惑。

---

## 5. Hooks 与脚本 (Hooks and Scripts)

### 5.1 Hook 运行时一致性

**问题：** Hooks 应保持一致的 Node 模式调度接口。持续学习观察（continuous-learning observation）现在通过 `run-with-flags.js` 和 `observe-runner.js` 进行调度，后者委托给现有的 `observe.sh` 实现，而没有暴露 shell 模式的 hook 入口。

**建议：**

- 尽可能优先使用 Node 编写新的 hook（跨平台、单一运行时）。如果必须使用 shell，请说明原因并保持接口尽可能小。
- 确保 `ECC_HOOK_PROFILE` 和 `ECC_DISABLED_HOOKS` 在所有代码路径（包括 shell）中都得到遵守，以保证行为一致。

**影响：** 低——保持当前设计；如果更多 hook 迁移到 Node 则有所改善。

---

## 6. 汇总表 (Summary Table)

| 领域 (Area)          | 改进项 (Improvement)                     | 优先级 (Priority) | 工作量 (Effort) |
|----------------------|------------------------------------------|-------------------|-----------------|
| 文档同步 (Doc sync)  | 同步 AGENTS.md/README 数量及表格          | 高 (High)         | 低 (Low)        |
| 单一来源 (Single source) | 目录脚本或清单                        | 高 (High)         | 中 (Medium)     |
| 测试发现 (Test discovery) | 基于 Glob 的测试运行器                | 高 (High)         | 低 (Low)        |
| 覆盖率 (Coverage)    | 添加 c8/nyc 并在 CI 中报告覆盖率         | 中 (Medium)       | 中 (Medium)     |
| Hook schema 集成 CI  | 通过 schema 校验 hooks.json               | 中 (Medium)       | 低 (Low)        |
| Command 映射 (Command map) | Command 到 agent/skill 注册表        | 中 (Medium)       | 中 (Medium)     |
| 子集同步 (Subset sync) | 文档化/CI 检查 .agents/.cursor           | 低到中 (Low–Med)  | 低到中 (Low–Med)|
| 翻译 (Translations)  | 流程 + 过期检测                           | 中 (Medium)       | 中 (Medium)     |
| Hook 运行时 (Hook runtime) | 优先使用 Node；文档化 shell 使用场景 | 低 (Low)          | 低 (Low)        |

---

## 7. 速赢项（可立即执行）(Quick Wins (Immediate))

1. **更新 AGENTS.md：** 将 agent 数量设为 16；在 agent 表格中添加 chief-of-staff、loop-operator、harness-optimizer；使 skill/command 数量与仓库一致。
2. **测试发现：** 修改 `run-all.js`，通过 `tests/` 目录下的 `**/*.test.js` 自动发现测试文件（可保留可选的允许列表），确保新测试始终被运行。
3. **接入 hooks schema：** 在 `validate-hooks.js` 中使用 ajv（或类似工具）根据 `schemas/hooks.schema.json` 校验 `hooks/hooks.json`，脚本中只保留 hook 特有的检查。

这三项工作可以在一到两个会话中完成，并能实质性地提升一致性和可靠性。

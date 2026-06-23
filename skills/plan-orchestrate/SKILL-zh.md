---
name: plan-orchestrate
description: 读取计划文档，将其分解为步骤，从 ECC 目录中为每步设计对应的 agent 链，并生成可直接粘贴的 /orchestrate 自定义提示。仅生成——从不自行调用 /orchestrate。当用户拥有多步骤计划并希望通过编排驱动执行而无需手动组合链时使用。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# Plan Orchestrate（计划编排）

通过为每个步骤生成一条可直接粘贴的调用命令，将计划文档桥接到 `/orchestrate custom`。本 skill 仅生成——从不执行 `/orchestrate`。用户在准备好后粘贴每行命令。

## 何时激活

- 用户拥有多步骤计划文档（PRD、RFC、实现计划）并希望通过 `/orchestrate` 驱动执行。
- 用户说出"编排此计划"、"为每个步骤提供编排提示"、"为此计划组合 agent 链"。
- 存在分步骤计划，但用户不希望手动为每个步骤挑选 agent。

在以下情况跳过：
- 工作内容仅为单个临时步骤 → 直接调用 `/orchestrate custom`。
- 计划不可读或为空。仅缺少显式编号不属于跳过条件——见下方"无清晰步骤"边界情况。

## 输入

```
<plan-doc-path> [--lang=python|typescript|go|rust|cpp|java|kotlin|flutter|auto] [--scope=all|step:<n>|range:<a>-<b>] [--dry-run]
```

- `<plan-doc-path>` — 必需；相对或绝对路径（接受 `@docs/...`）。
- `--lang` — 审查者语言变体；默认为 `auto`（从项目中检测）。
- `--scope` — 限制输出的步骤范围；默认为 `all`。
- `--dry-run` — 仅打印分解结果和链选择理由；不输出最终提示。

## 权威 `/orchestrate` 格式（请勿偏离）

```
{ORCH_CMD} custom "<agent1>,<agent2>,...,<agentN>" "<task description>"
```

其中 `{ORCH_CMD}` 在第 0 阶段确定（见下文）。输出的命令字符串**始终使用一种具体形式**——绝不混合两种，绝不用占位符。

- `custom` 是一个顺序链；每个 agent 的 HANDOFF 传递给下一个 agent。
- Agent 列表以逗号分隔。首选无空格；允许一个空格。
- 不存在 `--mode` / `--gate` / `--agents=...` 标志——请勿自行编造。
- Agent 名称来自本 skill 中的目录。任务描述中的嵌入双引号应转义为 `\"`。

## ECC 安装形式与命名空间

两种安装形式决定了**斜杠命令**和**每个 agent 名称**的前缀。两者必须保持一致——每次输出只使用一种形式，绝不混合：

设 `<claude-home>` 表示 Claude Code 主目录：macOS/Linux 下为 `~/.claude`，Windows 下为 `%USERPROFILE%\.claude`。按宿主平台解析用户主目录的方式解析（不要硬编码 `~`）。

| 形式 | 检测方式 | `{ORCH_CMD}` | Agent 名称格式 |
|---|---|---|---|
| 插件安装（1.9.0+） | `<claude-home>/plugins/marketplaces/everything-claude-code/` 存在 | `/everything-claude-code:orchestrate` | `everything-claude-code:<name>` |
| 传统裸安装 | 以上不存在；agent 文件在 `<claude-home>/agents/` 下 | `/orchestrate` | `<name>` |

为何重要：在插件安装模式下，agent 注册为 `everything-claude-code:tdd-guide`。裸名称会触发模糊匹配，在并行调用下间歇性失败。在传统模式下，带前缀的形式未注册，会直接失败。

## 可用 Agent 目录（必须从中选取）

通用：
- `planner` — 需求重述、风险分解、步骤规划
- `architect` — 架构、系统设计、重构方案
- `tdd-guide` — 编写测试 → 实现 → 80%+ 覆盖率
- `code-reviewer` — 通用代码审查
- `security-reviewer` — 安全审计、OWASP、秘密泄露检测
- `refactor-cleaner` — 死代码、重复代码、类似 knip 类的清理
- `doc-updater` — 文档、代码地图、README
- `docs-lookup` — 第三方库 API 查询（Context7）
- `e2e-runner` — 端到端测试编排
- `database-reviewer` — PostgreSQL 模式、迁移、性能
- `harness-optimizer` — 本地 agent harness 配置
- `loop-operator` — 长时间运行的自循环
- `chief-of-staff` — 多渠道分类（很少适用于计划步骤）

构建错误解析器：
- `build-error-resolver`（通用）/ `cpp-build-resolver` / `go-build-resolver` / `java-build-resolver` / `kotlin-build-resolver` / `rust-build-resolver` / `pytorch-build-resolver`

代码审查者：
- `python-reviewer` / `typescript-reviewer` / `go-reviewer` / `rust-reviewer` / `cpp-reviewer` / `java-reviewer` / `kotlin-reviewer` / `flutter-reviewer`

拼写错误的 agent 名称会导致 `/orchestrate` 失败。在输出前请对照此列表检查。

## 工作原理

### 第 0 阶段 — 检测 ECC 模式与语言

1. 读取 `<plan-doc-path>`。如果缺失或为空，报告并停止。
2. 检测 ECC 安装形式并冻结为 `ECC_MODE`。算法（按顺序执行，停在第一个匹配项）：
   1. 如果 `<claude-home>/plugins/marketplaces/everything-claude-code/` 存在 → `ECC_MODE=plugin`。
   2. 否则如果 `<claude-home>/agents/` 存在且包含至少一个 ECC agent 文件（如 `tdd-guide.md`、`code-reviewer.md`）→ `ECC_MODE=legacy`。
   3. 否则 → 默认设为 `ECC_MODE=legacy` 并在输出顶部输出一行警告：`> Warning: could not detect ECC install; defaulting to legacy form. If you use the plugin install, edit the prefixes manually.`
   4. 如果两种标记同时存在（混合安装），`plugin` 获胜——插件命名空间是唯一无需模糊匹配即可解析 agent 名称的方式。

   从此刻起，每条输出的行都在**斜杠命令**和**每个 agent 名称**上使用匹配的前缀。**绝不在同一次输出中同时使用两种形式。**
3. 解析 `--lang`。当为 `auto` 时，运行多语言感知检测：
   - 探测标记：`pyproject.toml` / `uv.lock` / `requirements.txt` → python；`package.json` → typescript；`go.mod` → go；`Cargo.toml` → rust；`CMakeLists.txt` 或顶层 `*.cpp` → cpp；`pom.xml` / `build.gradle`（Java）→ java；`build.gradle.kts` 或顶层 Kotlin → kotlin；`pubspec.yaml` → flutter。
   - **多语言平局处理**：如果多个标记匹配，选择源文件数量最多的语言（通过 `git ls-files` 计数，排除 `vendor/`、`node_modules/`、`dist/`、`build/`、`.venv/`、生成文件和明显的测试夹具）。平局或没有语言超过 60% 的源文件时，设置 `lang=unknown`。
   - 无标记匹配 → 设置 `lang=unknown`。
   - `lang=unknown` 是一个信号值——它**不是** agent 名称。第 2 阶段规则 4 和 5 在链组合时将其转换为 `code-reviewer` / `build-error-resolver`。
4. 检测 **PyTorch 子配置文件**：当 `lang=python` 且 `pyproject.toml` / `requirements.txt` / `uv.lock` 中任何一个声明了对 `torch` 的依赖时，设置 `pytorch=true`。这仅影响 `build` 链的选择（见下方第 2 阶段规则）；审查者仍为 `python-reviewer`。
5. **规范化计划中声明的任何 agent 名称**：如果计划文本以插件前缀形式引用 agent（例如 `everything-claude-code:tdd-guide`），在验证或组合链之前去除前缀以获取裸目录名称。重新添加前缀仅在输出时根据 `ECC_MODE` 进行（第 4 阶段）。绝不让预加前缀的名称流入链组合——否则在插件模式下会导致双重前缀。

### 第 1 阶段 — 分解步骤

按优先级顺序识别"步骤单元"：

1. 显式编号：`## Step N` / `### Phase N` / `## N. ...` / 顶层有序列表。
2. 表格中的"Step"列。
3. 以动词引导标题的 `---` 分隔块。
4. 否则将每个 H2 视为一个步骤。

每个步骤提取 `id`（从 1 开始）、`title`（≤ 80 字符）、`intent`（1-3 句话）、`tags`。

### 第 2 阶段 — 标记并选择链

按意图标记（允许多标记；链由主要标记 + 叠加的次要标记构建）：

下面的触发词不区分大小写匹配。支持多语言计划，只要含义与列出的英文触发词一致，即可匹配任何语言中的词干。

| 标记 | 触发词 | 默认链 |
|---|---|---|
| `design` | architecture, design, choose, evaluate, RFC | `planner,architect` |
| `plan` | plan, breakdown, milestone | `planner` |
| `impl` | implement, build, add, create, port | `tdd-guide,<lang>-reviewer` |
| `test` | test, coverage, e2e, integration | `tdd-guide,e2e-runner` |
| `refactor` | refactor, cleanup, dedupe, split | `architect,refactor-cleaner,<lang>-reviewer` |
| `migration` | migrate, upgrade, rewrite, port | `architect,tdd-guide,<lang>-reviewer` |
| `db` | schema, migration, index, SQL, Postgres, alembic, sqlmodel | `database-reviewer,<lang>-reviewer` |
| `security` | encrypt, auth, secret, OWASP, PII | `security-reviewer,<lang>-reviewer` |
| `build` | build, compile, lint failure, CI | `<lang>-build-resolver`（回退到 `build-error-resolver`） |
| `docs` | docs, readme, codemap, changelog | `doc-updater` |
| `lookup` | lookup, reference, API usage | `docs-lookup` |
| `review` | review, audit, verify | `<lang>-reviewer,code-reviewer` |
| `loop` | loop, autonomous, watchdog | `loop-operator` |

链组合规则：
1. **主要标记选择**：当一个步骤匹配多个标记时，**表格顺序中第一个**（表格顶部 = 最高优先级）为主要标记；其余为次要标记。以下规则 2 和 3 显式处理特定的多标记组合；否则按标记表顺序附加次要链。
2. `impl` + `security` → `tdd-guide,<lang>-reviewer,security-reviewer`。
3. `impl` + `db` → `tdd-guide,database-reviewer,<lang>-reviewer`。
4. **去重**结果链（保留首次出现）。例如 `review` + `lang=unknown` 在规则 5 后会生成 `code-reviewer,code-reviewer`；去重将其缩减为 `code-reviewer`。
5. 当 `lang=unknown` 时，`<lang>-reviewer` 解析为 `code-reviewer`。
6. 当 `lang=unknown` 时，`<lang>-build-resolver` 解析为 `build-error-resolver`。**特殊情况**：如果第 0 阶段设置了 `pytorch=true`，则对 `build` 链使用 `pytorch-build-resolver`，无论 `<lang>` 是什么。不存在 `python-build-resolver`；没有 `pytorch=true` 的 `--lang=python` 解析为 `build-error-resolver`。
7. **零标记步骤**：如果没有触发词匹配，将链设置为 `code-reviewer` 并在"链选择理由"中写入 `no tag matched; default review-only chain`。
8. 去重后链长度 ≤ 4。如果超出，丢弃最弱的标记（优先丢弃 `lookup` 和 `docs`）。
9. 不要在 `impl` 链中同时使用 `planner` 和 `architect`（浪费 token）。仅在 `design` 步骤中将它们配对。
10. 标记为 `impl`、`refactor` 或 `migration` 的步骤以**审查者类** agent 结尾——可以是 `<lang>-reviewer`、`code-reviewer`、`security-reviewer` 或 `database-reviewer`。最具领域针对性的审查者占据尾部位置（例如规则 2 的 `impl+security` 以 `security-reviewer` 结尾；规则 3 的 `impl+db` 以 `<lang>-reviewer` 结尾，因为 `database-reviewer` 已在链中更早的位置把关迁移）。`test` 和 `build` 步骤由其各自的验证器（分别为 `e2e-runner` 和构建解析器）把关，不需要额外的审查者。

### 第 3 阶段 — 压缩任务描述

每条输出的 `<task description>` 必须：
- 自包含（第一个 agent 不需要打开计划文档）。
- 以 `[Plan: <path>#step-<id>]` 开头。
- 包含 1-3 条可验证的验收标准。
- 包含范围保护声明（`Out of scope: ...`）**仅当计划为该步骤声明了范围说明时**。逐字继承。如果计划没有超出范围声明，则完全省略该子句——不要自行编造。
- 长度为 200-600 字符；单行；嵌入的 `"` 转义为 `\"`；不包含字面换行符。

### 第 4 阶段 — 输出

使用 **由 `ECC_MODE` 确定的形式**输出 Markdown。输出通篇使用一种形式——每个 `{ORCH_CMD}` 和每个 agent 名称都使用第 0 阶段确定的匹配前缀进行渲染。**不要同时输出两种形式；不要在渲染输出中包含"这是插件形式"/"去掉前缀"等说明。**

具体渲染规则：

- `{ORCH_CMD}` = 在 `plugin` 下为 `/everything-claude-code:orchestrate`，在 `legacy` 下为 `/orchestrate`。
- `{AGENT(name)}` = 在 `plugin` 下为 `everything-claude-code:<name>`，在 `legacy` 下为 `<name>`。
- 概览表的"Chain"列使用相同的 `{AGENT(name)}` 渲染。
- 每个步骤的 bash 代码块仅包含可运行的命令。**没有 `# plugin form` 或 `# legacy form` 注释**——形式是隐式的，在整个输出中保持一致。

输出结构：

````markdown
# Plan-Orchestrate Result

**Plan**: `<path>`
**Lang**: `<detected-or-given>`
**ECC mode**: `<plugin | legacy>`
**Steps**: <N>
**Scope**: <all | step:n | range:a-b>

## Steps overview

| # | Title | Tags | Chain |
|---|---|---|---|
| 1 | ... | impl, db | `{AGENT(tdd-guide)},{AGENT(database-reviewer)},{AGENT(python-reviewer)}` |
| ... | | | |

---

## Step 1 — <title>

**Intent**: <1–3 sentences>
**Tags**: <a, b>
**Chain rationale**: <why this chain; which agent closes the loop>

```bash
{ORCH_CMD} custom "{AGENT(tdd-guide)},{AGENT(database-reviewer)},{AGENT(python-reviewer)}" "[Plan: docs/foo.md#step-1] <compressed task description>; Acceptance: <1–3 items>; Out of scope: <…>"
```
````

> 上面的 `{ORCH_CMD}` 和 `{AGENT(...)}` 标记描述了本 skill 在运行时执行的替换。实际输出的 Markdown 包含解析后的字符串，绝不包含占位符。

追加一个最终的"批量执行"区块，按顺序汇总每个步骤的命令，以便用户一次性粘贴所有命令。**在仅概览模式下跳过该批量区块**（见"大型计划"边界情况）：当仅输出概览表时，没有需要汇总的逐步骤命令。

### 第 5 阶段 — 自我检查（输出前执行）

- [ ] 每条链中的每个 agent 均来自目录（在去除计划中可能出现的 `everything-claude-code:` 前缀后；见第 0 阶段步骤 5）。
- [ ] 解析后的 `{ORCH_CMD}` 和每个解析后的 `{AGENT(...)}` 使用**相同**形式（`plugin` 或 `legacy`）——决不在一次输出中混合使用。
- [ ] 渲染输出中没有 `# plugin form` / `# legacy form` 注释，也没有"去掉前缀"等说明。
- [ ] 没有自行编造的 `--mode` / `--gate` / `--agents=...` 字段。
- [ ] 每个任务描述为单行、双引号括起，嵌入的 `"` 已转义。
- [ ] 每个任务描述以 `[Plan: <path>#step-<id>]` 开头，并包含验收标准（1-3 项）。`Out of scope:` 子句仅当从计划继承时才存在。
- [ ] 第 2 阶段去重后，任何链中无重复 agent。
- [ ] 链长度 ≤ 4。
- [ ] 标记为 `impl`/`refactor`/`migration` 的步骤以审查者类 agent（`<lang>-reviewer`、`code-reviewer`、`security-reviewer` 或 `database-reviewer`）结尾。`test` 和 `build` 不受此限制——见第 2 阶段规则 10。
- [ ] 零标记步骤输出 `code-reviewer`，理由为 `no tag matched; default review-only chain`。
- [ ] 概览表列出计划中的每个步骤，无论 `--scope` 如何。
- [ ] 逐步骤详情块数量与解析后的 `--scope` 匹配（`--scope=all` 时为完整计划；`step:n` 时为 1 个块；`range:a-b` 时为范围大小）。在仅概览模式下，不输出逐步骤块和批量区块。

## 边界情况

- **无清晰步骤**：优先使用 H2/H3 分割；如果仍有歧义，报告"未检测到结构化步骤"，附上文档大纲，要求用户确认按大纲运行。
- **大型计划（超过 1500 行）**：进入**仅概览模式**——仅输出概览表，要求用户用 `--scope` 缩小范围后重新运行以获取详情。在此模式下，跳过逐步骤详情块和批量执行区块。
- **步骤过于宽泛**（例如"完成所有后端工作"）：不要强行使用一条链。建议拆分为 N.a 和 N.b，并建议拆分方式。
- **计划中声明了 agent**（罕见）：首先**去除任何 `everything-claude-code:` 前缀**以获取裸目录名称（第 0 阶段步骤 5），然后对照目录进行验证。替换无效的 agent 并在"链选择理由"中说明。裸名称在输出时根据 `ECC_MODE` 重新添加前缀。
- **多语言项目且 `--lang=auto` 无法选出优胜者**：设置 `lang=unknown`；审查者解析为 `code-reviewer`，构建解析器解析为 `build-error-resolver`。在"链选择理由"中提及回退说明。

## 示例

### 示例 1 — 插件模式，Python 计划

输入：
```
plan-orchestrate @docs/plan/example-feature.md --lang=python
```

预期输出片段：
````markdown
## Step 2 — Encrypt sensitive UserProfile fields

**Intent**: Introduce an `EncryptedString` SQLAlchemy type and AES-GCM encrypt `birth_datetime` / `location` before persistence; load the key from an environment variable.
**Tags**: impl, security, db
**Chain rationale**: Security-sensitive write path, so `security-reviewer` closes the chain; `database-reviewer` validates the alembic migration; `python-reviewer` covers typing and PEP 8.

```bash
/everything-claude-code:orchestrate custom "everything-claude-code:tdd-guide,everything-claude-code:database-reviewer,everything-claude-code:python-reviewer,everything-claude-code:security-reviewer" "[Plan: docs/plan/example-feature.md#step-2] Implement EncryptedString SQLAlchemy type and migrate UserProfile.birth_datetime/location columns; key from ENV APP_DB_KEY; Acceptance: encrypt/decrypt roundtrip tests pass; alembic upgrade/downgrade clean on empty DB; no plaintext in DB after migrate; Out of scope: cross-tenant profile sharing logic"
```
````

### 示例 2 — 传统模式，同一步骤

如果检测到 `ECC_MODE=legacy`，同一步骤将输出为一条统一的命令（输出中任何地方都不使用插件前缀形式）：

```bash
/orchestrate custom "tdd-guide,database-reviewer,python-reviewer,security-reviewer" "[Plan: docs/plan/example-feature.md#step-2] ..."
```

以上两个示例展示了**两个不同环境的两种可能输出**。单次 skill 调用仅产生其中一种输出，贯穿始终。

## 备注

- 仅生成。永远不要从本 skill 内部调用 `/orchestrate`。
- 任务描述使用计划文档的语言（agent 名称始终保持英文）。
- 除非用户明确要求，不要在输出中插入"Co-Authored-By"行或表情符号。

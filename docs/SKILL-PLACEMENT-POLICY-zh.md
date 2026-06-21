# Skill 放置与来源策略 (Skill Placement and Provenance Policy)

本文档定义了生成的、导入的和精选的 Skill 归属于何处、如何标识以及哪些内容会随仓库发布。

## Skill 类型与放置位置

| 类型 | 根路径 | 随仓库发布 | 来源信息 |
|------|--------|-----------|----------|
| 精选 (Curated) | `skills/`（仓库内） | 是 | 非必需 |
| 学习 (Learned) | `~/.claude/skills/learned/` | 否 | 必需 |
| 导入 (Imported) | `~/.claude/skills/imported/` | 否 | 必需 |
| 演化 (Evolved) | `~/.claude/homunculus/evolved/skills/`（全局）或 `projects/<hash>/evolved/skills/`（项目级） | 否 | 继承自本能源 (instinct source) |

精选 Skill 位于仓库内的 `skills/` 目录下。安装清单 (install manifests) 仅引用精选路径。生成的 Skill 和导入的 Skill 位于用户主目录下，不会随仓库发布。

## 精选 Skill (Curated Skills)

位置：`skills/<skill-name>/`，根目录包含 `SKILL.md`。

- 包含在 `manifests/install-modules.json` 的路径中。
- 由 `scripts/ci/validate-skills.js` 验证。
- 无需来源文件。在 `SKILL.md` 的前置元数据中使用 `origin`（`ECC`、`community`）进行归属说明。

## 学习 Skill (Learned Skills)

位置：`~/.claude/skills/learned/<skill-name>/`。

由持续学习机制（evaluate-session 钩子、/learn 命令）创建。默认路径可通过 `skills/continuous-learning/config.json` → `learned_skills_path` 配置。

- 不在仓库中。不随仓库发布。
- 必须在 `SKILL.md` 同级目录中包含 `.provenance.json`。
- 目录存在时在运行时加载。

## 导入 Skill (Imported Skills)

位置：`~/.claude/skills/imported/<skill-name>/`。

用户从外部来源（URL、文件复制等）安装的 Skill。目前尚无自动导入工具；该位置通过约定方式确立。

- 不在仓库中。不随仓库发布。
- 必须在 `SKILL.md` 同级目录中包含 `.provenance.json`。

## 演化 Skill（持续学习 v2）(Evolved Skills)

位置：`~/.claude/homunculus/evolved/skills/`（全局）或 `~/.claude/homunculus/projects/<hash>/evolved/skills/`（项目级）。

由 instinct-cli evolve 从聚类本能 (clustered instincts) 生成。与学习/导入系统相互独立。

- 不在仓库中。不随仓库发布。
- 来源信息从源本能继承，无需单独的 `.provenance.json`。

## 来源元数据 (Provenance Metadata)

学习和导入 Skill 必需。文件：`skill` 目录中的 `.provenance.json`。

必填字段：

| 字段 | 类型 | 描述 |
|-------|------|------|
| source | string | 来源（URL、路径或标识符） |
| created_at | string | ISO 8601 时间戳 |
| confidence | number | 0–1 |
| author | string | 生成该 Skill 的主体 |

模式：`schemas/provenance.schema.json`。验证：`scripts/lib/skill-evolution/provenance.js` → `validateProvenance`。

## 验证器行为 (Validator Behavior)

### validate-skills.js

范围：仅限精选 Skill（仓库中的 `skills/`）。

- 如果 `skills/` 目录不存在：exit 0（无需验证）。
- 对于每个子目录：必须包含非空的 `SKILL.md`。
- 不涉及学习/导入/演化根目录。

### validate-install-manifests.js

范围：仅限精选路径。模块中的所有 `paths` 必须在仓库中存在。

- 生成/导入的根目录不在范围内。清单中不引用它们。
- 路径缺失 → 报错。无可选路径处理。

### 使用生成根目录的脚本

`scripts/skills-health.js`、`scripts/lib/skill-evolution/health.js`、会话钩子：它们会探测 `~/.claude/skills/learned` 和 `~/.claude/skills/imported`。缺失的目录视为空目录，不报错。

## 可发布 vs. 仅本地 (Publishable vs Local-Only)

| 可发布 | 仅本地 |
|-------------|------------|
| `skills/*`（精选） | `~/.claude/skills/learned/*` |
| | `~/.claude/skills/imported/*` |
| | `~/.claude/homunculus/**/evolved/**` |

只有精选 Skill 会出现在安装清单中，并在安装过程中被复制。

## 实施路线图 (Implementation Roadmap)

1. 策略文档和来源模式（本次变更）。
2. 在学习 Skill 写入路径（evaluate-session、/learn 输出）中添加来源验证，使新学习到的 Skill 始终获得 `.provenance.json`。
3. 更新 instinct-cli evolve，在生成演化 Skill 时写入可选的来源信息。
4. 在 CI 中添加 `scripts/validate-provenance.js`，用于检查仓库中不应包含学习/导入内容的路径（如有需要）。
5. 在 CONTRIBUTING.md 或用户文档中记录学习/导入的根目录，以便贡献者知晓不应提交这些内容。

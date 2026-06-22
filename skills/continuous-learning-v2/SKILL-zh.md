---
name: continuous-learning-v2
description: 基于本能（instinct）的学习系统，通过钩子（hook）观察会话，创建带置信度评分的原子化本能（instinct），并将其演化为技能（skill）/命令（command）/代理（agent）。v2.1 新增了项目作用域（project-scoped）本能，防止跨项目污染。
metadata:
  origin: ECC
version: 2.1.0
translated_from: continuous-learning-v2/SKILL.md
translated_at: 2026-06-22
---

# Continuous Learning v2.1 - 基于本能（Instinct）的架构

一个高级学习系统，通过原子化的"本能（instinct）"——带有置信度评分的小型学习行为——将你的 Claude Code 会话转化为可复用的知识。

**v2.1** 新增了**项目作用域的本能（project-scoped instinct）**——React 模式保留在你的 React 项目中，Python 约定保留在你的 Python 项目中，而通用模式（如"始终验证输入"）则在全局共享。

## 何时激活

- 设置从 Claude Code 会话中自动学习
- 通过钩子（hook）配置基于本能的行为提取
- 调整学习行为的置信度阈值
- 审查、导出或导入本能库
- 将本能演化为完整的技能（skill）、命令（command）或代理（agent）
- 管理项目作用域本能与全局本能
- 将本能从项目作用域提升到全局作用域

## v2.1 新特性

| 特性 | v2.0 | v2.1 |
|---------|------|------|
| 存储位置 | 全局（`~/.claude/homunculus/`） | 项目作用域（`${XDG_DATA_HOME:-~/.local/share}/ecc-homunculus/projects/<hash>/`） |
| 作用域 | 所有本能全局适用 | 项目作用域 + 全局 |
| 项目检测 | 无 | git 远程 URL / 仓库路径 |
| 提升机制 | 无 | 在 2 个以上项目中出现后，从项目提升到全局 |
| 命令数量 | 4 个（status/evolve/export/import） | 6 个（+promote/projects） |
| 跨项目 | 有污染风险 | 默认隔离 |

## v2 新特性（对比 v1）

| 特性 | v1 | v2 |
|--------|----|----|
| 观察方式 | Stop 钩子（会话结束） | PreToolUse/PostToolUse（100% 可靠） |
| 分析方式 | 主上下文 | 后台代理（Haiku） |
| 粒度 | 完整技能 | 原子化"本能（instinct）" |
| 置信度 | 无 | 0.3-0.9 加权 |
| 演进方式 | 直接到技能 | 本能 -> 聚类 -> 技能/命令/代理 |
| 共享方式 | 无 | 导出/导入本能 |

## 本能模型（Instinct Model）

本能（instinct）是一个小型的学习行为：

```yaml
---
id: prefer-functional-style
trigger: "when writing new functions"
confidence: 0.7
domain: "code-style"
source: "session-observation"
scope: project
project_id: "a1b2c3d4e5f6"
project_name: "my-react-app"
---

# 偏好函数式风格（Prefer Functional Style）

## Action（行为）
在适当的情况下使用函数式模式而非类模式。

## Evidence（证据）
- 观察到 5 次函数式模式偏好
- 用户在 2025-01-15 将基于类的方法纠正为函数式
```

**属性:**
- **原子性（Atomic）** -- 一个触发器，一个行为
- **置信度加权（Confidence-weighted）** -- 0.3 = 初步试探，0.9 = 近乎确定
- **领域标记（Domain-tagged）** -- code-style（代码风格）、testing（测试）、git、debugging（调试）、workflow（工作流）等
- **证据支撑（Evidence-backed）** -- 追踪哪些观察结果创建了它
- **作用域感知（Scope-aware）** -- `project`（项目，默认）或 `global`（全局）

## 工作原理

```
Session Activity (in a git repo)
      |
      | Hooks capture prompts + tool use (100% reliable)
      | + detect project context (git remote / repo path)
      v
+---------------------------------------------+
|  projects/<project-hash>/observations.jsonl  |
|   (prompts, tool calls, outcomes, project)   |
+---------------------------------------------+
      |
      | Observer agent reads (background, Haiku)
      v
+---------------------------------------------+
|          PATTERN DETECTION                   |
|   * User corrections -> instinct             |
|   * Error resolutions -> instinct            |
|   * Repeated workflows -> instinct           |
|   * Scope decision: project or global?       |
+---------------------------------------------+
      |
      | Creates/updates
      v
+---------------------------------------------+
|  projects/<project-hash>/instincts/personal/ |
|   * prefer-functional.yaml (0.7) [project]   |
|   * use-react-hooks.yaml (0.9) [project]     |
+---------------------------------------------+
|  instincts/personal/  (GLOBAL)               |
|   * always-validate-input.yaml (0.85) [global]|
|   * grep-before-edit.yaml (0.6) [global]     |
+---------------------------------------------+
      |
      | /evolve clusters + /promote
      v
+---------------------------------------------+
|  projects/<hash>/evolved/ (project-scoped)   |
|  evolved/ (global)                           |
|   * commands/new-feature.md                  |
|   * skills/testing-workflow.md               |
|   * agents/refactor-specialist.md            |
+---------------------------------------------+
```

## 项目检测

系统自动检测当前项目：

1. **`CLAUDE_PROJECT_DIR` 环境变量**（最高优先级）
2. **`git remote get-url origin`** -- 计算哈希以生成可移植的项目 ID（同一仓库在不同机器上获得相同 ID）
3. **`git rev-parse --show-toplevel`** -- 使用仓库路径作为后备方案（机器相关）
4. **全局后备** -- 如果未检测到项目，本能归入全局作用域

每个项目获得一个 12 字符的哈希 ID（例如 `a1b2c3d4e5f6`）。注册文件位于 `${XDG_DATA_HOME:-~/.local/share}/ecc-homunculus/projects.json`，将 ID 映射到人类可读的名称。

### 数据目录

Continuous-learning-v2 将观察者数据存储在 `~/.claude` 之外，这样 Claude Code 的敏感路径防护就不会阻止后台本能写入：

1. `CLV2_HOMUNCULUS_DIR`（设置为绝对路径时）
2. `$XDG_DATA_HOME/ecc-homunculus`
3. `$HOME/.local/share/ecc-homunculus`

数据位于 `~/.claude/homunculus` 的现有用户可以迁移一次：

```bash
bash skills/continuous-learning-v2/scripts/migrate-homunculus.sh
```

## 快速开始

### 1. 启用观察钩子

**如果作为插件安装**（推荐）：

无需额外的 `settings.json` 钩子配置块。Claude Code v2.1+ 会自动加载插件的 `hooks/hooks.json`，`observe.sh` 已在该文件中注册。

如果你之前已将 `observe.sh` 复制到 `~/.claude/settings.json`，请删除重复的 `PreToolUse` / `PostToolUse` 配置块。重复的插件钩子会导致双重执行和 `${CLAUDE_PLUGIN_ROOT}` 解析错误，因为该变量仅在插件管理的 `hooks/hooks.json` 条目中可用。

**如果手动安装**到 `~/.claude/skills`，请将以下内容添加到 `~/.claude/settings.json`：

```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "~/.claude/skills/continuous-learning-v2/hooks/observe.sh"
      }]
    }],
    "PostToolUse": [{
      "matcher": "*",
      "hooks": [{
        "type": "command",
        "command": "~/.claude/skills/continuous-learning-v2/hooks/observe.sh"
      }]
    }]
  }
}
```

### 2. 初始化目录结构

系统在首次使用时自动创建目录，但你也可以手动创建：

```bash
# Global directories
mkdir -p "${XDG_DATA_HOME:-$HOME/.local/share}/ecc-homunculus"/{instincts/{personal,inherited},evolved/{agents,skills,commands},projects}

# Project directories are auto-created when the hook first runs in a git repo
```

### 3. 使用本能命令

```bash
/instinct-status     # 显示已学习的本能（项目 + 全局）
/evolve              # 将相关本能聚类为技能/命令
/instinct-export     # 导出本能到文件
/instinct-import     # 从他人处导入本能
/promote             # 将项目本能提升到全局作用域
/projects            # 列出所有已知项目及其本能数量
```

## 命令

| 命令 | 描述 |
|---------|-------------|
| `/instinct-status` | 显示所有本能（项目作用域 + 全局）及其置信度 |
| `/evolve` | 将相关本能聚类为技能/命令，建议提升 |
| `/instinct-export` | 导出本能（可按作用域/领域过滤） |
| `/instinct-import <file>` | 导入本能，带作用域控制 |
| `/promote [id]` | 将项目本能提升到全局作用域 |
| `/projects` | 列出所有已知项目及其本能数量 |

## 配置

编辑 `config.json` 来控制后台观察者：

```json
{
  "version": "2.1",
  "observer": {
    "enabled": false,
    "run_interval_minutes": 5,
    "min_observations_to_analyze": 20
  }
}
```

| 键 | 默认值 | 描述 |
|-----|---------|-------------|
| `observer.enabled` | `false` | 启用后台观察者代理 |
| `observer.run_interval_minutes` | `5` | 观察者分析观察结果的频率 |
| `observer.min_observations_to_analyze` | `20` | 运行分析所需的最少观察次数 |

其他行为（观察捕获、本能阈值、项目作用域设定、提升标准）通过 `instinct-cli.py` 和 `observe.sh` 中的代码默认值进行配置。

## 文件结构

```
${XDG_DATA_HOME:-~/.local/share}/ecc-homunculus/
+-- identity.json           # 你的配置文件、技术水平
+-- projects.json           # 注册表：项目哈希 -> 名称/路径/远程仓库
+-- observations.jsonl      # 全局观察结果（后备方案）
+-- instincts/
|   +-- personal/           # 全局自动学习的本能
|   +-- inherited/          # 全局导入的本能
+-- evolved/
|   +-- agents/             # 全局生成的代理
|   +-- skills/             # 全局生成的技能
|   +-- commands/           # 全局生成的命令
+-- projects/
    +-- a1b2c3d4e5f6/       # 项目哈希（来自 git 远程 URL）
    |   +-- project.json    # 每个项目的元数据镜像（id/name/root/remote）
    |   +-- observations.jsonl
    |   +-- observations.archive/
    |   +-- instincts/
    |   |   +-- personal/   # 项目特定的自动学习本能
    |   |   +-- inherited/  # 项目特定的导入本能
    |   +-- evolved/
    |       +-- skills/
    |       +-- commands/
    |       +-- agents/
    +-- f6e5d4c3b2a1/       # 另一个项目
        +-- ...
```

## 作用域决策指南

| 模式类型 | 作用域 | 示例 |
|-------------|-------|---------|
| 语言/框架约定 | **project（项目）** | "使用 React hooks"、"遵循 Django REST 模式" |
| 文件结构偏好 | **project（项目）** | "测试放在 `__tests__`/ 中"、"组件放在 src/components/ 中" |
| 代码风格 | **project（项目）** | "使用函数式风格"、"偏好 dataclasses" |
| 错误处理策略 | **project（项目）** | "对错误使用 Result 类型" |
| 安全实践 | **global（全局）** | "验证用户输入"、"清理 SQL" |
| 通用最佳实践 | **global（全局）** | "先写测试"、"始终处理错误" |
| 工具工作流偏好 | **global（全局）** | "先 Grep 再 Edit"、"先 Read 再 Write" |
| Git 实践 | **global（全局）** | "约定式提交"、"小型且聚焦的提交" |

## 本能提升（项目 -> 全局）

当同一本能在多个项目中以高置信度出现时，它就是提升到全局作用域的候选对象。

**自动提升标准:**
- 在 2 个以上项目中存在相同的本能 ID
- 平均置信度 >= 0.8

**如何提升:**

```bash
# 提升特定本能
python3 instinct-cli.py promote prefer-explicit-errors

# 自动提升所有符合条件的本能
python3 instinct-cli.py promote

# 预览（不实际变更）
python3 instinct-cli.py promote --dry-run
```

`/evolve` 命令也会建议提升候选对象。

## 置信度评分

置信度随时间演进：

| 分数 | 含义 | 行为 |
|-------|---------|----------|
| 0.3 | 初步试探（Tentative） | 建议但不强制 |
| 0.5 | 中等（Moderate） | 在相关时应用 |
| 0.7 | 强烈（Strong） | 自动批准应用 |
| 0.9 | 近乎确定（Near-certain） | 核心行为 |

**置信度增加**当:
- 模式被重复观察
- 用户没有纠正建议的行为
- 来自其他来源的类似本能保持一致

**置信度降低**当:
- 用户明确纠正该行为
- 长时间未观察到该模式
- 出现矛盾的证据

## 为什么使用钩子（Hook）而非技能（Skill）进行观察？

> "v1 依赖技能进行观察。技能是概率性的——它们基于 Claude 的判断大约在 50-80% 的情况下触发。"

钩子**100%** 确定性地触发。这意味着:
- 每次工具调用都被观察到
- 没有模式被遗漏
- 学习是全面的

## 向后兼容性

v2.1 完全兼容 v2.0 和 v1:
- 现有的全局本能可以通过 `scripts/migrate-homunculus.sh` 从 `~/.claude/homunculus/instincts/` 迁移
- v1 中现有的 `~/.claude/skills/learned/` 技能仍然有效
- Stop 钩子仍然运行（但现在也会输入到 v2）
- 渐进式迁移：两者可并行运行

## 隐私

- 观察结果保留在**本地**机器上
- 项目作用域的本能按项目隔离
- 只有**本能（模式）**可以导出——而非原始观察结果
- 不共享实际的代码或对话内容
- 你可以控制哪些内容被导出和提升

## 相关资源

- [ECC-Tools GitHub App](https://github.com/apps/ecc-tools) - 从仓库历史生成本能
- Homunculus - 启发 v2 本能架构的社区项目（原子化观察、置信度评分、本能演进管道）
- [长文指南（The Longform Guide）](https://x.com/affaanmustafa/status/2014040193557471352) - 持续学习章节

---

*基于本能的学习：教会 Claude 你的模式，一次一个项目。*

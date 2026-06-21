---
name: continuous-learning-v2
description: 基于本能的自主学习系统，通过钩子观察会话，创建带有置信度评分的原子化本能，并将其演进为技能/命令/智能体。v2.1 新增项目级作用域本能，防止项目间污染。
origin: ECC
version: 2.1.0
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 持续学习 v2.1 - 基于本能 (Instinct) 的架构

一个高级学习系统，通过"原子化本能（instinct）"——带有置信度评分的小型习得行为——将你的 Claude Code 会话转化为可复用的知识。

**v2.1** 新增了**项目级作用域本能**——React 模式留在你的 React 项目中，Python 约定留在你的 Python 项目中，而通用模式（如"始终验证输入"）则在全局共享。

## 何时启用

- 配置从 Claude Code 会话中自动学习
- 通过钩子配置基于本能的习得行为提取
- 调整习得行为的置信度阈值
- 审查、导出或导入本能库
- 将本能不能演进为完整的技能、命令或智能体
- 管理项目级与全局作用域的本能
- 将项目级本能不能提升为全局本能

## v2.1 的新特性

| 特性 | v2.0 | v2.1 |
|------|------|------|
| 存储 | 全局（`~/.claude/homunculus/`） | 项目级（`${XDG_DATA_HOME:-~/.local/share}/ecc-homunculus/projects/<hash>/`） |
| 作用域 | 所有本能不能处处适用 | 项目级 + 全局 |
| 检测 | 无 | 远程 git URL / 仓库路径 |
| 提升 | 无 | 在 2 个以上项目中观察到时，项目 → 全局 |
| 命令 | 4 个（status/evolve/export/import） | 6 个（+promote/projects） |
| 项目间 | 存在污染风险 | 默认隔离 |

## v2 的新特性（对比 v1）

| 特性 | v1 | v2 |
|------|----|----|
| 观察 | 停止钩子（会话结束） | PreToolUse/PostToolUse（100% 可靠） |
| 分析 | 主上下文 | 后台智能体（Haiku） |
| 粒度 | 完整技能 | 原子化"本能" |
| 置信度 | 无 | 加权 0.3-0.9 |
| 演进 | 直接提升为技能 | 本能 → 聚类 → 技能/命令/智能体 |
| 分享 | 无 | 导出/导入本能不能 |

## 本能模型 (Instinct Model)

一个本能就是一个小型习得行为：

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

# Prefer Functional Style

## Action
Use functional patterns over classes when appropriate.

## Evidence
- Observed 5 instances of functional pattern preference
- User corrected class-based approach to functional on 2025-01-15
```

**属性：**
- **原子化** — 一个触发器，一个行为
- **置信度加权** — 0.3 = 试探性，0.9 = 几近确定
- **领域标记** — code-style、testing、git、debugging、workflow 等
- **证据支持** — 追踪创建它的观察记录
- **作用域感知** — `project`（默认）或 `global`

## 工作原理

```
会话活动（在 git 仓库中）
      |
      | 钩子捕获提示 + 工具使用（100% 可靠）
      | + 检测项目上下文（git remote / 仓库路径）
      v
+---------------------------------------------+
|  projects/<project-hash>/observations.jsonl  |
|   (提示词、工具调用、结果、项目)              |
+---------------------------------------------+
      |
      | 观察者智能体读取（后台，Haiku）
      v
+---------------------------------------------+
|              模式检测                        |
|   * 用户纠正 → 本能                         |
|   * 错误解决 → 本能                         |
|   * 重复工作流 → 本能                       |
|   * 作用域决策：项目还是全局？               |
+---------------------------------------------+
      |
      | 创建/更新
      v
+---------------------------------------------+
|  projects/<project-hash>/instincts/personal/ |
|   * prefer-functional.yaml (0.7) [project]   |
|   * use-react-hooks.yaml (0.9) [project]     |
+---------------------------------------------+
|  instincts/personal/  (全局)                 |
|   * always-validate-input.yaml (0.85) [global]|
|   * grep-before-edit.yaml (0.6) [global]     |
+---------------------------------------------+
      |
      | /evolve 聚类 + /promote
      v
+---------------------------------------------+
|  projects/<hash>/evolved/ (项目级作用域)     |
|  evolved/ (全局)                             |
|   * commands/new-feature.md                  |
|   * skills/testing-workflow.md               |
|   * agents/refactor-specialist.md            |
+---------------------------------------------+
```

## 项目检测

系统自动检测你当前的项目：

1. **环境变量 `CLAUDE_PROJECT_DIR`**（最高优先级）
2. **`git remote get-url origin`** — 哈希处理后创建可移植的项目 ID（同一仓库在不同机器上获得相同的 ID）
3. **`git rev-parse --show-toplevel`** — 使用仓库路径作为后备方案（机器相关）
4. **全局后备方案** — 如果未检测到任何项目，本能归入全局作用域

每个项目获得一个 12 字符的哈希 ID（例如 `a1b2c3d4e5f6`）。注册文件位于 `${XDG_DATA_HOME:-~/.local/share}/ecc-homunculus/projects.json`，将 ID 映射为可读的名称。

### 数据目录

持续学习 v2 (continuous-learning-v2) 将观察者数据存储在 `~/.claude` 之外，以避免 Claude Code 的敏感路径守卫阻止后台本能写入：

1. 设置 `CLV2_HOMUNCULUS_DIR` 为绝对路径时使用
2. `$XDG_DATA_HOME/ecc-homunculus`
3. `$HOME/.local/share/ecc-homunculus`

已有数据在 `~/.claude/homunculus` 的用户可一次性迁移：

```bash
bash skills/continuous-learning-v2/scripts/migrate-homunculus.sh
```

## 快速入门

### 1. 启用观察钩子

**作为插件安装**（推荐）：

无需在 `settings.json` 中添加额外的钩子块。Claude Code v2.1+ 会自动加载插件的 `hooks/hooks.json`，并且 `observe.sh` 已注册在其中。

**作为技能手动安装**到 `~/.claude/skills` 时，请将以下内容添加到你的 `~/.claude/settings.json`：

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

### 2. 使用本能命令

```bash
/instinct-status     # 显示已习得的本能（项目 + 全局）
/evolve              # 将相关本能聚类为技能/命令
/instinct-export     # 将本能导出为文件
/instinct-import     # 从他人处导入本能
/promote             # 将项目级本能提升为全局作用域
/projects            # 列出所有已知项目及其本能数量
```

## 作用域决策指南

| 模式类型 | 作用域 | 示例 |
|----------|--------|------|
| 语言/框架约定 | **project** | "使用 React hooks"、"遵循 Django REST 模式" |
| 文件结构偏好 | **project** | "测试放在 `__tests__`/"、"组件放在 src/components/" |
| 代码风格 | **project** | "使用函数式风格"、"优先使用 dataclasses" |
| 错误处理策略 | **project** | "使用 Result 类型处理错误" |
| 安全实践 | **global** | "验证用户输入"、"清理 SQL" |
| 通用最佳实践 | **global** | "先编写测试"、"始终处理错误" |
| 工具工作流偏好 | **global** | "先 Grep 再 Edit"、"先 Read 再 Write" |
| Git 实践 | **global** | "Conventional commits"、"小型聚焦的提交" |

## 置信度评分 (Confidence Score)

置信度随时间演进：

| 评分 | 含义 | 行为 |
|------|------|------|
| 0.3 | 试探性 | 建议但不应用 |
| 0.5 | 中等 | 相关时应用 |
| 0.7 | 强 | 自动批准应用 |
| 0.9 | 几近确定 | 核心行为 |

**置信度提升**当：
- 模式被重复观察到
- 用户未纠正建议的行为
- 来自其他来源的类似本能相匹配

**置信度降低**当：
- 用户明确纠正该行为
- 该模式长时间未被观察到
- 出现矛盾证据

## 隐私

- 观察记录**本地**存储在您的机器上
- 项目级作用域的本能在项目间隔离
- 只有**本能**（模式）可被导出——原始观察记录不可导出
- 不共享任何实际代码或对话内容
- 您控制导出和提升的内容

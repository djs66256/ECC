---
name: continuous-learning-v2
description: 通过钩子观察会话，生成带有置信度分数的原子本能（instinct），并将其进化为技能/命令/智能体的本能驱动学习系统。v2.1新增了项目范围本能，以防止项目间污染。
origin: ECC
version: 2.1.0
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 持续学习 v2.1 - 本能驱动架构

将 Claude Code 会话通过原子"本能（instinct）"——带有置信度分数的小型学习行为——转化为可复用知识的高级学习系统。

**v2.1** 新增了**项目范围本能**——React 模式保留在 React 项目中，Python 规则保留在 Python 项目中，而通用模式（如"始终进行输入验证"）则全局共享。

## 激活时机

- 在 Claude Code 会话中设置自动学习时
- 通过钩子（hook）配置基于本能的行为提取时
- 调整学习行为的置信度（confidence）阈值时
- 审查、导出、导入本能库时
- 将本进化为完整技能（skill）、命令（command）或智能体（agent）时
- 管理项目范围与全局本能时
- 将项目本能提升（promote）至全局范围时

## v2.1 的新功能

| 功能 | v2.0 | v2.1 |
|---------|------|------|
| 存储 | 全局（~/.claude/homunculus/） | 项目范围（projects/<hash>/） |
| 范围 | 所有本能随处适用 | 项目范围 + 全局 |
| 检测 | 无 | git remote URL / 仓库路径 |
| 提升 | 不适用 | 在 2 个以上项目确认时，项目 -> 全局 |
| 命令 | 4 个（status/evolve/export/import） | 6 个（+promote/projects） |
| 项目间 | 存在污染风险 | 默认隔离 |

## v2 的新功能（对比 v1）

| 功能 | v1 | v2 |
|---------|----|----|
| 观察 | Stop 钩子（会话结束时） | PreToolUse/PostToolUse（100% 可靠性） |
| 分析 | 主上下文 | 后台智能体（Haiku） |
| 粒度 | 完整技能 | 原子"本能" |
| 置信度 | 无 | 0.3-0.9 权重 |
| 进化 | 直接生成技能 | 本能 -> 聚类 -> 技能/命令/智能体 |
| 共享 | 无 | 本能导出/导入 |

## 本能模型

本能是小型学习行为：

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

## 动作（Action）
在适当的情况下使用函数式模式而非类。

## 证据（Evidence）
- 观察到的 5 个函数式偏好实例
- 用户在 2025-01-15 将基于类的方法修正为函数式方法
```

**属性：**
- **原子性**——一个触发器，一个动作
- **置信度权重**——0.3 = 暂定，0.9 = 几乎确定
- **领域标签**——code-style、testing、git、debugging、workflow 等
- **基于证据**——追踪是哪些观察生成了它
- **范围感知**——`project`（默认）或 `global`

## 工作原理

```
会话活动（在 git 仓库内）
      |
      | 钩子捕获提示 + 工具调用（100% 可靠性）
      | + 项目上下文检测（git remote / 仓库路径）
      v
+---------------------------------------------+
|  projects/<project-hash>/observations.jsonl  |
|   （提示、工具调用、结果、项目）               |
+---------------------------------------------+
      |
      | 观察者智能体读取（后台，Haiku）
      v
+---------------------------------------------+
|          模式检测                             |
|   * 用户修正 -> 本能                         |
|   * 错误解决 -> 本能                         |
|   * 重复工作流 -> 本能                       |
|   * 范围判定：项目还是全局？                  |
+---------------------------------------------+
      |
      | 创建/更新
      v
+---------------------------------------------+
|  projects/<project-hash>/instincts/personal/ |
|   * prefer-functional.yaml (0.7) [project]   |
|   * use-react-hooks.yaml (0.9) [project]     |
+---------------------------------------------+
|  instincts/personal/  （全局）                |
|   * always-validate-input.yaml (0.85) [global]|
|   * grep-before-edit.yaml (0.6) [global]     |
+---------------------------------------------+
      |
      | /evolve 聚类 + /promote 提升
      v
+---------------------------------------------+
|  projects/<hash>/evolved/（项目范围）         |
|  evolved/（全局）                            |
|   * commands/new-feature.md                  |
|   * skills/testing-workflow.md               |
|   * agents/refactor-specialist.md            |
+---------------------------------------------+
```

## 项目检测

系统自动检测当前项目：

1. **`CLAUDE_PROJECT_DIR` 环境变量**（最高优先级）
2. **`git remote get-url origin`**——进行哈希以生成可移植的项目 ID（不同机器上的同一仓库具有相同 ID）
3. **`git rev-parse --show-toplevel`**——使用仓库路径作为回退（因机器而异）
4. **全局回退**——若未检测到项目，本能归入全局范围

每个项目获得一个 12 位哈希 ID（例如 `a1b2c3d4e5f6`）。`~/.claude/homunculus/projects.json` 中的注册表文件将 ID 映射到人类可读的名称。

## 快速开始

### 1. 激活观察钩子

请添加到 `~/.claude/settings.json`。

**通过插件安装时**（推荐）：

不要在 `~/.claude/settings.json` 中添加额外的钩子块。Claude Code v2.1+ 会自动加载插件的 `hooks/hooks.json`，`observe.sh` 已在那里注册。

如果之前已将 `observe.sh` 复制到 `~/.claude/settings.json`，请删除重复的 `PreToolUse` / `PostToolUse` 块。重复注册会导致双重执行和 `${CLAUDE_PLUGIN_ROOT}` 解析错误。该变量仅在插件拥有的 `hooks/hooks.json` 条目中生效。

**手动安装到 `~/.claude/skills` 时**，将以下内容添加到 `~/.claude/settings.json`：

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

系统会在首次使用时自动创建目录，但也可以手动创建：

```bash
# 全局目录
mkdir -p ~/.claude/homunculus/{instincts/{personal,inherited},evolved/{agents,skills,commands},projects}

# 项目目录在钩子首次于 git 仓库中运行时自动创建
```

### 3. 使用本能命令

```bash
/instinct-status     # 显示已学习的本能（项目 + 全局）
/evolve              # 将相关本能聚类为技能/命令
/instinct-export     # 将本能导出到文件
/instinct-import     # 导入他人的本能
/promote             # 将项目本能提升至全局范围
/projects            # 列出所有已知项目及其本能数量
```

## 命令

| 命令 | 描述 |
|---------|-------------|
| `/instinct-status` | 显示所有本能（项目范围 + 全局），附带置信度 |
| `/evolve` | 将相关本能聚类为技能/命令，并建议提升 |
| `/instinct-export` | 导出本能（可按范围/领域筛选） |
| `/instinct-import <file>` | 导入本能，附带范围控制 |
| `/promote [id]` | 将项目本能提升至全局范围 |
| `/projects` | 列出所有已知项目及其本能数量 |

## 配置

编辑 `config.json` 以控制后台观察者：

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
| `observer.enabled` | `false` | 启用后台观察者智能体 |
| `observer.run_interval_minutes` | `5` | 观察者分析观察结果的频率 |
| `observer.min_observations_to_analyze` | `20` | 执行分析前的最小观察次数 |

其他行为（观察捕获、本能阈值、项目范围、提升标准）由 `instinct-cli.py` 和 `observe.sh` 中的代码默认值配置。

## 文件结构

```
~/.claude/homunculus/
+-- identity.json           # 个人资料、技能水平
+-- projects.json           # 注册表：项目哈希 -> 名称/路径/远程
+-- observations.jsonl      # 全局观察结果（回退）
+-- instincts/
|   +-- personal/           # 全局自动学习的本能
|   +-- inherited/          # 全局导入的本能
+-- evolved/
|   +-- agents/             # 全局生成的智能体
|   +-- skills/             # 全局生成的技能
|   +-- commands/           # 全局生成的命令
+-- projects/
    +-- a1b2c3d4e5f6/       # 项目哈希（来自 git remote URL）
    |   +-- observations.jsonl
    |   +-- observations.archive/
    |   +-- instincts/
    |   |   +-- personal/   # 项目特定自动学习
    |   |   +-- inherited/  # 项目特定导入
    |   +-- evolved/
    |       +-- skills/
    |       +-- commands/
    |       +-- agents/
    +-- f6e5d4c3b2a1/       # 其他项目
        +-- ...
```

## 范围判定指南

| 模式类型 | 范围 | 示例 |
|-------------|-------|---------|
| 语言/框架规则 | **project** | "使用 React hooks"，"遵循 Django REST 模式" |
| 文件结构偏好 | **project** | "测试放在 `__tests__`/ 中"，"组件放在 src/components/ 中" |
| 代码风格 | **project** | "使用函数式风格"，"优先使用 dataclasses" |
| 错误处理策略 | **project** | "对错误使用 Result 类型" |
| 安全实践 | **global** | "验证用户输入"，"SQL 清理" |
| 通用最佳实践 | **global** | "先写测试"，"始终处理错误" |
| 工具工作流偏好 | **global** | "编辑前先 Grep"，"写前先 Read" |
| Git 实践 | **global** | "Conventional commits"，"小而专注的提交" |

## 本能提升（项目 -> 全局）

当同一本能以高置信度出现在多个项目中时，它就成为提升至全局范围的候选。

**自动提升标准：**
- 2 个以上项目中出现相同的本能 ID
- 平均置信度 >= 0.8

**提升方法：**

```bash
# 提升特定本能
python3 instinct-cli.py promote prefer-explicit-errors

# 自动提升所有符合条件的本能
python3 instinct-cli.py promote

# 预览而不实际执行
python3 instinct-cli.py promote --dry-run
```

`/evolve` 命令也会建议提升候选。

## 置信度分数

置信度随时间演变：

| 分数 | 含义 | 行为 |
|-------|---------|----------|
| 0.3 | 暂定 | 建议但不会强制执行 |
| 0.5 | 中等 | 相关时应用 |
| 0.7 | 强 | 应用自动批准 |
| 0.9 | 几乎确定 | 核心行为 |

**置信度上升时：**
- 模式被重复观察
- 用户未修正建议的行为
- 来自其他来源的相似本能达成一致

**置信度下降时：**
- 用户明确修正了该行为
- 模式长时间未被观察到
- 出现矛盾证据

## 为什么使用钩子而非技能进行观察？

> "v1 依赖技能进行观察。技能是概率性的——根据 Claude 的判断，大约以 50-80% 的概率执行。"

钩子以 **100% 的概率**确定性地执行。这意味着：
- 所有工具调用均被观察
- 模式不会遗漏
- 学习是全面的

## 向后兼容性

v2.1 与 v2.0 和 v1 完全兼容：
- `~/.claude/homunculus/instincts/` 中现有的全局本能继续作为全局本能运行
- v1 中现有的 `~/.claude/skills/learned/` 技能继续运行
- Stop 钩子仍然执行（但现在也为 v2 提供数据）
- 渐进迁移：两者可并行运行

## 隐私保护

- 观察结果保留在用户机器的**本地**
- 项目范围本能按项目隔离
- 仅可导出**本能**（模式）——而非原始观察结果
- 实际代码或对话内容不会被共享
- 导出和提升目标由用户控制

## 相关资料

- [Skill Creator](https://skill-creator.app) - 从仓库历史中生成本能
- Homunculus - 启发 v2 本能驱动架构的社区项目（原子观察、置信度分数、本能进化流水线）
- [The Longform Guide](https://x.com/affaanmustafa/status/2014040193557471352) - 持续学习章节

---

*本能驱动学习：教会 Claude 你的模式，一次一个项目。*

---
name: continuous-learning-v2
description: 通过钩子（hook）观察会话、使用置信度评分创建原子化直觉（instinct），并将其演化为技能（skill）/命令（command）/代理（agent）的基于直觉（instinct）的学习系统。v2.1 新增项目级直觉以预防跨项目污染。
origin: ECC
version: 2.1.0
translated_from: SKILL.md
translated_at: 2026-06-22
---

# 持续学习 v2.1 - 基于直觉（Instinct）的架构

一个先进的持续学习系统，通过置信度评分将您的 Claude Code 会话转化为原子化的"直觉（instinct）"——即小型习得行为——进而成为可复用的知识。

**v2.1** 新增了**项目级直觉（project-scoped instinct）**——React 模式留在您的 React 项目中，Python 规则留在您的 Python 项目中，而通用模式（例如"始终验证输入"）则在全局范围内共享。

## 何时启用

- 设置从 Claude Code 会话中自动学习时
- 通过钩子（hook）配置基于直觉（instinct）的行为提取时
- 为习得行为设置置信度阈值时
- 审查、导出或导入直觉库时
- 将直觉（instinct）演化为完整的技能（skill）、命令（command）或代理（agent）时
- 管理项目级与全局直觉时
- 将直觉从项目提升到全局范围时

## v2.1 中的新特性

| 特性 | v2.0 | v2.1 |
|---------|------|------|
| 存储 | 全局 (~/.claude/homunculus/) | 项目级 (projects/<hash>/) |
| 范围 | 所有直觉随处可用 | 项目级 + 全局 |
| 检测 | 无 | git remote URL / repo path |
| 提升 | 无 | 项目 -> 在 2+ 项目中出现时提升为全局 |
| 命令 | 4 个 (status/evolve/export/import) | 6 个 (+promote/projects) |
| 跨项目 | 存在污染风险 | 默认隔离 |

## v2 中的新特性（对比 v1）

| 特性 | v1 | v2 |
|---------|----|----|
| 观察 | Stop 钩子（会话结束） | PreToolUse/PostToolUse（100% 可靠） |
| 分析 | 主上下文 | 后台代理 (Haiku) |
| 粒度 | 完整技能 | 原子化"直觉（instinct）" |
| 置信度 | 无 | 0.3-0.9 加权 |
| 演化 | 直接到技能 | 直觉 -> 聚类 -> 技能/命令/代理 |
| 共享 | 无 | 导出/导入直觉 |

## 直觉（Instinct）模型

直觉（instinct）是一个小型习得行为：

```yaml
---
id: prefer-functional-style
trigger: "编写新函数时"
confidence: 0.7
domain: "code-style"
source: "session-observation"
scope: project
project_id: "a1b2c3d4e5f6"
project_name: "my-react-app"
---

# 偏好函数式风格

## 行为
在合适的情况下优先使用函数式模式而非类。

## 证据
- 观察到 5 次函数式模式偏好
- 用户于 2025-01-15 将基于类的方法修正为函数式
```

**特性：**
- **原子化** —— 一个触发器，一个行为
- **置信度加权** —— 0.3 = 临时，0.9 = 几乎确定
- **领域标记** —— code-style, testing, git, debugging, workflow 等
- **证据支持** —— 追踪产生该直觉的观察记录
- **范围感知** —— `project`（默认）或 `global`

## 工作原理

```
会话活动（在 git 仓库中）
      |
      | 钩子捕获提示 + 工具使用（100% 可靠）
      | + 检测项目上下文（git remote / repo path）
      v
+---------------------------------------------+
|  projects/<project-hash>/observations.jsonl  |
|   (提示、工具调用、结果、项目)                     |
+---------------------------------------------+
      |
      | 观察者代理读取（后台，Haiku）
      v
+---------------------------------------------+
|          模式检测                             |
|   * 用户修正 -> 直觉                        |
|   * 错误解决方案 -> 直觉                    |
|   * 重复工作流 -> 直觉                      |
|   * 范围决策：项目级还是全局？              |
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
|  projects/<hash>/evolved/ (项目级)           |
|  evolved/ (全局)                             |
|   * commands/new-feature.md                  |
|   * skills/testing-workflow.md               |
|   * agents/refactor-specialist.md            |
+---------------------------------------------+
```

## 项目检测

系统自动检测您的当前项目：

1. **`CLAUDE_PROJECT_DIR` 环境变量**（最高优先级）
2. **`git remote get-url origin`** —— 经过哈希处理生成可移植的项目 ID（同一仓库在不同机器上获得相同 ID）
3. **`git rev-parse --show-toplevel`** —— 使用 repo 路径的备用方案（机器相关）
4. **全局后备** —— 如果无法检测项目，直觉进入全局范围

每个项目获得一个 12 字符的哈希 ID（例如 `a1b2c3d4e5f6`）。`~/.claude/homunculus/projects.json` 中的注册文件将 ID 映射为人类可读的名称。

## 快速开始

### 1. 启用观察钩子（Hook）

添加到您的 `~/.claude/settings.json` 文件中。

**如果作为插件安装**（推荐）：

不要在 `~/.claude/settings.json` 中添加额外的钩子块。Claude Code v2.1+ 会自动加载插件的 `hooks/hooks.json` 文件；`observe.sh` 已在其中注册。

如果您之前已将 `observe.sh` 的行复制到了 `~/.claude/settings.json` 中，请移除重复的 `PreToolUse` / `PostToolUse` 块。重复注册既会导致双重执行，也会产生 `${CLAUDE_PLUGIN_ROOT}` 解析错误；该变量仅在插件所属的 `hooks/hooks.json` 条目中被展开。

**如果手动安装到 `~/.claude/skills` 目录**，请将以下内容添加到 `~/.claude/settings.json`：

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

系统会在首次使用时自动创建目录，但您也可以手动创建：

```bash
# 全局目录
mkdir -p ~/.claude/homunculus/{instincts/{personal,inherited},evolved/{agents,skills,commands},projects}

# 项目目录在钩子首次于 git 仓库中运行时自动创建
```

### 3. 使用直觉（Instinct）命令

```bash
/instinct-status     # 显示习得的直觉（项目级 + 全局）
/evolve              # 将相关直觉聚类为技能/命令
/instinct-export     # 导出直觉到文件
/instinct-import     # 从他人处导入直觉
/promote             # 将项目级直觉提升到全局范围
/projects            # 列出所有已知项目及其直觉数量
```

## 命令

| 命令 | 描述 |
|---------|-------------|
| `/instinct-status` | 显示所有直觉（项目级 + 全局）及其置信度 |
| `/evolve` | 将相关直觉聚类为技能/命令，并建议提升 |
| `/instinct-export` | 导出直觉（可按范围/领域筛选） |
| `/instinct-import <file>` | 导入直觉（含范围检查） |
| `/promote [id]` | 将项目级直觉提升到全局范围 |
| `/projects` | 列出所有已知项目及其直觉数量 |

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
| `observer.enabled` | `false` | 启用后台观察者代理（agent） |
| `observer.run_interval_minutes` | `5` | 观察者分析观察数据的频率 |
| `observer.min_observations_to_analyze` | `20` | 运行分析前的最小观察数 |

其他行为（观察捕获、直觉阈值、项目范围、提升标准）通过 `instinct-cli.py` 和 `observe.sh` 中的代码默认值进行配置。

## 文件结构

```
~/.claude/homunculus/
+-- identity.json           # 您的个人资料、技术水平
+-- projects.json           # 注册表：项目哈希 -> 名称/路径/远程
+-- observations.jsonl      # 全局观察数据（后备）
+-- instincts/
|   +-- personal/           # 全局自动习得的直觉
|   +-- inherited/          # 全局导入的直觉
+-- evolved/
|   +-- agents/             # 全局生成的代理
|   +-- skills/             # 全局生成的技能
|   +-- commands/           # 全局生成的命令
+-- projects/
    +-- a1b2c3d4e5f6/       # 项目哈希（来自 git remote URL）
    |   +-- project.json    # 按项目的元数据镜像（id/name/root/remote）
    |   +-- observations.jsonl
    |   +-- observations.archive/
    |   +-- instincts/
    |   |   +-- personal/   # 项目特定的自动习得直觉
    |   |   +-- inherited/  # 项目特定的导入直觉
    |   +-- evolved/
    |       +-- skills/
    |       +-- commands/
    |       +-- agents/
    +-- f6e5d4c3b2a1/       # 另一个项目
        +-- ...
```

## 范围决策指南

| 模式类型 | 范围 | 示例 |
|-------------|-------|---------|
| 语言/框架规则 | **project** | "使用 React 钩子", "遵循 Django REST 模式" |
| 文件结构偏好 | **project** | "测试放在 `__tests__`/ 中", "组件放在 src/components/ 中" |
| 代码风格 | **project** | "使用函数式风格", "优先使用 Dataclass" |
| 错误处理策略 | **project** | "对错误使用 Result 类型" |
| 安全实践 | **global** | "验证用户输入", "清理 SQL" |
| 通用最佳实践 | **global** | "先写测试", "始终处理错误" |
| 工具工作流偏好 | **global** | "编辑前先 Grep", "写入前先 Read" |
| Git 实践 | **global** | "常规提交（conventional commit）", "小型聚焦的提交" |

## 直觉提升（项目 -> 全局）

当同一个直觉在多个项目中以高置信度出现时，它将成为提升到全局范围的候选。

**自动提升标准：**
- 同一直觉 ID 出现在 2 个以上项目中
- 平均置信度 >= 0.8

**如何提升：**

```bash
# 提升特定直觉
python3 instinct-cli.py promote prefer-explicit-errors

# 自动提升所有符合条件的直觉
python3 instinct-cli.py promote

# 预览而不做实际更改
python3 instinct-cli.py promote --dry-run
```

`/evolve` 命令也会建议提升候选。

## 置信度评分

置信度随时间演化：

| 分数 | 含义 | 行为 |
|-------|---------|----------|
| 0.3 | 临时 | 建议但非强制 |
| 0.5 | 中等 | 相关时应用 |
| 0.7 | 强 | 自动确认应用 |
| 0.9 | 几乎确定 | 核心行为 |

**置信度增加**当：
- 模式被反复观察到
- 用户未修正建议的行为
- 来自其他来源的相似直觉达成一致

**置信度降低**当：
- 用户明确修正了该行为
- 模式长时间未被观察到
- 出现矛盾的证据

## 为什么使用钩子（Hook）而非技能（Skill）进行观察

> "v1 依赖技能进行观察。技能是概率性的——根据 Claude 的判断，大约在 ~50-80% 的时间内被触发。"

钩子（Hook）以 **100%** 的确定性被触发。这意味着：
- 每次工具调用都被观察到
- 没有模式会被遗漏
- 学习是全面的

## 向后兼容性

v2.1 与 v2.0 和 v1 完全兼容：
- `~/.claude/homunculus/instincts/` 中的现有全局直觉仍然作为全局直觉工作
- 来自 v1 的 `~/.claude/skills/learned/` 技能仍然有效
- Stop 钩子仍然工作（但现在也会馈送给 v2）
- 渐进式迁移：两者并行运行

## 隐私

- 观察数据**本地**保留在您的机器上
- 项目级直觉按项目隔离
- 只有**直觉（模式）**可以导出——而非原始观察数据
- 实际代码或对话内容不会被共享
- 您控制着导出和提升的内容

## 相关资源

- [ECC-Tools GitHub App](https://github.com/apps/ecc-tools) - 从仓库历史中生成直觉
- Homunculus - 启发 v2 基于直觉架构的社区项目（原子化观察、置信度评分、直觉演化管道）
- [The Longform Guide](https://x.com/affaanmustafa/status/2014040193557471352) - 持续学习章节

---

*基于直觉的学习：教会 Claude 您的模式，一次一个项目。*

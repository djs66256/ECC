# Antigravity 安装与使用指南

Google 的 [Antigravity](https://antigravity.dev) 是一款 AI 编码 IDE，使用 `.agent/` 目录约定进行配置。ECC 通过其选择性安装系统为 Antigravity 提供了一流支持。

## 快速开始

```bash
# 以 Antigravity 为目标安装 ECC
./install.sh --target antigravity typescript

# 或安装多个语言模块
./install.sh --target antigravity typescript python go
```

上述命令将 ECC 组件安装到项目目录下的 `.agent/` 中，供 Antigravity 加载使用。

## 安装映射原理

ECC 将其组件结构重新映射以匹配 Antigravity 的预期目录布局：

| ECC 源路径 | Antigravity 目标路径 | 内容说明 |
|------------|----------------------|----------|
| `rules/` | `.agent/rules/` | 语言规则与编码规范（扁平化） |
| `commands/` | `.agent/workflows/` | 斜杠命令转为 Antigravity 工作流 |
| `agents/` | `.agent/skills/` | 代理定义转为 Antigravity 技能 |

> **关于 `.agents/`、`.agent/` 和 `agents/` 的说明**：安装器仅明确处理三个源路径的映射：`rules` → `.agent/rules/`、`commands` → `.agent/workflows/`、以及 `agents`（无点前缀）→ `.agent/skills/`。ECC 仓库中带点前缀的 `.agents/` 目录是 **静态布局**，用于 Codex/Antigravity 技能定义和 `openai.yaml` 配置——安装器不会直接映射它。任何 `.agents/` 路径都会回退到默认的脚手架操作。如果你希望 `.agents/skills/` 中的内容在 Antigravity 运行时可用，必须手动将其复制到 `.agent/skills/`。

### 与 Claude Code 的主要区别

- **规则扁平化**：Claude Code 将规则嵌套在子目录下（`rules/common/`、`rules/typescript/`）。Antigravity 期望扁平的 `rules/` 目录——安装器会自动处理这一转换。
- **命令转为工作流**：ECC 的 `/command` 文件存放在 `.agent/workflows/` 中，相当于 Antigravity 中的斜杠命令。
- **代理转为技能**：ECC 的代理定义映射到 `.agent/skills/`，供 Antigravity 加载技能配置。

## 安装后的目录结构

```
your-project/
├── .agent/
│   ├── rules/
│   │   ├── coding-standards.md
│   │   ├── testing.md
│   │   ├── security.md
│   │   └── typescript.md          # 特定语言规则
│   ├── workflows/
│   │   ├── plan.md
│   │   ├── code-review.md
│   │   ├── tdd.md
│   │   └── ...
│   ├── skills/
│   │   ├── planner.md
│   │   ├── code-reviewer.md
│   │   ├── tdd-guide.md
│   │   └── ...
│   └── ecc-install-state.json     # 记录 ECC 安装状态
```

## openai.yaml 代理配置

每个位于 `.agents/skills/` 下的技能目录都包含一个 `agents/openai.yaml` 文件（路径为 `.agents/skills/<skill-name>/agents/openai.yaml`），用于配置该技能在 Antigravity 中的行为：

```yaml
interface:
  display_name: "API Design"
  short_description: "REST API design patterns and best practices"
  brand_color: "#F97316"
  default_prompt: "Design REST API: resources, status codes, pagination"
policy:
  allow_implicit_invocation: true
```

| 字段 | 用途 |
|------|------|
| `display_name` | Antigravity UI 中显示的人类可读名称 |
| `short_description` | 技能的简要描述 |
| `brand_color` | 技能视觉徽标的十六进制颜色 |
| `default_prompt` | 手动调用技能时的建议提示词 |
| `allow_implicit_invocation` | 为 `true` 时，Antigravity 可根据上下文自动激活该技能 |

## 管理安装

### 检查已安装内容

```bash
node scripts/list-installed.js --target antigravity
```

### 修复损坏的安装

```bash
# 首先，诊断问题
node scripts/doctor.js --target antigravity

# 然后，恢复缺失或漂移的文件
node scripts/repair.js --target antigravity
```

### 卸载

```bash
node scripts/uninstall.js --target antigravity
```

### 安装状态

安装器会在 `.agent/ecc-install-state.json` 中记录 ECC 所拥有的文件。这使得安全卸载和修复成为可能——ECC 绝不会触碰其未创建的文件。

## 为 Antigravity 添加自定义技能

如果你要贡献一个新技能并希望在 Antigravity 上可用：

1. 照常在 `skills/your-skill-name/SKILL.md` 下创建技能
2. 在 `agents/your-skill-name.md` 添加代理定义——安装器会在运行时将此路径映射到 `.agent/skills/`，使你的技能在 Antigravity 中可用
3. 在 `.agents/skills/your-skill-name/agents/openai.yaml` 添加 Antigravity 代理配置——这是一个静态仓库布局，供 Codex 用于隐式调用元数据
4. 将 `SKILL.md` 的内容镜像到 `.agents/skills/your-skill-name/SKILL.md`——此静态副本供 Codex 使用，并作为 Antigravity 的参考
5. 在你的 PR 中注明添加了 Antigravity 支持

> **关键区别**：安装器部署 `agents/`（无点）→ `.agent/skills/`——这是使技能在运行时可用的机制。带点前缀的 `.agents/` 目录是独立的静态布局，用于 Codex 的 `openai.yaml` 配置，不会由安装器自动部署。

完整贡献指南请参见 [CONTRIBUTING.md](../CONTRIBUTING.md)。

## 与其他目标的比较

| 特性 | Claude Code | Cursor | Codex | Antigravity |
|------|-------------|--------|-------|-------------|
| 安装目标 | `claude-home` | `cursor-project` | `codex-home` | `antigravity` |
| 配置根目录 | `~/.claude/` | `.cursor/` | `~/.codex/` | `.agent/` |
| 范围 | 用户级 | 项目级 | 用户级 | 项目级 |
| 规则格式 | 嵌套目录 | 扁平 | 扁平 | 扁平 |
| 命令 | `commands/` | 无 | 无 | `workflows/` |
| 代理/技能 | `agents/` | 无 | 无 | `skills/` |
| 安装状态 | `ecc-install-state.json` | `ecc-install-state.json` | `ecc-install-state.json` | `ecc-install-state.json` |

## 故障排除

### 技能无法在 Antigravity 中加载

- 确认项目根目录（而非 home 目录）下存在 `.agent/` 目录
- 检查 `ecc-install-state.json` 是否已创建——如果缺失，请重新运行安装器
- 确保文件使用 `.md` 扩展名且包含有效的前置元数据

### 规则未生效

- 规则必须位于 `.agent/rules/` 下，不能嵌套在子目录中
- 运行 `node scripts/doctor.js --target antigravity` 验证安装

### 工作流不可用

- Antigravity 在工作流目录 `.agent/workflows/` 中查找，而非 `commands/`
- 如果你手动复制了 ECC 命令，请重命名该目录

## 相关资源

- [选择性安装架构](./SELECTIVE-INSTALL-ARCHITECTURE.md) —— 安装系统的底层工作原理
- [选择性安装设计](./SELECTIVE-INSTALL-DESIGN.md) —— 设计决策与目标适配器约定
- [CONTRIBUTING.md](../CONTRIBUTING.md) —— 如何贡献技能、代理和命令

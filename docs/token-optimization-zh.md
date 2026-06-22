# Token 优化指南 (Token Optimization Guide)

减少 token 消耗、延长会话质量、在日常限额内完成更多工作的实用设置与习惯。

> 参见：`rules/common/performance.md` 了解模型选择策略，`skills/strategic-compact/` 了解自动压缩建议。

---

## 推荐设置 (Recommended Settings)

以下是大多数用户的推荐默认值。高级用户可以根据自己的工作负载进一步调整数值——例如，对简单任务将 `MAX_THINKING_TOKENS` 设得更低，对复杂的架构工作则设得更高。

添加到你的 `~/.claude/settings.json`：

```json
{
  "model": "sonnet",
  "env": {
    "MAX_THINKING_TOKENS": "10000",
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku"
  }
}
```

### 各项设置的作用

| 设置项 | 默认值 | 推荐值 | 效果 |
|---------|---------|-------------|--------|
| `model` | opus | **sonnet** | Sonnet 可以很好地处理约 80% 的编码任务。对于复杂推理，使用 `/model opus` 切换到 Opus。成本降低约 60%。 |
| `MAX_THINKING_TOKENS` | 31,999 | **10,000** | 扩展思考 (Extended Thinking) 为内部推理预留了每个请求最多 31,999 个输出 token。降低此值可减少约 70% 的隐藏成本。对于简单任务可设为 `0` 以禁用。 |
| `CLAUDE_CODE_SUBAGENT_MODEL` | _(继承主模型)_ | **haiku** | 子代理 (Subagent)（Task 工具）使用此模型运行。Haiku 成本降低约 80%，足以胜任探索、文件读取和测试运行等任务。 |
| `ECC_CONTEXT_MONITOR_COST_WARNINGS` | 开启 | **订阅用户建议关闭** | 隐藏面向代理的 API 费率估算警告，同时保留上下文耗尽、作用域和循环警告。 |

### 关于自动压缩覆盖设置的社区说明

近期一些 Claude Code 版本有社区报告称，`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` 只能降低压缩阈值，这意味着低于默认值的设置可能导致压缩提前发生，而非延后。如果你的环境出现此情况，请删除该覆盖设置，依赖手动 `/compact` 以及 ECC 的 `strategic-compact` 指南。参见[故障排查](./TROUBLESHOOTING.md)。

### 切换扩展思考 (Extended Thinking)

- **Alt+T**（Windows/Linux）或 **Option+T**（macOS）—— 开启/关闭
- **Ctrl+O** —— 查看思考输出（详细模式）

---

## 模型选择 (Model Selection)

根据任务选择合适的模型：

| 模型 | 最适合 | 成本 |
|-------|----------|------|
| **Haiku** | 子代理探索、文件读取、简单查询 | 最低 |
| **Sonnet** | 日常编码、审查、测试编写、实现 | 中等 |
| **Opus** | 复杂架构、多步骤推理、调试细微问题 | 最高 |

在会话中切换模型：

```
/model sonnet     # 大多数工作的默认选择
/model opus       # 复杂推理
/model haiku      # 快速查询
```

---

## 上下文管理 (Context Management)

### 命令

| 命令 | 使用时机 |
|---------|-------------|
| `/clear` | 在不相关的任务之间使用。过时的上下文会浪费每次后续消息中的 token。 |
| `/compact` | 在逻辑任务断点处（规划完成后、调试完成后、切换关注点之前）。 |
| `/cost` | 查看当前会话的 token 花费。 |

### API 费率成本估算警告

ECC 的上下文监视器 (Context Monitor) 可以通过本地钩子遥测数据输出 API 费率成本估算。如果你使用的是 Claude 订阅，且这些估算不能反映你的实际账单，可以仅禁用面向代理的成本警告：

```bash
export ECC_CONTEXT_MONITOR_COST_WARNINGS=off
```

Windows PowerShell：

```powershell
[Environment]::SetEnvironmentVariable('ECC_CONTEXT_MONITOR_COST_WARNINGS', 'off', 'User')
```

这不会禁用上下文耗尽警告、作用域警告、循环警告、`/cost` 命令或成本遥测文件。

### 战略压缩 (Strategic Compaction)

`strategic-compact` skill（位于 `skills/strategic-compact/`）建议在逻辑间隔处使用 `/compact`，而不是依赖可能中途触发的自动压缩。详情请参见该 skill 的 README 了解钩子设置说明。

**何时压缩：**
- 探索完成后、实现开始之前
- 完成一个里程碑之后
- 调试完成后、继续新工作之前
- 重大上下文切换之前

**不要压缩的情况：**
- 正处于相关变更的中途实现中
- 正在调试一个活跃的问题
- 正在进行多文件重构

### 子代理保护你的上下文

使用子代理（Task 工具）进行探索，而不是在主会话中读取大量文件。子代理可以读取 20 个文件，但只返回摘要——你的主上下文保持干净。

---

## MCP 服务器管理 (MCP Server Management)

每个启用的 MCP 服务器都会向你的上下文窗口添加工具定义。README 中警告：**每个项目保持启用不超过 10 个**。

提示：
- 运行 `/mcp` 查看活跃的服务器及其上下文成本
- 如需进行实时运行时更改，使用 `/mcp` 禁用 Claude Code MCP 服务器。Claude Code 会将这些运行时禁用状态持久化到 `~/.claude.json` 中
- 优先使用 CLI 工具（用 `gh` 代替 GitHub MCP，用 `aws` 代替 AWS MCP）
- 不要依赖 `.claude/settings.json` 或 `.claude/settings.local.json` 来禁用已加载的 Claude Code MCP 服务器；请使用 `/mcp` 来实现
- `ECC_DISABLED_MCPS` 仅在安装/同步流程（如 `install.sh`、`npx ecc-install` 和 Codex MCP 合并）中影响 ECC 生成的 MCP 配置输出。它不是 Claude Code 的实时开关
- `memory` MCP 服务器默认配置但未被任何 skill、agent 或 hook 使用——建议禁用它

---

## Agent Teams 成本警告

[Agent Teams](https://code.claude.com/docs/en/agent-teams)（实验性功能）会生成多个独立的上下文窗口。每个团队成员独立消耗 token。

- 仅在并行性能够带来明确价值的任务中使用（多模块工作、并行审查）
- 对于简单的顺序任务，子代理（Task 工具）更节省 token
- 启用方法：在设置中添加 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`

---

## 未来规划：configure-ecc 集成

`configure-ecc` 安装向导可以在设置过程中提供配置这些环境变量的选项，并附上成本权衡的说明。这将帮助新用户从第一天就开始优化，而不是在遇到限制后才去发现这些设置。

---

## 快速参考 (Quick Reference)

```bash
# 日常工作流
/model sonnet              # 从这里开始
/model opus                # 仅用于复杂推理
/clear                     # 在不相关的任务之间使用
/compact                   # 在逻辑断点处使用
/cost                      # 检查花费

# 环境变量（添加到 ~/.claude/settings.json 的 "env" 块中）
MAX_THINKING_TOKENS=10000
CLAUDE_CODE_SUBAGENT_MODEL=haiku
CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
```

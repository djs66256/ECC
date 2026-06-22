---
name: codehealth-mcp
description: 通过 CodeScene MCP 实现代码结构的实时健康检查（Code Health）— 在编辑前审查，在变更后验证评分变化，在提交和 PR 时做门控。用于代码质量审查、重构、检查 AI 变更是否降低了文件质量，或在提交/PR 前使用。
metadata:
  origin: community
translated_from: codehealth-mcp/SKILL.md
translated_at: 2026-06-22
---

# Code Health MCP (CodeScene) — 代码健康 MCP

面向 AI 辅助编程的结构性可维护性反馈。补充风格/代码检查技能（`coding-standards`、`plankton-code-quality`），提供**设计层面**的健康评分和回归门控。

**上游仓库：** [codescene-oss/codescene-mcp-server](https://github.com/codescene-oss/codescene-mcp-server)
**包名：** `@codescene/codehealth-mcp`（通过 npx 的 stdio 模式）

## 安全与边界

**选择性启用（ECC）：** `mcp-configs/mcp-servers.json` 中的 `codescene` 块仅为模板。ECC 插件安装不会自动启用捆绑的 MCP 服务器。仅在需要时将该项复制到你的配置中。你可以在 ECC 安装/同步时通过 `ECC_DISABLED_MCPS=codescene,...` 排除它。

**凭证：** 不捆绑令牌。请自行设置 `CS_ACCESS_TOKEN`（参见上游仓库中的 [getting-a-personal-access-token.md](https://github.com/codescene-oss/codescene-mcp-server/blob/main/docs/getting-a-personal-access-token.md)）。切勿将令牌提交到仓库。

**工具读取内容：** 调用时，这些工具会分析**本地仓库**中的文件和 git 状态（你传入的路径，以及用于 `analyze_change_set` 的分支上下文）。它们不会自行运行。对于独立模式，请遵循上游隐私文档：[codescene-mcp-server README](https://github.com/codescene-oss/codescene-mcp-server#frequently-asked-questions) 和 [CodeScene 政策](https://codescene.com/policies)。不要将此技能用于你不希望被分析的机密、凭证或路径。

**如果 MCP 不可用（离线、令牌无效、服务器崩溃）：** 不要虚构代码健康评分。告知用户检查已跳过。仅在获得用户明确批准后继续操作。当 MCP 宕机时，优先使用代码检查/测试/验证循环（verification-loop）作为门控。服务器重新连接后重新启用检查。

## 何时使用

- 用户要求**审查代码质量**、**重构**文件，或检查 **AI 变更是否降低了可维护性**
- 在编辑**热点**（hotspot）、遗留模块或不熟悉的文件之前
- 在**提交**或**拉取请求（PR）**前，需要可维护性保障时
- 在大量由 agent 生成的差异（diff）之后 — 验证代码健康（Code Health）没有退化
- 与验证循环（verification-loop）、测试驱动开发工作流（tdd-workflow）或 `/quality-gate` 配合使用，作为结构性检查（非测试/代码检查的替代）

## 何时激活

与**何时使用**的触发条件相同 — ECC 使用此标题进行技能自动激活。

## 工作原理

### 1. 连接 MCP 服务器

将 `mcp-configs/mcp-servers.json` 中的 `codescene` 项复制到你的工具链 MCP 配置中。

**Claude Code**（`~/.claude.json` → `mcpServers`）：

```json
"codescene": {
  "command": "npx",
  "args": ["-y", "@codescene/codehealth-mcp"],
  "env": {
    "CS_ACCESS_TOKEN": "YOUR_CS_ACCESS_TOKEN_HERE"
  }
}
```

**项目级别配置：** 将相同块合并到仓库根目录的 `.mcp.json` 中。

令牌设置在上游仓库中有文档说明（见上方链接）。独立模式不需要付费的 CodeScene 平台账户即可使用下面列出的四个工具。在依赖评分前，重启会话并确认 `codescene` 服务器已连接。

### 2. 仅调用独立工具

| 工具 | 何时使用 |
|------|----------|
| `code_health_review` | **修改文件前**进行完整结构性分析 |
| `code_health_score` | 每次变更后获取快速数值评分（增量检查） |
| `pre_commit_code_health_safeguard` | 阻止引入代码健康退化的提交 |
| `analyze_change_set` | **打开 PR 前**进行分支级别检查 |

**不要**调用仅限平台的工具（例如仓库级技术债务热点列表）。**不要**引用 `delta_analysis` — 独立模式下不可用。

### 3. 解读评分（1–10）

| 范围 | 含义 | Agent 行为 |
|------|------|------------|
| **9.0–10.0** | 绿色 — 健康 | 较安全可扩展；仍建议垂直切片 |
| **4.0–8.9** | 黄色 — 有债务 | 谨慎操作；不做附带重构 |
| **1.0–3.9** | 红色 — 严重债务 | 仅做最小范围改动 |

### 4. 运行反馈循环

**在接触文件之前**

1. 对目标路径运行 `code_health_review`。
2. 记录基准评分和列出的代码坏味道（code smells）。
3. 规划完成任务所需的最小变更。

按评分确定范围：**低于 5** — 仅做最小差异；**5–7** — 不做宽泛重构；**高于 7** — 重构较安全，每次编辑后仍需验证。

**每次变更之后**

1. 对同一文件运行 `code_health_score`。
2. 与 `code_health_review` 的基准评分进行比较。
3. 如果评分**退步**，先修复再继续。当评分低于开始时，绝不标记任务为完成。

**每次提交前** — 对仓库路径运行 `pre_commit_code_health_safeguard`。

**PR 之前** — 对基础分支（例如 `main`）运行 `analyze_change_set`。

## 示例

### 示例：Flask 可维护性改进

在 `pallets/flask` 上，一个仅使用独立工具的 agent 循环：

1. 对目标模块运行 `code_health_review`（基准评分 **4.82**）
2. 针对性重构，处理列出的坏味道
3. 每次编辑后运行 `code_health_score`
4. 提交前运行 `pre_commit_code_health_safeguard`
5. PR 前运行 `analyze_change_set`

结果：代码健康 **4.82 → 9.1**（仅需免费独立令牌）。

### 示例：AGENTS.md 强制执行块

粘贴到项目的 `AGENTS.md` 或 `CLAUDE.md` 中：

```md
## Code Health (CodeScene MCP)

修改任何文件之前：运行 `code_health_review`，记录评分和问题。

- 评分低于 5：问题范围 — 严格控制变更范围。
- 评分 5–7：警告范围 — 不做宽泛重构。

每次变更之后：运行 `code_health_score` 验证增量。

- 如果评分退步：先修复再继续；如果评分下降，绝不标记为完成。

每次提交前：运行 `pre_commit_code_health_safeguard`。

PR 前：运行 `analyze_change_set`。
```

### 示例：反模式与正确循环对比

```markdown
# 错误：先编辑，后检查
[没有使用 code_health_review 的大范围重构]

# 错误：忽略评分下降
"测试通过了" → 代码健康下降却标记任务完成

# 错误：在红色评分文件（低于 5）上做宽泛重构
跨模块的附带清理

# 正确：审查 → 小变更 → 评分 → 提交门控 → analyze_change_set
```

## 与 ECC 的配合使用

| ECC 技能/流程 | Code Health MCP 的角色 |
|---------------|------------------------|
| `coding-standards` | 风格/命名；代码健康 = 结构/复杂度 |
| `plankton-code-quality` | 编写时代码检查/格式化；代码健康 = 编辑前后结构性门控 |
| `verification-loop` / `/quality-gate` | 在"完成"前添加结构性回归检查 |
| `security-review` | 安全与可维护性 — 相关时两者都使用 |
| `tdd-workflow` | 测试通过 != 设计健康 — 重构后检查评分 |

**上下文提示：** ECC 建议保持 MCP 数量较少。在进行实质性编辑时启用 `codescene`；不需要时禁用它。

## 相关技能

- `coding-standards` — 基础编码规范
- `plankton-code-quality` — 编写时代码检查/格式化钩子
- `verification-loop` — 构建/测试/代码检查门控
- `tdd-workflow` — 测试驱动开发
- `security-review` — 安全检查清单
- `documentation-lookup` — 通过 Context7 查询库文档（正交功能）

---
translated_from: PLUGIN_SCHEMA_NOTES.md
translated_at: 2026-06-21
---

# 插件清单 Schema 说明 (Plugin Manifest Schema Notes)

本文档记录了 Claude Code 插件清单验证器中 **未文档化但已强制实施** 的约束条件。

这些规则基于真实的安装失败案例、验证器行为以及对已知工作插件的对比分析。
它们的存在是为了防止静默损坏和反复出现的问题。

如果你要编辑 `.claude-plugin/plugin.json`，请先阅读本文。

---

## 摘要（请先阅读此处）

Claude 插件清单验证器是 **严格且有主见** 的。
它强制执行一些未在公开 schema 参考中完整记录的规则。

最常见的失败模式是：

> 清单看起来合理，但验证器用模糊的错误信息拒绝它，例如
> `agents: Invalid input`

本文档会解释原因。

---

## 必填字段

### `version`（强制）

即使某些示例中省略了 `version` 字段，验证器仍要求它。

如果缺少该字段，安装可能在 marketplace 安装或 CLI 验证期间失败。

示例：

```json
{
  "version": "1.1.0"
}
```

---

## 字段形状规则

以下字段 **必须始终为数组**：

* `commands`
* `skills`
* `hooks`（如果存在）

即使只有一项，**字符串也是不被接受的**。

此规则适用于所有组件路径字段。

---

## `agents` 字段：请勿添加

> 警告：**关键：** 请勿在 `plugin.json` 中添加 `"agents"` 字段。Claude Code 插件验证器会完全拒绝它。

### 为什么这很重要

`agents` 字段不属于 Claude Code 插件清单 schema。任何形式——字符串路径、路径数组或目录数组——都会导致验证错误：

```
agents: Invalid input
```

`agents/` 目录下的 Agent `.md` 文件会按约定自动发现（类似于 hooks）。它们无需在清单中声明。

### 历史

此前，此仓库在 `plugin.json` 中将 agents 列为文件路径数组。这能通过仓库自身的 schema 检查，但无法通过 Claude Code 的实际验证器（该验证器不识别此字段）。已在 #1459 中移除。

---

## 路径解析规则

### Commands 和 Skills

* `commands` 和 `skills` **仅当包裹在数组中时**才接受目录路径
* 显式文件路径最安全且最具前瞻性

---

## 验证器行为说明

* `claude plugin validate` 比某些 marketplace 预览更严格
* 验证可能在本地通过，但如果在安装时路径不明确则可能失败
* 错误信息通常是通用的（`Invalid input`），并不指示根本原因
* 跨平台安装（尤其是 Windows）对路径假设的容忍度更低

请假定验证器是严苛且字面理解的。

---

## `hooks` 字段：请勿添加

> 警告：**关键：** 请勿在 `plugin.json` 中添加 `"hooks"` 字段。这一点由回归测试强制执行。

### 为什么这很重要

Claude Code v2.1+ 会按约定**自动加载**任何已安装插件的 `hooks/hooks.json`。如果你同时在 `plugin.json` 中声明它，你会得到：

```
Duplicate hooks file detected: ./hooks/hooks.json resolves to already-loaded file.
The standard hooks/hooks.json is loaded automatically, so manifest.hooks should
only reference additional hook files.
```

### 反复变更的历史

这在此仓库中引发过多次修复/回滚循环：

| 提交 | 操作 | 触发原因 |
|------|------|----------|
| `22ad036` | 添加 hooks | 用户报告"hooks 未加载" |
| `a7bc5f2` | 移除 hooks | 用户报告"hooks 重复错误"(#52) |
| `779085e` | 添加 hooks | 用户报告"agents 未加载"(#88) |
| `e3a1306` | 移除 hooks | 用户报告"hooks 重复错误"(#103) |

**根本原因：** Claude Code CLI 在不同版本间改变了行为：
- v2.1 之前：需要显式声明 `hooks`
- v2.1+：按约定自动加载，重复时报错

### 当前规则（由测试强制执行）

`tests/hooks/hooks.test.js` 中的测试 `plugin.json does NOT have explicit hooks declaration` 阻止了此问题的再次引入。

**如果你要添加额外的 hook 文件**（非 `hooks/hooks.json`），这些**可以**声明。但标准的 `hooks/hooks.json` **不得**声明。

---

## `mcpServers` 字段：保留空的退出声明

ECC 在仓库根目录保留 `.mcp.json` 供 Codex 插件安装和手动 MCP 设置使用。
Claude Code 也会按约定自动发现插件根目录下的 `.mcp.json` 文件，这会将相同的 MCP 服务器打包到 Claude 插件安装中。
Claude 插件 slug 被有意设置为短名称（`ecc`），但这一退出声明仍然是必需的，因为旧版安装和严格的供应商网关曾在较长插件标识符生成的名称上失败。

请在 `.claude-plugin/plugin.json` 中保留此字段：

```json
{
  "mcpServers": {}
}
```

这个显式的空对象可防止 Claude 插件安装自动加载 ECC 根目录的 MCP 定义。
如果没有这个退出声明，严格的 OpenAI 兼容网关可能会拒绝插件 MCP 工具名称（如 `mcp__plugin_everything-claude-code_github__create_pull_request_review`），因为它们超过了 64 个字符。

需要捆绑 MCP 服务器的用户应手动从 `.mcp.json` 或 `mcp-configs/mcp-servers.json` 配置。

---

## 已知的反模式

以下写法看起来正确但会被拒绝：

* 使用字符串值而非数组
* **以任何形式添加 `"agents"`** —— 这不是可识别的清单字段，会导致 `Invalid input`
* 缺少 `version`
* 依赖路径推断
* 假设 marketplace 行为与本地验证一致
* **添加 `"hooks": "./hooks/hooks.json"`** —— 按约定自动加载，会导致重复错误
* 移除 `"mcpServers": {}` —— 会重新启用 Claude 插件安装时对根目录 `.mcp.json` 的自动发现，并可能产生过长的 MCP 工具名称

避免耍聪明，请显式声明。

---

## 极简已知可用示例

```json
{
  "version": "1.1.0",
  "commands": ["./commands/"],
  "skills": ["./skills/"]
}
```

此结构已通过 Claude 插件验证器的验证。

**重要：** 注意这里既没有 `"hooks"` 字段，也没有 `"agents"` 字段。两者都会按约定自动加载。显式添加任一字段都会导致错误。

---

## 给贡献者的建议

在提交涉及 `plugin.json` 的更改之前：

1. 确保所有组件字段均为数组
2. 包含 `version`
3. **不要**添加 `agents` 或 `hooks` 字段（两者均按约定自动加载）
4. 保留 `"mcpServers": {}`，除非你打算有意识地改变 Claude 插件的 MCP 打包行为
5. 运行：

```bash
claude plugin validate .claude-plugin/plugin.json
```

如有疑问，宁可冗余，切勿偷懒。

---

## 本文档为何存在

此仓库被广泛 fork 并用作参考实现。

在此记录验证器的奇怪行为：

* 防止问题反复出现
* 减少贡献者的挫败感
* 随着生态系统的发展保持插件稳定性

如果验证器发生变化，请先更新本文档。

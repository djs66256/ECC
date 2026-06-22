---
translated_from: README.md
translated_at: 2026-06-22
---

# plugins/ecc — Codex 仓库市场插件目标目录

此目录是 `.agents/plugins/marketplace.json` 指向的插件文件夹。Codex 不会发现其本地市场 `source.path` 为市场根目录本身（`./`）的插件，因此市场条目必须指向一个具体的插件子目录——已针对 Codex CLI 0.137.0 和官方插件文档（`$REPO_ROOT/plugins/<name>`）进行验证。

## 单一事实来源

根据仓库的无重复政策，此处不复制任何 skill 或 MCP 内容。`.codex-plugin/plugin.json` 通过父级相对路径引用规范的根目录内容：

| 清单字段 | 解析路径 |
|---|---|
| `skills` | 仓库根目录下的 `skills/` |
| `mcpServers` | 仓库根目录下的 `.mcp.json` |
| `interface.composerIcon` / `interface.logo` | 仓库根目录下的 `assets/` |

面向仓库根目录包的规范 Codex 插件清单（供官方 `openai/plugins` 目录结构及其他工具链使用）仍位于 `.codex-plugin/plugin.json`。请保持两个清单中的 `name` 和 `version` 同步——`tests/plugin-manifest.test.js` 强制执行此要求，`scripts/release.sh` 会同时更新两者。

## 当前 Codex 插件模式状态

使用此布局后，`codex plugin marketplace add affaan-m/ECC` 可以发现并安装 `ecc@ecc`。从仓库市场加载运行时技能在上游仍不可靠——Codex 仅将插件文件夹复制到其安装缓存中，且本地/个人市场插件并不总是在运行时暴露（参见 [openai/codex#26037](https://github.com/openai/codex/issues/26037) 和 [affaan-m/ECC#2128](https://github.com/affaan-m/ECC/issues/2128)）。

安装后，`codex plugin list` 不足以证明运行时能够加载引用的技能和资源。在 ECC 检出目录中运行：

```bash
node scripts/codex/check-plugin-cache.js
```

该检查会检查 `CODEX_HOME`（或 `~/.codex`）下的安装缓存，如果 `.codex-plugin/plugin.json` 指向的文件未复制到该缓存条目中，则检查失败。

在上游发现相关问题解决之前，受支持的 Codex 路径是 README 中记录的手动同步流程：

```bash
npm install && bash scripts/sync-ecc-to-codex.sh
```

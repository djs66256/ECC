# .codex-plugin — ECC 的 Codex 原生插件

此目录包含 ECC 的 **Codex 插件清单**。

## 目录结构

```
.codex-plugin/
└── plugin.json   — Codex 插件清单（名称、版本、技能引用、MCP 引用）
.mcp.json         — MCP 服务器配置，位于插件根目录（不在 .codex-plugin/ 内部）
```

## 功能概览

- **249 个技能**，来自 `./skills/` ——可复用的 Codex 工作流，涵盖 TDD、安全、
  代码审查、架构等领域
- **6 个 MCP 服务器** ——GitHub、Context7、Exa、Memory、Playwright、Sequential Thinking

## 安装方式

Codex 插件支持基于市场（marketplace）。本仓库在 `.agents/plugins/marketplace.json` 中暴露了一个仓库作用域的市场；
Codex 可通过 CLI 添加并跟踪该市场来源：

```bash
# 添加公共仓库市场
codex plugin marketplace add affaan-m/ECC

# 或在开发时添加本地检出
codex plugin marketplace add /absolute/path/to/ECC
```

市场条目指向 `plugins/ecc/` ——如果本地市场的 `source.path` 设置为市场根目录（`./`），
Codex 将无法发现插件，因此条目必须指向一个具体的插件子目录（参见
[#2128](https://github.com/affaan-m/ECC/issues/2128)）。该精简插件文件夹
引用根目录的 `skills/` 和 `.mcp.json`，确保内容保持单一来源。
添加或更新市场后，重新启动 Codex，然后从插件目录安装或启用 `ecc`。

安装后，`codex plugin list` 仅用于注册检查。在 ECC 检出目录中，
运行缓存检查以验证已安装的清单能否解析其引用的技能、MCP 配置和资源：

```bash
node scripts/codex/check-plugin-cache.js
```

> **插件模式目前在 Codex 上尚不稳定。** 市场发现和安装在此布局下可正常工作，
> 但从本地/仓库市场加载运行时技能在上游尚不可靠
> （[openai/codex#26037](https://github.com/openai/codex/issues/26037)）——Codex
> 仅将插件文件夹复制到其安装缓存中，因此父目录引用的内容可能无法在新会话中暴露。
> 目前更安全且完全受支持的方式是手动同步流程：
> `npm install && bash scripts/sync-ecc-to-codex.sh`。

官方插件目录即将推出。如需通过 OpenAI 官方插件目录审核，请按 `openai/plugins`
仓库结构打包：`plugins/ecc/.codex-plugin/plugin.json`、
`plugins/ecc/skills/` 以及配套的 README/资源。在该列表被接受之前，
请将公共仓库市场视为受支持的 Codex 分发路径，并将发布内容定位为
仓库市场/手动安装方式。

已安装的插件以短名称 `ecc` 注册，确保工具和命令名称不超过提供商长度限制。

## 内置 MCP 服务器

| 服务器 | 用途 |
|---|---|
| `chrome-devtools` | 通过 Chrome DevTools 进行交互式浏览器调试（CDP 会话、性能追踪、控制台/网络检查） |

原有的默认配置（`github`、`context7`、`exa`、`memory`、`playwright`、`sequential-thinking`）已在
2026 年 6 月的连接器审查中退役——它们的功能已由封装 CLI/REST API 的技能或工具原生功能所覆盖。
这些配置仍作为可选条目保留在 `mcp-configs/mcp-servers.json` 中。相关策略及各连接器的理由说明
请参见 `docs/MCP-CONNECTOR-POLICY.md`。

## 注意事项

- 仓库根目录下的 `skills/` 目录是 Codex 插件包的权威来源；
  请勿在 `.codex-plugin/` 内重复存放技能内容。
- ECC 正在转向以技能优先的工作流形式。原有的 `commands/` 目录保留，用于兼容
  仍需斜杠命令入口的工具。
- MCP 服务器凭证继承自启动环境（环境变量）
- 本清单 **不会** 覆盖 `~/.codex/config.toml` 设置

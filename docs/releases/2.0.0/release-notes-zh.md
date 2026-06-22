# ECC 2.0.0 — 代理框架操作系统 (Agent Harness Operating System)

ECC 2.0.0 是 2.0 系列的稳定毕业版本：ECC 作为一个跨框架的代理化工作操作系统。Claude Code 依然是一等公民；Codex、OpenCode、Cursor、Gemini、Zed 以及纯终端工作流共享同一套技能、规则、钩子、MCP 约定、发布门控和运维工作流。

## 亮点

- 涵盖编码、研究、安全、媒体、企业运维和代理工作流共 261 个公开技能。
- ECC 2.0 控制面板基板（control-pane substrate）：跨框架的会话适配器（`ecc.session.v1`），覆盖 Claude Code、Codex、OpenCode 和 dmux。
- MCP 清单（`ecc.mcp.v1`）：跨框架统一的 MCP 服务器配置视图，支持碎片化和漂移检测以及密钥脱敏。
- 工作树生命周期服务（Worktree-lifecycle service）：对并行代理工作树进行确定性冲突预测和安全垃圾回收。
- `orch-*` 编排器技能家族，外加动态工作流团队编排。
- 基于滚动的优化包：`parallel-execution-optimizer`、`benchmark-optimization-loop`、`data-throughput-accelerator`、`latency-critical-systems`、`recursive-decision-ledger`。

## 自 rc.1 以来的加固

从 rc.1 到稳定版之间，大约合入了三十个修复 PR。值得关注的如下：

- **插件钩子在 Node 21+ 上静默空转**（#2184）。钩子运行器依赖 `node -e` 下的 `require.main`，而较新版本的 Node 将其设为 undefined——每个插件钩子都干净地退出但未实际运行。如果你使用的是 Node 21 或更高版本，请立即更新。
- **Windows 可靠性**：`CLAUDE_PLUGIN_ROOT` 路径规范化（#2139）；通过标准输入传递提示词，避免 shell 对其进行破坏（#2174）；断开的符号链接和 chmod 测试保护（#2171, #2176）。
- **安全性**：curl 凭据不放在 argv 中（#2175）；gateguard 现在将 force/path checkout 视为破坏性操作（#2158），并为常规指令门控提供环境变量开关（#2161）；安全公告摄入加固。
- **正确性**：会话结束摘要不再破坏用户消息中的 `$` 序列（#2180）；项目检测在边界上匹配包键名，因此 `preact` 不再被误读为 `react`（#2181）；安装清单打包漏洞修复（#2172）；损坏的旧版命令 shim 被安全截断（#2167）。
- **更精简的默认配置**：更小的 OpenCode 安装范围，带门控的钩子运行时（#2140）；`rules/zh` 从始终加载的默认安装中移除（#2170）。
- **新功能范围**：`kubernetes-patterns` 技能（#2178）；工作树生命周期服务（#2164）；MCP 清单（#2146）；codex-worktree 和 opencode 会话适配器（#2145）；`orch-*` 家族（#2153）。

## 社区启动

ECC Discord 现已上线：<https://discord.gg/36yGMHGFbR>

- 发布动态发布在 #announcements 频道，由本次发布中包含的发布工作流自动发布并置顶（#2201）。
- #pr-and-issues 频道运行实时 PR 和 issue 推送。
- ECC 机器人在服务内响应 `/skill`、`/docs` 和 `/release` 查询。
- #feedback 和 #feature-requests 频道由维护者直接阅读，并影响路线图的制定。

## 安装或升级

```
/plugin marketplace add https://github.com/affaan-m/ECC
/plugin install ecc
```

已有安装：`/plugin update ecc`

完整变更日志：<https://github.com/affaan-m/ECC/compare/v2.0.0-rc.1...v2.0.0>

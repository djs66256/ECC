# Harness 配置质量手册 (Harness Config Quality Playbook)

候选 (Candidate) ID：`adapter-matrix-backed-drift-check`

在处理触及以下内容的 PR（Pull Request）、安装变更或设置建议时，请使用本手册：
MCP（Model Context Protocol）、插件 (plugins)、钩子 (hooks)、命令 (commands)、代理 (agents)、规则 (rules)、安装目标 (install targets) 或 harness 适配器 (adapter) 接口。

## 可接受路径 (Accepted Path)

1. 识别被触及的 harness/配置接口。
2. 从 `docs/architecture/harness-adapter-compliance.md` 或 `scripts/lib/harness-adapter-compliance.js` 获取适配器状态。
3. 记录该 harness 是 `Native`（原生）、`Adapter-backed`（适配器支持的）、`Instruction-backed`（指令驱动的）还是 `Reference-only`（仅参考的）。
4. 从矩阵中命名安装/接入路径及验证命令。
5. 通过使用合并 (merge)、试运行 (dry-run) 或明确的不覆盖行为，保护现有的用户和项目配置。
6. 运行相关的验证门禁：
   - `npm run harness:adapters -- --check`
   - `npm run harness:audit -- --format json`
   - `node tests/lib/install-targets.test.js`
   - `node tests/opencode-plugin-hooks.test.js`
   - `node tests/docs/mcp-management-docs.test.js`
7. 仅当证据与 harness 状态匹配且配置保护行为明确时，才提出配置建议。

## 拒绝路径 (Rejected Path)

除非适配器矩阵和测试能够证明，否则不得声称 Claude 在 Codex、Gemini、Zed、OpenCode 或其他 harness 上具有同等钩子功能 (hook parity)。

不得在没有合并/试运行路径和回滚说明的情况下，覆盖 `settings.json`、MCP 配置、插件清单、规则文件或命令接口。

不得在评估器运行期间切换在线 MCP 服务器、发布插件或编辑用户级别的 harness 配置。

## 最低验证要求 (Minimum Validation)

- `npm run harness:adapters -- --check`
- `npm run harness:audit -- --format json`
- 针对变更接口的聚焦测试（包括安装、插件、MCP 或钩子）
- `git diff --check`
- 当文档变更时运行 Markdown 文档检查 (Markdown lint)

在维护者的 PR 正文或交接文档中，记录适配器状态、风险说明、验证命令以及配置保护行为。

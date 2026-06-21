### 插件清单注意事项

如果你打算编辑 `.claude-plugin/plugin.json`，请注意 Claude 插件验证器会强制执行一些**未在文档中说明但非常严格的限制**，这些限制可能导致安装失败并出现模糊的错误信息（例如 `agents: Invalid input`）。具体来说，组件字段必须是数组，`agents` 不是受支持的清单字段且不得包含在 plugin.json 中，并且需要 `version` 字段以确保可靠的验证和安装。

这些限制在公开示例中并不明显，过去曾多次导致安装失败。这些限制已在 `.claude-plugin/PLUGIN_SCHEMA_NOTES.md` 中详细记录，在对插件清单进行任何更改之前应仔细阅读该文件。

### 自定义端点和网关

ECC (Everything Claude Code) 不会覆盖 Claude Code 的传输设置。如果 Claude Code 配置为通过官方 LLM 网关或兼容的自定义端点运行，该插件仍能正常工作，因为钩子（hooks）、技能（skills）以及任何保留的旧版命令垫片（command shims）在 CLI 成功启动后会本地执行。

请使用 Claude Code 自身的环境/配置来选择传输方式，例如：

```bash
export ANTHROPIC_BASE_URL=https://your-gateway.example.com
export ANTHROPIC_AUTH_TOKEN=your-token
claude
```

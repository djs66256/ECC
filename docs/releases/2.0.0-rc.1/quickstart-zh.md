# ECC v2.0.0-rc.1 快速入门

本指南适用于希望在接触功能开发前验证发布功能面的新贡献者。

## 克隆

```bash
git clone https://github.com/affaan-m/ECC.git
cd ECC
```

从干净的检出目录开始。不要将私有的操作者状态、原始工作区导出、令牌或本地 Hermes 文件复制到仓库中。

## 安装

```bash
npm ci
```

这会安装公开发布面所使用的基于 Node 的验证和打包工具链。

如果想直接从 npm 安装 rc.1 包，而不是从检出目录开始工作：

```bash
npm install ecc-universal@next
```

`next` 当前解析为 `ecc-universal@2.0.0-rc.1`；在发布候选窗口期间，`latest` 仍保持在 `1.10.0`。

## 验证

```bash
node tests/run-all.js
```

预期结果：所有测试通过，零失败。如需检查发布特定的偏差，请运行针对性检查：

```bash
node tests/docs/ecc2-release-surface.test.js
```

然后检查本地可观测性面：

```bash
npm run observability:ready
```

这会运行[可观测性就绪门控](../../architecture/observability-readiness.md)，检查循环状态、会话追踪、工具链审计和 ECC2 工具风险日志。

## 第一个 Skill

首先阅读 `skills/hermes-imports/SKILL.md`。

它展示了预期的 ECC 2.0 模式：

- 获取一个重复的操作者工作流
- 移除凭据、私有路径、原始工作区导出和个人记忆
- 保留持久的工作流形态
- 将净化后的结果发布为可复用的 `SKILL.md`

不要一开始就批量导入私有的 Hermes 工作流。从一个可复用的 skill 提炼开始。

## 切换工具链

在不同工具链之间使用相同的 skill 源：

- Claude Code 通过 Claude 插件和原生钩子使用 ECC。
- Codex 通过 `AGENTS.md`、`.codex-plugin/plugin.json` 和 MCP 参考配置使用 ECC。
- OpenCode 通过 OpenCode 包/插件面使用 ECC。

可移植单元仍然是 `skills/*/SKILL.md`。特定于工具链的文件应加载或适配该源，而不是重新定义工作流。

## 后续文档

- [Hermes 设置](../../HERMES-SETUP.md)
- [跨工具链架构](../../architecture/cross-harness.md)
- [发布说明](release-notes.md)

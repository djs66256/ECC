# ECC 1.10.1 版本发布公告草稿

ECC 1.10.1 是继 1.10.0 之后的稳定性修复版本。

本版本专注于安装正确性、跨平台命名清晰度、Windows/PowerShell 恢复、Cursor 项目安装正确性以及 Claude Code 钩子兼容性。这不是一个功能密集的版本。

## 稳定性修复内容

- npm/package/release 各表面已对齐，`ecc-universal@1.10.0` 已在 npm 上发布
- 修复了 Windows 区域设置/路径和 PowerShell 安装路径回归问题
- 修复了 Bash 钩子进程风暴回归问题
- 修复了 Claude Code 2.1.x 钩子 schema 兼容性问题
- 修复了 Cursor 原生项目安装路径：
  - `.cursor/hooks.json` 现在包含所需的 schema/version 表面
  - `.cursor/mcp.json` 已写入原生 Cursor 项目位置
- continuous-learning-v2 现在接受 `claude-desktop` 作为有效入口点
- Windows observe 路径现在跳过 `AppInstallerPythonRedirector.exe`
- 文档现在更清晰地区分插件安装和完整手动安装

## 1.10.1 的目标

- 使当前安装各表面可预测
- 减少过时的命名/安装指导
- 修复 1.10.0 遗留的回归问题
- 为用户提供一个稳定的更新点，而不是拼凑各种问题和讨论中的修复

## 包含的版本修复

- `#1543` Cursor 原生项目钩子 + MCP 安装修复
- `#1524` Claude Code v2.1.116 在 `settings.local.json` 中的 argv-dup 缓解措施
- `#1522` continuous-learning-v2 接受 `claude-desktop` 作为有效入口点
- `#1511` Windows observe 路径跳过 `AppInstallerPythonRedirector.exe`
- `#1546` continuous-learning-v2 插件快速启动修正
- `#1535` hero overflow 后续修复

## 重要命名说明

- Claude marketplace/插件标识符：`everything-claude-code@everything-claude-code`
- npm 包：`ecc-universal`
- GitHub 仓库：`affaan-m/everything-claude-code`

这些是故意不同的表面。插件标识符遵循 Anthropic marketplace 规则；npm 包保持为 `ecc-universal`。

## 仍在监控中

这应作为一个稳定性发布进行公告，而不是"所有边缘问题都已解决"。

我们仍在关注：
- macOS、Windows、Linux 各操作系统的特定边缘情况
- shell 特定行为差异
- Cursor 与 Claude 插件安装路径不匹配问题（仅在旧版或混合安装中出现）
- 第三方提供商/工具名称兼容性报告（仍需在当前 main 分支上复现）

当前监控列表示例：
- `#1520` 除非在当前安装程序上重新出现复现，否则可能已过时
- `#1516` 除非在当前 `main` 上复现，否则不会成为阻塞问题
- `#1484` 仍是一个 Windows 综合/监控列表问题，而非活跃发布阻塞

## 推荐的更新指南

如果你遇到 1.10.0 的安装/运行时问题：
1. 更新到最新的包/插件表面
2. 避免混合使用插件安装和完整手动仓库拷贝，除非文档明确说明
3. 如果问题仍然存在，请报告：
   - 操作系统 + shell
   - Claude Code/Cursor 版本
   - 使用的安装方法
   - 确切的标准错误输出/输出
   - 问题是插件安装、npm 安装、仓库同步还是 Cursor 项目安装

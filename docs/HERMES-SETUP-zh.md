# Hermes x ECC 设置指南

Hermes 是操作员外壳（operator shell），ECC 是其背后的可复用系统。

本指南是用于运行内容运营、外联推广、调研、销售运营、财务审核和工程工作流的 Hermes 技术栈的公开、脱敏版本，所有这些操作均在一个终端原生界面中完成。

## 公开提供的内容

- 本仓库中的 ECC 技能（skills）、代理（agents）、命令（commands）、钩子（hooks）和 MCP 配置
- Hermes 生成的可稳定复用的工作流技能
- 一份文档化的操作员拓扑结构，涵盖聊天、定时任务、工作区内存和分发流程
- 用于公开分享该技术栈的启动推广材料

本指南不包含私密密钥、实时令牌、个人数据或原始的 `~/.hermes` 导出内容。

## 架构

使用 Hermes 作为前端入口，ECC 作为可复用的工作流基础层。

```text
Telegram / CLI / TUI
        ↓
      Hermes
        ↓
 ECC skills + hooks + MCPs + generated workflow packs
        ↓
 Google Drive / GitHub / browser automation / research APIs / media tools / finance tools
```

## 公开工作区映射

将此作为最小化表面来重现该设置，而不会泄露私有状态。

- `~/.hermes/config.yaml`
  - 模型路由（model routing）
  - MCP 服务器注册
  - 插件加载
- `~/.hermes/skills/ecc-imports/`
  - 为 Hermes 原生使用而导入的 ECC 技能
- `skills/hermes-generated/`
  - 从反复的 Hermes 会话中提炼出的操作员模式
- `~/.hermes/plugins/`
  - 用于钩子、提醒和特定工作流工具粘合的桥接插件
- `~/.hermes/cron/jobs.json`
  - 带有显式提示词和渠道的定时自动化运行任务
- `~/.hermes/workspace/`
  - 业务、运营、健康、内容和内存类工作产物

## 推荐能力栈

### 核心

- Hermes：用于聊天、定时任务、编排和工作区状态管理
- ECC：用于技能、规则、提示词和跨工具链约定
- GitHub + Context7 + Exa + Firecrawl + Playwright 作为基础 MCP 层

### 内容

- FFmpeg：用于本地剪辑和合成
- Remotion：用于可编程视频片段
- fal.ai：用于图像/视频生成
- ElevenLabs：用于语音、音频清理和音频打包
- CapCut 或 VectCutAPI：用于最终社交媒体原生风格的精修

### 业务运营

- Google Drive：作为文档、表格、演示文稿和调研资料的系统记录层
- Stripe：用于收入和支付运营
- GitHub：用于工程执行
- Telegram 和 iMessage 风格渠道：用于紧急提醒和审批

## 仍需本地认证的项目

以下项目保持本地配置，应由每位操作员自行配置：

- Google OAuth 令牌（用于 Drive / Docs / Sheets / Slides）
- X / LinkedIn / 对外分发凭据
- Stripe 密钥
- 浏览器自动化凭据及隐身/代理设置
- 任何 CRM 或项目系统凭据（如 Linear 或 Apollo）
- 如果启用了健康自动化，则需要 Apple Health 导出或导入路径

## 建议的启动顺序

0. 首先运行 `ecc migrate audit --source ~/.hermes` 来盘点遗留工作区，查看哪些部分已可直接映射到 ECC2。
0.5. 在导入任何内容之前，先规划并搭建迁移产物：
   - 使用 `ecc migrate plan` 和 `ecc migrate scaffold` 生成可审阅的计划
   - 使用 `ecc migrate import-skills --output-dir migration-artifacts/skills` 搭建可复用的遗留技能
   - 使用 `ecc migrate import-tools --output-dir migration-artifacts/tools` 搭建工具翻译模板
   - 使用 `ecc migrate import-plugins --output-dir migration-artifacts/plugins` 搭建桥接插件模板
   - 使用 `ecc migrate import-schedules --dry-run` 预览定期任务
   - 使用 `ecc migrate import-remote --dry-run` 预览网关分发
   - 使用 `ecc migrate import-env --dry-run` 预览安全的环境/服务上下文
   - 使用 `ecc migrate import-memory` 导入脱敏的工作区内存
1. 安装 ECC 并使用 `node tests/run-all.js` 验证基础工具链设置；预期结果为零失败的测试摘要。
2. 安装 Hermes 并将其指向导入的 ECC 技能。
3. 注册你日常实际使用的 MCP 服务器。
4. 首先认证 Google Drive，然后认证 GitHub，最后认证分发渠道。
5. 从较小规模的定时任务开始：就绪检查、内容问责、收件箱分类、收入监控。
6. 只有在完成上述步骤后，再添加较重的个人工作流，如健康管理、关系图谱或对外联系序列。

## 相关文档

- [Hermes/OpenClaw 迁移指南](HERMES-OPENCLAW-MIGRATION.md)
- [跨工具链架构](architecture/cross-harness.md)

## 为何选择 Hermes x ECC

当你需要以下能力时，这套技术栈非常有用：

- 一个终端原生的场所，用于运行商业和工程运营
- 可复用的技能，而非一次性的提示词
- 能够提醒、审计和升级处理的自动化
- 一个能展示系统形态但又不暴露私有操作员状态的公开仓库

## 公开发布候选版范围

ECC v2.0.0-rc.1 现已记录 Hermes 的表面形态并发布了启动推广材料。

剩余的非公开部分可在后续分层添加：

- 更多脱敏模板
- 更丰富的公开示例
- 更多生成的工作流包
- 更紧密的 CRM 和 Google Workspace 集成

---
description: 针对 agent、hook、MCP、权限和密钥等层面运行 AgentShield。
agent: everything-claude-code:security-reviewer
subtask: true
translated_from: security-scan.md
translated_at: 2026-06-21
---

# 安全扫描命令

对当前项目或指定目标路径运行 AgentShield，然后将发现结果转化为按优先级排序的修复计划。

## 用法

`/security-scan [path] [--format text|json|markdown|html] [--min-severity low|medium|high|critical] [--fix]`

- `path`（可选）：默认为当前项目。可以使用 `.claude/` 路径、仓库根目录或已检入的模板目录。
- `--format`：输出格式。`json` 用于 CI、`markdown` 用于交接、`html` 用于独立审查报告。
- `--min-severity`：过滤掉优先级较低的发现。
- `--fix`：仅应用 AgentShield 中明确标记为安全且可自动修复的修复项。

## 确定性引擎

优先使用打包的扫描器：

```bash
npx ecc-agentshield scan --path "${TARGET_PATH:-.}" --format text
```

如果是本地 AgentShield 开发，请从 AgentShield 检出目录运行：

```bash
npm run scan -- --path "${TARGET_PATH:-.}" --format text
```

请勿编造发现结果。以 AgentShield 输出为事实依据，并将扫描器的事实与后续判断分开处理。

## 审查清单

1. 首先识别活跃的运行时发现：
   - 硬编码的密钥
   - 过宽的权限
   - 可执行的 hook
   - 使用 shell、文件系统、远程传输或未固定版本 `npx` 的 MCP 服务器
   - 处理不可信内容时缺乏防御机制的 agent 提示词
2. 将低置信度的清单单独归类：
   - 文档示例
   - 模板示例
   - 插件清单
   - 项目本地的可选设置
3. 对于每个严重或高风险的发现，返回：
   - 文件路径
   - 严重级别
   - 运行时置信度
   - 为什么重要
   - 精确的修复方案
   - 是否可安全自动修复
4. 如果请求了 `--fix`，在应用修复之前说明计划中的编辑内容。
5. 修复后重新运行扫描，并报告修复前后的评分。

## 输出约定

返回：

1. 安全等级和评分。
2. 按严重级别和运行时置信度统计的数量。
3. 严重/高风险发现及其精确路径。
4. 低置信度发现单独分组列出。
5. 一份修复优先级顺序。
6. 已运行的命令以及扫描是本地执行、CI 执行还是通过 npx 执行。

## CI 模式

在 GitHub Actions 中使用 AgentShield 作为强制门禁：

```yaml
- uses: affaan-m/agentshield@v1
  with:
    path: "."
    min-severity: "medium"
    fail-on-findings: true
```

## 链接

- Skill：`skills/security-scan/SKILL.md`
- Agent：`agents/security-reviewer.md`
- 扫描器：<https://github.com/affaan-m/agentshield>

## 参数

$ARGUMENTS：
- 可选的目标路径
- 可选的 AgentShield 标志

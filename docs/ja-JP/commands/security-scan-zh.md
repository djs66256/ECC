---
description: 针对Agent、Hook、MCP、权限和密钥表面对项目运行AgentShield。
agent: everything-claude-code:security-reviewer
subtask: true
translated_from: security-scan.md
translated_at: 2026-06-21
---

# 安全扫描命令

对当前项目或目标路径运行AgentShield，并将发现项转换为带优先级的修复计划。

## 使用方法

`/security-scan [path] [--format text|json|markdown|html] [--min-severity low|medium|high|critical] [--fix]`

- `path`（可选）：默认为当前项目。可使用`.claude/`路径、仓库根目录或已检入的模板目录。
- `--format`：输出格式。CI使用`json`，交接使用`markdown`，独立审查报告使用`html`。
- `--min-severity`：过滤低优先级的发现项。
- `--fix`：仅应用被明确标记为安全且可自动修复的AgentShield修复。

## 确定性引擎

优先使用打包的扫描器：

```bash
npx ecc-agentshield scan --path "${TARGET_PATH:-.}" --format text
```

对于本地AgentShield开发，从AgentShield检出目录运行：

```bash
npm run scan -- --path "${TARGET_PATH:-.}" --format text
```

不要自行编造发现项。将AgentShield的输出作为可信来源，将扫描器的事实与后续判断相分离。

## 审查清单

1. 首先识别活跃的运行时发现项：
   - 硬编码的密钥
   - 过宽的权限
   - 可执行的钩子
   - 包含Shell、文件系统、远程传输或未固定`npx`的MCP服务器
   - 无防御机制处理不可信内容的Agent提示词
2. 隔离低可信度的清单：
   - 文档示例
   - 模板示例
   - 插件清单
   - 项目本地的可选设置
3. 对于每个critical或high发现项，返回：
   - 文件路径
   - 严重程度
   - 运行时可信度
   - 重要的原因
   - 精确的修复方法
   - 自动修复是否安全
4. 当请求`--fix`时，在应用修复之前说明计划中的编辑。
5. 修复后重新运行扫描，并报告前后得分。

## 输出约定

返回内容：

1. 安全等级与评分。
2. 按严重程度和运行时可信度分类的数量。
3. 带有精确路径的critical/high发现项。
4. 低可信度的发现项单独分组。
5. 修复顺序。
6. 已执行的命令，以及扫描是在本地、CI还是基于npx进行的。

## CI模式

在GitHub Actions中使用AgentShield作为强制门禁：

```yaml
- uses: affaan-m/agentshield@v1
  with:
    path: "."
    min-severity: "medium"
    fail-on-findings: true
```

## 链接

- 技能：`skills/security-scan/SKILL.md`
- Agent：`agents/security-reviewer.md`
- 扫描器：<https://github.com/affaan-m/agentshield>

## 参数

$ARGUMENTS:
- 可选的目标路径
- 可选的AgentShield标志

---
name: security-scan
description: 使用 AgentShield 扫描您的 Claude Code 配置（.claude/ 目录），检查安全漏洞、配置错误和注入风险。检查 CLAUDE.md、settings.json、MCP 服务器、钩子和 Agent 定义。
metadata:
  origin: ECC
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# 安全扫描技能 (Security Scan Skill)

使用 [AgentShield](https://github.com/affaan-m/agentshield) 审计您的 Claude Code 配置是否存在安全问题。

## 何时激活 (When to Activate)

- 设置新的 Claude Code 项目时
- 修改 `.claude/settings.json`、`CLAUDE.md` 或 MCP 配置后
- 提交配置变更前
- 接手已有 Claude Code 配置的新仓库时
- 定期安全卫生检查

## 扫描内容 (What It Scans)

| 文件 | 检查项 |
|------|--------|
| `CLAUDE.md` | 硬编码密钥、自动执行指令、提示注入模式 |
| `settings.json` | 过度宽松的允许列表、缺失的拒绝列表、危险的绕过标志 |
| `mcp.json` | 有风险的 MCP 服务器、硬编码的环境密钥、npx 供应链风险 |
| `hooks/` | 通过插值实现的命令注入、数据泄露、静默错误抑制 |
| `agents/*.md` | 无限制的工具访问、提示注入面、缺失的模型规格 |

## 前提条件 (Prerequisites)

必须安装 AgentShield。检查并在需要时安装：

```bash
# Check if installed
npx ecc-agentshield --version

# Install globally (recommended)
npm install -g ecc-agentshield

# Or run directly via npx (no install needed)
npx ecc-agentshield scan .
```

## 使用方法 (Usage)

### 基础扫描 (Basic Scan)

对当前项目的 `.claude/` 目录运行扫描：

```bash
# Scan current project
npx ecc-agentshield scan

# Scan a specific path
npx ecc-agentshield scan --path /path/to/.claude

# Scan with minimum severity filter
npx ecc-agentshield scan --min-severity medium
```

### 输出格式 (Output Formats)

```bash
# Terminal output (default) — colored report with grade
npx ecc-agentshield scan

# JSON — for CI/CD integration
npx ecc-agentshield scan --format json

# Markdown — for documentation
npx ecc-agentshield scan --format markdown

# HTML — self-contained dark-theme report
npx ecc-agentshield scan --format html > security-report.html
```

### 自动修复 (Auto-Fix)

自动应用安全的修复（仅修复标记为可自动修复的项目）：

```bash
npx ecc-agentshield scan --fix
```

此项操作将：
- 将硬编码密钥替换为环境变量引用
- 将通配符权限收紧为限定范围的替代方案
- 绝不修改仅建议手动处理的项目

### Opus 4.6 深度分析 (Opus 4.6 Deep Analysis)

运行对抗性三 Agent 管道进行更深入的分析：

```bash
# Requires ANTHROPIC_API_KEY
export ANTHROPIC_API_KEY=your-key
npx ecc-agentshield scan --opus --stream
```

此过程运行：
1. **攻击方（红队）** — 寻找攻击向量
2. **防御方（蓝队）** — 推荐加固措施
3. **审计方（最终裁决）** — 综合双方视角

### 初始化安全配置 (Initialize Secure Config)

从头搭建新的安全 `.claude/` 配置框架：

```bash
npx ecc-agentshield init
```

创建内容：
- `settings.json`，包含限定范围的权限和拒绝列表
- `CLAUDE.md`，包含安全最佳实践
- `mcp.json` 占位文件

### GitHub Action

将其添加到您的 CI 管道中：

```yaml
- uses: affaan-m/agentshield@v1
  with:
    path: '.'
    min-severity: 'medium'
    fail-on-findings: true
```

## 严重级别 (Severity Levels)

| 等级 | 分数 | 含义 |
|-------|-------|-------|
| A | 90-100 | 安全配置 |
| B | 75-89 | 次要问题 |
| C | 60-74 | 需要注意 |
| D | 40-59 | 重大风险 |
| F | 0-39 | 严重漏洞 |

## 结果解读 (Interpreting Results)

### 严重发现（立即修复）
- 配置文件中的硬编码 API 密钥或令牌
- 允许列表中的 `Bash(*)`（无限制的 Shell 访问权限）
- 钩子中通过 `${file}` 插值实现的命令注入
- 运行 Shell 的 MCP 服务器

### 高危发现（上线前修复）
- CLAUDE.md 中的自动执行指令（提示注入向量）
- 权限配置中缺失拒绝列表
- 拥有不必要 Bash 访问权限的 Agent

### 中等发现（建议修复）
- 钩子中的静默错误抑制（`2>/dev/null`、`|| true`）
- 缺失 PreToolUse 安全钩子
- MCP 服务器配置中的 `npx -y` 自动安装

### 信息发现（仅供参考）
- MCP 服务器缺少描述
- 禁止性指令被正确标记为良好实践

## 链接 (Links)

- **GitHub**: [github.com/affaan-m/agentshield](https://github.com/affaan-m/agentshield)
- **npm**: [npmjs.com/package/ecc-agentshield](https://www.npmjs.com/package/ecc-agentshield)

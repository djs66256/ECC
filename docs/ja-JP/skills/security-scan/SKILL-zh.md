---
name: security-scan
description: 使用 AgentShield 扫描 Claude Code 配置（.claude/ 目录）中的安全漏洞、配置错误和注入风险。检查 CLAUDE.md、settings.json、MCP 服务器、钩子和代理定义。
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Security Scan Skill  (安全扫描技能)

使用 [AgentShield](https://github.com/affaan-m/agentshield) 审计 Claude Code 配置中的安全问题。

## 触发时机

- 设置新的 Claude Code 项目时
- 修改 `.claude/settings.json`、`CLAUDE.md` 或 MCP 配置后
- 提交配置变更之前
- 加入带有现有 Claude Code 配置的新仓库时
- 定期进行安全卫生检查

## 扫描目标

| 文件 | 检查内容 |
|------|--------|
| `CLAUDE.md` | 硬编码密钥、自动执行指令、提示词注入模式（Prompt Injection） |
| `settings.json` | 过于宽松的允许列表、缺失的拒绝列表、危险的绕过标志 |
| `mcp.json` | 有风险的 MCP 服务器、硬编码的环境密钥、npx 供应链风险 |
| `hooks/` | 通过插值导致的命令注入、数据泄露、静默错误抑制 |
| `agents/*.md` | 无限制的工具访问、提示词注入面、缺失的模型规格 |

## 前提条件

需要安装 AgentShield。请确认并在必要时安装：

```bash
# 检查是否已安装
npx ecc-agentshield --version

# 全局安装（推荐）
npm install -g ecc-agentshield

# 或通过 npx 直接运行（无需安装）
npx ecc-agentshield scan .
```

## 使用方法

### 基本扫描

针对当前项目的 `.claude/` 目录运行：

```bash
# 扫描当前项目
npx ecc-agentshield scan

# 扫描特定路径
npx ecc-agentshield scan --path /path/to/.claude

# 使用最低严重度过滤器进行扫描
npx ecc-agentshield scan --min-severity medium
```

### 输出格式

```bash
# 终端输出（默认） — 带评级的彩色报告
npx ecc-agentshield scan

# JSON — 用于 CI/CD 集成
npx ecc-agentshield scan --format json

# Markdown — 用于文档
npx ecc-agentshield scan --format markdown

# HTML — 自包含的深色主题报告
npx ecc-agentshield scan --format html > security-report.html
```

### 自动修复

自动应用安全的修复（仅限标记为可自动修复的修复项）：

```bash
npx ecc-agentshield scan --fix
```

这将执行以下操作：
- 将硬编码的密钥替换为环境变量引用
- 将通配符权限收紧为限定范围的替代方案
- 不会修改仅限手动处理的建议

### Opus 4.6 深度分析

运行对抗性三代理流水线以进行更深入的分析：

```bash
# 需要 ANTHROPIC_API_KEY
export ANTHROPIC_API_KEY=your-key
npx ecc-agentshield scan --opus --stream
```

这将执行以下操作：
1. **攻击者（红队）** — 发现攻击向量
2. **防御者（蓝队）** — 推荐强化措施
3. **审计员（最终裁决）** — 综合双方观点

### 安全配置初始化

从头构建新的安全 `.claude/` 配置：

```bash
npx ecc-agentshield init
```

创建的内容包括：
- 具有限定权限和拒绝列表的 `settings.json`
- 包含安全最佳实践的 `CLAUDE.md`
- `mcp.json` 占位符

### GitHub Action

添加到 CI 流水线：

```yaml
- uses: affaan-m/agentshield@v1
  with:
    path: '.'
    min-severity: 'medium'
    fail-on-findings: true
```

## 严重度等级

| 等级 | 分数 | 含义 |
|-------|-------|---------|
| A | 90-100 | 安全配置 |
| B | 75-89 | 轻微问题 |
| C | 60-74 | 需要注意 |
| D | 40-59 | 重大风险 |
| F | 0-39 | 严重漏洞 |

## 结果解读

### 严重发现（立即修复）
- 配置文件中的硬编码 API 密钥或令牌
- 允许列表中的 `Bash(*)`（无限制的 shell 访问）
- 通过 `${file}` 插值导致的钩子命令注入
- 执行 shell 的 MCP 服务器

### 高危发现（上线前修复）
- CLAUDE.md 中的自动执行指令（提示词注入向量）
- 权限中缺失的拒绝列表
- 拥有不必要 Bash 访问权限的代理

### 中等发现（建议修复）
- 钩子中的静默错误抑制（`2>/dev/null`、`|| true`）
- 缺失的 PreToolUse 安全钩子
- MCP 服务器配置中的 `npx -y` 自动安装

### 信息性发现（知悉即可）
- MCP 服务器缺少描述
- 正确标记的禁止指令（良好实践）

## 链接

- **GitHub**: [github.com/affaan-m/agentshield](https://github.com/affaan-m/agentshield)
- **npm**: [npmjs.com/package/ecc-agentshield](https://www.npmjs.com/package/ecc-agentshield)

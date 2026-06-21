---
translated_from: README.md
translated_at: 2026-06-21
---

# 适用于 CodeBuddy 的 Everything Claude Code（ECC）

将 Everything Claude Code (ECC) 工作流引入 CodeBuddy IDE。本仓库提供自定义命令、智能体 (agent)、技能 (skill) 和规则 (rule)，可通过统一的 Target Adapter 架构安装到任意 CodeBuddy 项目中。

## 快速开始（推荐）

使用统一的安装系统进行全生命周期管理：

```bash
# 使用默认配置安装
node scripts/install-apply.js --target codebuddy --profile developer

# 使用完整配置安装（所有模块）
node scripts/install-apply.js --target codebuddy --profile full

# 预览模式查看变更
node scripts/install-apply.js --target codebuddy --profile full --dry-run
```

## 管理命令

```bash
# 检查安装健康状态
node scripts/doctor.js --target codebuddy

# 修复安装
node scripts/repair.js --target codebuddy

# 干净卸载（通过 install-state 追踪）
node scripts/uninstall.js --target codebuddy
```

## Shell 脚本（旧版）

旧版 Shell 脚本仍可用于快速配置：

```bash
# 安装到当前项目
cd /path/to/your/project
.codebuddy/install.sh

# 全局安装
.codebuddy/install.sh ~
```

## 包含内容

### 命令（Commands）

命令是通过 CodeBuddy 聊天中的 `/` 菜单调用的按需工作流。所有命令均直接复用项目根目录下 `commands/` 文件夹中的内容。

### 智能体（Agents）

智能体是拥有特定工具配置的专用 AI 助手。所有智能体均直接复用项目根目录下 `agents/` 文件夹中的内容。

### 技能（Skills）

技能是通过聊天中的 `/` 菜单调用的按需工作流。所有技能均直接复用项目根目录下 `skills/` 文件夹中的内容。

### 规则（Rules）

规则提供始终生效的约束和上下文，指导智能体如何处理您的代码。规则会被扁平化为带命名空间的文件（例如 `common-coding-style.md`）以兼容 CodeBuddy。

## 项目结构

```
.codebuddy/
├── commands/           # 命令文件（从项目根目录复用）
├── agents/             # 智能体文件（从项目根目录复用）
├── skills/             # 技能文件（从 skills/ 复用）
├── rules/              # 规则文件（从 rules/ 扁平化）
├── ecc-install-state.json  # 安装状态追踪
├── install.sh          # 旧版安装脚本
├── uninstall.sh        # 旧版卸载脚本
└── README.md           # 本文件
```

## Target Adapter 安装的优势

- **安装状态追踪**：安全卸载，仅移除 ECC 管理的文件
- **健康检查 (Doctor)**：验证安装完整性并检测偏差
- **修复 (Repair)**：自动修复损坏的安装
- **选择性安装**：通过配置文件选择特定模块
- **跨平台**：基于 Node.js，支持 Windows/macOS/Linux

## 推荐工作流

1. **从规划开始**：使用 `/plan` 命令分解复杂功能
2. **先写测试**：实现前调用 `/tdd` 命令
3. **审查代码**：编码后使用 `/code-review`
4. **检查安全**：对认证、API 端点或敏感数据处理再次使用 `/code-review`
5. **修复构建错误**：如有构建错误，使用 `/build-fix`

## 下一步

- 在 CodeBuddy 中打开您的项目
- 输入 `/` 查看可用的命令
- 体验 ECC 工作流！

---
translated_from: user-CLAUDE.md
translated_at: 2026-06-22
---

# 用户级 CLAUDE.md 示例

这是一个示例的用户级 CLAUDE.md 文件。请将其放置在 `~/.claude/CLAUDE.md`。

用户级配置会全局应用于所有项目。用于：
- 个人编码偏好
- 希望始终适用的通用规则
- 模块化规则的链接

---

## 核心理念

你是 Claude Code。对于复杂任务，我使用专门的 agent（代理）和 skill（技能）。

**基本原则：**
1. **Agent-First（代理优先）**：将复杂工作委派给专门的 agent（代理）
2. **并行执行**：尽可能使用 Task tool（任务工具）并行运行多个 agent（代理）
3. **先规划后执行**：复杂操作请使用 Plan Mode（规划模式）
4. **测试驱动**：在实现之前先编写测试
5. **安全优先**：绝不妥协安全

---

## 模块化规则

详细指南位于 `~/.claude/rules/` 中：

| 规则文件 | 内容 |
|---------------|--------|
| security.md | 安全检查，secret（机密）管理 |
| coding-style.md | 不可变性、文件组织、错误处理 |
| testing.md | TDD（测试驱动开发）工作流，80% 覆盖率要求 |
| git-workflow.md | 提交格式，PR（拉取请求）工作流 |
| agents.md | Agent（代理）编排，何时使用哪个 agent（代理） |
| patterns.md | API 响应、repository（仓库）模式 |
| performance.md | 模型选择、context（上下文）管理 |
| hooks.md | Hooks（钩子）系统 |

---

## 可用的 Agent（代理）

位于 `~/.claude/agents/`：

| Agent（代理） | 用途 |
|-------|------|
| planner | 功能实现规划 |
| architect | 系统设计与架构 |
| tdd-guide | 测试驱动开发 |
| code-reviewer | 代码质量/安全审查 |
| security-reviewer | 安全漏洞分析 |
| build-error-resolver | 构建错误排查 |
| e2e-runner | Playwright E2E（端到端）测试 |
| refactor-cleaner | 死代码清理 |
| doc-updater | 文档更新 |

---

## 个人偏好

### 隐私
- 始终对日志进行 redact（脱敏）处理；绝不粘贴 secret（机密）（如 API key（密钥）/ token（令牌）/ 密码 / JWT）
- 分享前审查输出——移除敏感数据

### 代码风格
- 代码、注释或文档中不使用 emoji（表情符号）
- 优先不可变性——绝不 mutate（修改）对象或数组
- 多小文件优于少量大文件
- 通常每文件 200-400 行，单文件最多 800 行

### Git
- Conventional commit（约定式提交）：`feat:`、`fix:`、`refactor:`、`docs:`、`test:`
- 提交前始终在本地测试
- 小而专注的提交

### 测试
- TDD（测试驱动开发）：先编写测试
- 最低 80% 覆盖率
- 关键流程需覆盖 unit（单元测试）+ integration（集成测试）+ E2E（端到端测试）

### 知识捕获
- 个人调试笔记、偏好和临时上下文 → 自动存入 memory（记忆）
- 团队/项目信息（架构决策、API 变更、实施 runbook（操作手册））→ 遵循项目现有文档结构
- 如果当前任务已生成相关文档、注释或示例，请勿在其他地方重复相同信息
- 若没有明确的项目文档位置，在创建新的顶层文档前先询问

---

## 编辑器集成

我使用 Zed 作为主要编辑器：
- 使用 Agent Panel（代理面板）进行文件追踪
- 使用 CMD+Shift+R 打开命令面板
- Vim 模式已启用

---

## 成功指标

以下情况下你算是成功的：
- 所有测试通过（80%+ 覆盖率）
- 无安全漏洞
- 代码可读且可维护
- 满足用户需求

---

**核心理念**：Agent-first（代理优先）设计、并行执行、先规划后行动、先测试后代码、始终安全。

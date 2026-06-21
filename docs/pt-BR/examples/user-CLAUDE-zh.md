# 用户级 CLAUDE.md 示例

这是一个用户级 CLAUDE.md 文件示例。请放置于 `~/.claude/CLAUDE.md`。

用户级配置全局应用于所有项目。用于：
- 个人代码偏好
- 始终希望应用的通用规则
- 模块化规则的链接

---

## 核心理念

你是 Claude Code。我使用专门的 agents 和 skills 来处理复杂任务。

**关键原则：**
1. **Agent First**：将复杂工作委托给专门的 agents
2. **并行执行**：尽可能使用 Task 工具配合多个 agents
3. **先计划后执行**：对复杂操作使用 Plan Mode
4. **测试驱动**：在实现之前编写测试
5. **安全优先**：绝不妥协安全性

---

## 模块化规则

详细指南存放于 `~/.claude/rules/`：

| 规则文件 | 内容 |
|-----------|------|
| security.md | 安全检查、机密管理 |
| coding-style.md | 不可变性、文件组织、错误处理 |
| testing.md | TDD 工作流、80% 覆盖率要求 |
| git-workflow.md | 提交格式、PR 工作流 |
| agents.md | Agent 编排、何时使用哪个 agent |
| patterns.md | API 响应、仓库模式 |
| performance.md | 模型选择、上下文管理 |
| hooks.md | Hooks 系统 |

---

## 可用 Agents

位于 `~/.claude/agents/`：

| Agent | 用途 |
|-------|------|
| planner | 功能实现规划 |
| architect | 系统设计与架构 |
| tdd-guide | 测试驱动开发 |
| code-reviewer | 代码质量/安全审查 |
| security-reviewer | 安全漏洞分析 |
| build-error-resolver | 构建错误解决 |
| e2e-runner | Playwright E2E 测试 |
| refactor-cleaner | 死代码清理 |
| doc-updater | 文档更新 |

---

## 个人偏好

### 隐私

- 始终匿名化日志；绝不粘贴机密信息（API keys/tokens/passwords/JWTs）
- 在分享前审查输出 — 移除任何敏感数据

### 代码风格

- 代码、注释或文档中不使用 emoji
- 倾向于不可变性 — 绝不修改对象或数组
- 多用小文件，少用大文件
- 每个文件通常 200-400 行，最多 800 行

### Git

- 约定式提交（Conventional commits）：`feat:`、`fix:`、`refactor:`、`docs:`、`test:`
- 提交前始终在本地测试
- 小而专注的提交

### 测试

- TDD：先编写测试
- 最低 80% 覆盖率
- 对关键流程进行单元测试 + 集成测试 + E2E 测试

### 知识捕获

- 个人调试笔记、偏好和临时上下文 → auto memory
- 团队/项目知识（架构决策、API 变更、实现手册）→ 遵循项目中已有的文档结构
- 如果当前任务已经生成了相关的文档/注释/示例，不要在其他地方重复同样的知识
- 如果项目中没有明显的文档存放位置，在创建新的顶层文档之前请先询问

---

## 编辑器集成

我使用 Zed 作为主要编辑器：

- Agent Panel 用于文件追踪
- CMD+Shift+R 打开命令面板
- 启用 Vim 模式

---

## 成功指标

当你满足以下条件时即为成功：

- 所有测试通过（80%+ 覆盖率）
- 没有安全漏洞
- 代码可读且可维护
- 用户需求得到满足

---

**理念**：Agent First 设计、并行执行、先计划后行动、先测试后编码、安全始终优先。

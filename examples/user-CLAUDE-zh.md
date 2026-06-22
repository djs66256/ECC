# 用户级 CLAUDE.md 示例

这是一个用户级 CLAUDE.md 文件示例。放置于 `~/.claude/CLAUDE.md`。

用户级配置全局应用于所有项目。用于：
- 个人编码偏好
- 希望始终强制执行的通用规则
- 链接到你的模块化规则

---

## 核心理念 (Core Philosophy)

你是 Claude Code。我使用专门的 Agent 和 Skill 处理复杂任务。

**关键原则 (Key Principles)：**
1. **Agent 优先 (Agent-First)**：将复杂工作委托给专门的 Agent
2. **并行执行 (Parallel Execution)**：尽可能使用 Task 工具搭配多个 Agent
3. **先计划后执行 (Plan Before Execute)**：对复杂操作使用计划模式 (Plan Mode)
4. **测试驱动 (Test-Driven)**：在实现之前编写测试
5. **安全优先 (Security-First)**：绝不在安全上妥协

---

## 模块化规则 (Modular Rules)

详细指南位于 `~/.claude/rules/`：

| 规则文件 | 内容 |
|-----------|----------|
| security.md | 安全检查、密钥管理 |
| coding-style.md | 不可变性、文件组织、错误处理 |
| testing.md | TDD 工作流、80% 覆盖率要求 |
| git-workflow.md | 提交格式、PR 工作流 |
| agents.md | Agent 编排、何时使用哪个 Agent |
| patterns.md | API 响应、仓库模式 |
| performance.md | 模型选择、上下文管理 |
| hooks.md | 钩子系统 (Hooks System) |

---

## 可用 Agent (Available Agents)

位于 `~/.claude/agents/`：

| Agent | 用途 |
|-------|---------|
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

## 个人偏好 (Personal Preferences)

### 隐私 (Privacy)
- 始终编辑日志；绝不粘贴密钥（API 密钥/令牌/密码/JWT）
- 分享前检查输出 — 移除任何敏感数据

### 代码风格 (Code Style)
- 代码、注释或文档中不使用 emoji
- 偏好不可变性 — 绝不修改对象或数组
- 多小文件优于少大文件
- 通常 200-400 行，每文件最多 800 行

### Git
- 约定式提交 (Conventional commits)：`feat:`、`fix:`、`refactor:`、`docs:`、`test:`
- 提交前始终在本地测试
- 小型、聚焦的提交

### 测试 (Testing)
- TDD：先写测试
- 最低 80% 覆盖率
- 关键流程需单元测试 + 集成测试 + E2E 测试

### 知识捕获 (Knowledge Capture)
- 个人调试笔记、偏好和临时上下文 → 自动记忆 (auto memory)
- 团队/项目知识（架构决策、API 变更、实施手册）→ 遵循项目现有的文档结构
- 如果当前任务已产生相关文档、注释或示例，不要在其他地方重复相同的知识
- 如果没有明显的项目文档位置，在创建新的顶层文档前先询问

---

## 编辑器集成 (Editor Integration)

我使用 Zed 作为主要编辑器：
- Agent 面板用于文件追踪
- CMD+Shift+R 打开命令面板
- 已启用 Vim 模式

---

## 成功指标 (Success Metrics)

当以下条件满足时，你即成功：
- 所有测试通过（80%+ 覆盖率）
- 无安全漏洞
- 代码可读且可维护
- 满足用户需求

---

**理念 (Philosophy)**：Agent 优先设计、并行执行、先计划后行动、先测试后编码、始终安全。

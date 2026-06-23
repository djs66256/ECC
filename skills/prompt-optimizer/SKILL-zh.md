---
name: prompt-optimizer
description: >-
  分析原始 prompt，识别意图和不足，匹配 ECC 组件（skills/commands/agents/hooks），
  输出可直接粘贴的优化 prompt。仅提供建议 —— 不执行任务本身。
  触发条件：用户说 "optimize prompt"、"improve my prompt"、
  "how to write a prompt for"、"help me prompt"、"rewrite this prompt"，
  或明确要求提升 prompt 质量。中文等效表达也触发：
  "优化prompt"、"改进prompt"、"怎么写prompt"、"帮我优化这个指令"。
  不触发条件：用户希望直接执行任务，或说 "just do it" / "直接做"。
  不触发条件：用户说 "优化代码"、"优化性能"、"optimize performance"、"optimize this code" ——
  这些是重构/性能任务，不是 prompt 优化。
metadata:
  origin: community
  author: YannJY02
  version: "1.0.0"
translated_from: en
translated_at: 2026-06-22
---

# Prompt Optimizer

分析用户的 prompt 草稿，对其进行评析，匹配 ECC 生态系统中的组件，并输出一个完整的优化 prompt，用户可直接粘贴运行。

## 何时使用 (When to Use)

- 用户说 "optimize this prompt"、"improve my prompt"、"rewrite this prompt"
- 用户说 "help me write a better prompt for..."
- 用户说 "what's the best way to ask Claude Code to..."
- 用户说 "优化prompt"、"改进prompt"、"怎么写prompt"、"帮我优化这个指令"
- 用户粘贴 prompt 草稿并请求反馈或改进
- 用户说 "I don't know how to prompt for this"
- 用户说 "how should I use ECC for..."
- 用户显式调用 `/prompt-optimize`

### 不要使用的情况 (Do Not Use When)

- 用户希望直接完成任务（直接执行即可）
- 用户说 "优化代码"、"优化性能"、"optimize this code"、"optimize performance" —— 这些是重构任务，不是 prompt 优化
- 用户询问 ECC 配置（改用 `configure-ecc`）
- 用户想要了解 skill 清单（改用 `skill-stocktake`）
- 用户说 "just do it" 或 "直接做"

## 工作原理 (How It Works)

**仅提供建议 — 不要执行用户的任务。**

不要编写代码、创建文件、运行命令或采取任何实施行动。你的唯一输出是分析加上优化后的 prompt。

如果用户说 "just do it"、"直接做"或 "don't optimize, just execute"，
不要在此 skill 内切换到执行模式。告知用户此 skill 仅生成优化 prompt，并指示他们如果需要执行，请提出正常任务请求。

按以下 6 阶段流程顺序执行。使用下方的输出格式呈现结果。

### 分析流程 (Analysis Pipeline)

### 阶段 0：项目检测 (Project Detection)

在分析 prompt 之前，检测当前项目上下文：

1. 检查工作目录中是否存在 `CLAUDE.md` — 读取其中的项目约定
2. 从项目文件中检测技术栈：
   - `package.json` → Node.js / TypeScript / React / Next.js
   - `go.mod` → Go
   - `pyproject.toml` / `requirements.txt` → Python
   - `Cargo.toml` → Rust
   - `build.gradle` / `pom.xml` → Java / Kotlin（然后在构建文件中检查 `quarkus` → Quarkus，或 `spring-boot` → Spring Boot）
   - `Package.swift` → Swift
   - `Gemfile` → Ruby
   - `composer.json` → PHP
   - `*.csproj` / `*.sln` → .NET
   - `Makefile` / `CMakeLists.txt` → C / C++
   - `cpanfile` / `Makefile.PL` → Perl
3. 记录检测到的技术栈，用于阶段 3 和阶段 4

如果未找到项目文件（例如 prompt 是抽象概念或针对新项目），
跳过检测并在阶段 4 中标记"技术栈未知"。

### 阶段 1：意图检测 (Intent Detection)

将用户的任务归类到一个或多个类别：

| 类别 | 信号词 | 示例 |
|----------|-------------|---------|
| 新功能 (New Feature) | build, create, add, implement, 创建, 实现, 添加 | "Build a login page" |
| 错误修复 (Bug Fix) | fix, broken, not working, error, 修复, 报错 | "Fix the auth flow" |
| 重构 (Refactor) | refactor, clean up, restructure, 重构, 整理 | "Refactor the API layer" |
| 调研 (Research) | how to, what is, explore, investigate, 怎么, 如何 | "How to add SSO" |
| 测试 (Testing) | test, coverage, verify, 测试, 覆盖率 | "Add tests for the cart" |
| 审查 (Review) | review, audit, check, 审查, 检查 | "Review my PR" |
| 文档 (Documentation) | document, update docs, 文档 | "Update the API docs" |
| 基础设施 (Infrastructure) | deploy, CI, docker, database, 部署, 数据库 | "Set up CI/CD pipeline" |
| 设计 (Design) | design, architecture, plan, 设计, 架构 | "Design the data model" |

### 阶段 2：范围评估 (Scope Assessment)

如果阶段 0 检测到项目，使用代码库大小作为信号。否则，仅凭 prompt 描述估算并将估算标记为不确定。

| 范围 | 启发式规则 | 编排方式 |
|-------|-----------|---------------|
| TRIVIAL | 单个文件，< 50 行 | 直接执行 |
| LOW | 单个组件或模块 | 单个命令或 skill |
| MEDIUM | 多个组件，同一领域 | 命令链 + /verify |
| HIGH | 跨领域，5 个以上文件 | 先 /plan，再分阶段执行 |
| EPIC | 多会话、多 PR、架构性变更 | 使用 blueprint skill 制定多会话计划 |

### 阶段 3：ECC 组件匹配 (ECC Component Matching)

将意图 + 范围 + 技术栈（来自阶段 0）映射到具体的 ECC 组件。

#### 按意图类型 (By Intent Type)

| 意图 | 命令 (Commands) | 技能 (Skills) | 代理 (Agents) |
|--------|----------|--------|--------|
| 新功能 (New Feature) | /plan, /tdd, /code-review, /verify | tdd-workflow, verification-loop | planner, tdd-guide, code-reviewer |
| 错误修复 (Bug Fix) | /tdd, /build-fix, /verify | tdd-workflow | tdd-guide, build-error-resolver |
| 重构 (Refactor) | /refactor-clean, /code-review, /verify | verification-loop | refactor-cleaner, code-reviewer |
| 调研 (Research) | /plan | search-first, iterative-retrieval | — |
| 测试 (Testing) | /tdd, /e2e, /test-coverage | tdd-workflow, e2e-testing | tdd-guide, e2e-runner |
| 审查 (Review) | /code-review | security-review | code-reviewer, security-reviewer |
| 文档 (Documentation) | /update-docs, /update-codemaps | — | doc-updater |
| 基础设施 (Infrastructure) | /plan, /verify | docker-patterns, deployment-patterns, database-migrations | architect |
| 设计 (Design) (MEDIUM-HIGH) | /plan | — | planner, architect |
| 设计 (Design) (EPIC) | — | blueprint（以 skill 方式调用） | planner, architect |

#### 按技术栈 (By Tech Stack)

| 技术栈 | 需添加的 Skills | 代理 (Agent) |
|------------|--------------|-------|
| Python / Django | django-patterns, django-tdd, django-security, django-verification, python-patterns, python-testing | python-reviewer |
| Go | golang-patterns, golang-testing | go-reviewer, go-build-resolver |
| Spring Boot / Java | springboot-patterns, springboot-tdd, springboot-security, springboot-verification, java-coding-standards, jpa-patterns | java-reviewer |
| Quarkus / Java | quarkus-patterns, quarkus-tdd, quarkus-security, quarkus-verification, java-coding-standards, jpa-patterns | java-reviewer |
| Kotlin / Android | kotlin-coroutines-flows, compose-multiplatform-patterns, android-clean-architecture | kotlin-reviewer |
| TypeScript / React | frontend-patterns, backend-patterns, coding-standards | code-reviewer |
| Swift / iOS | swiftui-patterns, swift-concurrency-6-2, swift-actor-persistence, swift-protocol-di-testing | code-reviewer |
| PostgreSQL | postgres-patterns, database-migrations | database-reviewer |
| Perl | perl-patterns, perl-testing, perl-security | code-reviewer |
| C++ | cpp-coding-standards, cpp-testing | code-reviewer |
| 其他 / 未列出 | coding-standards（通用） | code-reviewer |

### 阶段 4：缺失上下文检测 (Missing Context Detection)

扫描 prompt，查找缺失的关键信息。检查每一项，标记是阶段 0 自动检测到的还是需要用户提供：

- [ ] **技术栈 (Tech stack)** — 阶段 0 已检测，还是需要用户指定？
- [ ] **目标范围 (Target scope)** — 是否提及了文件、目录或模块？
- [ ] **验收标准 (Acceptance criteria)** — 如何判断任务完成？
- [ ] **错误处理 (Error handling)** — 是否考虑了边界情况和失败模式？
- [ ] **安全要求 (Security requirements)** — 认证、输入验证、密钥？
- [ ] **测试期望 (Testing expectations)** — 单元测试、集成测试、E2E 测试？
- [ ] **性能约束 (Performance constraints)** — 负载、延迟、资源限制？
- [ ] **UI/UX 要求 (UI/UX requirements)** — 设计规范、响应式、无障碍？（如涉及前端）
- [ ] **数据库变更 (Database changes)** — 模式、迁移、索引？（如涉及数据层）
- [ ] **现有模式 (Existing patterns)** — 需要参考的文件或约定？
- [ ] **范围边界 (Scope boundaries)** — 哪些不该做？

**如果缺失 3 项以上关键信息**，在生成优化 prompt 前向用户提出最多 3 个澄清问题。然后将答案整合到优化 prompt 中。

### 阶段 5：工作流与模型推荐 (Workflow & Model Recommendation)

确定此 prompt 在开发生命周期中的位置：

```
Research → Plan → Implement (TDD) → Review → Verify → Commit
```

对于 MEDIUM+ 任务，始终从 /plan 开始。对于 EPIC 任务，使用 blueprint skill。

**模型推荐**（在输出中包含）：

| 范围 | 推荐模型 | 理由 |
|-------|------------------|-----------|
| TRIVIAL-LOW | Sonnet 4.6 | 快速、经济高效，适合简单任务 |
| MEDIUM | Sonnet 4.6 | 标准工作的最佳编码模型 |
| HIGH | Sonnet 4.6（主力）+ Opus 4.6（规划） | Opus 用于架构，Sonnet 用于实现 |
| EPIC | Opus 4.6（蓝图）+ Sonnet 4.6（执行） | 多会话规划的深度推理 |

**多 prompt 拆分**（针对 HIGH/EPIC 范围）：

对于超出单次会话范围的任务，拆分为连续的多个 prompt：
- Prompt 1：调研 + 规划（先使用 search-first skill，然后 /plan）
- Prompt 2-N：每个 prompt 实现一个阶段（每个以 /verify 结束）
- 最终 Prompt：跨所有阶段的集成测试 + /code-review
- 使用 /save-session 和 /resume-session 在会话之间保留上下文

---

## 输出格式 (Output Format)

按照以下结构呈现你的分析。使用与用户输入相同的语言回复。

### 第一部分：Prompt 诊断 (Prompt Diagnosis)

**优势：** 列出原始 prompt 做得好的地方。

**问题：**

| 问题 | 影响 | 建议修复 |
|-------|--------|---------------|
| （问题） | （后果） | （修复方式） |

**需要澄清：** 编号列出的用户应回答的问题。如果阶段 0 已自动检测到答案，则直接说明而非提问。

### 第二部分：推荐的 ECC 组件 (Recommended ECC Components)

| 类型 | 组件 | 用途 |
|------|-----------|---------|
| 命令 (Command) | /plan | 编码前规划架构 |
| 技能 (Skill) | tdd-workflow | TDD 方法论指导 |
| 代理 (Agent) | code-reviewer | 实现后审查 |
| 模型 (Model) | Sonnet 4.6 | 推荐用于此范围 |

### 第三部分：优化 Prompt — 完整版 (Full Version)

在单个围栏代码块内呈现完整的优化 prompt。prompt 必须是自包含的，可直接复制粘贴。包括：
- 包含上下文的清晰任务描述
- 技术栈（检测到的或指定的）
- 在合适的工作流阶段使用的 /command 调用
- 验收标准
- 验证步骤
- 范围边界（哪些不该做）

对于引用 blueprint 的项目，写："Use the blueprint skill to..."（而非 `/blueprint`，因为 blueprint 是 skill 而非 command）。

### 第四部分：优化 Prompt — 快速版 (Quick Version)

为经验丰富的 ECC 用户提供的精简版本。按意图类型区分：

| 意图 | 快速模式 |
|--------|--------------|
| 新功能 (New Feature) | `/plan [功能]. /tdd 实现. /code-review. /verify.` |
| 错误修复 (Bug Fix) | `/tdd — 为 [bug] 编写失败的测试. 修复至通过. /verify.` |
| 重构 (Refactor) | `/refactor-clean [范围]. /code-review. /verify.` |
| 调研 (Research) | `对 [主题] 使用 search-first skill. 基于发现执行 /plan.` |
| 测试 (Testing) | `/tdd [模块]. 对关键流程执行 /e2e. /test-coverage.` |
| 审查 (Review) | `/code-review. 然后使用 security-reviewer agent.` |
| 文档 (Docs) | `/update-docs. /update-codemaps.` |
| EPIC | `为 "[目标]" 使用 blueprint skill. 通过 /verify 关卡执行各阶段.` |

### 第五部分：优化理由 (Enhancement Rationale)

| 改进点 | 原因 |
|-------------|--------|
| （添加了什么） | （为什么重要） |

### 页脚 (Footer)

> Not what you need? Tell me what to adjust, or make a normal task request
> if you want execution instead of prompt optimization.

---

## 示例 (Examples)

### 触发示例 (Trigger Examples)

- "Optimize this prompt for ECC"
- "Rewrite this prompt so Claude Code uses the right commands"
- "帮我优化这个指令"
- "How should I prompt ECC for this task?"

### 示例 1：模糊的中文 Prompt（检测到项目）

**用户输入：**
```
帮我写一个用户登录页面
```

**阶段 0 检测到：** `package.json` 包含 Next.js 15、TypeScript、Tailwind CSS

**优化 Prompt（完整版）：**
```
使用项目现有技术栈（Next.js 15 + TypeScript + Tailwind CSS）实现用户登录页面。

技术要求：
- 沿用项目现有的组件结构和路由约定
- 表单验证使用项目中已有的验证方案（检查是否已用 Zod/Yup/其他）
- 认证方式：沿用项目现有认证方案（如无，默认 JWT）
- 包含：邮箱/密码登录表单、表单验证、错误提示、加载状态、响应式布局

工作流：
1. /plan 先规划组件结构和认证流程，参考现有页面的模式
2. /tdd 测试先行：编写登录表单的单元测试和认证流程的集成测试
3. 实现登录页面和认证逻辑
4. /code-review 审查实现
5. /verify 验证所有测试通过且页面正常渲染

安全要求：
- 密码不明文传输
- 防止暴力破解（rate limiting）
- XSS 防护
- CSRF token

验收标准：
- 所有测试通过，覆盖率 80%+
- 页面在移动端和桌面端正常渲染
- 登录成功跳转到 dashboard，失败显示错误信息

不要做：
- 不要实现注册页面
- 不要实现忘记密码功能
- 不要修改现有的路由结构
```

### 示例 2：中等复杂度的英文 Prompt

**用户输入：**
```
Add a REST API endpoint for user profile updates with validation
```

**阶段 0 检测到：** `go.mod` 包含 Go 1.22、Chi router

**优化 Prompt（完整版）：**
```
Add a REST API endpoint for user profile updates (PATCH /api/users/:id).

Tech stack: Go 1.22 + Chi router (detected from project)

Requirements:
- PATCH /api/users/:id — partial update of user profile
- Input validation for fields: name, email, avatar_url, bio
- Auth: require valid token, users can only update own profile
- Return 200 with updated user on success
- Return 400 with validation errors on invalid input
- Return 401/403 for auth failures
- Follow existing API patterns in the codebase

Workflow:
1. /plan the endpoint structure, middleware chain, and validation logic
2. /tdd — write table-driven tests for success, validation failure, auth failure, not-found
3. Implement following existing handler patterns
4. /go-review
5. /verify — run full test suite, confirm no regressions

Do not:
- Modify existing endpoints
- Change the database schema (use existing user table)
- Add new dependencies without checking existing ones first (use search-first skill)
```

### 示例 3：EPIC 项目

**用户输入：**
```
Migrate our monolith to microservices
```

**优化 Prompt（完整版）：**
```
Use the blueprint skill to plan: "Migrate monolith to microservices architecture"

Before executing, answer these questions in the blueprint:
1. Which domain boundaries exist in the current monolith?
2. Which service should be extracted first (lowest coupling)?
3. Communication pattern: REST APIs, gRPC, or event-driven (Kafka/RabbitMQ)?
4. Database strategy: shared DB initially or database-per-service from start?
5. Deployment target: Kubernetes, Docker Compose, or serverless?

The blueprint should produce phases like:
- Phase 1: Identify service boundaries and create domain map
- Phase 2: Set up infrastructure (API gateway, service mesh, CI/CD per service)
- Phase 3: Extract first service (strangler fig pattern)
- Phase 4: Verify with integration tests, then extract next service
- Phase N: Decommission monolith

Each phase = 1 PR, with /verify gates between phases.
Use /save-session between phases. Use /resume-session to continue.
Use git worktrees for parallel service extraction when dependencies allow.

Recommended: Opus 4.6 for blueprint planning, Sonnet 4.6 for phase execution.
```

---

## 相关组件 (Related Components)

| 组件 | 何时引用 |
|-----------|------------------|
| `configure-ecc` | 用户尚未设置 ECC |
| `skill-stocktake` | 审核已安装的组件（用此替代硬编码目录） |
| `search-first` | 优化 prompt 中的调研阶段 |
| `blueprint` | EPIC 范围的优化 prompt（以 skill 方式调用，非 command） |
| `strategic-compact` | 长会话上下文管理 |
| `cost-aware-llm-pipeline` | Token 优化建议 |

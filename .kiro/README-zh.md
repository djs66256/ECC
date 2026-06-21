---
translated_from: README.md
translated_at: 2026-06-21
---

# Everything Claude Code for Kiro

将 [Everything Claude Code (ECC)](https://github.com/anthropics/courses/tree/master/everything-claude-code) 的工作流引入 [Kiro](https://kiro.dev)。本仓库提供了可自定义的代理（Agents）、技能（Skills）、钩子（Hooks）、引导文件（Steering Files）和脚本（Scripts），可通过一条命令安装到任何 Kiro 项目中。

## 快速开始

```bash
# 进入 .kiro 文件夹
cd .kiro

# 安装到你的项目
./install.sh /path/to/your/project

# 或者安装到当前目录
./install.sh

# 或者全局安装（适用于所有 Kiro 项目）
./install.sh ~
```

安装器采用非破坏性复制 —— 不会覆盖你现有的文件。

## 组件清单

| 组件 | 数量 | 位置 |
|-----------|-------|----------|
| 代理 (JSON) | 33 个 | `.kiro/agents/*.json` |
| 代理 (MD) | 33 个 | `.kiro/agents/*.md` |
| 技能 | 43 个 | `.kiro/skills/*/SKILL.md` |
| 引导文件 | 22 个 | `.kiro/steering/*.md` |
| IDE 钩子 | 13 个 | `.kiro/hooks/*.kiro.hook` |
| 脚本 | 2 个 | `.kiro/scripts/*.sh` |
| MCP 示例 | 1 个 | `.kiro/settings/mcp.json.example` |
| 文档 | 5 个 | `docs/*.md` |

## 内容说明

### 代理 (Agents)

代理是具有特定工具配置的专用 AI 助手。

**格式：**
- **IDE**：Markdown 文件 (`.md`) — 通过自动选择或显式调用访问
- **CLI**：JSON 文件 (`.json`) — 通过 `/agent swap` 命令访问

两种格式均已包含，以实现最大的兼容性。

> **注意：** 代理使用的模型由你在 Kiro 中当前选择的模型决定，而非代理配置本身。

| 代理 | 描述 |
|-------|-------------|
| `planner` | 负责复杂功能和重构的专家级规划专员。仅使用只读工具进行安全分析。 |
| `code-reviewer` | 资深代码审查员，确保代码质量和安全性。审查关键安全漏洞、代码质量、React/Next.js 模式和性能。 |
| `tdd-guide` | 测试驱动开发（TDD）专员，强制遵循先写测试的方法论。确保 80% 以上的测试覆盖率，含全面的测试套件。 |
| `security-reviewer` | 安全漏洞检测和修复专员。标记密钥泄露、SSRF、注入攻击、不安全的加密和 OWASP Top 10 漏洞。 |
| `architect` | 软件架构专员，负责系统设计、可扩展性和技术决策。仅使用只读工具进行安全分析。 |
| `build-error-resolver` | 构建和 TypeScript 错误解析专员。以最小变更修复构建/类型错误，不做架构性更改。 |
| `doc-updater` | 文档和代码地图专员。更新代码地图和文档，生成 docs/CODEMAPS/*，更新 README 文件。 |
| `refactor-cleaner` | 死代码清理和整合专员。移除未使用的代码和重复代码，安全地进行重构。 |
| `go-reviewer` | Go 代码审查专员。审查 Go 代码是否符合惯用模式、错误处理、并发和性能要求。 |
| `python-reviewer` | Python 代码审查专员。审查 Python 代码是否符合 PEP 8、类型提示、错误处理和最佳实践。 |
| `typescript-reviewer` | TypeScript/JavaScript 代码审查员。类型安全、异步正确性、Node/Web 安全和惯用模式。 |
| `rust-reviewer` | Rust 代码审查员。所有权、生命周期、错误处理、unsafe 用法和惯用模式。 |
| `rust-build-resolver` | Rust/Cargo 构建错误解析专员。修复编译、依赖和链接错误。 |
| `kotlin-reviewer` | Kotlin/Android/KMP 代码审查员。协程安全、Compose 最佳实践、整洁架构。 |
| `kotlin-build-resolver` | Kotlin/Gradle 构建错误解析专员。修复 Gradle、KSP 和依赖错误。 |
| `java-reviewer` | Java/Spring Boot/Quarkus 代码审查员。企业模式、安全和性能。 |
| `java-build-resolver` | Java/Maven/Gradle 构建错误解析专员。修复编译和依赖错误。 |
| `cpp-reviewer` | C++ 代码审查员。内存安全、现代 C++、RAII 和性能模式。 |
| `cpp-build-resolver` | C++/CMake 构建错误解析专员。修复编译、链接和 CMake 错误。 |
| `django-reviewer` | Django 代码审查员。ORM 模式、DRF、迁移和 Django 安全。 |
| `swift-reviewer` | Swift 代码审查员。并发、ARC、协议和 SwiftUI 模式。 |
| `fsharp-reviewer` | F# 函数式代码审查员。不可变性、模式匹配和类型驱动的设计。 |
| `react-reviewer` | React 代码审查员。组件模式、钩子、性能和可访问性。 |
| `react-build-resolver` | React/Next.js 构建错误解析专员。修复打包器、SSR 和水合（hydration）错误。 |
| `pytorch-build-resolver` | PyTorch 运行时/CUDA/训练错误解析专员。 |
| `mle-reviewer` | 生产环境机器学习工程审查员。管道、评估、服务、监控和回滚。 |
| `performance-optimizer` | 性能分析和优化专员。性能剖析、瓶颈检测和调优。 |
| `database-reviewer` | 数据库和 SQL 专员。审查模式设计、查询、迁移和数据库安全。 |
| `e2e-runner` | 端到端测试专员。使用 Playwright 或 Cypress 创建和维护 E2E 测试。 |
| `harness-optimizer` | 测试框架优化专员。提高测试性能、可靠性和可维护性。 |
| `loop-operator` | 验证循环操作员。运行全面检查并迭代直至全部通过。 |
| `chief-of-staff` | 执行助理，负责项目管理、协调和战略规划。 |
| `go-build-resolver` | Go 构建错误解析专员。修复 Go 编译错误、依赖问题和构建问题。 |

**在 IDE 中使用：**
- 你可以在 Kiro 会话中输入 `/` 来运行一个代理，例如 `/code-reviewer`。
- Kiro 的 Spec 会话原生提供了规划器、设计器和架构师，可替代 `planner` 和 `architect` 代理使用。

**在 CLI 中使用：**
1. 启动聊天会话
2. 输入 `/agent swap` 查看可用代理
3. 选择一个代理进行切换（例如，在编写代码后选择 `code-reviewer`）
4. 或者直接以特定代理启动：`kiro-cli --agent planner`


### 技能 (Skills)

技能是通过聊天中的 `/` 菜单调用的按需工作流。

| 技能 | 描述 |
|-------|-------------|
| `tdd-workflow` | 强制执行测试驱动开发，覆盖率 80% 以上，包含单元测试、集成测试和 E2E 测试。适用于编写新功能或修复 Bug 时使用。 |
| `coding-standards` | 通用的编码标准和最佳实践，适用于 TypeScript、JavaScript、React 和 Node.js。适用于启动项目、审查代码或重构时。 |
| `security-review` | 全面的安全检查清单和模式。适用于添加身份验证、处理用户输入、创建 API 端点或操作密钥时。 |
| `verification-loop` | 全面的验证系统，运行构建、类型检查、代码检查、测试、安全扫描和差异审查。适用于完成功能后或创建 PR 前。 |
| `api-design` | RESTful API 设计模式和最佳实践。适用于设计新 API 或重构现有端点时。 |
| `frontend-patterns` | React、Next.js 和前端架构模式。适用于构建 UI 组件或优化前端性能时。 |
| `backend-patterns` | Node.js、Express 和后端架构模式。适用于构建 API、服务或后端基础设施时。 |
| `e2e-testing` | 使用 Playwright 或 Cypress 进行端到端测试。适用于添加 E2E 测试或提高测试覆盖率时。 |
| `golang-patterns` | Go 语言惯用写法、并发模式和最佳实践。适用于编写 Go 代码或审查 Go 项目时。 |
| `golang-testing` | Go 语言测试模式，包括表格驱动测试和基准测试。适用于编写 Go 测试或提高测试覆盖率时。 |
| `python-patterns` | Python 惯用写法、类型提示和最佳实践。适用于编写 Python 代码或审查 Python 项目时。 |
| `python-testing` | 使用 pytest 和覆盖率工具的 Python 测试。适用于编写 Python 测试或提高测试覆盖率时。 |
| `database-migrations` | 数据库模式设计和迁移模式。适用于创建迁移或重构数据库模式时。 |
| `postgres-patterns` | PostgreSQL 特定模式和优化。适用于使用 PostgreSQL 数据库时。 |
| `docker-patterns` | Docker 和容器化最佳实践。适用于创建 Dockerfile 或优化容器构建时。 |
| `deployment-patterns` | 部署策略和 CI/CD 模式。适用于设置部署或改进 CI/CD 管道时。 |
| `search-first` | 搜索优先的开发方法论。适用于探索不熟悉的代码库或调试问题时。 |
| `agentic-engineering` | 智能体软件工程模式和工作流。适用于使用 AI 代理或构建智能体系统时。 |
| `rust-patterns` | 地道的 Rust 模式，包括所有权、错误处理、特质和并发。适用于编写 Rust 代码时。 |
| `rust-testing` | Rust 测试模式，包括单元测试、集成测试、异步测试、基于属性的测试和覆盖率。 |
| `kotlin-patterns` | 地道的 Kotlin 模式，包括协程、空安全和 DSL 构建器。适用于编写 Kotlin 代码时。 |
| `kotlin-testing` | 使用 Kotest、MockK、协程测试和 Kover 覆盖率的 Kotlin 测试。 |
| `java-coding-standards` | Spring Boot 和 Quarkus 服务的 Java 编码标准。 |
| `jpa-patterns` | JPA/Hibernate 模式，用于实体设计、关系和查询优化。 |
| `springboot-patterns` | Spring Boot 架构模式、REST API 设计和分层服务。 |
| `springboot-security` | Spring Security 最佳实践，用于认证/授权、验证和密钥管理。 |
| `django-patterns` | Django 架构模式、使用 DRF 的 REST API 设计和 ORM 最佳实践。 |
| `django-security` | Django 安全最佳实践、身份验证和 CSRF/XSS 防护。 |
| `fastapi-patterns` | FastAPI 模式，用于异步 API、依赖注入和 Pydantic 模型。 |
| `nestjs-patterns` | NestJS 架构模式，用于模块、控制器和提供者。 |
| `react-patterns` | React 18/19 模式，包括钩子、服务端/客户端组件和 Suspense。 |
| `react-testing` | 使用 Testing Library、Vitest/Jest 和 MSW 进行 React 组件测试。 |
| `nextjs-turbopack` | Next.js 16+ 和 Turbopack 增量打包模式。 |
| `cpp-coding-standards` | 基于 C++ Core Guidelines 的 C++ 编码标准。 |
| `cpp-testing` | 使用 GoogleTest、CTest 和 sanitizers 的 C++ 测试。 |
| `swift-actor-persistence` | 在 Swift 中使用 actor 进行线程安全的数据持久化。 |
| `swift-protocol-di-testing` | 基于协议的依赖注入，用于可测试的 Swift 代码。 |
| `mle-workflow` | 生产环境机器学习工程工作流，涵盖训练、评估、部署和监控。 |
| `pytorch-patterns` | PyTorch 深度学习模式，用于训练管道和模型架构。 |
| `deep-research` | 多来源深度研究，含综合分析和来源归属。 |
| `strategic-compact` | 上下文管理及在逻辑节点的手动压缩建议。 |
| `autonomous-loops` | 自主代理循环模式 —— 从顺序管道到多代理 DAG。 |
| `content-hash-cache-pattern` | 使用 SHA-256 内容哈希缓存耗时的文件处理过程。 |

**使用方法：**

1. 在聊天中输入 `/` 打开技能菜单
2. 选择一个技能（例如，开始新功能时选择 `tdd-workflow`，添加身份验证时选择 `security-review`）
3. 代理会通过具体说明和检查清单引导你完成工作流

**注意：** 对于规划复杂功能，请使用 `planner` 代理（见上方代理章节）。

### 引导文件 (Steering Files)

引导文件提供始终生效的规则和上下文，用于塑造代理处理代码的方式。

| 文件 | 包含方式 | 描述 |
|------|-----------|-------------|
| `coding-style.md` | 自动 | 核心代码风格规则：不可变性、文件组织、错误处理和代码质量标准。加载到每次对话中。 |
| `security.md` | 自动 | 安全最佳实践，包括强制性检查、密钥管理和安全响应协议。加载到每次对话中。 |
| `testing.md` | 自动 | 测试要求：最低 80% 的测试覆盖率、TDD 工作流和测试类型（单元、集成、E2E）。加载到每次对话中。 |
| `development-workflow.md` | 自动 | 开发流程、PR 工作流和协作模式。加载到每次对话中。 |
| `git-workflow.md` | 自动 | Git 提交规范、分支策略和版本控制最佳实践。加载到每次对话中。 |
| `patterns.md` | 自动 | 常见设计模式和架构原则。加载到每次对话中。 |
| `performance.md` | 自动 | 性能优化指南和分析策略。加载到每次对话中。 |
| `lessons-learned.md` | 自动 | 项目特定的模式和经验总结。编辑此文件以记录你团队的约定。加载到每次对话中。 |
| `typescript-patterns.md` | fileMatch: `*.ts,*.tsx` | TypeScript 特定模式、类型安全和最佳实践。在编辑 TypeScript 文件时加载。 |
| `python-patterns.md` | fileMatch: `*.py` | Python 特定模式、类型提示和最佳实践。在编辑 Python 文件时加载。 |
| `golang-patterns.md` | fileMatch: `*.go` | Go 特定模式、并发和最佳实践。在编辑 Go 文件时加载。 |
| `swift-patterns.md` | fileMatch: `*.swift` | Swift 特定模式和最佳实践。在编辑 Swift 文件时加载。 |
| `rust-patterns.md` | fileMatch: `*.rs` | Rust 所有权、生命周期、错误处理和惯用模式。在编辑 Rust 文件时加载。 |
| `kotlin-patterns.md` | fileMatch: `*.kt` | Kotlin 协程、Compose 和 Android/KMP 最佳实践。在编辑 Kotlin 文件时加载。 |
| `java-patterns.md` | fileMatch: `*.java` | Java 模式、Spring Boot 和企业最佳实践。在编辑 Java 文件时加载。 |
| `cpp-patterns.md` | fileMatch: `*.cpp,*.hpp,*.h,*.cc,*.cxx` | C++ RAII、智能指针和现代 C++ 模式。在编辑 C++ 文件时加载。 |
| `php-patterns.md` | fileMatch: `*.php` | PHP 模式、Laravel 和现代 PHP 最佳实践。在编辑 PHP 文件时加载。 |
| `ruby-patterns.md` | fileMatch: `*.rb` | Ruby 模式和 Rails 最佳实践。在编辑 Ruby 文件时加载。 |
| `typescript-security.md` | fileMatch: `*.ts,*.tsx` | TypeScript 安全模式。在编辑 TypeScript 文件时加载。 |
| `dev-mode.md` | 手动 | 开发上下文模式。通过 `#dev-mode` 调用以聚焦开发。 |
| `review-mode.md` | 手动 | 代码审查上下文模式。通过 `#review-mode` 调用以进行深入审查。 |
| `research-mode.md` | 手动 | 研究上下文模式。通过 `#research-mode` 调用以进行探索和学习。 |

包含方式为 `auto` 的引导文件会自动加载。无需额外操作 —— 在安装完成后即可生效。

要创建你自己的引导文件，请在 `.kiro/steering/` 中添加带有 YAML frontmatter 的 markdown 文件：

```yaml
---
inclusion: auto        # auto | fileMatch | manual
description: 简要说明此引导文件的内容
fileMatchPattern: "*.ts"  # 当 inclusion 为 fileMatch 时必需
---

你的规则写在这里...
```

### 钩子 (Hooks)

Kiro 支持两种类型的钩子：

1. **IDE 钩子** - 位于 `.kiro/hooks/` 中的独立 JSON 文件（适用于 Kiro IDE）
2. **CLI 钩子** - 内嵌在代理配置中（适用于 `kiro-cli`）

#### IDE 钩子（独立文件）

这些钩子出现在 Kiro IDE 的代理钩子面板中，可以开关。钩子文件使用 `.kiro.hook` 扩展名。

| 钩子 | 触发方式 | 动作 | 描述 |
|------|---------|--------|-------------|
| `quality-gate` | 手动 (`userTriggered`) | `runCommand` | 通过 `quality-gate.sh` 运行构建、类型检查、代码检查和测试。点击触发全面质量检查。 |
| `typecheck-on-edit` | 文件编辑 (`*.ts`, `*.tsx`) | `askAgent` | 在编辑 TypeScript 文件时检查类型错误，以便及早发现问题。 |
| `console-log-check` | 文件编辑 (`*.js`, `*.ts`, `*.tsx`) | `askAgent` | 检查 console.log 语句，防止调试代码被提交。 |
| `tdd-reminder` | 文件创建 (`*.ts`, `*.tsx`) | `askAgent` | 在创建新的 TypeScript 文件时提醒你先编写测试。 |
| `git-push-review` | Shell 命令执行前 | `askAgent` | 在推送前审查 git push 命令，确保代码质量。 |
| `code-review-on-write` | 写入操作后 | `askAgent` | 在文件修改后触发代码审查。 |
| `auto-format` | 文件编辑 (`*.ts`, `*.tsx`, `*.js`) | `askAgent` | 检查格式问题并以内联方式修复，无需启动终端。 |
| `extract-patterns` | 代理停止 | `askAgent` | 在工作完成后建议将模式添加到 lessons-learned.md。 |
| `session-summary` | 代理停止 | `askAgent` | 提供本次会话中已完成工作的摘要。 |
| `doc-file-warning` | 写入操作前 | `askAgent` | 在修改文档文件前发出警告，确保变更是有意的。 |
| `rust-check-on-edit` | 文件编辑 (`*.rs`) | `askAgent` | 检查 Rust 文件中的编译错误、所有权问题或生命周期问题。 |
| `python-lint-on-edit` | 文件编辑 (`*.py`) | `askAgent` | 检查 Python 文件中的类型错误、PEP 8 违规或常见的反模式。 |
| `security-check-on-create` | 文件创建 (`**/auth/**`, `**/api/**`, `**/middleware/**`) | `askAgent` | 在敏感目录中创建新文件时快速运行安全检查。 |

**IDE 钩子格式：**

```json
{
  "version": "1.0.0",
  "enabled": true,
  "name": "hook-name",
  "description": "此钩子的功能描述",
  "when": {
    "type": "fileEdited",
    "patterns": ["*.ts"]
  },
  "then": {
    "type": "runCommand",
    "command": "npx tsc --noEmit"
  }
}
```

**必填字段：** `version`、`enabled`、`name`、`description`、`when`、`then`

**可用的触发类型：** `fileEdited`、`fileCreated`、`fileDeleted`、`userTriggered`、`promptSubmit`、`agentStop`、`preToolUse`、`postToolUse`

#### CLI 钩子（内嵌在代理中）

CLI 钩子内嵌在代理配置文件中，用于 `kiro-cli`。

**示例：** 查看 `.kiro/agents/tdd-guide-with-hooks.json`，了解一个带内嵌钩子的代理配置。

**CLI 钩子格式：**

```json
{
  "name": "my-agent",
  "hooks": {
    "postToolUse": [
      {
        "matcher": "fs_write",
        "command": "npx tsc --noEmit"
      }
    ]
  }
}
```

**可用的触发器：** `agentSpawn`、`userPromptSubmit`、`preToolUse`、`postToolUse`、`stop`

有关两种钩子类型的完整文档，请参见 `.kiro/hooks/README.md`。

### 脚本 (Scripts)

钩子使用的 Shell 脚本，用于执行质量检查和格式化。

| 脚本 | 描述 |
|--------|-------------|
| `quality-gate.sh` | 检测你的包管理器（pnpm/yarn/bun/npm）并运行构建、类型检查、代码检查和测试命令。如果缺少工具则优雅跳过检查。 |
| `format.sh` | 检测你的格式化工具（biome 或 prettier）并自动格式化指定文件。由格式化钩子使用。 |

## 项目结构

```
.kiro/
├── agents/                       # 33 个代理（JSON + MD 格式）
│   ├── planner.json / .md        # 规划专员
│   ├── code-reviewer.json / .md  # 代码审查专员
│   ├── tdd-guide.json / .md      # TDD 专员
│   ├── security-reviewer.json / .md # 安全专员
│   ├── architect.json / .md      # 架构专员
│   ├── build-error-resolver.json / .md # 构建错误专员
│   ├── typescript-reviewer.json / .md  # TypeScript/JS 审查员
│   ├── rust-reviewer.json / .md  # Rust 审查员
│   ├── kotlin-reviewer.json / .md # Kotlin/Android 审查员
│   ├── java-reviewer.json / .md  # Java/Spring Boot 审查员
│   ├── cpp-reviewer.json / .md   # C++ 审查员
│   ├── django-reviewer.json / .md # Django 审查员
│   ├── swift-reviewer.json / .md # Swift 审查员
│   ├── react-reviewer.json / .md # React 审查员
│   ├── mle-reviewer.json / .md   # ML 工程审查员
│   ├── performance-optimizer.json / .md # 性能专员
│   ├── ... 还有 17 个           #（构建解析器、Go、Python、数据库、E2E 等）
│   └──（每个代理都有 .json 用于 CLI 和 .md 用于 IDE）
├── skills/                       # 43 个技能
│   ├── tdd-workflow/             # TDD 工作流
│   ├── coding-standards/         # 通用编码标准
│   ├── security-review/          # 安全检查清单
│   ├── verification-loop/        # 构建/测试/代码检查验证
│   ├── api-design/               # REST API 模式
│   ├── frontend-patterns/        # React/Next.js 模式
│   ├── backend-patterns/         # Node.js/Express 模式
│   ├── react-patterns/           # React 18/19 模式
│   ├── react-testing/            # React Testing Library
│   ├── rust-patterns/            # Rust 惯用写法和所有权
│   ├── kotlin-patterns/          # Kotlin 协程和 KMP
│   ├── springboot-patterns/      # Spring Boot 架构
│   ├── django-patterns/          # Django ORM 和 DRF
│   ├── fastapi-patterns/         # FastAPI 异步 API
│   ├── nestjs-patterns/          # NestJS 模块和 DI
│   ├── mle-workflow/             # ML 工程工作流
│   ├── pytorch-patterns/         # PyTorch 训练管道
│   ├── ... 还有 26 个           #（测试、部署、Docker 等）
│   └──（每个技能都有带 YAML frontmatter 的 SKILL.md）
├── steering/                     # 22 个引导文件
│   ├── coding-style.md           # 自动加载的代码风格规则
│   ├── security.md               # 自动加载的安全规则
│   ├── testing.md                # 自动加载的测试规则
│   ├── development-workflow.md   # 自动加载的开发工作流
│   ├── git-workflow.md           # 自动加载的 Git 工作流
│   ├── patterns.md               # 自动加载的设计模式
│   ├── performance.md            # 自动加载的性能规则
│   ├── lessons-learned.md        # 自动加载的项目模式
│   ├── typescript-patterns.md    # 对 .ts/.tsx 文件加载
│   ├── typescript-security.md    # 对 .ts/.tsx 文件加载
│   ├── python-patterns.md        # 对 .py 文件加载
│   ├── golang-patterns.md        # 对 .go 文件加载
│   ├── swift-patterns.md         # 对 .swift 文件加载
│   ├── rust-patterns.md          # 对 .rs 文件加载
│   ├── kotlin-patterns.md        # 对 .kt 文件加载
│   ├── java-patterns.md          # 对 .java 文件加载
│   ├── cpp-patterns.md           # 对 .cpp/.hpp/.h 文件加载
│   ├── php-patterns.md           # 对 .php 文件加载
│   ├── ruby-patterns.md          # 对 .rb 文件加载
│   ├── dev-mode.md               # 手动：#dev-mode
│   ├── review-mode.md            # 手动：#review-mode
│   └── research-mode.md          # 手动：#research-mode
├── hooks/                        # 13 个 IDE 钩子
│   ├── README.md                      # IDE 和 CLI 钩子文档
│   ├── quality-gate.kiro.hook         # 手动质量门禁钩子
│   ├── typecheck-on-edit.kiro.hook    # 编辑时自动类型检查
│   ├── console-log-check.kiro.hook    # 检查 console.log
│   ├── tdd-reminder.kiro.hook         # 创建文件时的 TDD 提醒
│   ├── git-push-review.kiro.hook      # git push 前审查
│   ├── code-review-on-write.kiro.hook # 写入后审查
│   ├── auto-format.kiro.hook          # 编辑时自动格式化
│   ├── extract-patterns.kiro.hook     # 停止时提取模式
│   ├── session-summary.kiro.hook      # 停止时生成摘要
│   ├── doc-file-warning.kiro.hook     # 文档变更前警告
│   ├── rust-check-on-edit.kiro.hook   # Rust 编译检查
│   ├── python-lint-on-edit.kiro.hook  # Python 编辑时代码检查
│   └── security-check-on-create.kiro.hook # 敏感目录安全检查
├── scripts/                      # 2 个 Shell 脚本
│   ├── quality-gate.sh           # 质量门禁 Shell 脚本
│   └── format.sh                 # 自动格式化 Shell 脚本
└── settings/                     # MCP 配置
    └── mcp.json.example          # MCP 服务器配置示例

docs/                             # 5 个文档文件
├── longform-guide.md             # 智能体工作流深度解析
├── shortform-guide.md            # 快速参考指南
├── security-guide.md             # 安全最佳实践
├── migration-from-ecc.md         # 从 ECC 迁移指南
└── ECC-KIRO-INTEGRATION-PLAN.md  # 集成计划与分析
```

## 自定义

安装后所有文件都归你所有，可以自由修改。安装器从不覆盖已有文件，因此你的自定义内容在重新安装后依然安全。

- **编辑代理提示词**：在 `.kiro/agents/*.json` 中调整行为或添加项目特定说明
- **修改技能工作流**：在 `.kiro/skills/*/SKILL.md` 中匹配你团队的流程
- **调整引导规则**：在 `.kiro/steering/*.md` 中强制执行你的编码标准
- **开关或编辑钩子**：在 `.kiro/hooks/*.json` 中自动化你的工作流
- **自定义脚本**：在 `.kiro/scripts/*.sh` 中匹配你的工具链设置

## 推荐工作流

1. **从规划开始**：使用 `planner` 代理分解复杂功能
2. **先写测试**：在实现前调用 `tdd-workflow` 技能
3. **审查代码**：编写代码后切换到 `code-reviewer` 代理
4. **检查安全**：对身份验证、API 端点或敏感数据处理使用 `security-reviewer` 代理
5. **运行质量门禁**：在提交前触发 `quality-gate` 钩子
6. **全面验证**：在创建 PR 前使用 `verification-loop` 技能

自动加载的引导文件（coding-style、security、testing）可确保你在整个会话中保持一致的标准。

## 使用示例

### 示例 1：使用 TDD 构建新功能

```bash
# 1. 使用规划器代理分解功能
kiro-cli --agent planner
> "我需要添加使用 JWT 令牌的用户身份验证功能"

# 2. 调用 TDD 工作流技能
> /tdd-workflow

# 3. 遵循 TDD 循环：先写测试，再写实现
# tdd-workflow 技能将引导你完成：
# - 编写身份验证逻辑的单元测试
# - 编写 API 端点的集成测试
# - 编写登录流程的 E2E 测试

# 4. 实现完成后切换到代码审查员
> /agent swap code-reviewer
> "审查身份验证实现"

# 5. 对认证相关代码运行安全审查
> /agent swap security-reviewer
> "检查认证系统中的安全漏洞"

# 6. 提交前触发质量门禁
#（在 IDE 中：点击代理钩子面板中的 quality-gate 钩子）
```

### 示例 2：代码审查工作流

```bash
# 1. 切换到 code-reviewer 代理
kiro-cli --agent code-reviewer

# 2. 审查特定文件或目录
> "审查 src/api/users.ts 中的更改"

# 3. 使用 verification-loop 技能进行全面检查
> /verification-loop

# 4. 验证循环将：
# - 运行构建和类型检查
# - 运行代码检查
# - 运行所有测试
# - 执行安全扫描
# - 审查 git diff
# - 迭代直至所有检查通过
```

### 示例 3：安全优先的开发

```bash
# 1. 在处理敏感功能时调用 security-review 技能
> /security-review

# 2. 该技能提供全面的检查清单：
# - 输入验证和清理
# - 身份验证和授权
# - 密钥管理
# - SQL 注入防护
# - XSS 防护
# - CSRF 保护

# 3. 切换到 security-reviewer 代理进行深度分析
> /agent swap security-reviewer
> "分析 API 端点的安全漏洞"

# 4. security.md 引导文件自动加载，确保：
# - 没有硬编码的密钥
# - 正确的错误处理
# - 安全的加密使用
# - 符合 OWASP Top 10 标准
```

### 示例 4：语言特定开发

```bash
# 针对 Go 项目：
kiro-cli --agent go-reviewer
> "审查此服务中的并发模式"
> /golang-patterns  # 调用 Go 特定模式技能

# 针对 Python 项目：
kiro-cli --agent python-reviewer
> "审查类型提示和错误处理"
> /python-patterns  # 调用 Python 特定模式技能

# 语言特定的引导文件会自动加载：
# - 编辑 .go 文件时加载 golang-patterns.md
# - 编辑 .py 文件时加载 python-patterns.md
# - 编辑 .ts/.tsx 文件时加载 typescript-patterns.md
```

### 示例 5：使用钩子实现自动化

```bash
# 钩子根据触发条件自动运行：

# 1. typecheck-on-edit 钩子
# - 当你保存 .ts 或 .tsx 文件时触发
# - 代理内联检查类型错误，无需启动终端

# 2. console-log-check 钩子
# - 当你保存 .js、.ts 或 .tsx 文件时触发
# - 代理标记 console.log 语句并提供移除选项

# 3. tdd-reminder 钩子
# - 当你创建新的 .ts 或 .tsx 文件时触发
# - 提醒你先编写测试
# - 强化 TDD 纪律

# 4. extract-patterns 钩子
# - 在代理停止工作时运行
# - 建议将模式添加到 lessons-learned.md
# - 随时间积累你团队的知识库

# 在 IDE 的代理钩子面板中开关钩子
# 或在钩子 JSON 文件中禁用它
```

### 示例 6：手动上下文模式

```bash
# 为特定上下文使用手动引导文件：

# 开发模式 - 专注于实现
> #dev-mode
> "实现用户注册端点"

# 审查模式 - 深入的代码审查
> #review-mode
> "审查当前 PR 中的所有更改"

# 研究模式 - 探索和学习
> #research-mode
> "解释身份验证系统的工作原理"

# 手动引导文件提供上下文特定的指令
# 而不会让每次对话都变得臃肿
```

### 示例 7：数据库工作

```bash
# 1. 使用 database-reviewer 代理处理模式工作
kiro-cli --agent database-reviewer
> "审查用户表的数据库模式"

# 2. 调用 database-migrations 技能
> /database-migrations

# 3. 针对 PostgreSQL 特定的工作
> /postgres-patterns
> "优化此查询以获得更好的性能"

# 4. database-reviewer 检查：
# - 模式设计和规范化
# - 索引使用情况和性能
# - 迁移安全性
# - SQL 注入漏洞
```

### 示例 8：构建和部署

```bash
# 1. 使用 build-error-resolver 修复构建错误
kiro-cli --agent build-error-resolver
> "修复 TypeScript 编译错误"

# 2. 使用 docker-patterns 技能进行容器化
> /docker-patterns
> "创建一个生产环境可用的 Dockerfile"

# 3. 使用 deployment-patterns 技能配置 CI/CD
> /deployment-patterns
> "为部署设置 GitHub Actions 工作流"

# 4. 部署前运行质量门禁
#（触发 quality-gate 钩子运行所有检查）
```

### 示例 9：重构和清理

```bash
# 1. 使用 refactor-cleaner 代理进行安全重构
kiro-cli --agent refactor-cleaner
> "移除未使用的代码并合并重复函数"

# 2. 该代理将：
# - 识别死代码
# - 查找重复实现
# - 建议合并机会
# - 安全地重构，不引入破坏性变更

# 3. 重构后使用 verification-loop
> /verification-loop
# 确保重构后所有测试仍然通过
```

### 示例 10：文档更新

```bash
# 1. 使用 doc-updater 代理处理文档工作
kiro-cli --agent doc-updater
> "用新的 API 端点更新 README"

# 2. 该代理将：
# - 更新 docs/CODEMAPS/ 中的代码地图
# - 更新 README 文件
# - 生成 API 文档
# - 保持文档与代码同步

# 3. doc-file-warning 钩子防止意外的文档修改
# - 在写入文档文件前触发
# - 请求确认
# - 防止无意的修改
```

## 文档

更多详细信息，请参见 `docs/` 目录：

- **[长篇指南](docs/longform-guide.md)** - 关于智能体工作流和最佳实践的深度解析
- **[短篇指南](docs/shortform-guide.md)** - 常见任务的快速参考
- **[安全指南](docs/security-guide.md)** - 全面的安全最佳实践



## 贡献者

- Himanshu Sharma [@ihimanss](https://github.com/ihimanss)
- Sungmin Hong [@aws-hsungmin](https://github.com/aws-hsungmin)



## 许可协议

MIT — 详情见 [LICENSE](LICENSE)。

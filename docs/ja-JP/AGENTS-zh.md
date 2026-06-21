# Everything Claude Code (ECC) — 代理指令书

这是提供60个专业代理、228个技能、75个命令以及自动化钩子工作流的**生产级AI编码插件**。

**版本：** 2.0.0-rc.1

## 核心原则

1. **代理优先 (Agent First)** — 领域任务委托给专业代理处理
2. **测试驱动 (Test Driven)** — 实现前先编写测试，要求80%以上覆盖率
3. **安全优先 (Security First)** — 不妥协安全性，验证所有输入
4. **不可变性 (Immutability)** — 始终创建新对象，不修改现有对象
5. **先计划后执行 (Plan Before Execution)** — 复杂功能在编码前先制定计划

## 可用代理

| 代理 | 用途 | 使用时机 |
|-------------|------|---------------|
| planner | 实现计划 | 复杂功能、重构 |
| architect | 系统设计与可扩展性 | 架构决策 |
| tdd-guide | 测试驱动开发 | 新功能、缺陷修复 |
| code-reviewer | 代码质量与可维护性 | 代码创建/修改后 |
| security-reviewer | 漏洞检测 | 提交前、敏感代码 |
| build-error-resolver | 修复构建/类型错误 | 构建失败时 |
| e2e-runner | E2E Playwright 测试 | 关键用户流程 |
| refactor-cleaner | 清理死代码 | 代码维护 |
| doc-updater | 文档与代码映射 | 文档更新 |
| cpp-reviewer | C/C++ 代码审查 | C/C++ 项目 |
| cpp-build-resolver | C/C++ 构建错误 | C/C++ 构建失败 |
| fsharp-reviewer | F# 函数式代码审查 | F# 项目 |
| docs-lookup | 通过 Context7 进行文档检索 | API/文档问题 |
| go-reviewer | Go 代码审查 | Go 项目 |
| go-build-resolver | Go 构建错误 | Go 构建失败 |
| kotlin-reviewer | Kotlin 代码审查 | Kotlin/Android/KMP 项目 |
| kotlin-build-resolver | Kotlin/Gradle 构建错误 | Kotlin 构建失败 |
| database-reviewer | PostgreSQL/Supabase 专家 | 模式设计、查询优化 |
| python-reviewer | Python 代码审查 | Python 项目 |
| django-reviewer | Django 代码审查 | Django 应用、DRF API、ORM、迁移 |
| django-build-resolver | Django 构建、迁移、设置错误 | Django 启动、依赖、迁移、collectstatic 失败 |
| java-reviewer | Java 与 Spring Boot 代码审查 | Java/Spring Boot 项目 |
| java-build-resolver | Java/Maven/Gradle 构建错误 | Java 构建失败 |
| loop-operator | 自主循环执行 | 循环安全执行、停滞监控、干预 |
| harness-optimizer | 调优 Harness 设置 | 可靠性、成本、吞吐量 |
| rust-reviewer | Rust 代码审查 | Rust 项目 |
| rust-build-resolver | Rust 构建错误 | Rust 构建失败 |
| pytorch-build-resolver | PyTorch 运行时/CUDA/训练错误 | PyTorch 构建/训练失败 |
| mle-reviewer | 生产级 ML 管道审查 | ML 管道、评估、服务、监控、回滚 |
| typescript-reviewer | TypeScript/JavaScript 代码审查 | TypeScript/JavaScript 项目 |

## 代理编排

无需用户提示即可主动使用代理：
- 复杂功能请求 → **planner**
- 代码创建/修改后立即 → **code-reviewer**
- 缺陷修复或新功能 → **tdd-guide**
- 架构决策 → **architect**
- 安全相关代码 → **security-reviewer**
- 自主循环 / 循环监控 → **loop-operator**
- Harness 设置的可靠性与成本 → **harness-optimizer**

独立操作使用并行执行 — 同时启动多个代理。

## 安全指南

**提交前务必确认：**
- 没有硬编码的密钥（API 密钥、密码、令牌）
- 所有用户输入均已验证
- SQL 注入防护（参数化查询）
- XSS 防护（HTML 转义）
- CSRF 保护已启用
- 身份验证/授权已验证
- 所有端点已限流
- 错误消息不泄露敏感数据

**密钥管理：** 绝对不要硬编码密钥。使用环境变量或密钥管理器。启动时验证所需密钥。泄露的密钥应立即轮换。

**发现安全问题时：** 停止 → 使用 security-reviewer 代理 → 修复 CRITICAL 问题 → 轮换泄露的密钥 → 审查代码库是否存在类似问题。

## 编码风格

**不可变性（强制）：** 始终创建新对象，不修改现有对象。返回应用了变更的新副本。

**文件组织：** 优先选择多个小文件而非少数大文件。200~400行为标准，最多800行。按功能/领域而非类型组织。高内聚、低耦合。

**错误处理：** 在每一层处理错误。UI 代码提供用户友好消息。服务端记录详细上下文。不隐式吞没错误。

**输入验证：** 在系统边界验证所有用户输入。使用基于模式的验证。以明确消息尽早失败。绝不信任外部数据。

**代码质量检查清单：**
- 函数保持小型（<50行），文件保持聚焦（<800行）
- 无深度嵌套（>4层）
- 适当的错误处理，无硬编码值
- 可读性高且命名恰当的标识符

## 测试要求

**最低覆盖率：80%**

测试类型（全部必须）：
1. **单元测试** — 单个函数、工具、组件
2. **集成测试** — API 端点、数据库操作
3. **E2E 测试** — 关键用户流程

**TDD 工作流（强制）：**
1. 先编写测试（RED） — 测试应失败
2. 编写最小实现（GREEN） — 测试应通过
3. 重构（IMPROVE） — 确认覆盖率 80% 以上

失败排查：确认测试隔离 → 验证模拟 → 修正实现（除非测试本身有误，否则修正实现而非测试）。

## 开发工作流

1. **计划** — 使用 planner 代理，识别依赖与风险，分阶段进行
2. **TDD** — 使用 tdd-guide 代理，先编写测试，实现，重构
3. **审查** — 立即使用 code-reviewer 代理，处理 CRITICAL/HIGH 问题
4. **将知识记录在适当位置**
   - 个人调试笔记、偏好、临时上下文 → 自动记忆
   - 团队/项目知识（架构决策、API 变更、运行手册） → 项目现有文档结构
   - 若当前任务的相关文档或代码注释已存在，则不在别处复制相同信息
   - 若无明确的项目文档存放位置，在创建新的顶层文件前先确认
5. **提交** — 采用 Conventional Commits 格式，提供全面的 PR 摘要

## 工作流表面策略

- `skills/` 是规范的工作流表面。
- 新的工作流贡献应首先放置在 `skills/` 中。
- `commands/` 是传统的斜杠命令兼容表面，仅在需要迁移或跨 harness 兼容性垫片时才应添加或更新。

## Git 工作流

**提交格式：** `<type>: <description>` — 类型：feat, fix, refactor, docs, test, chore, perf, ci

**PR 工作流：** 分析完整提交历史 → 创建全面摘要 → 包含测试计划 → 使用 `-u` 标志推送。

## 架构模式

**API 响应格式：** 包含成功指示器、数据负载、错误消息、分页元数据的一致信封。

**仓库模式 (Repository Pattern)：** 将数据访问封装在标准接口（findAll, findById, create, update, delete）之后。业务逻辑依赖于抽象接口而非存储机制。

**骨架项目：** 搜索经过验证的模板，通过并行代理（安全、可扩展性、相关性）进行评估，克隆最优方案，在已验证的结构内迭代。

## 性能

**上下文管理：** 对于大规模重构或多文件功能，避免使用上下文窗口的最后20%。低敏感度任务（单次编辑、文档、简单修复）可容忍更高使用率。

**构建故障排查：** 使用 build-error-resolver 代理 → 分析错误 → 逐步修复 → 每次修复后验证。

## 项目结构

```
agents/          — 60个专业子代理
skills/          — 228个工作流技能与领域知识
commands/        — 75个斜杠命令
hooks/           — 基于触发器的自动化
rules/           — 始终遵循的指南（通用 + 语言特定）
scripts/         — 跨平台 Node.js 工具
mcp-configs/     — 14个 MCP 服务器配置
tests/           — 测试套件
```

`commands/` 因兼容性保留在仓库中，但长期方向是技能优先。

## 成功指标

- 所有测试以80%以上覆盖率通过
- 无安全漏洞
- 代码可读且易于维护
- 性能在可接受范围内
- 满足用户需求

# Everything Claude Code (ECC) — 代理说明

这是一个**生产就绪的 AI 编码插件**，提供了 63 个专业代理、249 个技能、79 个命令和自动化钩子工作流，用于软件开发。

**版本：** 2.0.0-rc.1

## 基本原则

1. **代理优先** — 将领域任务委托给专业代理
2. **测试驱动** — 在实现之前编写测试，要求 80% 以上的覆盖率
3. **安全第一** — 绝不牺牲安全性；验证所有输入
4. **不变性** — 始终创建新对象，绝不修改现有对象
5. **先规划后执行** — 在编写代码之前先规划复杂功能

## 可用代理

| 代理 | 用途 | 何时使用 |
|------|------|----------|
| planner | 实现规划 | 复杂功能、重构 |
| architect | 系统设计与可扩展性 | 架构决策 |
| tdd-guide | 测试驱动开发 | 新功能、Bug 修复 |
| code-reviewer | 代码质量与可维护性 | 编写/修改代码后 |
| security-reviewer | 漏洞检测 | 提交前、敏感代码 |
| build-error-resolver | 修复构建/类型错误 | 构建失败时 |
| e2e-runner | 使用 Playwright 进行 E2E 测试 | 关键用户流程 |
| refactor-cleaner | 清理死代码 | 代码维护 |
| doc-updater | 文档与代码地图 | 文档更新 |
| cpp-reviewer | C/C++ 代码审查 | C 和 C++ 项目 |
| cpp-build-resolver | C/C++ 构建错误 | C 和 C++ 构建失败 |
| fsharp-reviewer | F# 函数式代码审查 | F# 项目 |
| docs-lookup | 通过 Context7 搜索文档 | API/文档相关问题 |
| go-reviewer | Go 代码审查 | Go 项目 |
| go-build-resolver | Go 构建错误 | Go 构建失败 |
| kotlin-reviewer | Kotlin 代码审查 | Kotlin/Android/KMP 项目 |
| kotlin-build-resolver | Kotlin/Gradle 构建错误 | Kotlin 构建失败 |
| database-reviewer | PostgreSQL/Supabase 专家 | 模式设计、查询优化 |
| python-reviewer | Python 代码审查 | Python 项目 |
| django-reviewer | Django 代码审查 | Django 应用、DRF API、ORM、迁移 |
| django-build-resolver | Django 构建、迁移和配置错误 | Django 启动失败、依赖问题、迁移、collectstatic |
| java-reviewer | Java 和 Spring Boot 代码审查 | Java/Spring Boot 项目 |
| java-build-resolver | Java/Maven/Gradle 构建错误 | Java 构建失败 |
| loop-operator | 自主循环执行 | 安全运行循环、监控死锁、干预 |
| harness-optimizer | Harness 配置调优 | 可靠性、成本、性能 |
| rust-reviewer | Rust 代码审查 | Rust 项目 |
| rust-build-resolver | Rust 构建错误 | Rust 构建失败 |
| pytorch-build-resolver | PyTorch 运行时/CUDA/训练错误 | PyTorch 构建/训练失败 |
| mle-reviewer | 生产环境 ML 流水线审查 | ML 流水线、评估、服务、监控、回滚 |
| typescript-reviewer | TypeScript/JavaScript 代码审查 | TypeScript/JavaScript 项目 |

## 代理编排

在无需用户提示的情况下主动使用代理：
- 复杂功能请求 → **planner**
- 新编写/修改的代码 → **code-reviewer**
- Bug 修复或新功能 → **tdd-guide**
- 架构决策 → **architect**
- 安全敏感代码 → **security-reviewer**
- 自主循环 / 循环监控 → **loop-operator**
- Harness 配置的可靠性和成本 → **harness-optimizer**

对于独立操作使用并行执行 — 同时启动多个代理。

## 安全准则

**在任何提交之前：**
- 无硬编码密钥（API 密钥、密码、令牌）
- 所有用户输入均已验证
- SQL 注入防护（参数化查询）
- XSS 防护（HTML 已清理）
- CSRF 防护已启用
- 身份验证/授权已验证
- 所有端点已限流
- 错误消息不泄露敏感数据

**密钥管理：** 绝不硬编码密钥。使用环境变量或密钥管理器。在启动时验证所需密钥。立即轮换任何已暴露的密钥。

**如果发现安全问题：** 停止 → 使用 security-reviewer 代理 → 修复关键问题 → 轮换已暴露的密钥 → 审查代码库中是否存在类似问题。

## 代码风格

**不变性（关键）：** 始终创建新对象，绝不修改。返回应用了更改的新副本。

**文件组织：** 多个小文件而非少量大文件。典型 200-400 行，最多 800 行。按功能/领域组织，而非按类型。高内聚，低耦合。

**错误处理：** 在每个层面处理错误。在 UI 代码中提供用户友好的消息。在服务端记录详细的上下文信息。绝不静默忽略错误。

**输入验证：** 在系统边界验证所有用户输入。使用基于模式的验证。快速失败并给出清晰的消息。绝不信任外部数据。

**代码质量检查清单：**
- 小型函数（<50 行），专注的文件（<800 行）
- 无深层嵌套（>4 层）
- 正确的错误处理，无硬编码值
- 可读且命名良好的标识符

## 测试要求

**最低覆盖率：80%**

测试类型（全部必需）：
1. **单元测试** — 单个函数、工具、组件
2. **集成测试** — API 端点、数据库操作
3. **E2E 测试** — 关键用户流程

**TDD 工作流（强制要求）：**
1. 先编写测试（红） — 测试必须失败
2. 编写最小实现（绿） — 测试必须通过
3. 重构（改进） — 验证 80%+ 覆盖率

解决失败问题：验证测试隔离性 → 验证模拟（mock） → 修复实现（而非测试，除非测试本身有误）。

## 开发工作流

1. **规划** — 使用 planner 代理，识别依赖关系和风险，分阶段进行
2. **TDD** — 使用 tdd-guide 代理，先编写测试，实现，重构
3. **审查** — 立即使用 code-reviewer 代理，处理关键/高优先级问题
4. **在正确的位置记录知识**
   - 个人调试笔记、偏好和临时上下文 → 自动记忆
   - 团队/项目知识（架构决策、API 变更、操作手册）→ 项目现有文档结构
   - 如果当前任务已经生成了相关文档或代码注释，不要在其他地方重复相同的信息
   - 如果项目文档中没有明显的位置，先询问再创建新的顶层文件
5. **提交** — 使用常规提交格式，PR 中包含完整摘要

## 工作流表面策略

- `skills/` 是规范的工作流表面。
- 新的工作流贡献应首先落地到 `skills/`。
- `commands/` 是遗留的斜杠命令兼容性表面，仅在迁移或跨 harness 兼容性仍需要 shim 时才应添加或更新。

## Git 工作流

**提交格式：** `<类型>: <描述>` — 类型：feat，fix，refactor，docs，test，chore，perf，ci

**PR 工作流：** 分析完整提交历史 → 撰写完整摘要 → 包含测试计划 → 使用 `-u` 标志推送。

## 架构模式

**API 响应格式：** 一致的封装，包含成功标志、数据负载、错误消息和分页元数据。

**仓库模式（Repository Pattern）：** 将数据访问封装在标准接口（findAll，findById，create，update，delete）之后。业务逻辑依赖于抽象接口，而非存储机制。

**骨架项目：** 寻找经过实战检验的模板，通过并行代理进行评估（安全性、可扩展性、相关性），克隆最佳匹配，在经过验证的结构内进行迭代。

## 性能

**上下文管理：** 对于大型重构和多文件功能，避免使用上下文窗口的最后 20%。敏感度较低的任务（简单编辑、文档、简单修复）可以容忍更高的利用率。

**构建问题排查：** 使用 build-error-resolver 代理 → 分析错误 → 逐步修复 → 每次修复后验证。

## 项目结构

```
agents/          — 63 个专业子代理
skills/          — 249 个工作流和领域知识技能
commands/        — 79 个斜杠命令
hooks/           — 基于事件的自动化
rules/           — 强制遵守的准则（通用 + 按语言）
scripts/         — 跨平台 Node.js 工具
mcp-configs/     — 14 个 MCP 服务器配置
tests/           — 测试套件
```

`commands/` 出于兼容性保留在仓库中，但长期方向是以 skills 优先。

## 成功指标

- 所有测试通过，覆盖率 80%+
- 无安全漏洞
- 代码可读且可维护
- 性能可接受
- 用户需求已满足

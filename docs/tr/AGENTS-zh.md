# Everything Claude Code (ECC) — Agent 说明

这是一个为软件开发提供 28 个专用 agent、116 个 skill、59 个 command 和自动 hook 工作流的**生产就绪型 AI 编码插件**。

**版本：** 2.0.0

## 基本原则

1. **Agent 优先** — 将领域任务委托给专用 agent
2. **测试驱动** — 在实现之前编写测试，要求 80% 以上的覆盖率
3. **安全优先** — 绝不妥协安全性；验证所有输入
4. **不可变性** — 始终创建新对象，绝不修改现有对象
5. **执行前先规划** — 在编写代码之前先规划复杂功能

## 可用 Agent

| Agent | 目的 | 使用时机 |
|-------|---------|-------------|
| planner | 实现规划 | 复杂功能、重构 |
| architect | 系统设计和可扩展性 | 架构决策 |
| tdd-guide | 测试驱动开发 | 新功能、缺陷修复 |
| code-reviewer | 代码质量和可维护性 | 编写/修改代码后 |
| security-reviewer | 安全漏洞检测 | 提交前、敏感代码 |
| build-error-resolver | 构建/类型错误修复 | 构建失败时 |
| e2e-runner | 端到端 Playwright 测试 | 关键用户流程 |
| refactor-cleaner | 死代码清理 | 代码维护 |
| doc-updater | 文档和 codemap | 更新文档 |
| docs-lookup | 文档和 API 参考查询 | 库/API 文档问题 |
| cpp-reviewer | C++ 代码审查 | C++ 项目 |
| cpp-build-resolver | C++ 构建错误 | C++ 构建失败 |
| go-reviewer | Go 代码审查 | Go 项目 |
| go-build-resolver | Go 构建错误 | Go 构建失败 |
| kotlin-reviewer | Kotlin 代码审查 | Kotlin/Android/KMP 项目 |
| kotlin-build-resolver | Kotlin/Gradle 构建错误 | Kotlin 构建失败 |
| database-reviewer | PostgreSQL/Supabase 专家 | 模式设计、查询优化 |
| python-reviewer | Python 代码审查 | Python 项目 |
| java-reviewer | Java 和 Spring Boot 代码审查 | Java/Spring Boot 项目 |
| java-build-resolver | Java/Maven/Gradle 构建错误 | Java 构建失败 |
| chief-of-staff | 沟通优先级排序和草稿 | 多渠道邮件、Slack、LINE、Messenger |
| loop-operator | 自主循环执行 | 安全运行循环、监控卡住状态、干预 |
| harness-optimizer | Harness 配置调优 | 可靠性、成本、效率 |
| rust-reviewer | Rust 代码审查 | Rust 项目 |
| rust-build-resolver | Rust 构建错误 | Rust 构建失败 |
| pytorch-build-resolver | PyTorch 运行时/CUDA/训练错误 | PyTorch 构建/训练失败 |
| typescript-reviewer | TypeScript/JavaScript 代码审查 | TypeScript/JavaScript 项目 |

## Agent 编排

主动使用 agent，无需用户提示：
- 复杂功能请求 → **planner**
- 新编写/修改的代码 → **code-reviewer**
- 缺陷修复或新功能 → **tdd-guide**
- 架构决策 → **architect**
- 安全敏感代码 → **security-reviewer**
- 多渠道沟通优先级排序 → **chief-of-staff**
- 自主循环 / 循环监控 → **loop-operator**
- Harness 配置可靠性和成本 → **harness-optimizer**

对于独立操作使用并行执行——同时启动多个 agent。

## 安全规则

**在任意提交之前：**
- 无硬编码密钥（API 密钥、密码、token）
- 所有用户输入已验证
- SQL 注入防护（参数化查询）
- XSS 防护（已清理的 HTML）
- CSRF 防护已启用
- 身份验证/授权已验证
- 所有端点均设置速率限制
- 错误消息不泄露敏感数据

**密钥管理：** 切勿硬编码密钥。使用环境变量或密钥管理器。在启动时验证所需密钥。立即轮换已泄露的密钥。

**如果发现安全问题：** 停止 → 使用 security-reviewer agent → 修复严重问题 → 轮换已泄露的密钥 → 检查代码库中是否存在类似问题。

## 编码风格

**不可变性（关键）：** 始终创建新对象，绝不修改。返回已应用更改的新副本。

**文件组织：** 多个小文件而非少量大文件。典型 200-400 行，最大 800 行。按功能/领域而非类型组织。高内聚、低耦合。

**错误处理：** 在每一层处理错误。在 UI 代码中提供用户友好的消息。在服务端记录详细的上下文信息。切勿静默吞没错误。

**输入验证：** 在系统边界验证所有用户输入。使用基于 schema 的验证。快速失败并提供清晰的消息。绝不信任外部数据。

**代码质量检查清单：**
- 函数短小（<50 行），文件专注（<800 行）
- 无深层嵌套（>4 层）
- 正确的错误处理，无硬编码值
- 可读性强、命名良好的标识符

## 测试要求

**最低覆盖率：80%**

测试类型（全部必需）：
1. **单元测试** — 独立函数、工具程序、组件
2. **集成测试** — API 端点、数据库操作
3. **端到端测试** — 关键用户流程

**TDD 工作流（强制）：**
1. 先编写测试（RED）— 测试必须失败
2. 编写最小实现（GREEN）— 测试必须通过
3. 重构（REFACTOR）— 验证 80% 以上覆盖率

排查失败问题：检查测试隔离 → 验证 mock → 修复实现（而非测试，除非测试本身有误）。

## 开发工作流

1. **规划** — 使用 planner agent，识别依赖关系和风险，划分为阶段
2. **TDD** — 使用 tdd-guide agent，先编写测试，实现，重构
3. **审查** — 立即使用 code-reviewer agent，处理严重/高优先级问题
4. **在正确的位置捕获信息**
   - 个人调试笔记、偏好和临时上下文 → 自动记忆
   - 团队/项目信息（架构决策、API 变更、runbook）→ 项目现有文档结构
   - 如果当前任务已经在生成相关文档或代码注释，请勿在其他位置复制相同信息
   - 如果没有明确的项目文档存放位置，在创建新的顶层文件之前先询问
5. **提交** — Conventional commits 格式，全面的 PR 摘要

## Git 工作流

**提交格式：** `<type>: <description>` — 类型：feat, fix, refactor, docs, test, chore, perf, ci

**PR 工作流：** 分析完整提交历史 → 编写全面摘要 → 添加测试计划 → 使用 `-u` 标志推送。

## 架构模式

**API 响应格式：** 包含成功指示符、数据负载、错误消息和分页元数据的一致信封格式。

**Repository 模式：** 将数据访问封装在标准接口之后（findAll、findById、create、update、delete）。业务逻辑依赖于抽象接口而非存储机制。

**骨架项目：** 寻找经过实战检验的模板，使用并行 agent 评估（安全性、可扩展性、适用性），克隆最佳匹配，在经过验证的结构内进行迭代。

## 性能

**上下文管理：** 对于大型重构和多文件功能，避免使用上下文窗口的最后 20%。对精度要求较低的任务（单次编辑、文档、简单修复）可以容忍较高的使用率。

**构建问题排查：** 使用 build-error-resolver agent → 分析错误 → 增量修复 → 每次修复后验证。

## 项目结构

```
agents/          — 28 özel subagent
skills/          — 115 iş akışı skillleri ve alan bilgisi
commands/        — 59 slash command
hooks/           — Tetikleyici tabanlı otomasyonlar
rules/           — Her zaman uyulması gereken kurallar (ortak + dile özel)
scripts/         — Platformlar arası Node.js yardımcı programları
mcp-configs/     — 14 MCP sunucu yapılandırması
tests/           — Test paketi
```

## 成功指标

- 所有测试通过，覆盖率达 80% 以上
- 无安全漏洞
- 代码可读且可维护
- 性能可接受
- 用户需求已满足

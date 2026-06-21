# 规则 (Rules)

面向 Claude Code 的编码约定与最佳实践。

## 目录结构

### Common（语言无关规则）

适用于所有编程语言的基础规则：

- **agents.md** — Agent 的编排与使用
- **coding-style.md** — 通用代码风格规则（不可变性、文件组织、错误处理）
- **development-workflow.md** — 功能开发工作流程（调研、规划、TDD、代码审查）
- **git-workflow.md** — Git 提交与 PR 工作流程
- **hooks.md** — Hook 系统（PreToolUse、PostToolUse、Stop）
- **patterns.md** — 通用设计模式（Repository、API 响应格式）
- **performance.md** — 性能优化（模型选择、上下文窗口管理）
- **security.md** — 安全规则（密钥管理、安全检查）
- **testing.md** — 测试要求（TDD、最低 80% 覆盖率）

### TypeScript/JavaScript

TypeScript 和 JavaScript 项目的特定规则：

- **coding-style.md** — 类型系统、不可变性、错误处理、输入验证
- **hooks.md** — Prettier、TypeScript 检查、console.log 警告
- **patterns.md** — API 响应格式、自定义 hooks、Repository 模式
- **security.md** — 密钥管理、环境变量
- **testing.md** — 使用 Playwright 进行 E2E 测试

### Python

Python 项目的特定规则：

- **coding-style.md** — PEP 8、类型注解、不可变性、格式化工具
- **hooks.md** — 使用 black/ruff 格式化、使用 mypy/pyright 进行类型检查
- **patterns.md** — Protocol（鸭子类型）、dataclasses、上下文管理器（context managers）
- **security.md** — 密钥管理、使用 bandit 进行安全扫描
- **testing.md** — pytest 框架、覆盖率、测试组织

### Golang

Go 项目的特定规则：

- **coding-style.md** — gofmt/goimports、设计原则、错误处理
- **hooks.md** — 使用 gofmt/goimports 格式化、go vet、staticcheck
- **patterns.md** — Functional options、小接口、依赖注入
- **security.md** — 密钥管理、使用 gosec 进行安全扫描、context 与超时
- **testing.md** — 表格驱动测试、竞态条件检测、覆盖率

## 使用方式

这些规则由 Claude Code 自动加载并应用。规则：

1. **语言无关** — `common/` 目录下的规则适用于所有项目
2. **按语言特定** — 各语言目录（typescript/、python/、golang/）下的规则对通用规则进行扩展
3. **基于路径匹配** — 规则根据 YAML frontmatter 中的路径模式应用于匹配的文件

## 原始文档

本文档的英文原版位于 `rules/` 目录下。

---
name: codebase-onboarding
description: 分析不熟悉的代码库（codebase），生成结构化的上手指南（onboarding guide），包含架构地图（architecture map）、关键入口点（entry points）、项目约定（conventions）以及入门版 CLAUDE.md。在加入新项目或首次在仓库中设置 Claude Code 时使用。
metadata:
  origin: ECC
translated_from: codebase-onboarding/SKILL.md
translated_at: 2026-06-22
---

# 代码库上手指南 (Codebase Onboarding)

系统性地分析不熟悉的代码库（codebase），生成结构化的上手指南（onboarding guide）。适用于开发者加入新项目或首次在现有仓库中设置 Claude Code 的场景。

## 何时使用 (When to Use)

- 首次使用 Claude Code 打开项目
- 加入新团队或新仓库
- 用户要求"帮我看懂这个代码库"
- 用户要求为项目生成 CLAUDE.md
- 用户说"带我上手"或"带我浏览这个仓库"

## 工作原理 (How It Works)

### 第一阶段：侦察 (Phase 1: Reconnaissance)

收集项目的原始信号（raw signals），无需阅读每个文件。并行执行以下检查：

```
1. 包清单检测 (Package manifest detection)
   → package.json, go.mod, Cargo.toml, pyproject.toml, pom.xml, build.gradle,
     Gemfile, composer.json, mix.exs, pubspec.yaml

2. 框架指纹识别 (Framework fingerprinting)
   → next.config.*, nuxt.config.*, angular.json, vite.config.*,
     django settings, flask app factory, fastapi main, rails config

3. 入口点识别 (Entry point identification)
   → main.*, index.*, app.*, server.*, cmd/, src/main/

4. 目录结构快照 (Directory structure snapshot)
   → 目录树顶部两层，忽略 node_modules、vendor、
     .git、dist、build、__pycache__、.next

5. 配置与工具检测 (Config and tooling detection)
   → .eslintrc*, .prettierrc*, tsconfig.json, Makefile, Dockerfile,
     docker-compose*, .github/workflows/, .env.example, CI configs

6. 测试结构检测 (Test structure detection)
   → tests/, test/, __tests__/, *_test.go, *.spec.ts, *.test.js,
     pytest.ini, jest.config.*, vitest.config.*
```

### 第二阶段：架构映射 (Phase 2: Architecture Mapping)

根据侦察数据，识别以下内容：

**技术栈 (Tech Stack)**
- 编程语言及版本约束
- 框架及主要库
- 数据库及 ORM (Object-Relational Mapping)
- 构建工具与打包工具 (bundler)
- CI/CD 平台

**架构模式 (Architecture Pattern)**
- 单体应用 (monolith)、单体仓库 (monorepo)、微服务 (microservices) 或无服务器 (serverless)
- 前端/后端拆分或全栈
- API 风格：REST、GraphQL、gRPC、tRPC

**关键目录 (Key Directories)**
将顶层目录映射到其用途：

<!-- Example for a React project — replace with detected directories -->
```
src/components/  → React UI 组件
src/api/         → API 路由处理器
src/lib/         → 共享工具
src/db/          → 数据库模型与迁移
tests/           → 测试套件
scripts/         → 构建与部署脚本
```

**数据流 (Data Flow)**
追踪一个请求从入口到响应的完整路径：
- 请求从哪里进入？（路由器、处理器、控制器）
- 如何验证？（中间件、模式、守卫）
- 业务逻辑在哪里？（服务、模型、用例）
- 如何到达数据库？（ORM、原始查询、仓库模式）

### 第三阶段：约定检测 (Phase 3: Convention Detection)

识别代码库已遵循的模式：

**命名约定 (Naming Conventions)**
- 文件命名：kebab-case、camelCase、PascalCase、snake_case
- 组件/类命名模式
- 测试文件命名：`*.test.ts`、`*.spec.ts`、`*_test.go`

**代码模式 (Code Patterns)**
- 错误处理风格：try/catch、Result 类型、错误码
- 依赖注入或直接导入
- 状态管理方式
- 异步模式：回调 (callback)、Promise、async/await、channel

**Git 约定 (Git Conventions)**
- 分支命名（参考近期分支）
- 提交消息风格（参考近期提交）
- PR 工作流（squash、merge、rebase）
- 如果仓库尚无提交或只有浅层历史记录（如 `git clone --depth 1`），则跳过本节并注明"Git 历史不可用或过浅，无法检测约定"

### 第四阶段：生成上手产物 (Phase 4: Generate Onboarding Artifacts)

生成两个输出：

#### 输出 1：上手指南 (Output 1: Onboarding Guide)

```markdown
# Onboarding Guide: [Project Name]

## Overview
[2-3 sentences: what this project does and who it serves]

## Tech Stack
<!-- Example for a Next.js project — replace with detected stack -->
| Layer | Technology | Version |
|-------|-----------|---------|
| Language | TypeScript | 5.x |
| Framework | Next.js | 14.x |
| Database | PostgreSQL | 16 |
| ORM | Prisma | 5.x |
| Testing | Jest + Playwright | - |

## Architecture
[Diagram or description of how components connect]

## Key Entry Points
<!-- Example for a Next.js project — replace with detected paths -->
- **API routes**: `src/app/api/` — Next.js route handlers
- **UI pages**: `src/app/(dashboard)/` — authenticated pages
- **Database**: `prisma/schema.prisma` — data model source of truth
- **Config**: `next.config.ts` — build and runtime config

## Directory Map
[Top-level directory → purpose mapping]

## Request Lifecycle
[Trace one API request from entry to response]

## Conventions
- [File naming pattern]
- [Error handling approach]
- [Testing patterns]
- [Git workflow]

## Common Tasks
<!-- Example for a Node.js project — replace with detected commands -->
- **Run dev server**: `npm run dev`
- **Run tests**: `npm test`
- **Run linter**: `npm run lint`
- **Database migrations**: `npx prisma migrate dev`
- **Build for production**: `npm run build`

## Where to Look
<!-- Example for a Next.js project — replace with detected paths -->
| I want to... | Look at... |
|--------------|-----------|
| Add an API endpoint | `src/app/api/` |
| Add a UI page | `src/app/(dashboard)/` |
| Add a database table | `prisma/schema.prisma` |
| Add a test | `tests/` matching the source path |
| Change build config | `next.config.ts` |
```

#### 输出 2：入门版 CLAUDE.md (Output 2: Starter CLAUDE.md)

根据检测到的约定生成或更新项目专属的 CLAUDE.md。如果 `CLAUDE.md` 已存在，先读取并增强它——保留已有的项目专属说明，并清楚标注新增或更改的内容。

```markdown
# Project Instructions

## Tech Stack
[Detected stack summary]

## Code Style
- [Detected naming conventions]
- [Detected patterns to follow]

## Testing
- Run tests: `[detected test command]`
- Test pattern: [detected test file convention]
- Coverage: [if configured, the coverage command]

## Build & Run
- Dev: `[detected dev command]`
- Build: `[detected build command]`
- Lint: `[detected lint command]`

## Project Structure
[Key directory → purpose map]

## Conventions
- [Commit style if detectable]
- [PR workflow if detectable]
- [Error handling patterns]
```

## 最佳实践 (Best Practices)

1. **不要通读所有文件**——侦察应使用 Glob 和 Grep 工具，而不是逐个 Read 每个文件。仅在信号不明确时有选择地阅读。
2. **验证而非猜测**——如果根据配置文件检测到某个框架，但实际代码使用了不同的框架，请相信实际代码。
3. **尊重已有的 CLAUDE.md**——如果已存在，则增强而非替换。明确标注新增内容与已有内容的区别。
4. **保持简洁**——上手指南应在 2 分钟内可浏览完毕。细节属于代码本身，而非指南。
5. **标注未知项**——如果无法确定某个约定，如实说明而非猜测。"无法确定测试运行器"好过给出错误答案。

## 需避免的反模式 (Anti-Patterns to Avoid)

- 生成超过 100 行的 CLAUDE.md——保持聚焦
- 列出所有依赖项——仅突出那些影响编码方式的依赖
- 描述显而易见的目录名称——`src/` 不需要解释
- 复制 README——上手指南提供了 README 所缺乏的结构性洞察

## 示例 (Examples)

### 示例 1：首次进入新仓库
**用户**："带我上手这个代码库"
**操作**：执行完整的四阶段工作流——生成上手指南 + 入门版 CLAUDE.md
**输出**：上手指南直接打印到对话中，并将 `CLAUDE.md` 写入项目根目录

### 示例 2：为现有项目生成 CLAUDE.md
**用户**："为这个项目生成一个 CLAUDE.md"
**操作**：执行第一阶段到第三阶段，跳过上手指南，仅生成 CLAUDE.md
**输出**：包含检测到的约定的项目专属 `CLAUDE.md`

### 示例 3：增强已有的 CLAUDE.md
**用户**："根据当前项目约定更新 CLAUDE.md"
**操作**：读取已有的 CLAUDE.md，执行第一阶段到第三阶段，合并新发现
**输出**：更新的 `CLAUDE.md`，新增内容已清晰标注

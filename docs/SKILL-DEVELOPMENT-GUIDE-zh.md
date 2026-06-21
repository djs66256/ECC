# 技能开发指南 (Skill Development Guide)

为 Everything Claude Code (ECC) 创建高效技能的综合指南。

## 目录

- [什么是技能？](#什么是技能)
- [技能架构](#技能架构)
- [创建你的第一个技能](#创建你的第一个技能)
- [技能分类](#技能分类)
- [编写高效的技能内容](#编写高效的技能内容)
- [最佳实践](#最佳实践)
- [常见模式](#常见模式)
- [测试你的技能](#测试你的技能)
- [提交你的技能](#提交你的技能)
- [示例展示](#示例展示)

---

## 什么是技能？

技能是 **知识模块 (knowledge modules)**，Claude Code 根据上下文加载它们。它们提供：

- **领域专业知识 (Domain expertise)**：框架模式、语言惯用法、最佳实践
- **工作流定义 (Workflow definitions)**：常见任务的分步骤流程
- **参考资料 (Reference material)**：代码片段、检查清单、决策树
- **上下文注入 (Context injection)**：在满足特定条件时激活

与 **agent**（专用子助手）或 **command**（用户触发的操作）不同，技能是被动知识，Claude Code 在相关时会引用它们。

### 技能何时激活

技能在以下情况下激活：
- 用户的任务与技能领域匹配
- Claude Code 检测到相关上下文
- 命令引用了某个技能
- agent 需要领域知识

### 技能 vs Agent vs 命令 vs 钩子 vs 规则

| 组件 | 用途 | 激活方式 |
|-----------|---------|------------|
| **技能 (Skill)** | 知识库 | 基于上下文（自动） |
| **Agent** | 任务执行器 | 显式委派 |
| **命令 (Command)** | 用户操作 | 用户调用 (`/command`) |
| **钩子 (Hook)** | 自动化 | 事件触发 |
| **规则 (Rule)** | 始终启用的准则 | 始终激活 |

---

## 技能架构

### 文件结构

```
skills/
└── your-skill-name/
    ├── SKILL.md           # 必需：主要技能定义文件
    ├── examples/          # 可选：代码示例
    │   ├── basic.ts
    │   └── advanced.ts
    └── references/        # 可选：外部参考资料
        └── links.md
```

### SKILL.md 格式

```markdown
---
name: skill-name
description: 在技能列表中显示并用于自动激活的简短描述
origin: ECC
---

# 技能标题

简要概述该技能涵盖的内容。

## 何时激活 (When to Activate)

描述 Claude 应使用此技能的场景。

## 核心概念 (Core Concepts)

主要模式与指南。

## 代码示例 (Code Examples)

```typescript
// 实用、经过测试的示例
```

## 反模式 (Anti-Patterns)

通过具体示例展示**不要**怎么做。

## 最佳实践 (Best Practices)

- 可操作的指南
- 该做什么与不该做什么

## 相关技能 (Related Skills)

链接到互补的技能。
```

### YAML 前置元数据字段 (YAML Frontmatter Fields)

| 字段 | 必需 | 描述 |
|-------|----------|-------------|
| `name` | 是 | 小写、连字符分隔的标识符（如 `react-patterns`） |
| `description` | 是 | 用于技能列表和自动激活的单行描述 |
| `origin` | 否 | 来源标识（如 `ECC`、`community`、项目名称） |
| `tags` | 否 | 用于分类的标签数组 |
| `version` | 否 | 用于跟踪更新的技能版本 |

---

## 创建你的第一个技能

### 第一步：选择焦点

好的技能是 **专注且可操作的**：

| 通过：好的焦点 | 失败：过于宽泛 |
|---------------|--------------|
| `react-hook-patterns` | `react` |
| `postgresql-indexing` | `databases` |
| `pytest-fixtures` | `python-testing` |
| `nextjs-app-router` | `nextjs` |

### 第二步：创建目录

```bash
mkdir -p skills/your-skill-name
```

### 第三步：编写 SKILL.md

这是一个最小模板：

```markdown
---
name: your-skill-name
description: 何时使用此技能的简要描述
---

# 你的技能标题

简要概述（1-2 句话）。

## 何时激活 (When to Activate)

- 场景 1
- 场景 2
- 场景 3

## 核心概念 (Core Concepts)

### 概念 1

包含示例的解释。

### 概念 2

另一个包含代码的模式。

## 代码示例 (Code Examples)

```typescript
// 实用示例
```

## 最佳实践 (Best Practices)

- 这样做
- 避免那样做

## 相关技能 (Related Skills)

- `related-skill-1`
- `related-skill-2`
```

### 第四步：添加内容

编写 Claude 可以 **立即使用** 的内容：

- 通过：可复制粘贴的代码示例
- 通过：清晰的决策树
- 通过：用于验证的检查清单
- 失败：没有示例的模糊解释
- 失败：没有可操作指导的长篇大论

---

## 技能分类

### 语言标准 (Language Standards)

专注于惯用代码、命名约定和语言特定模式。

**示例：** `python-patterns`、`golang-patterns`、`typescript-standards`

```markdown
---
name: python-patterns
description: Python 惯用法、最佳实践和模式，用于编写简洁、地道的代码。
---

# Python 模式

## 何时激活 (When to Activate)

- 编写 Python 代码
- 重构 Python 模块
- Python 代码审查

## 核心概念 (Core Concepts)

### 上下文管理器 (Context Managers)

```python
# 始终对资源使用上下文管理器
with open('file.txt') as f:
    content = f.read()
```
```

### 框架模式 (Framework Patterns)

专注于框架特定的约定、常见模式和反模式。

**示例：** `django-patterns`、`nextjs-patterns`、`springboot-patterns`

```markdown
---
name: django-patterns
description: Django 中关于模型、视图、URL 和模板的最佳实践。
---

# Django 模式

## 何时激活 (When to Activate)

- 构建 Django 应用
- 创建模型和视图
- Django URL 配置
```

### 工作流技能 (Workflow Skills)

定义常见开发任务的分步骤流程。

**示例：** `tdd-workflow`、`code-review-workflow`、`deployment-checklist`

```markdown
---
name: code-review-workflow
description: 系统化的代码审查流程，确保质量和安全。
---

# 代码审查工作流

## 步骤

1. **理解上下文 (Understand Context)** — 阅读 PR 描述和相关 Issue
2. **检查测试 (Check Tests)** — 验证测试覆盖率和质量
3. **审查逻辑 (Review Logic)** — 分析实现是否正确
4. **检查安全 (Check Security)** — 查找漏洞
5. **验证风格 (Verify Style)** — 确保代码遵循约定
```

### 领域知识 (Domain Knowledge)

特定领域的专门知识（安全、性能等）。

**示例：** `security-review`、`performance-optimization`、`api-design`

```markdown
---
name: api-design
description: REST 和 GraphQL API 设计模式、版本控制及最佳实践。
---

# API 设计模式

## RESTful 约定

| 方法 | 端点 | 用途 |
|--------|----------|---------|
| GET | /resources | 列出所有 |
| GET | /resources/:id | 获取单个 |
| POST | /resources | 创建 |
```

### 工具集成 (Tool Integration)

关于使用特定工具、库或服务的指导。

**示例：** `supabase-patterns`、`docker-patterns`、`mcp-server-patterns`

---

## 编写高效的技能内容

### 1. 从"何时激活"开始

这一部分对 **自动激活** 至关重要。要具体：

```markdown
## 何时激活 (When to Activate)

- 创建新的 React 组件
- 重构现有组件
- 调试 React 状态问题
- 审查 React 代码是否符合最佳实践
```

### 2. 使用"展示，而非告知"

不好的写法：
```markdown
## 错误处理

在异步函数中始终正确处理错误。
```

好的写法：
```markdown
## 错误处理

```typescript
async function fetchData(url: string) {
  try {
    const response = await fetch(url)

    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`)
    }

    return await response.json()
  } catch (error) {
    console.error('Fetch failed:', error)
    throw new Error('Failed to fetch data')
  }
}
```

### 关键要点

- 在解析之前检查 `response.ok`
- 记录错误以便调试
- 以用户友好的消息重新抛出
```

### 3. 包含反模式

展示**不要**怎么做：

```markdown
## 反模式 (Anti-Patterns)

### 失败：直接状态变更

```typescript
// 不要这样做
user.name = 'New Name'
items.push(newItem)
```

### 通过：不可变更新

```typescript
// 始终这样做
const updatedUser = { ...user, name: 'New Name' }
const updatedItems = [...items, newItem]
```
```

### 4. 提供检查清单

检查清单可操作且易于遵循：

```markdown
## 预部署检查清单

- [ ] 所有测试通过
- [ ] 生产代码中没有 console.log
- [ ] 环境变量已记录
- [ ] 密钥未硬编码
- [ ] 错误处理完整
- [ ] 输入验证已就位
```

### 5. 使用决策树

用于复杂决策：

```markdown
## 选择正确的方法

```
需要获取数据？
├── 单个请求 → 直接使用 fetch
├── 多个独立请求 → Promise.all()
├── 多个依赖请求 → 顺序 await
└── 需要缓存 → 使用 SWR 或 React Query
```
```

---

## 最佳实践

### 该做的 (DO)

| 实践 | 示例 |
|----------|---------|
| **具体明确** | "对传递给子组件的事件处理器使用 `useCallback`" |
| **展示示例** | 包含可复制粘贴的代码 |
| **解释原因** | "不可变性防止 React 状态中出现意外的副作用" |
| **链接相关技能** | "另见：`react-performance`" |
| **保持专注** | 一个技能 = 一个领域/概念 |
| **使用章节** | 清晰的标题便于快速浏览 |

### 不该做的 (DON'T)

| 实践 | 为什么不好 |
|----------|--------------|
| **含糊不清** | "写好代码" — 不可操作 |
| **长篇大论** | 难以解析，不如写成代码 |
| **涵盖过多** | "Python、Django 和 Flask 模式" — 过于宽泛 |
| **跳过示例** | 没有实践的理论用处不大 |
| **忽略反模式** | 学习不该做什么同样有价值 |

### 内容指南

1. **长度**：通常 200-500 行，最多 800 行
2. **代码块**：包含语言标识符
3. **标题**：使用 `##` 和 `###` 层级
4. **列表**：无序列表用 `-`，有序列表用 `1.`
5. **表格**：用于比较和参考

---

## 常见模式

### 模式 1：标准技能 (Standards Skill)

```markdown
---
name: language-standards
description: [语言] 的编码标准和最佳实践。
---

# [语言] 编码标准

## 何时激活 (When to Activate)

- 编写 [语言] 代码
- 代码审查
- 配置 linting

## 命名约定

| 元素 | 约定 | 示例 |
|---------|------------|---------|
| 变量 | camelCase | userName |
| 常量 | SCREAMING_SNAKE | MAX_RETRY |
| 函数 | camelCase | fetchUser |
| 类 | PascalCase | UserService |

## 代码示例 (Code Examples)

[包含实用示例]

## Linting 配置

[包含配置]

## 相关技能 (Related Skills)

- `language-testing`
- `language-security`
```

### 模式 2：工作流技能 (Workflow Skill)

```markdown
---
name: task-workflow
description: [任务] 的分步骤工作流。
---

# [任务] 工作流

## 何时激活 (When to Activate)

- [触发条件 1]
- [触发条件 2]

## 前置条件 (Prerequisites)

- [要求 1]
- [要求 2]

## 步骤

### 步骤 1：[名称]

[描述]

```bash
[命令]
```

### 步骤 2：[名称]

[描述]

## 验证 (Verification)

- [ ] [检查项 1]
- [ ] [检查项 2]

## 故障排除 (Troubleshooting)

| 问题 | 解决方案 |
|---------|----------|
| [问题] | [修复] |
```

### 模式 3：参考技能 (Reference Skill)

```markdown
---
name: api-reference
description: [API/库] 快速参考。
---

# [API/库] 参考

## 何时激活 (When to Activate)

- 使用 [API/库]
- 查询 [API/库] 语法

## 常见操作 (Common Operations)

### 操作 1

```typescript
// 基本用法
```

### 操作 2

```typescript
// 高级用法
```

## 配置 (Configuration)

[包含配置示例]

## 错误处理 (Error Handling)

[包含错误模式]
```

---

## 测试你的技能

### 本地测试

1. **复制到 Claude Code 技能目录**：
   ```bash
   cp -r skills/your-skill-name ~/.claude/skills/
   ```

2. **使用 Claude Code 测试**：
   ```
   你："我需要 [应触发你技能的任务]"

   Claude 应引用你技能中的模式。
   ```

3. **验证激活**：
   - 让 Claude 解释你技能中的一个概念
   - 检查它是否使用了你的示例和模式
   - 确保它遵循你的指南

### 验证检查清单

- [ ] **YAML 前置元数据有效** — 无语法错误
- [ ] **名称符合约定** — 小写连字符格式 (lowercase-with-hyphens)
- [ ] **描述清晰** — 说明何时使用
- [ ] **示例可用** — 代码能编译和运行
- [ ] **链接有效** — 相关技能存在
- [ ] **无敏感数据** — 没有 API 密钥、令牌、路径

### 代码示例测试

测试所有代码示例：

```bash
# 从仓库根目录执行
npx tsc --noEmit skills/your-skill-name/examples/*.ts

# 或在技能目录内执行
npx tsc --noEmit examples/*.ts

# 从仓库根目录执行
python -m py_compile skills/your-skill-name/examples/*.py

# 或在技能目录内执行
python -m py_compile examples/*.py

# 从仓库根目录执行
go build ./skills/your-skill-name/examples/...

# 或在技能目录内执行
go build ./examples/...
```

---

## 提交你的技能

### 1. Fork 并克隆

```bash
gh repo fork affaan-m/everything-claude-code --clone
cd everything-claude-code
```

### 2. 创建分支

```bash
git checkout -b feat/skill-your-skill-name
```

### 3. 添加技能

```bash
mkdir -p skills/your-skill-name
# 创建 SKILL.md
```

### 4. 验证

```bash
# 检查 YAML 前置元数据
head -10 skills/your-skill-name/SKILL.md

# 验证结构
ls -la skills/your-skill-name/

# 如果可用，运行测试
npm test
```

### 5. 提交并推送

```bash
git add skills/your-skill-name/
git commit -m "feat(skills): add your-skill-name skill"
git push -u origin feat/skill-your-skill-name
```

### 6. 创建 Pull Request

使用此 PR 模板：

```markdown
## 摘要

简要描述该技能及其价值。

## 技能类型

- [ ] 语言标准
- [ ] 框架模式
- [ ] 工作流
- [ ] 领域知识
- [ ] 工具集成

## 测试

我如何在本地测试此技能。

## 检查清单

- [ ] YAML 前置元数据有效
- [ ] 代码示例已测试
- [ ] 遵循技能指南
- [ ] 无敏感数据
- [ ] 明确的激活触发条件
```

---

## 示例展示

### 示例 1：语言标准

**文件：** `skills/rust-patterns/SKILL.md`

```markdown
---
name: rust-patterns
description: Rust 惯用法、所有权模式及安全和地道代码的最佳实践。
origin: ECC
---

# Rust 模式

## 何时激活 (When to Activate)

- 编写 Rust 代码
- 处理所有权和借用
- 使用 Result/Option 进行错误处理
- 实现 trait

## 所有权模式

### 借用规则

```rust
// 通过：正确：不需要所有权时使用借用
fn process_data(data: &str) -> usize {
    data.len()
}

// 通过：正确：需要修改或消耗时取得所有权
fn consume_data(data: Vec<u8>) -> String {
    String::from_utf8(data).unwrap()
}
```

## 错误处理

### Result 模式

```rust
use thiserror::Error;

#[derive(Error, Debug)]
pub enum AppError {
    #[error("IO error: {0}")]
    Io(#[from] std::io::Error),

    #[error("Parse error: {0}")]
    Parse(#[from] std::num::ParseIntError),
}

pub type AppResult<T> = Result<T, AppError>;
```

## 相关技能 (Related Skills)

- `rust-testing`
- `rust-security`
```

### 示例 2：框架模式

**文件：** `skills/fastapi-patterns/SKILL.md`

```markdown
---
name: fastapi-patterns
description: FastAPI 中关于路由、依赖注入、验证和异步操作的模式。
origin: ECC
---

# FastAPI 模式

## 何时激活 (When to Activate)

- 构建 FastAPI 应用
- 创建 API 端点
- 实现依赖注入
- 处理异步数据库操作

## 项目结构

```
app/
├── main.py              # FastAPI 应用入口点
├── routers/             # 路由处理器
│   ├── users.py
│   └── items.py
├── models/              # Pydantic 模型
│   ├── user.py
│   └── item.py
├── services/            # 业务逻辑
│   └── user_service.py
└── dependencies.py      # 共享依赖
```

## 依赖注入

```python
from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession

async def get_db() -> AsyncSession:
    async with AsyncSessionLocal() as session:
        yield session

@router.get("/users/{user_id}")
async def get_user(
    user_id: int,
    db: AsyncSession = Depends(get_db)
):
    # 使用 db 会话
    pass
```

## 相关技能 (Related Skills)

- `python-patterns`
- `pydantic-validation`
```

### 示例 3：工作流技能

**文件：** `skills/refactoring-workflow/SKILL.md`

```markdown
---
name: refactoring-workflow
description: 系统化的重构工作流，在不改变行为的前提下提升代码质量。
origin: ECC
---

# 重构工作流

## 何时激活 (When to Activate)

- 改进代码结构
- 减少技术债务
- 简化复杂代码
- 提取可重用组件

## 前置条件 (Prerequisites)

- 所有测试通过
- Git 工作目录干净
- 已创建功能分支

## 工作流步骤

### 步骤 1：确定重构目标

- 查找代码坏味（长方法、重复代码、大类）
- 检查目标区域的测试覆盖率
- 记录当前行为

### 步骤 2：确保测试存在

```bash
# 运行测试以验证当前行为
npm test

# 检查目标文件的覆盖率
npm run test:coverage
```

### 步骤 3：做小幅度更改

- 一次只做一个重构
- 每次更改后运行测试
- 频繁提交

### 步骤 4：验证行为未变

```bash
# 运行完整测试套件
npm test

# 运行 E2E 测试
npm run test:e2e
```

## 常见重构

| 坏味 | 重构方法 |
|-------|-------------|
| 长方法 | 提取方法 |
| 重复代码 | 提取为共享函数 |
| 大类 | 提取类 |
| 长参数列表 | 引入参数对象 |

## 检查清单

- [ ] 目标代码存在测试
- [ ] 做了小型、聚焦的修改
- [ ] 每次修改后测试通过
- [ ] 行为不变
- [ ] 用清晰的消息提交
```

---

## 附加资源

- [CONTRIBUTING.md](../CONTRIBUTING.md) — 通用贡献指南
- [project-guidelines-template](./examples/project-guidelines-template.md) — 项目特定技能模板
- [coding-standards](../skills/coding-standards/SKILL.md) — 标准技能示例
- [tdd-workflow](../skills/tdd-workflow/SKILL.md) — 工作流技能示例
- [security-review](../skills/security-review/SKILL.md) — 领域知识技能示例

---

**记住**：好的技能是专注、可操作且立即可用的。编写你自己也愿意使用的技能。

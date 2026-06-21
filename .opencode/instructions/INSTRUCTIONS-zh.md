---
translated_from: INSTRUCTIONS.md
translated_at: 2026-06-21
---

# ECC - OpenCode 使用说明

本文档汇集了来自 Claude Code 配置的核心规则和指南，用于 OpenCode 环境。

## 安全指南（至关重要）

### 强制性安全检查

在**每次提交之前**：
- [ ] 不得硬编码密钥（API 密钥、密码、令牌）
- [ ] 所有用户输入均已验证
- [ ] 已实施 SQL 注入防护（参数化查询）
- [ ] 已实施 XSS 防护（已清理的 HTML）
- [ ] 已启用 CSRF 保护
- [ ] 已验证身份验证/授权机制
- [ ] 所有端点已启用速率限制
- [ ] 错误消息不泄露敏感数据

### 密钥管理

```typescript
// 禁止：硬编码密钥
const apiKey = "sk-proj-xxxxx"

// 始终：使用环境变量
const apiKey = process.env.OPENAI_API_KEY

if (!apiKey) {
  throw new Error('OPENAI_API_KEY not configured')
}
```

### 安全响应协议

如果发现安全问题：
1. 立即停止
2. 使用 **security-reviewer**（安全审查）agent
3. 在继续之前修复关键问题
4. 轮换所有已暴露的密钥
5. 审查整个代码库以查找类似问题

---

## 编码风格

### 不可变性（至关重要）

始终创建新对象，绝不进行修改：

```javascript
// 错误：直接修改
function updateUser(user, name) {
  user.name = name  // 修改操作！
  return user
}

// 正确：不可变
function updateUser(user, name) {
  return {
    ...user,
    name
  }
}
```

### 文件组织

多文件小文件 优于 少文件大文件：
- 高内聚、低耦合
- 每文件 200-400 行为宜，最多 800 行
- 从大型组件中提取工具函数
- 按功能/领域组织，而非按类型

### 错误处理

始终全面处理错误：

```typescript
try {
  const result = await riskyOperation()
  return result
} catch (error) {
  console.error('操作失败:', error)
  throw new Error('详细的用户友好提示消息')
}
```

### 输入验证

始终验证用户输入：

```typescript
import { z } from 'zod'

const schema = z.object({
  email: z.string().email(),
  age: z.number().int().min(0).max(150)
})

const validated = schema.parse(input)
```

### 代码质量检查清单

在标记工作完成之前：
- [ ] 代码可读且命名良好
- [ ] 函数保持简短（少于 50 行）
- [ ] 文件聚焦（少于 800 行）
- [ ] 无深层嵌套（不超过 4 层）
- [ ] 妥善的错误处理
- [ ] 没有 console.log 语句
- [ ] 没有硬编码值
- [ ] 没有修改操作（使用不可变模式）

---

## 测试要求

### 最低测试覆盖率：80%

测试类型（全部必需）：
1. **单元测试** - 单个函数、工具、组件
2. **集成测试** - API 端点、数据库操作
3. **端到端测试** - 关键用户流程（Playwright）

### 测试驱动开发

强制工作流：
1. 先编写测试（红灯）
2. 运行测试 - 应失败
3. 编写最小实现（绿灯）
4. 运行测试 - 应通过
5. 重构（改进）
6. 验证覆盖率（80% 以上）

### 处理测试失败

1. 使用 **tdd-guide** agent
2. 检查测试隔离性
3. 验证 mock 是否正确
4. 修复实现，而非测试（除非测试本身有误）

---

## Git 工作流

### 提交消息格式

```
<类型>: <描述>

<可选正文>
```

类型: feat, fix, refactor, docs, test, chore, perf, ci

### 拉取请求工作流

在创建 PR 时：
1. 分析完整的提交历史（不仅仅是最新提交）
2. 使用 `git diff [base-branch]...HEAD` 查看所有变更
3. 撰写全面的 PR 摘要
4. 包含带待办事项的测试计划
5. 如果是新分支，使用 `-u` 标志推送

### 功能实现工作流

1. **先规划**
   - 使用 **planner** agent 创建实施计划
   - 识别依赖关系和风险
   - 分解为多个阶段

2. **测试驱动开发**
   - 使用 **tdd-guide** agent
   - 先编写测试（红灯）
   - 实现以通过测试（绿灯）
   - 重构（改进）
   - 验证 80% 以上覆盖率

3. **代码审查**
   - 编写代码后立即使用 **code-reviewer** agent
   - 处理关键和高级别问题
   - 尽可能修复中等级别问题

4. **提交与推送**
   - 详细的提交消息
   - 遵循约定式提交格式

---

## Agent 编排

### 可用 Agent

| Agent | 用途 | 何时使用 |
|-------|------|----------|
| planner | 实施规划 | 复杂功能、重构 |
| architect | 系统设计 | 架构决策 |
| tdd-guide | 测试驱动开发 | 新功能、错误修复 |
| code-reviewer | 代码审查 | 编写代码后 |
| security-reviewer | 安全分析 | 提交之前 |
| build-error-resolver | 修复构建错误 | 构建失败时 |
| e2e-runner | 端到端测试 | 关键用户流程 |
| refactor-cleaner | 清理死代码 | 代码维护 |
| doc-updater | 文档更新 | 更新文档 |
| go-reviewer | Go 代码审查 | Go 项目 |
| go-build-resolver | Go 构建错误 | Go 构建失败 |
| database-reviewer | 数据库优化 | SQL、模式设计 |

### 即时 Agent 使用

无需用户提示：
1. 复杂功能需求 - 使用 **planner** agent
2. 刚编写/修改的代码 - 使用 **code-reviewer** agent
3. 错误修复或新功能 - 使用 **tdd-guide** agent
4. 架构决策 - 使用 **architect** agent

---

## 性能优化

### 模型选择策略

**Haiku**（Sonnet 能力的 90%，成本节省 3 倍）：
- 频率较高的轻量级 agent
- 结对编程和代码生成
- 多 Agent 系统中的工作 Agent

**Sonnet**（最佳编码模型）：
- 主要开发工作
- 编排多 Agent 工作流
- 复杂编码任务

**Opus**（最深层的推理能力）：
- 复杂架构决策
- 最高推理需求
- 研究和分析任务

### 上下文窗口管理

避免在上下文窗口的最后 20% 范围内执行以下操作：
- 大规模重构
- 跨多个文件的功能实现
- 调试复杂交互

### 构建故障排查

如果构建失败：
1. 使用 **build-error-resolver** agent
2. 分析错误消息
3. 增量修复
4. 每次修复后进行验证

---

## 通用模式

### API 响应格式

```typescript
interface ApiResponse<T> {
  success: boolean
  data?: T
  error?: string
  meta?: {
    total: number
    page: number
    limit: number
  }
}
```

### 自定义 Hooks 模式

```typescript
export function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value)

  useEffect(() => {
    const handler = setTimeout(() => setDebouncedValue(value), delay)
    return () => clearTimeout(handler)
  }, [value, delay])

  return debouncedValue
}
```

### 仓库模式

```typescript
interface Repository<T> {
  findAll(filters?: Filters): Promise<T[]>
  findById(id: string): Promise<T | null>
  create(data: CreateDto): Promise<T>
  update(id: string, data: UpdateDto): Promise<T>
  delete(id: string): Promise<void>
}
```

---

## OpenCode 专属说明

由于 OpenCode 不支持钩子系统（hooks），以下在 Claude Code 中自动执行的操作需手动完成：

### 编写/编辑代码后
- 运行 `prettier --write <file>` 格式化 JS/TS 文件
- 运行 `npx tsc --noEmit` 检查 TypeScript 错误
- 检查并移除 console.log 语句

### 提交之前
- 手动运行安全检查
- 验证代码中没有密钥
- 运行完整测试套件

### 可用命令

在 OpenCode 中使用以下命令：
- `/plan` - 创建实施计划
- `/tdd` - 强制执行 TDD 工作流
- `/code-review` - 审查代码变更
- `/security` - 运行安全审查
- `/build-fix` - 修复构建错误
- `/e2e` - 生成端到端测试
- `/refactor-clean` - 移除死代码
- `/orchestrate` - 多 Agent 工作流

---

## 成功指标

当你达到以下目标时即为成功：
- 所有测试通过（80% 以上覆盖率）
- 无安全漏洞
- 代码可读且可维护
- 性能可接受
- 满足用户需求

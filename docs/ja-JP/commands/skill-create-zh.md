---
name: skill-create
description: 分析本地git历史记录，提取编码模式，并生成SKILL.md文件。Skill Creator GitHub App的本地版本。
allowed_tools: ["Bash", "Read", "Write", "Grep", "Glob"]
translated_from: skill-create.md
translated_at: 2026-06-21
---

# /skill-create - 本地技能生成

分析仓库的git历史记录，提取编码模式，生成SKILL.md文件，帮助Claude学习团队的实践。

## 使用方法

```bash
/skill-create                    # 分析当前仓库
/skill-create --commits 100      # 分析最后100个提交
/skill-create --output ./skills  # 自定义输出目录
/skill-create --instincts        # 同时为continuous-learning-v2生成instincts
```

## 执行内容

1. **Git历史解析** - 分析提交、文件变更、模式
2. **模式检测** - 识别重复的工作流和惯例
3. **生成SKILL.md** - 创建有效的Claude Code技能文件
4. **可选创建Instincts** - 用于continuous-learning-v2系统

## 分析步骤

### 步骤1: 收集Git数据

```bash
# 获取包含文件变更的最近提交
git log --oneline -n ${COMMITS:-200} --name-only --pretty=format:"%H|%s|%ad" --date=short

# 获取按文件统计的提交频率
git log --oneline -n 200 --name-only | grep -v "^$" | grep -v "^[a-f0-9]" | sort | uniq -c | sort -rn | head -20

# 获取提交消息的模式
git log --oneline -n 200 | cut -d' ' -f2- | head -50
```

### 步骤2: 模式检测

查找以下模式类型：

| 模式 | 检测方法 |
|---------|-----------------|
| **提交规范** | 提交消息的正则表达式 (feat:, fix:, chore:) |
| **文件共变** | 始终一起变更的文件 |
| **工作流序列** | 重复的文件变更模式 |
| **架构** | 文件夹结构和命名规则 |
| **测试模式** | 测试文件位置、命名、覆盖率 |

### 步骤3: 生成SKILL.md

输出格式：

```markdown
---
name: {repo-name}-patterns
description: 从{repo-name}提取的编码模式
version: 1.0.0
source: local-git-analysis
analyzed_commits: {count}
---

# {Repo Name} Patterns

## 提交规范
{检测到的提交消息模式}

## 代码架构
{检测到的文件夹结构和配置}

## 工作流
{检测到的重复文件变更模式}

## 测试模式
{检测到的测试规范}
```

### 步骤4: 生成Instincts（使用--instincts时）

用于continuous-learning-v2集成：

```yaml
---
id: {repo}-commit-convention
trigger: "when writing a commit message"
confidence: 0.8
domain: git
source: local-repo-analysis
---

# 使用Conventional Commits

## Action
提交时使用前缀: feat:, fix:, chore:, docs:, test:, refactor:

## Evidence
- 分析了{n}个提交
- {percentage}%遵循conventional commit格式
```

## 输出示例

在TypeScript项目中执行`/skill-create`，可能生成如下输出：

```markdown
---
name: my-app-patterns
description: 来自my-app仓库的编码模式
version: 1.0.0
source: local-git-analysis
analyzed_commits: 150
---

# My App Patterns

## 提交规范

该项目使用**conventional commits**：
- `feat:` - 新功能
- `fix:` - 错误修复
- `chore:` - 维护任务
- `docs:` - 文档更新

## 代码架构

```
src/
├── components/     # React组件 (PascalCase.tsx)
├── hooks/          # 自定义Hook (use*.ts)
├── utils/          # 工具函数
├── types/          # TypeScript类型定义
└── services/       # API和外部服务
```

## 工作流

### 添加新组件
1. 创建 `src/components/ComponentName.tsx`
2. 在 `src/components/__tests__/ComponentName.test.tsx` 中添加测试
3. 从 `src/components/index.ts` 导出

### 数据库迁移
1. 修改 `src/db/schema.ts`
2. 执行 `pnpm db:generate`
3. 执行 `pnpm db:migrate`

## 测试模式

- 测试文件: `__tests__/` 目录或 `.test.ts` 后缀
- 覆盖率目标: 80%以上
- 框架: Vitest
```

## GitHub App集成

对于高级功能（10k以上提交、团队共享、自动PR），请使用[Skill Creator GitHub App](https://github.com/apps/skill-creator)：

- 安装: [github.com/apps/skill-creator](https://github.com/apps/skill-creator)
- 在任何issue中评论 `/skill-creator analyze`
- 接收包含生成技能文件的PR

## 相关命令

- `/instinct-import` - 导入生成的instincts
- `/instinct-status` - 显示已学习的instincts
- `/evolve` - 将instincts聚类为技能/代理

---

*[Everything Claude Code](https://github.com/affaan-m/everything-claude-code)的一部分*

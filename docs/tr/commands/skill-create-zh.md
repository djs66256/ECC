---
name: skill-create
description: 分析本地 git 历史以提取编码模式（coding patterns）并创建 SKILL.md 文件。Skill Creator GitHub App 的本地版本。
allowed_tools: ["Bash", "Read", "Write", "Grep", "Glob"]
translated_from: skill-create.md
translated_at: 2026-06-22
---

# /skill-create - 本地 Skill 创建

通过分析仓库的 git 历史来提取编码模式（coding patterns），并创建能够向 Claude 传授团队实践的 SKILL.md 文件。

## 使用方法

```bash
/skill-create                    # 分析当前仓库
/skill-create --commits 100      # 分析最近 100 次提交
/skill-create --output ./skills  # 指定输出目录
/skill-create --instincts        # 同时为 continuous-learning-v2 创建 instinct
```

## 功能说明

1. **解析 Git 历史** - 分析提交（commit）、文件变更和模式
2. **检测模式** - 识别重复出现的工作流程和规则
3. **生成 SKILL.md** - 创建有效的 Claude Code skill 文件
4. **可选生成 Instinct** - 为 continuous-learning-v2 系统创建 instinct

## 分析步骤

### 步骤 1：收集 Git 数据

```bash
# 获取带文件变更的最新提交
git log --oneline -n ${COMMITS:-200} --name-only --pretty=format:"%H|%s|%ad" --date=short

# 按文件统计提交频率
git log --oneline -n 200 --name-only | grep -v "^$" | grep -v "^[a-f0-9]" | sort | uniq -c | sort -rn | head -20

# 获取提交消息模式
git log --oneline -n 200 | cut -d' ' -f2- | head -50
```

### 步骤 2：检测模式

搜索以下模式类型：

| 模式 | 检测方法 |
|---------|-----------------|
| **提交规范** | 通过正则表达式匹配提交消息（feat:, fix:, chore:） |
| **文件联动变更** | 总是同时变更的文件 |
| **工作流序列** | 重复出现的文件变更模式 |
| **架构** | 文件夹结构和命名规范 |
| **测试模式** | 测试文件位置、命名、覆盖范围 |

### 步骤 3：生成 SKILL.md

输出格式：

```markdown
---
name: {repo-name}-patterns
description: 从 {repo-name} 提取的编码模式
version: 1.0.0
source: local-git-analysis
analyzed_commits: {count}
---

# {Repo Name} 模式

## 提交规范
{检测到的提交消息模式}

## 代码架构
{检测到的文件夹结构和组织方式}

## 工作流程
{检测到的重复文件变更模式}

## 测试模式
{检测到的测试规范}
```

### 步骤 4：生成 Instinct（如果指定了 --instincts）

用于 continuous-learning-v2 集成：

```yaml
---
id: {repo}-commit-convention
trigger: "编写提交消息时"
confidence: 0.8
domain: git
source: local-repo-analysis
---

# 使用 Conventional Commits

## 操作
提交消息以以下前缀开头：feat:, fix:, chore:, docs:, test:, refactor:

## 证据
- 分析了 {n} 次提交
- {percentage}% 遵循 conventional commit 格式
```

## 输出示例

在 TypeScript 项目中运行 `/skill-create` 可能生成以下内容：

```markdown
---
name: my-app-patterns
description: 从 my-app 仓库提取的编码模式
version: 1.0.0
source: local-git-analysis
analyzed_commits: 150
---

# My App 模式

## 提交规范

本项目使用 **conventional commits**：
- `feat:` - 新功能
- `fix:` - 错误修复
- `chore:` - 维护任务
- `docs:` - 文档更新

## 代码架构

```
src/
├── components/     # React 组件（PascalCase.tsx）
├── hooks/          # 自定义 hook（use*.ts）
├── utils/          # 辅助函数
├── types/          # TypeScript 类型定义
└── services/       # API 和外部服务
```

## 工作流程

### 添加新组件
1. 创建 `src/components/ComponentName.tsx`
2. 在 `src/components/__tests__/ComponentName.test.tsx` 中添加测试
3. 从 `src/components/index.ts` 导出

### 数据库迁移
1. 修改 `src/db/schema.ts`
2. 运行 `pnpm db:generate`
3. 运行 `pnpm db:migrate`

## 测试模式

- 测试文件：`__tests__/` 目录或 `.test.ts` 后缀
- 覆盖率目标：80%+
- 框架：Vitest
```

## GitHub App 集成

如需高级功能（10k+ 提交、团队共享、自动 PR），请使用 [Skill Creator GitHub App](https://github.com/apps/skill-creator)：

- 安装：[github.com/apps/skill-creator](https://github.com/apps/skill-creator)
- 在任意 issue 中评论 `/skill-creator analyze`
- 接收包含已生成 skill 的 PR

## 相关命令

- `/instinct-import` - 导入生成的 instinct
- `/instinct-status` - 查看已学习的 instinct
- `/evolve` - 将 instinct 聚类为 skill/agent

---

*[Everything Claude Code](https://github.com/affaan-m/everything-claude-code) 的一部分*

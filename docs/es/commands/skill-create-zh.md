---
name: skill-create
description: 分析本地 git 历史，提取编码模式并生成 SKILL.md 文件。Skill Creator GitHub App 的本地版本。
allowed_tools: ["Bash", "Read", "Write", "Grep", "Glob"]
translated_from: skill-create.md
translated_at: 2026-06-21
---

# /skill-create - 本地技能生成 (Local Skill Generation)

分析你仓库的 git 历史，提取编码模式并生成 SKILL.md 文件，教会 Claude 你团队的实践。

## 用法 (Usage)

```bash
/skill-create                    # 分析当前仓库
/skill-create --commits 100      # 分析最近 100 次提交
/skill-create --output ./skills  # 自定义输出目录
/skill-create --instincts        # 同时为 continuous-learning-v2 生成本能
```

## 功能说明 (What It Does)

1. **解析 Git 历史** - 分析提交、文件变更和模式
2. **检测模式** - 识别常见工作流和惯例
3. **生成 SKILL.md** - 创建有效的 Claude Code 技能文件
4. **可选创建本能** - 用于 continuous-learning-v2 系统

## 分析步骤 (Analysis Steps)

### 步骤 1：收集 Git 数据

```bash
# 获取最近的提交及文件变更
git log --oneline -n ${COMMITS:-200} --name-only --pretty=format:"%H|%s|%ad" --date=short

# 获取每个文件的提交频率
git log --oneline -n 200 --name-only | grep -v "^$" | grep -v "^[a-f0-9]" | sort | uniq -c | sort -rn | head -20

# 获取提交消息模式
git log --oneline -n 200 | cut -d' ' -f2- | head -50
```

### 步骤 2：检测模式

| 模式 (Pattern) | 检测方法 (Detection Method) |
|--------|---------------------|
| **提交惯例 (Commit conventions)** | 在提交消息中使用正则表达式 (feat:, fix:, chore:) |
| **文件协同变更 (Co-change files)** | 总是同时变更的文件 |
| **工作流序列 (Workflow sequences)** | 重复的文件变更模式 |
| **架构 (Architecture)** | 文件夹结构和命名惯例 |
| **测试模式 (Testing patterns)** | 测试文件位置、命名、覆盖率 |

### 步骤 3：生成 SKILL.md

```markdown
---
name: {repo-name}-patterns
description: 从 {repo-name} 提取的编码模式
version: 1.0.0
source: local-git-analysis
analyzed_commits: {quantity}
---

# {Repo Name} 的模式 (Patterns)

## 提交惯例 (Commit Conventions)
{在提交消息中检测到的模式}

## 代码架构 (Code Architecture)
{检测到的文件夹结构和组织方式}

## 工作流 (Workflows)
{检测到的重复文件变更模式}

## 测试模式 (Testing Patterns)
{检测到的测试惯例}
```

## 与 GitHub App 集成 (Integration with GitHub App)

对于高级功能（10k+ 提交、团队共享、自动 PR），请使用 [Skill Creator GitHub App](https://github.com/apps/skill-creator)：

- 在任何 issue 中评论 `/skill-creator analyze`
- 将收到一个包含生成技能的 PR

## 相关命令 (Related Commands)

- `/instinct-import` - 导入生成的本能
- `/instinct-status` - 查看已学习的本能
- `/evolve` - 将本能聚合为技能/代理

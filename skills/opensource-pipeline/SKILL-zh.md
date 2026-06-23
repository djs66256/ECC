---
name: opensource-pipeline
description: "开源管道：分叉、清理并打包私有项目，以实现安全公开发布。串联 3 个代理（分叉器、清理器、打包器）。触发关键词：'/opensource'、'open source this'、'make this public'、'prepare for open source'。"
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: ECC
---

# 开源管道技能 (Open-Source Pipeline Skill)

通过 3 阶段管道安全地将任何项目开源：**分叉 (Fork)**（剥离机密）→ **清理 (Sanitize)**（验证干净）→ **打包 (Package)**（生成 CLAUDE.md + setup.sh + README）。

## 何时激活 (When to Activate)

- 用户说"把这个项目开源"或"让它公开"
- 用户想为私有仓库准备公开发布
- 用户需要在推送到 GitHub 前剥离机密信息
- 用户调用 `/opensource fork`、`/opensource verify` 或 `/opensource package`

## 命令 (Commands)

| 命令 | 操作 |
|---------|--------|
| `/opensource fork PROJECT` | 完整管道：分叉 + 清理 + 打包 |
| `/opensource verify PROJECT` | 在现有仓库上运行清理器 |
| `/opensource package PROJECT` | 生成 CLAUDE.md + setup.sh + README |
| `/opensource list` | 显示所有已暂存的项目 |
| `/opensource status PROJECT` | 显示已暂存项目的报告 |

## 协议 (Protocol)

### /opensource fork PROJECT

**完整管道——主要工作流。**

#### 第 1 步：收集参数 (Gather Parameters)

解析项目路径。如果 PROJECT 包含 `/`，则视为路径（绝对或相对）。否则依次检查：当前工作目录、`$HOME/PROJECT`，然后询问用户。

```
SOURCE_PATH="<resolved absolute path>"
STAGING_PATH="$HOME/opensource-staging/${PROJECT_NAME}"
```

询问用户：
1. "哪个项目？"（如果未找到）
2. "许可证？(MIT / Apache-2.0 / GPL-3.0 / BSD-3-Clause)"
3. "GitHub 组织或用户名？"（默认：通过 `gh api user -q .login` 检测）
4. "GitHub 仓库名称？"（默认：项目名称）
5. "README 的描述？"（分析项目以提供建议）

#### 第 2 步：创建暂存目录 (Create Staging Directory)

```bash
mkdir -p $HOME/opensource-staging/
```

#### 第 3 步：运行分叉器代理 (Run Forker Agent)

启动 `opensource-forker` 代理：

```
Agent(
  description="Fork {PROJECT} for open-source",
  subagent_type="opensource-forker",
  prompt="""
Fork project for open-source release.

Source: {SOURCE_PATH}
Target: {STAGING_PATH}
License: {chosen_license}

Follow the full forking protocol:
1. Copy files (exclude .git, node_modules, __pycache__, .venv)
2. Strip all secrets and credentials
3. Replace internal references with placeholders
4. Generate .env.example
5. Clean git history
6. Generate FORK_REPORT.md in {STAGING_PATH}/FORK_REPORT.md
"""
)
```

等待完成。读取 `{STAGING_PATH}/FORK_REPORT.md`。

#### 第 4 步：运行清理器代理 (Run Sanitizer Agent)

启动 `opensource-sanitizer` 代理：

```
Agent(
  description="Verify {PROJECT} sanitization",
  subagent_type="opensource-sanitizer",
  prompt="""
Verify sanitization of open-source fork.

Project: {STAGING_PATH}
Source (for reference): {SOURCE_PATH}

Run ALL scan categories:
1. Secrets scan (CRITICAL)
2. PII scan (CRITICAL)
3. Internal references scan (CRITICAL)
4. Dangerous files check (CRITICAL)
5. Configuration completeness (WARNING)
6. Git history audit

Generate SANITIZATION_REPORT.md inside {STAGING_PATH}/ with PASS/FAIL verdict.
"""
)
```

等待完成。读取 `{STAGING_PATH}/SANITIZATION_REPORT.md`。

**如果为 FAIL：** 向用户展示发现的问题。询问："修复这些问题并重新扫描，还是中止？"
- 如果选择修复：应用修复，重新运行清理器（最多重试 3 次——3 次 FAIL 后，展示所有发现并让用户手动修复）
- 如果选择中止：清理暂存目录

**如果为 PASS 或 PASS WITH WARNINGS：** 继续执行第 5 步。

#### 第 5 步：运行打包器代理 (Run Packager Agent)

启动 `opensource-packager` 代理：

```
Agent(
  description="Package {PROJECT} for open-source",
  subagent_type="opensource-packager",
  prompt="""
Generate open-source packaging for project.

Project: {STAGING_PATH}
License: {chosen_license}
Project name: {PROJECT_NAME}
Description: {description}
GitHub repo: {github_repo}

Generate:
1. CLAUDE.md (commands, architecture, key files)
2. setup.sh (one-command bootstrap, make executable)
3. README.md (or enhance existing)
4. LICENSE
5. CONTRIBUTING.md
6. .github/ISSUE_TEMPLATE/ (bug_report.md, feature_request.md)
"""
)
```

#### 第 6 步：最终审查 (Final Review)

向用户展示：
```
Open-Source Fork Ready: {PROJECT_NAME}

Location: {STAGING_PATH}
License: {license}
Files generated:
  - CLAUDE.md
  - setup.sh (executable)
  - README.md
  - LICENSE
  - CONTRIBUTING.md
  - .env.example ({N} variables)

Sanitization: {sanitization_verdict}

Next steps:
  1. Review: cd {STAGING_PATH}
  2. Create repo: gh repo create {github_org}/{github_repo} --public
  3. Push: git remote add origin ... && git push -u origin main

Proceed with GitHub creation? (yes/no/review first)
```

#### 第 7 步：GitHub 发布 (GitHub Publish)（需用户批准后执行）

```bash
cd "{STAGING_PATH}"
gh repo create "{github_org}/{github_repo}" --public --source=. --push --description "{description}"
```

---

### /opensource verify PROJECT

独立运行清理器。解析路径：如果 PROJECT 包含 `/`，则视为路径。否则依次检查 `$HOME/opensource-staging/PROJECT`、`$HOME/PROJECT`，然后检查当前目录。

```
Agent(
  subagent_type="opensource-sanitizer",
  prompt="Verify sanitization of: {resolved_path}. Run all 6 scan categories and generate SANITIZATION_REPORT.md."
)
```

---

### /opensource package PROJECT

独立运行打包器。询问"许可证？"和"描述？"，然后：

```
Agent(
  subagent_type="opensource-packager",
  prompt="Package: {resolved_path} ..."
)
```

---

### /opensource list

```bash
ls -d $HOME/opensource-staging/*/
```

展示每个项目及其管道进度（FORK_REPORT.md、SANITIZATION_REPORT.md、CLAUDE.md 是否存在）。

---

### /opensource status PROJECT

```bash
cat $HOME/opensource-staging/${PROJECT}/SANITIZATION_REPORT.md
cat $HOME/opensource-staging/${PROJECT}/FORK_REPORT.md
```

## 暂存目录结构 (Staging Layout)

```
$HOME/opensource-staging/
  my-project/
    FORK_REPORT.md           # 来自分叉器代理
    SANITIZATION_REPORT.md   # 来自清理器代理
    CLAUDE.md                # 来自打包器代理
    setup.sh                 # 来自打包器代理
    README.md                # 来自打包器代理
    .env.example             # 来自分叉器代理
    ...                      # 清理后的项目文件
```

## 反模式 (Anti-Patterns)

- **绝不**在未获用户批准的情况下推送到 GitHub
- **绝不**跳过清理器——它是安全门
- **绝不**在清理器 FAIL 后不修复所有严重发现就继续
- **绝不**在暂存目录中遗留 `.env`、`*.pem` 或 `credentials.json`

## 最佳实践 (Best Practices)

- 对于新版本，始终运行完整管道（分叉 → 清理 → 打包）
- 暂存目录会一直保留直到被显式清理——可用于审查
- 在发布前进行任何手动修复后，重新运行清理器
- 将密钥参数化而非直接删除——以保留项目功能

## 相关技能 (Related Skills)

参见 `security-review`，了解清理器使用的秘密检测模式。

---
name: opensource-pipeline
description: "开源流水线 (Open-Source Pipeline): 对私有项目进行分支复制 (Fork)、清理消毒 (Sanitize) 并打包 (Package)，以便安全公开发布。串联三个代理 (Agent): 分支器 (Forker)、消毒器 (Sanitizer)、打包器 (Packager)。触发词: '/opensource'、'open source this'、'make this public'、'prepare for open source'。"
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# 开源流水线技能 (Open-Source Pipeline Skill)

通过 3 阶段流水线 (Pipeline) 将任意项目安全地开源: **分支 (Fork)**（清除机密信息）-> **消毒 (Sanitize)**（确认干净状态）-> **打包 (Package)**（生成 CLAUDE.md + setup.sh + README）。

## 激活时机

- 当用户说"将此项目开源"或"将其公开"时
- 当用户希望将私有仓库准备为公开发布版本时
- 当用户需要在推送到 GitHub 之前清除机密信息时
- 当用户调用 `/opensource fork`、`/opensource verify` 或 `/opensource package` 时

## 命令

| 命令 | 操作 |
|---------|--------|
| `/opensource fork PROJECT` | 完整流水线: 分支 + 消毒 + 打包 |
| `/opensource verify PROJECT` | 对现有仓库执行消毒器 |
| `/opensource package PROJECT` | 生成 CLAUDE.md + setup.sh + README |
| `/opensource list` | 显示所有已暂存的项目 |
| `/opensource status PROJECT` | 显示已暂存项目的报告 |

## 协议

### /opensource fork PROJECT

**完整流水线 — 主工作流。**

#### 步骤 1: 收集参数

解析项目路径。如果 PROJECT 中包含 `/`，则视为路径（绝对或相对）。否则: 依次检查当前工作目录、`$HOME/PROJECT`，如果未找到则询问用户。

```
SOURCE_PATH="<解析后的绝对路径>"
STAGING_PATH="$HOME/opensource-staging/${PROJECT_NAME}"
```

向用户询问:
1. "哪个项目？"（如果未找到）
2. "许可证？(MIT / Apache-2.0 / GPL-3.0 / BSD-3-Clause）"
3. "GitHub 组织或用户名？"（默认: 通过 `gh api user -q .login` 检测）
4. "GitHub 仓库名称？"（默认: 项目名称）
5. "README 描述？"（分析项目以提供建议）

#### 步骤 2: 创建暂存目录

```bash
mkdir -p $HOME/opensource-staging/
```

#### 步骤 3: 执行分支代理 (Forker Agent)

生成 `opensource-forker` 代理:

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

#### 步骤 4: 执行消毒代理 (Sanitizer Agent)

生成 `opensource-sanitizer` 代理:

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

**若结果为 FAIL:** 向用户显示结果。询问"是否修复这些问题并重新扫描，还是中止？"
- 如果修复: 应用修复，重新执行消毒器（最多重试 3 次 — 3 次 FAIL 后，展示所有结果并请用户手动修复）
- 如果中止: 清理暂存目录

**若结果为 PASS 或 PASS with WARNINGS:** 继续步骤 5。

#### 步骤 5: 执行打包代理 (Packager Agent)

生成 `opensource-packager` 代理:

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

#### 步骤 6: 最终审查

向用户展示:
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

#### 步骤 7: 发布到 GitHub（经用户批准后）

```bash
cd "{STAGING_PATH}"
gh repo create "{github_org}/{github_repo}" --public --source=. --push --description "{description}"
```

---

### /opensource verify PROJECT

独立执行消毒器。解析路径: 如果 PROJECT 中包含 `/`，则视为路径。否则依次检查 `$HOME/opensource-staging/PROJECT`、`$HOME/PROJECT`、当前目录。

```
Agent(
  subagent_type="opensource-sanitizer",
  prompt="Verify sanitization of: {resolved_path}. Run all 6 scan categories and generate SANITIZATION_REPORT.md."
)
```

---

### /opensource package PROJECT

独立执行打包器。先询问"许可证？"和"描述？"，然后:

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

根据 FORK_REPORT.md、SANITIZATION_REPORT.md、CLAUDE.md 的存在情况，显示每个项目的流水线进度。

---

### /opensource status PROJECT

```bash
cat $HOME/opensource-staging/${PROJECT}/SANITIZATION_REPORT.md
cat $HOME/opensource-staging/${PROJECT}/FORK_REPORT.md
```

## 暂存布局 (Staging Layout)

```
$HOME/opensource-staging/
  my-project/
    FORK_REPORT.md           # 来自分支代理 (Forker Agent)
    SANITIZATION_REPORT.md   # 来自消毒代理 (Sanitizer Agent)
    CLAUDE.md                # 来自打包代理 (Packager Agent)
    setup.sh                 # 来自打包代理 (Packager Agent)
    README.md                # 来自打包代理 (Packager Agent)
    .env.example             # 来自分支代理 (Forker Agent)
    ...                      # 消毒后的项目文件
```

## 反模式 (Anti-patterns)

- **绝对不要**在未经用户批准的情况下推送到 GitHub
- **绝对不要**跳过消毒器 — 这是安全门禁
- **绝对不要**在未修复所有严重问题的情况下从消毒器 FAIL 状态继续执行
- **绝对不要**在暂存目录中残留 `.env`、`*.pem` 或 `credentials.json`

## 最佳实践 (Best Practices)

- 对于新版本，始终执行完整流水线（分支 -> 消毒 -> 打包）
- 暂存目录会持续存在，直到被显式清理 — 用于审查
- 在公开前进行手动修复后，重新执行消毒器
- 将机密信息参数化而非删除 — 保持项目功能完好

## 相关技能

关于消毒器使用的机密信息检测模式，请参阅 `security-review`。

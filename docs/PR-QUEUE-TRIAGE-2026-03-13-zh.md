# PR 审查与队列分类 — 2026年3月13日

## 快照

本文档记录了 `everything-claude-code` 拉取请求队列在 `2026-03-13T08:33:31Z` 的实时 GitHub 分类快照。

使用的数据源：

- `gh pr view`
- `gh pr checks`
- `gh pr diff --name-only`
- 针对已合并的 `#399` 头部进行本地定向验证

本次使用的过期阈值：

- `last updated before 2026-02-11`（距离 2026 年 3 月 13 日超过 30 天）

## PR `#399` 追溯审查

PR 信息：

- `#399` — `fix(observe): 5-layer automated session guard to prevent self-loop observations`
- 状态：`MERGED`
- 合并时间：`2026-03-13T06:40:03Z`
- 合并提交：`c52a28ace9e7e84c00309fc7b629955dfc46ecf9`

变更文件：

- `skills/continuous-learning-v2/hooks/observe.sh`
- `skills/continuous-learning-v2/agents/observer-loop.sh`

针对合并头部 `546628182200c16cc222b97673ddd79e942eacce` 执行的验证：

- 对两个变更的 shell 脚本执行 `bash -n`
- `node tests/hooks/hooks.test.js`（`204` 通过，`0` 失败）
- 针对以下场景执行定向钩子调用：
  - 交互式 CLI 会话
  - `CLAUDE_CODE_ENTRYPOINT=mcp`
  - `ECC_HOOK_PROFILE=minimal`
  - `ECC_SKIP_OBSERVE=1`
  - `agent_id` 负载
  - 精简后的 `ECC_OBSERVE_SKIP_PATHS`

行为结果：

- 核心自循环修复正常工作
- 自动化会话防护分支按预期抑制了观测写入
- 最终的 `non-cli => exit` 入口点逻辑是正确的事故闭环形态

剩余发现：

1. 中：被跳过的自动化会话在退出新防护之前仍会创建异常项目状态。
   `observe.sh` 在到达自动化会话防护块之前先解析了 `cwd` 并执行了项目检测，因此 `detect-project.sh` 仍然会为后续提前退出的会话创建 `projects/<id>/...` 目录并更新 `projects.json`。
2. 低：新的防护矩阵缺少直接的回归测试覆盖。
   钩子测试套件仍在验证相邻行为，但并未直接断言新的 `CLAUDE_CODE_ENTRYPOINT`、`ECC_HOOK_PROFILE`、`ECC_SKIP_OBSERVE`、`agent_id` 或精简跳过路径分支。

结论：

- `#399` 在其主要目标上技术正确，作为紧急循环停止修复合并是安全的。
- 但仍需后续 issue 或补丁，将自动化会话防护提前到项目注册副作用之前，并添加明确的防护路径测试。

## 开放 PR 清单

目前共有 `4` 个开放 PR。

### 队列表

| PR | 标题 | 草稿 | 可合并 | 合并状态 | 更新时间 | 过期 | 当前判定 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `#292` | `chore(config): governance and config foundation (PR #272 split 1/6)` | `否` | `MERGEABLE` | `UNSTABLE` | `2026-03-13T07:26:55Z` | `否` | `当前最佳合并候选` |
| `#298` | `feat(agents,skills,rules): add Rust, Java, mobile, DevOps, and performance content` | `否` | `CONFLICTING` | `DIRTY` | `2026-03-11T04:29:07Z` | `否` | `审查完成前需要修改` |
| `#336` | `Customisation for Codex CLI - Features from Claude Code and OpenCode` | `是` | `MERGEABLE` | `UNSTABLE` | `2026-03-13T07:26:12Z` | `否` | `需要人工审查并退出草稿` |
| `#420` | `feat: add laravel skills` | `是` | `MERGEABLE` | `UNSTABLE` | `2026-03-12T22:57:36Z` | `否` | `低风险草稿，退出草稿后审查` |

当前没有开放 PR 按"上次更新超过 30 天"规则过期。

## 各 PR 评估

### `#292` — 治理 / 配置基础

实时状态：

- 开放
- 非草稿
- `MERGEABLE`
- 合并状态 `UNSTABLE`
- 可见检查：
  - `CodeRabbit` 通过
  - `GitGuardian Security Checks` 通过

范围：

- `.env.example`
- `.github/ISSUE_TEMPLATE/copilot-task.md`
- `.github/PULL_REQUEST_TEMPLATE.md`
- `.gitignore`
- `.markdownlint.json`
- `.tool-versions`
- `VERSION`

评估：

- 这是当前队列中最干净的合并候选。
- 该分支已经刷新到当前 `main`。
- 当前可见的机器人反馈是次要/细微层面的，而非明显的合并阻塞问题。
- 主要注意点是当前仅能看到外部机器人检查；PR 检查输出中未出现 GitHub Actions 矩阵运行。

当前建议：

- `经过最后一轮主人审查后可合并。`
- 如果希望保守处理，合并前对剩余的 `.env.example`、PR 模板和 `.tool-versions` 细节进行一次快速人工审查。

### `#298` — 大型多领域内容扩展

实时状态：

- 开放
- 非草稿
- `CONFLICTING`
- 合并状态 `DIRTY`
- 可见检查：
  - `CodeRabbit` 通过
  - `GitGuardian Security Checks` 通过
  - `cubic · AI code reviewer` 通过

范围：

- `35` 个文件
- 涵盖 Java、Rust、移动端、DevOps、性能、数据和 MLOps 的大型文档和技能/规则扩展

评估：

- 此 PR 尚未准备好合并。
- 它与当前 `main` 存在冲突，因此在分支层面尚且不可合并。
- cubic 在本次审查中识别了 `35` 个文件中的 `34` 个问题。这些发现是实质性的技术问题，而不仅仅是风格清理，涉及多个新技能中存在错误或误导性的示例。
- 即使没有冲突，其范围也足够大，需要经过一次有计划的实质内容修复，而非快速合并决策。

当前建议：

- `需要修改。`
- 先 rebase 或 restack，然后解决实质性的示例质量问题。
- 如果推进速度重要，建议按领域拆分，而非承载一个过大的 PR。

### `#336` — Codex CLI 定制

实时状态：

- 开放
- 草稿
- `MERGEABLE`
- 合并状态 `UNSTABLE`
- 可见检查：
  - `CodeRabbit` 通过
  - `GitGuardian Security Checks` 通过

范围：

- `scripts/codex-git-hooks/pre-commit`
- `scripts/codex-git-hooks/pre-push`
- `scripts/codex/check-codex-global-state.sh`
- `scripts/codex/install-global-git-hooks.sh`
- `scripts/sync-ecc-to-codex.sh`

评估：

- 此 PR 不再存在冲突，但仍处于草稿状态，且尚未经过有意义的第一方审查。
- 它修改了用户全局的 Codex 设置行为和 git-hook 安装，因此操作影响范围比纯文档 PR 更大。
- 可见检查仅为外部机器人；当前检查集中未显示完整的 GitHub Actions 运行。
- 由于该分支来自贡献者分支 `main`，在更改状态前还应额外进行一轮合理性检查，确认所提议的内容。

当前建议：

- `合并就绪前需要修改`，所需的修改侧重于流程和审查，而非已证明的代码缺陷：
  - 完成人工审查
  - 运行或确认对全局状态脚本的验证
  - 仅在审查完成后才退出草稿状态

### `#420` — Laravel 技能

实时状态：

- 开放
- 草稿
- `MERGEABLE`
- 合并状态 `UNSTABLE`
- 可见检查：
  - `CodeRabbit` 通过
  - `GitGuardian Security Checks` 通过

范围：

- `README.md`
- `examples/laravel-api-CLAUDE.md`
- `rules/php/patterns.md`
- `rules/php/security.md`
- `rules/php/testing.md`
- `skills/configure-ecc/SKILL.md`
- `skills/laravel-patterns/SKILL.md`
- `skills/laravel-security/SKILL.md`
- `skills/laravel-tdd/SKILL.md`
- `skills/laravel-verification/SKILL.md`

评估：

- 这是内容密集型的 PR，操作风险低于 `#336`。
- 仍处于草稿状态，尚未经过实质性的人工审查。
- 可见检查仅为外部机器人。
- 当前 PR 状态中没有任何合并阻塞因素的迹象，但由于其仍为草稿且审查不足，尚不可合并。

当前建议：

- `在最高优先级的非草稿工作之后进行审查。`
- 一旦作者准备好退出草稿状态，很可能是一个不错的审查对象。

## 可合并性分类

### 现在即可合并，或经过最后一轮主人审查后合并

- `#292`

### 合并前需要修改

- `#298`
- `#336`

### 草稿 / 做出任何合并决策前需要审查

- `#420`

### 过期（超过30天）

- 无

## 建议顺序

1. `#292`
   这是当前最干净的合并候选。
2. `#420`
   运行时风险较低，但需等待退出草稿状态并进行一次真正的审查。
3. `#336`
   需仔细审查，因为它会修改全局 Codex 同步和钩子行为。
4. `#298`
   在花费更多审查时间之前，先 rebase 并修复实质性的内容问题。

## 要点总结

- `#399`：安全的 bug 修复合并，仍值得进行一次后续清理
- `#292`：当前开放队列中优先级最高的合并候选
- `#298`：不可合并；存在冲突及实质性的内容缺陷
- `#336`：不再冲突，但作为草稿且验证不足，尚未就绪
- `#420`：草稿，低风险内容类别，在非草稿队列之后审查

## 实时刷新

刷新时间 `2026-03-13T22:11:40Z`。

### 主分支

- `origin/main` 当前为绿色状态，包括 Windows 测试矩阵。
- 主线 CI 修复并非当前瓶颈。

### 更新后的队列解读

#### `#292` — 治理 / 配置基础

- 开放
- 非草稿
- `MERGEABLE`
- 可见检查：
  - `CodeRabbit` 通过
  - `GitGuardian Security Checks` 通过
- 剩余最重要的工作不是 CI 修复，而是合并前对 `.env.example` 和 PR 模板对齐进行一轮小的正确性检查

当前建议：

- `下一个可操作的 PR。`
- 要么修补剩余的文档/配置正确性问题，要么进行最后一轮主人审查，在可接受当前权衡的前提下合并。

#### `#420` — Laravel 技能

- 开放
- 草稿
- `MERGEABLE`
- 可见检查：
  - `CodeRabbit` 因 PR 为草稿已跳过
  - `GitGuardian Security Checks` 通过
- 尚未观察到实质性的人工审查

当前建议：

- `在非草稿队列之后进行审查。`
- 实现风险较低，但在仍是草稿且审查不足的情况下，尚不可合并。

#### `#336` — Codex CLI 定制

- 开放
- 草稿
- `MERGEABLE`
- 可见检查：
  - `CodeRabbit` 通过
  - `GitGuardian Security Checks` 通过
- 仍需要一次有意识的人工审查，因为它涉及全局 Codex 同步和 git-hook 安装行为

当前建议：

- `属于人工审查通道，而非立即合并通道。`

#### `#298` — 大型内容扩展

- 开放
- 非草稿
- `CONFLICTING`
- 仍是队列中最困难的未处理 PR

当前建议：

- `当前开放 PR 中优先级最低。`
- 先 rebase，然后处理实质性的内容/示例修正。

### 当前顺序

1. `#292`
2. `#420`
3. `#336`
4. `#298`

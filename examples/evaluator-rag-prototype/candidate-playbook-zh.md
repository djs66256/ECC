# 候选人操作手册：维护者主导的过时内容挽救 (Candidate Playbook: Maintainer-Owned Stale Salvage)

候选人 ID (Candidate id): `maintainer-salvage-branch`

## 适用场景 (Use When)

- 一个过时或冲突的 PR (Pull Request) 被关闭，以保持公共队列可用。
- 已关闭的差异 (diff) 中包含一个有用的聚焦想法、技能 (skill)、命令 (command)、文档、测试或错误修复。
- 贡献者可能没有时间或兴趣进行变基 (rebase)。

## 操作步骤 (Steps)

1. 在 `docs/stale-pr-salvage-ledger.md` 中记录来源 PR (Pull Request)、作者、有用概念和关闭原因。
2. 重新阅读已关闭的 PR (Pull Request) 差异 (diff) 与当前主分支 (main) 的对比。
3. 判断该补丁是否可以安全地挑选 (cherry-pick)。当当前架构已发生变动时，优先考虑重新实现。
4. 创建一个维护者主导的分支 (branch)，包含一个聚焦的挽救单元。
5. 在 PR (Pull Request) 正文中保留归属信息，并在有用时将其写入提交 (commit) 正文。
6. 更新所触及模块所需的目录 (catalog)、文档、测试或发布证据 (release evidence)。
7. 运行正常变更所需的相同验证关卡 (validation gates)。
8. 合并后，将台账 (ledger) 从待定/挽救分支状态更新为已落地、已存在、已取代、已跳过或需翻译者/人工审核。

## 拒绝条件 (Reject Conditions)

- 该补丁是批量生成的无效变更 (bulk generated churn)。
- 该补丁是过时的本地化 (stale localization)，需要翻译者/人工审核。
- 该补丁导入了个人路径、密钥、本地设置或私有操作者上下文 (operator context)。
- 该补丁绕过了当前的安装、目录、插件 (plugin) 或发布架构 (release architecture)。
- 该分支会将不相关的挽救单元混合到同一个 PR (Pull Request) 中。

## 最低验证标准 (Minimum Validation)

- 针对所触及模块的定向测试。
- `git diff --check`。
- 当涉及文档时，运行 Markdown 检查 (Markdown lint)。
- 当涉及技能 (skills)、代理 (agents)、命令 (commands) 或插件 (plugin) 表面时，运行目录/安装验证。

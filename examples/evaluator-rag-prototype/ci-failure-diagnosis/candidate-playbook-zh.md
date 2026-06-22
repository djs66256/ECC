# CI 故障诊断手册 (CI Failure Diagnosis Playbook)

候选者编号 (Candidate id): `log-backed-minimal-fix`

当 PR（Pull Request，拉取请求）、维护者分支或发布就绪分支有一个或多个 GitHub Actions 检查结果为红色（失败）时，请使用本手册。

## 采纳路径 (Accepted Path)

1. 捕获 PR 和分支上下文：
   - `gh pr view <pr-number> --json files,statusCheckRollup,headRefName,baseRefName`
   - `gh run view <run-id> --json jobs`
2. 获取失败日志证据：
   - `gh run view <run-id> --log-failed`
3. 记录失败的 job（任务）、step（步骤）、操作系统、Node/Python/Rust 版本、包管理器以及最短的有效错误摘要。
4. 将失败的步骤与 PR 变更文件进行对比。
5. 在当前文档、测试和先前的 PR 中搜索已知的匹配故障模式。
6. 仅当最小的修复路径包含本地重现或回归测试命令时，才采纳该路径。
7. 在独立的实现分支创建完成后，重新运行聚焦的本地门控测试，然后在合并前等待完整的 GitHub Actions 矩阵通过。

## 拒绝路径 (Rejected Path)

不得反复重新运行 CI 直到出现临时的绿色结果，而未记录原始故障及其可安全忽视的原因。

不得为了通过检查而削弱测试、跳过矩阵分支或扩大补丁范围到不相关的文件。

不得在必需检查仍为红色的分支上声称发布就绪状态。

## 最低验证要求 (Minimum Validation)

- `gh run view <run-id> --log-failed`
- 针对失败范围运行的聚焦本地命令，例如：
  - `node tests/<matching-test>.js`
  - `npm run harness:audit -- --format json`
  - `npm run observability:ready`
  - `cargo test`
- `git diff --check`
- 合并前完整的必需 GitHub Actions 矩阵

在合并修复之前，将失败日志摘要和选定的回归测试命令记录在维护者的 PR 正文或交接文档中。

---
description: 使用特化Agent进行全面的PR评审
translated_from: review-pr.md
translated_at: 2026-06-21
---

对拉取请求（Pull Request）执行全面的多视角评审。

## 使用方法

`/review-pr [PR编号或URL] [--focus=comments|tests|errors|types|code|simplify]`

如果未指定PR，则评审当前分支的PR。如果未指定focus，则执行完整的评审堆栈。

## 步骤

1. 确定PR:
   - 使用 `gh pr view` 获取PR详情、变更文件和diff
2. 搜索项目指南:
   - 查找 `CLAUDE.md`、lint配置、TypeScript配置、仓库约定
3. 运行特化评审Agent:
   - `code-reviewer`
   - `comment-analyzer`
   - `pr-test-analyzer`
   - `silent-failure-hunter`
   - `type-design-analyzer`
   - `code-simplifier`
4. 汇总结果:
   - 排除重复发现
   - 按严重程度排序
5. 按严重程度分组报告发现

## 置信度规则

仅报告置信度80及以上的问题:

- Critical（严重）: 错误(Bug)、安全漏洞、数据丢失
- Important（重要）: 缺少测试、质量问题、风格违规
- Advisory（建议）: 仅在明确要求时提出建议

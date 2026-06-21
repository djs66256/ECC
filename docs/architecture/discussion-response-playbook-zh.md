# 讨论回复操作手册 (Discussion Response Playbook)

本操作手册将 GitHub Discussions（GitHub 讨论）纳入与 PR、Issue、Linear
任务和发布证据相同的操作队列。这是一份操作指南，并非意味着每个信息性线程都需要公开回复。

## 审计循环 (Audit Loop)

在发布前、大量合并批次后以及 Linear ITO-59 刷新时，执行以下检查：

```bash
npm run discussion:audit -- --json
node scripts/platform-audit.js --json
```

队列处于最新状态需满足以下条件：

- 讨论获取错误已被解释或修复；
- 支持类讨论分类的 `needsMaintainerTouch` 为零；
- 可回答的问答类讨论要么有被接受的答案，要么有明确的转发说明；
- 所有产品范围内的线程已关联到 GitHub Issue、Linear Issue、路线图条目或明确的延期说明。

公告、参考资料、展示分享或维护者撰写的更新等信息性线程可以保持可见，不会成为响应债务。

## 分类 (Categories)

| 分类 | 处理方式 | 需回读的内容 |
| --- | --- | --- |
| 产品支持或安装困惑 | 回复准确的命令/文档路径；修复完成后在问答中标记已接受的答案 | 讨论 URL 及适用的已接受答案 URL |
| Bug 报告 | 询问最小复现步骤、版本、环境和日志；可复现时创建或关联 GitHub Issue | Issue URL 或延期原因 |
| 功能请求 | 确认期望的结果并关联最接近的路线图 Issue；除非已明确定义范围，否则不暗示承诺 | Linear/GitHub 路线图链接 |
| 安全问题 | 将漏洞利用细节和机密信息移至私人渠道；保持公开回复简短且不涉及操作细节 | 私有升级说明加公开安全回复 |
| 发布或账单问题 | 根据发布 URL 台账和发布就绪门控进行回答；不声称未发布的 URL、账单就绪状态或插件可用性 | 证据工件或阻塞链接 |
| 展示分享、参考资料或公告 | 除非有直接提问或产品范围信号，否则保持信息性状态 | 可选的路线图链接（如有用） |
| 过期或已结线程 | 总结当前状态并关联持久的文档/Issue；避免复活低价值线程 | 结束说明或明确的不采取行动理由 |

## 模板 (Templates)

### 公共支持 (Public Support)

感谢您的报告。当前支持的路径是：

```bash
<command>
```

相关文档位于 `<doc path or URL>`。如果这与您的环境不匹配，请回复您的运行环境、操作系统、包管理器以及确切的错误信息。

### 维护者协调 (Maintainer Coordination)

我将此问题转发至 `<issue or Linear key>`，以免在讨论队列中丢失。下一步决策是 `<specific decision>`。在该决策落地之前，支持的变通方案是 `<workaround or "none">`。

### 过期或已结 (Stale Or Concluded)

此线程似乎已被 `<doc/issue/release>` 解决或替代。我将其保持可见以供历史参考，但不再将其视为活跃的支持队列项目。新的复现详情请提交至 `<issue/discussion path>`。

### 发布公告 (Release Announcement)

当前发布状态为 `<rc/beta/GA state>`。实时 URL 已记录在 `docs/releases/2.0.0-rc.1/release-url-ledger-2026-05-18.md` 中。其中标记为待定的内容尚不应宣布为已发布。

### 安全升级 (Security Escalation)

感谢您的标记。请不要在公共线程中发布漏洞利用步骤、令牌、客户数据或机密信息。我将通过安全响应流程处理此事，并将公共线程内容限制为安全状态更新。

## 记录结果 (Recording Outcomes)

对于每个高价值讨论，记录以下结果之一：

- 已公开回复并确认已接受的答案；
- 已关联 GitHub Issue 或 Linear Issue；
- 已转发至安全响应流程；
- 已归类为信息性内容；或
- 已明确延期并附有理由。

在批次关闭时将摘要同步到 ITO-59，并将计数纳入下一次操作控制台或发布证据刷新中。

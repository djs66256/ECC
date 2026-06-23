---
name: production-audit
description: 针对已发布应用、上线前审查、合并后检查以及"生产环境会出什么问题？"等场景的本地证据生产就绪度审计，无需将仓库数据发送到外部审计服务。
metadata:
  origin: community
translated_from: en
translated_at: 2026-06-22
---

# 生产环境审计 (Production Audit)

当用户询问应用程序是否已准备好发布、生产环境中可能出现什么问题，或上线前必须修复哪些问题时，使用此技能。这是对过时的社区生产审计（production-audit）理念的维护者安全重写：它保留了有用的生产就绪度（production-readiness）视角，并移除了未锁定的外部执行和第三方数据共享。

## 何时使用

- 用户询问"这个生产就绪了吗"、"生产环境会出什么问题"、"我们漏掉了什么"、"审计这个仓库"或"准备发布了吗？"
- 某个功能已合并，需要进行部署前或合并后的风险检查。
- 公开发布、演示、客户上线或投资者演示临近。
- CI 通过了，但用户想要的是生产风险，而不仅仅是测试状态。
- 已部署的 URL、发布分支、PR 或当前检出可用于证据收集。

## 何时不使用

- 在积极实施过程中，当正确的视角是行级安全编码时；请先使用 `security-review`。
- 对于纯库、模板、仅文档仓库或脚手架，除非用户想要的是打包/发布就绪性而非应用就绪性。
- 当用户要求进行正式的合规审计时。此技能是工程分类，而非法律、财务、医疗或监管认证。
- 当唯一可用的证据是一个产品创意，没有仓库、部署、CI 或运行时表面。

## 工作原理

基于本地和用户授权的证据构建审计。不要运行未锁定的远程代码、将仓库内容上传到第三方服务，或调用外部扫描器，除非用户明确批准该特定工具和数据流。

使用以下顺序：

1. 确定发布面（release surface）。
2. 读取最近的变更和当前分支状态。
3. 检查仓库中实际存在的运行时、认证、数据、支付、后台任务、AI 和部署边界。
4. 检查 CI、测试、迁移、环境文档和回滚路径。
5. 给出简短的发版/阻止建议，附带具体的修复方案。

## 证据清单

从低成本的本地信号开始：

```text
git status --short --branch
git log --oneline --decorate -20
git diff --stat origin/main...HEAD
```

然后检查项目特定的表面：

- 包脚本、CI 工作流、发布脚本、Docker 文件和部署清单。
- API 路由、Webhook、认证中间件、后台工作者、定时任务和数据库迁移。
- 环境变量文档和启动检查。
- 可观测性钩子、错误报告、日志、健康检查和仪表盘。
- 回滚、种子数据、迁移和回填说明。
- 最重要的用户路径的端到端测试覆盖。

如果部署 URL 在范围内，只对该 URL 使用浏览器或 HTTP 检查，除非用户提供安全的测试账号，否则避免需要凭证的操作。

## 风险视角

### 安全与认证 (Security And Auth)

- 公开路由、API 路由和管理路由是否清晰分离？
- 认证和授权是否在服务端强制实施？
- 密钥是否被排除在客户端打包文件、日志、示例输出和已检查的文件之外？
- 速率限制、CSRF 保护、CORS 策略和上传验证是否在应用需要的地方存在？
- AI 或代理面是否防御了提示注入（prompt injection）、工具滥用以及跨越到特权操作的不可信内容？

### 数据完整性 (Data Integrity)

- 迁移是否能够干净地正向运行，并且有回滚或恢复计划？
- 破坏性迁移、回填和数据导入是否安全地分阶段进行？
- 数据库策略、授权和服务角色边界是否应用的多租户模型匹配？
- 写入、任务和 Webhook 处理程序的重试是否幂等（idempotent）？

### 支付与 Webhook (Payments And Webhooks)

- 在解析受信任的负载字段之前，是否验证了 Webhook 签名？
- 每个支付、订阅或履行 Webhook 是否幂等？
- 是否处理了重放、重复投递和乱序投递？
- 测试模式和实时模式的凭据是否分离？

### 运维 (Operations)

- 应用能否通过文档化的命令从干净的检出启动？
- 必需的环境变量是否已命名、验证并快速失败（fail-fast）？
- 是否有健康检查来证明依赖项是可访问的？
- 部署、回滚和事故负责人路径是否已文档化？
- 日志是否在不会泄露密钥或个人数据的情况下有用？

### 用户体验 (User Experience)

- 对桌面端和移动端来说，发布关键路径是否覆盖？
- 表单在移动端是否可用，不会出现输入缩放、布局重叠或提交状态被阻塞？
- 加载、空状态、错误和权限拒绝状态是否告知用户发生了什么？
- 当关键操作失败时，是否有支持或恢复路径？

## 评分

使用评分来强制优先排序，而非暗示数学上的确定性。

| 级别 (Band) | 分数 (Score) | 含义 (Meaning) |
| --- | --- | --- |
| 阻止 (Blocked) | 0-49 | 修复最高风险之前不要发布 |
| 高风险 (Risky) | 50-69 | 仅在小范围灰度或内测后发布 |
| 可发布但有注意事项 (Launchable With Caveats) | 70-84 | 所有者接受所列风险后发布 |
| 强 (Strong) | 85-100 | 根据现有证据，无明显发布阻碍 |

如果以下任一条件成立，分数上限为 `69`：

- 敏感数据缺少认证或授权。
- 支付或履行 Webhook 不幂等。
- 必需的迁移不能安全运行。
- 密钥暴露在客户端打包文件、日志或已提交文件中。
- 高风险发布没有回滚路径。

如果 CI 未通过或发布关键路径未经端到端测试，分数上限为 `84`。

## 输出格式

以一句话开头：

```text
Production audit: 76/100, launchable with caveats, with webhook idempotency and rollback docs as the two risks to fix before public launch.
```

然后列出：

- `Blockers`（阻止项）：部署前必须修复的项目。
- `High-value fixes`（高价值修复）：如果用户想提高分数，接下来要修复的内容。
- `Evidence checked`（已检查的证据）：已检查的文件、命令、CI、部署 URL 或 PR。
- `Evidence missing`（缺失的证据）：如果提供会改变置信度的内容。
- `Next action`（下一步行动）：一个具体的修复或验证步骤。

优势部分保持简短。用户询问的是就绪性，因此有价值的答案是剩余风险和下一步行动。

## 示例

用户：

```text
is this ready to ship?
```

回复：

```text
Production audit: 68/100, risky, because Stripe webhooks are verified but not idempotent and there is no rollback note for the pending migration.

Blockers:
- Add idempotency for `checkout.session.completed` before fulfilling orders.
- Write and test the rollback path for `20260511_add_billing_state.sql`.

High-value fixes:
- Add a health check that verifies database and payment-provider reachability.
- Add one E2E path for upgrade, webhook fulfillment, and billing-page refresh.

Evidence checked:
- `api/stripe/webhook.ts`
- `db/migrations/20260511_add_billing_state.sql`
- GitHub Actions run for the release branch

Next action: Want me to patch webhook idempotency first?
```

## 反模式

- 将 `npx <package>@latest` 或远程扫描器作为默认审计路径运行。
- 未经明确批准就将源代码、密钥、客户数据或私有拓扑上传到外部审计服务。
- 给出评分但不列明已检查的证据。
- 将绿色 CI 视为生产就绪。
- 以泛泛的"告诉我你想怎么做"结束。

## 参见

- 技能: `security-review`
- 技能: `deployment-patterns`
- 技能: `e2e-testing`
- 技能: `tdd-workflow`
- 技能: `verification-loop`

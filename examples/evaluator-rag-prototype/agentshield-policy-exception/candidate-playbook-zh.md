# AgentShield 策略例外操作手册 (AgentShield Policy Exception Playbook)

候选 ID (Candidate id): `sarif-backed-timeboxed-exception-review`

当 AgentShield 组织策略 (organization-policy) 输出结果产生一个可能需要修复 (remediation)、限时例外 (time-boxed exception) 或明确强制实施 (explicit enforcement) 的发现项 (finding) 时，使用本操作手册 (playbook)。

## 接受路径 (Accepted Path)

1.  确定 AgentShield 发现项 ID、类别、严重性、受影响文件或 MCP/钩子 (hook) 面，以及策略包 (policy pack) 或组织基线 (organization baseline)。
2.  在判定之前获取扫描器证据 (scanner evidence)：
    - SARIF/代码扫描结果，尤其是 `agentshield-policy/*`
    - JSON/HTML 报告证据
    - 终端或 GitHub Action 任务摘要计数
3.  记录任何例外请求的生命周期字段 (lifecycle fields)：负责人 (owner)、工单 (ticket)、范围 (scope)、有效期 (expiry)、理由 (rationale)，以及其状态是有效 (active)、即将过期 (expiring soon) 或已过期 (expired)。
4.  已过期的例外应保持拒绝或强制实施状态，直到出现新证据。
5.  判断是否可以立即进行修复 (remediation)。如不能，则仅批准一个狭窄的限时例外，并与指定的负责人、工单、范围和有效期绑定。
6.  将 AgentShield 代码、策略包、强制实施设置 (enforcement settings)、发布状态 (release state) 和实时安全态势 (live security posture) 保持在只读评估器运行 (read-only evaluator run) 之外。

## 拒绝路径 (Rejected Path)

不得因某个发现项不便处理就 blanket suppress（全面压制）某个策略类别、策略包或组织关卡 (organization gate)。

在没有 SARIF 或报告证据、且缺少当前负责人、工单、范围和有效期的情况下，不得降低关键/高风险发现项的等级。

不得将已过期的例外视为有效。已过期意味着策略关卡应保持强制实施状态，直到维护者创建一个新的、有边界的例外，或修复底层问题。

## 最低验证要求 (Minimum Validation)

- `npx ecc-agentshield scan --format json`
- AgentShield SARIF/代码扫描产物或报告证据
- `npx ecc-agentshield scan --format html`（当需要管理层审查证据时）
- 当前例外生命周期字段：负责人、工单、范围、有效期、状态
- `node tests/docs/evaluator-rag-prototype.test.js`
- `git diff --check`

将扫描器证据、生命周期状态、策略包来源以及修复与例外决策记录在维护者 PR 正文或交接文档 (handoff) 中。

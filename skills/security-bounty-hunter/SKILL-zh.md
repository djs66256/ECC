---
name: security-bounty-hunter
description: 在仓库中搜寻可利用、值得发起赏金计划的安全问题。专注于远程可达的漏洞，这些漏洞有资格提交真实报告，而非仅限本地的嘈杂发现。
metadata:
  origin: ECC direct-port adaptation
version: "1.0.0"
translated_from: SKILL.md
translated_at: "2026-06-22"
---

# 安全赏金猎人 (Security Bounty Hunter)

当目标是进行负责任的披露或赏金提交的实际漏洞发现时使用此技能，而非广泛的代码最佳实践审查。

## 何时使用 (When to Use)

- 扫描仓库以发现可利用的漏洞
- 准备 Huntr、HackerOne 或类似平台的赏金提交
- 评估时关注"这真的能拿到赏金吗？"而非"这在理论上是否不安全？"

## 工作原理 (How It Works)

偏向于远程可达、用户可控的攻击路径，丢弃那些平台通常判定为仅供参考或超出范围的模式。

## 范围内模式 (In-Scope Patterns)

以下是始终会被重视的几类问题：

| 模式 | CWE | 典型影响 |
| --- | --- | --- |
| 通过用户可控 URL 实现的服务器端请求伪造 (SSRF) | CWE-918 | 内网访问、云元数据窃取 |
| 中间件或 API 防护中的认证绕过 (Auth bypass) | CWE-287 | 未授权账户或数据访问 |
| 远程反序列化或上传至 RCE 的路径 (Remote deserialization / upload-to-RCE) | CWE-502 | 代码执行 |
| 可达端点中的 SQL 注入 (SQL injection) | CWE-89 | 数据窃取、认证绕过、数据破坏 |
| 请求处理器中的命令注入 (Command injection) | CWE-78 | 代码执行 |
| 文件服务路径中的路径遍历 (Path traversal) | CWE-22 | 任意文件读取或写入 |
| 自动触发的跨站脚本攻击 (Auto-triggered XSS) | CWE-79 | 会话窃取、管理员权限沦陷 |

## 跳过这些 (Skip These)

这些通常信号较弱或超出赏金范围，除非项目另有说明：

- 仅本地的 `pickle.loads`、`torch.load` 或等效函数（无远程路径）
- CLI 工具中的 `eval()` 或 `exec()`
- 完全硬编码命令上的 `shell=True`
- 仅缺失安全标头
- 无利用影响的通用速率限制投诉
- 需要受害者手动粘贴代码的自跨站脚本攻击 (Self-XSS)
- 不属于目标项目范围的 CI/CD 注入
- 演示、示例或仅用于测试的代码

## 工作流程 (Workflow)

1. 首先检查范围：项目规则、SECURITY.md、披露渠道和排除项。
2. 找到真实入口点：HTTP 处理器、上传功能、后台任务、webhook、解析器和集成端点。
3. 在合适的情况下运行静态工具，但仅将其作为分类输入。
4. 从头到尾阅读真实代码路径。
5. 证明用户控制能够到达有意义的接收点 (sink)。
6. 尽可能使用最小的可行概念验证 (PoC) 确认可利用性和影响。
7. 在起草报告前检查是否存在重复。

## 示例分类循环 (Example Triage Loop)

```bash
semgrep --config=auto --severity=ERROR --severity=WARNING --json
```

然后手动筛选：

- 排除测试、演示、测试夹具、供应商代码
- 排除仅本地或不可达的路径
- 仅保留具有明确网络或用户可控路径的发现

## 报告结构 (Report Structure)

```markdown
## Description
[What the vulnerability is and why it matters]

## Vulnerable Code
[File path, line range, and a small snippet]

## Proof of Concept
[Minimal working request or script]

## Impact
[What the attacker can achieve]

## Affected Version
[Version, commit, or deployment target tested]
```

## 质量关卡 (Quality Gate)

提交前请确认：

- 代码路径可从真实用户或网络边界到达
- 输入确实是用户可控的
- 接收点 (sink) 有意义且可利用
- 概念验证 (PoC) 可正常运行
- 该问题尚未被安全公告 (advisory)、CVE 或公开工单覆盖
- 目标确实在赏金计划的范围之内

---
agent: agent
translated_from: security-review.prompt.md
translated_at: 2026-06-21
description: 深度安全分析 — OWASP Top 10、密钥、身份验证、注入及依赖风险
---

# 安全审查 (Security Review)

对所选代码或当前分支变更进行全面的安全分析。

## 检查清单

### 密钥与配置
- [ ] 源代码中没有硬编码的 API 密钥、令牌、密码或私钥
- [ ] 所有密钥从环境变量或密钥管理器加载
- [ ] 启动时验证必要的环境变量（缺失时快速失败）
- [ ] `.env` 文件已从版本控制中排除

### 输入验证与注入
- [ ] 所有用户输入在使用前经过验证和清理
- [ ] 每次数据库操作使用参数化查询（无字符串拼接）
- [ ] HTML 输出已转义或清理（XSS 防护）
- [ ] 文件路径输入已清理（路径遍历防护）
- [ ] 命令输入已清理（命令注入防护）

### 身份验证与授权
- [ ] 服务端强制执行身份验证检查 — 绝不信任客户端提供的用户 ID 或角色
- [ ] 会话令牌具有足够的随机性并能适时过期
- [ ] 敏感操作不仅由身份认证（authn）保护，还要有授权检查（authz）
- [ ] 对改变状态的端点启用 CSRF 防护

### 数据泄露
- [ ] 错误响应中清除堆栈跟踪、内部路径和敏感数据
- [ ] 日志不包含个人身份信息（PII）、令牌或密码
- [ ] API 响应排除敏感字段（避免过度获取）
- [ ] 设置了适当的安全相关 HTTP 头

### 依赖项
- [ ] 无已知漏洞的软件包（运行 `npm audit` / `pip-audit` / `cargo audit`）
- [ ] 依赖版本已锁定或固定
- [ ] 无增加攻击面的未使用依赖项

### 基础设施（如适用）
- [ ] 所有公共端点启用速率限制
- [ ] 强制执行 HTTPS；生产环境中无 HTTP 回退
- [ ] 服务账户和 IAM 角色遵循最小权限原则

## 响应协议

如果发现**严重 (CRITICAL)** 问题：
1. 立即停止并报告。
2. 修复前不得发布。
3. 轮换所有已暴露的密钥。
4. 扫描代码库其余部分寻找类似模式。

## 输出格式

```
## Findings

**[CRITICAL|HIGH|MEDIUM|LOW]** — [category]
Location: [file:line if known]
Issue: [what is wrong and why it is dangerous]
Fix: [concrete remediation]

## Summary
- Critical: N
- High: N
- Medium: N
- Safe to ship: yes / no
```

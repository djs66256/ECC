---
description: 运行全面的安全审查
agent: everything-claude-code:security-reviewer
subtask: true
translated_from: security.md
translated_at: 2026-06-21
---

# 安全审查命令 (Security Review Command)

对指定代码进行全面安全审查：$ARGUMENTS

## 你的任务

按照 OWASP 指南和安全最佳实践，分析指定代码中的安全漏洞。

## 安全检查清单

### OWASP Top 10

1. **注入 (Injection)**（SQL、NoSQL、操作系统命令、LDAP）
   - 检查参数化查询
   - 验证输入清理
   - 审查动态查询构建

2. **失效的身份认证 (Broken Authentication)**
   - 密码存储（bcrypt、argon2）
   - 会话管理
   - 多因素认证
   - 密码重置流程

3. **敏感数据泄露 (Sensitive Data Exposure)**
   - 静态和传输中加密
   - 正确的密钥管理
   - 个人身份信息 (PII) 处理

4. **XML 外部实体 (XXE)**
   - 禁用 DTD 处理
   - XML 输入验证

5. **失效的访问控制 (Broken Access Control)**
   - 每个端点的授权检查
   - 基于角色的访问控制
   - 资源所有权验证

6. **安全配置错误 (Security Misconfiguration)**
   - 移除默认凭据
   - 错误处理不泄露信息
   - 配置安全头

7. **跨站脚本 (XSS)**
   - 输出编码
   - 内容安全策略 (Content Security Policy)
   - 输入清理

8. **不安全的反序列化 (Insecure Deserialization)**
   - 验证序列化数据
   - 实现完整性检查

9. **使用含有已知漏洞的组件**
   - 运行 `npm audit`
   - 检查过时的依赖项

10. **日志记录和监控不足 (Insufficient Logging & Monitoring)**
    - 记录安全事件
    - 日志中不包含敏感数据
    - 配置告警

### 额外检查

- [ ] 代码中的秘密信息（API 密钥、密码）
- [ ] 环境变量处理
- [ ] CORS 配置
- [ ] 速率限制
- [ ] CSRF 保护
- [ ] 安全 Cookie 标志

## 报告格式

### 严重问题
[必须立即修复的问题]

### 高优先级
[应在发布前修复的问题]

### 建议
[可考虑的安全改进]

---

**重要提示**：安全问题是阻塞项。在严重问题得到解决之前，请勿继续。

# 安全指南

## 必需安全检查

每次提交前：
- [ ] 没有硬编码的机密（secrets）（API 密钥、密码、令牌）
- [ ] 所有用户输入已验证
- [ ] 已防止 SQL 注入（SQL injection）（使用参数化查询）
- [ ] 已防止 XSS（cross-site scripting）（HTML 清理 sanitization）
- [ ] CSRF（cross-site request forgery）保护已启用
- [ ] 认证/授权（authentication/authorization）已验证
- [ ] 所有端点有速率限制（rate limiting）
- [ ] 错误消息不泄露敏感数据

## 机密管理（Secret Management）

- 绝不在源代码中硬编码机密
- 始终使用环境变量或机密管理器（Secret Manager）
- 启动时验证所需机密是否存在
- 替换可能已泄露的机密

## 安全响应协议（Security Response Protocol）

发现安全问题后：
1. 立即暂停
2. 使用 **security-reviewer** 代理
3. 继续之前修复严重问题
4. 替换已泄露的机密
5. 审查整个代码库（codebase）是否存在类似问题

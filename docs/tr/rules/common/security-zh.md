# 安全规则 (Güvenlik Kuralları)

## 强制性安全检查 (Zorunlu Güvenlik Kontrolleri)

在任何提交之前：
- [ ] 没有硬编码的机密信息（API 密钥、密码、令牌）
- [ ] 所有用户输入已通过验证
- [ ] SQL 注入防护（参数化查询）
- [ ] XSS 防护（已清理的 HTML）
- [ ] CSRF 保护已启用
- [ ] 身份验证/授权已确认
- [ ] 所有端点已启用速率限制 (rate limiting)
- [ ] 错误消息不泄露敏感数据

## 机密管理 (Secret Yönetimi)

- 绝不在源代码中硬编码机密信息
- 始终使用环境变量或机密管理器 (secret manager)
- 在启动时验证所需机密信息是否存在
- 轮换可能已泄露的机密信息

## 安全响应协议 (Güvenlik Yanıt Protokolü)

如果发现安全问题：
1. 立即停止
2. 使用 **security-reviewer** agent
3. 在继续之前修复关键问题
4. 轮换已泄露的机密信息
5. 检查整个代码库中是否存在类似问题

---
translated_from: security-guide.md
translated_at: 2026-06-21
---

# 智能体工作流安全指南 (Security Guide for Agentic Workflows)

## 简介 (Introduction)

AI 智能体是强大的开发工具，但它们也引入了独特的安全考量。本指南涵盖了安全使用智能体工作流的最佳实践。

## 核心安全原则 (Core Security Principles)

### 1. 信任但验证 (Trust but Verify)

**原则**：始终审阅智能体生成的代码，尤其是安全关键组件。

**原因**：智能体可能犯错、遗漏边缘情况，或在无意中引入漏洞。

**实践**：
- 手动审阅所有身份验证和授权代码
- 对照标准验证加密实现
- 检查输入验证和清理
- 测试错误处理是否存在信息泄露

### 2. 最小权限 (Least Privilege)

**原则**：仅授予智能体完成其特定角色所需的工具和访问权限。

**原因**：限制智能体能力可减少潜在失误的爆炸半径。

**实践**：
- 使用 `allowedTools` 限制智能体能力
- 只读智能体（规划者、架构师）不应具有写入权限
- 审阅智能体不应具有 shell 访问权限
- 使用 `toolsSettings.allowedPaths` 限制文件访问

### 3. 纵深防御 (Defense in Depth)

**原则**：使用多层安全控制。

**原因**：没有任何单一控制是完美的；分层防御能捕捉到其他层遗漏的问题。

**实践**：
- 启用安全相关的钩子（git-push-review、doc-file-warning）
- 在合并前使用 security-reviewer 智能体
- 维护安全引导文件以确保规则一致性
- 在 CI/CD 中运行自动化安全扫描

### 4. 默认安全 (Secure by Default)

**原则**：安全应该是默认配置，而不是事后补救。

**原因**：从一开始就维护安全性比事后改造更容易。

**实践**：
- 启用自动包含的安全引导文件
- 使用包含安全测试用例的 TDD 工作流
- 在规划阶段包含安全需求
- 在经验教训中记录安全决策

## 智能体特定安全 (Agent-Specific Security)

### 规划者智能体 (Planner Agent)

**风险**：可能建议不安全的架构或跳过安全需求。

**缓解措施**：
- 始终在规划提示中包含安全需求
- 使用 security-reviewer 智能体审阅计划
- 在规划期间使用安全审阅技能
- 在需求中记录安全约束

**安全提示示例 (Example Secure Prompt)**：
```
Plan a user authentication feature with these security requirements:
- Password hashing with bcrypt (cost factor 12)
- Rate limiting (5 attempts per minute)
- JWT tokens with 15-minute expiry
- Refresh tokens in httpOnly cookies
- CSRF protection for state-changing operations
```

### 代码编写智能体（TDD 指南、构建错误修复器）(Code-Writing Agents)

**风险**：可能引入 SQL 注入、XSS 或不安全反序列化等漏洞。

**缓解措施**：
- 启用安全引导文件（自动加载）
- 使用 git-push-review 钩子在提交前捕获问题
- 在实现后运行 security-reviewer 智能体
- 在 TDD 工作流中包含安全测试用例

**需警惕的常见漏洞 (Common Vulnerabilities to Watch)**：
- SQL 注入（使用参数化查询）
- XSS（清理用户输入，转义输出）
- CSRF（对状态更改操作使用令牌）
- 路径遍历（验证并清理文件路径）
- 命令注入（避免使用用户输入执行 shell 命令）
- 不安全反序列化（反序列化前进行验证）

### 安全审阅者智能体 (Security Reviewer Agent)

**风险**：可能遗漏细微漏洞或提供虚假信心。

**缓解措施**：
- 将其作为一层使用，而非唯一一层
- 结合自动化安全扫描器
- 手动审阅发现的问题
- 使用新模式更新安全引导文件

**最佳实践 (Best Practice)**：
```
1. Run security-reviewer agent
2. Run automated scanner (Snyk, SonarQube, etc.)
3. Manual review of critical components
4. Document findings in lessons-learned
```

### 重构清理智能体 (Refactor Cleaner Agent)

**风险**：可能在重构过程中意外移除安全检查。

**缓解措施**：
- 使用验证循环技能验证行为是否保留
- 在测试套件中包含安全测试
- 仔细审查差异，防止安全代码被移除
- 重构后运行 security-reviewer

## 钩子安全 (Hook Security)

### Git Push 审阅钩子 (Git Push Review Hook)

**目的**：在问题到达代码仓库前捕获安全问题。

**配置 (Configuration)**：
```json
{
  "name": "git-push-review",
  "version": "1.0.0",
  "description": "Review code before git push",
  "enabled": true,
  "when": {
    "type": "preToolUse",
    "toolTypes": ["shell"]
  },
  "then": {
    "type": "askAgent",
    "prompt": "Review the code for security issues before pushing. Check for: SQL injection, XSS, CSRF, authentication bypasses, information leakage, and insecure cryptography. Block the push if critical issues are found."
  }
}
```

**最佳实践**：始终保持此钩子启用，尤其是在生产分支上。

### 控制台日志检查钩子 (Console Log Check Hook)

**目的**：防止意外记录敏感数据。

**配置 (Configuration)**：
```json
{
  "name": "console-log-check",
  "version": "1.0.0",
  "description": "Check for console.log statements",
  "enabled": true,
  "when": {
    "type": "fileEdited",
    "patterns": ["*.js", "*.ts", "*.tsx"]
  },
  "then": {
    "type": "runCommand",
    "command": "grep -n 'console\\.log' \"$KIRO_FILE_PATH\" && echo 'Warning: console.log found' || true"
  }
}
```

**原因**：控制台日志可能在生产环境中泄露敏感数据（密码、令牌、个人身份信息）。

### 文档文件警告钩子 (Doc File Warning Hook)

**目的**：防止意外修改关键文档。

**配置 (Configuration)**：
```json
{
  "name": "doc-file-warning",
  "version": "1.0.0",
  "description": "Warn before modifying documentation files",
  "enabled": true,
  "when": {
    "type": "preToolUse",
    "toolTypes": ["write"]
  },
  "then": {
    "type": "askAgent",
    "prompt": "If you're about to modify a README, SECURITY, or LICENSE file, confirm this is intentional and the changes are appropriate."
  }
}
```

## 引导文件安全 (Steering File Security)

### 安全引导文件 (Security Steering File)

**目的**：将安全规则注入每次对话。

**需包含的关键规则 (Key Rules to Include)**：
```markdown
---
inclusion: auto
description: Security best practices and vulnerability prevention
---

# Security Rules

## Input Validation
- Validate all user input on the server side
- Use allowlists, not denylists
- Sanitize input before use
- Reject invalid input, don't try to fix it

## Authentication
- Use bcrypt/argon2 for password hashing (never MD5/SHA1)
- Implement rate limiting on authentication endpoints
- Use secure session management (httpOnly, secure, sameSite cookies)
- Implement account lockout after failed attempts

## Authorization
- Check authorization on every request
- Use principle of least privilege
- Implement role-based access control (RBAC)
- Never trust client-side authorization checks

## Cryptography
- Use TLS 1.3 for transport security
- Use established libraries (don't roll your own crypto)
- Use secure random number generators
- Rotate keys regularly

## Data Protection
- Encrypt sensitive data at rest
- Never log passwords, tokens, or PII
- Use parameterized queries (prevent SQL injection)
- Sanitize output (prevent XSS)

## Error Handling
- Never expose stack traces to users
- Log errors securely with correlation IDs
- Use generic error messages for users
- Implement proper exception handling
```

### 语言特定安全 (Language-Specific Security)

**TypeScript/JavaScript**：
```markdown
- Use Content Security Policy (CSP) headers
- Sanitize HTML with DOMPurify
- Use helmet.js for Express security headers
- Validate with Zod/Yup, not manual checks
- Use prepared statements for database queries
```

**Python**：
```markdown
- Use parameterized queries with SQLAlchemy
- Sanitize HTML with bleach
- Use secrets module for random tokens
- Validate with Pydantic
- Use Flask-Talisman for security headers
```

**Go**：
```markdown
- Use html/template for HTML escaping
- Use crypto/rand for random generation
- Use prepared statements with database/sql
- Validate with validator package
- Use secure middleware for HTTP headers
```

## MCP 服务器安全 (MCP Server Security)

### 风险评估 (Risk Assessment)

MCP 服务器扩展了智能体能力，但也引入了安全风险：

- **网络访问**：服务器可以发起外部 API 调用
- **文件系统访问**：某些服务器可以读写文件
- **凭据存储**：服务器可能需要 API 密钥
- **代码执行**：某些服务器可以执行任意代码

### 安全 MCP 配置 (Secure MCP Configuration)

**1. 审查服务器权限 (Review Server Permissions)**

在安装 MCP 服务器前，审阅其能力：
```bash
# Check server documentation
# Understand what APIs it calls
# Review what data it accesses
```

**2. 对环境变量使用机密信息 (Use Environment Variables for Secrets)**

切勿在 `mcp.json` 中硬编码 API 密钥：
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

**3. 限制服务器范围 (Limit Server Scope)**

对 API 令牌使用最小权限：
- GitHub：使用最小范围的细粒度令牌
- 云服务商：使用最小权限的服务账户
- 数据库：尽可能使用只读凭据

**4. 审查服务器代码 (Review Server Code)**

对于开源 MCP 服务器：
```bash
# Clone and review the source
git clone https://github.com/org/mcp-server
cd mcp-server
# Review for security issues
grep -r "eval\|exec\|shell" .
```

**5. 谨慎使用自动批准 (Use Auto-Approve Carefully)**

仅自动批准完全信任的工具：
```json
{
  "mcpServers": {
    "github": {
      "autoApprove": ["search_repositories", "get_file_contents"]
    }
  }
}
```

切勿自动批准：
- 文件写入操作
- Shell 命令执行
- 数据库修改
- 改变状态的 API 调用

## 机密信息管理 (Secrets Management)

### 绝不提交机密信息 (Never Commit Secrets)

**风险**：版本控制中的机密信息可能从历史记录中被提取。

**预防措施 (Prevention)**：
```bash
# Add to .gitignore
echo ".env" >> .gitignore
echo ".kiro/settings/mcp.json" >> .gitignore
echo "secrets/" >> .gitignore

# Use git-secrets or similar tools
git secrets --install
git secrets --register-aws
```

### 使用环境变量 (Use Environment Variables)

**正确做法 (Good)**：
```bash
# .env file (not committed)
DATABASE_URL=postgresql://user:pass@localhost/db
API_KEY=sk-...

# Load in application
export $(cat .env | xargs)
```

**错误做法 (Bad)**：
```javascript
// Hardcoded secret (never do this!)
const apiKey = "sk-1234567890abcdef";
```

### 定期轮换机密信息 (Rotate Secrets Regularly)

- API 密钥：每 90 天
- 数据库密码：每 90 天
- JWT 签名密钥：每 30 天
- 刷新令牌：发现可疑活动时

### 使用机密信息管理服务 (Use Secret Management Services)

用于生产环境：
- AWS Secrets Manager
- HashiCorp Vault
- Azure Key Vault
- Google Secret Manager

## 事件响应 (Incident Response)

### 如果智能体生成了包含漏洞的代码 (If an Agent Generates Vulnerable Code)

1. **停止 (Stop)**：不要合并或部署该代码
2. **分析 (Analyze)**：了解漏洞详情
3. **修复 (Fix)**：手动或使用 security-reviewer 智能体修复问题
4. **测试 (Test)**：通过安全测试验证修复
5. **记录 (Document)**：将模式添加到 lessons-learned.md
6. **更新 (Update)**：改进安全引导文件以防止再次发生

### 如果机密信息被暴露 (If Secrets Are Exposed)

1. **撤销 (Revoke)**：立即撤销暴露的凭据
2. **轮换 (Rotate)**：生成新的凭据
3. **审计 (Audit)**：检查是否有未授权访问
4. **清理 (Clean)**：从 git 历史中移除机密信息（git-filter-repo）
5. **预防 (Prevent)**：更新 .gitignore 和预提交钩子

### 如果安全问题进入生产环境 (If a Security Issue Reaches Production)

1. **评估 (Assess)**：确定严重程度和影响范围
2. **遏制 (Contain)**：部署热修复或将系统下线
3. **通知 (Notify)**：如需要，通知受影响的用户
4. **调查 (Investigate)**：确定根本原因
5. **修复 (Remediate)**：永久修复问题
6. **学习 (Learn)**：更新流程以防止再次发生

## 安全检查清单 (Security Checklist)

### 开发开始前 (Before Starting Development)

- [ ] 安全引导文件已启用（自动包含）
- [ ] 安全相关钩子已启用（git-push-review、console-log-check）
- [ ] MCP 服务器已审查并安全配置
- [ ] 机密信息管理策略已就位
- [ ] .gitignore 包含敏感文件

### 开发过程中 (During Development)

- [ ] 规划中包含安全需求
- [ ] TDD 工作流包含安全测试用例
- [ ] 所有用户输入进行输入验证
- [ ] 所有面向用户的内容进行输出清理
- [ ] 身份验证和授权正确实现
- [ ] 加密使用成熟的库
- [ ] 错误处理不泄露信息

### 合并前 (Before Merging)

- [ ] 代码已由 security-reviewer 智能体审阅
- [ ] 已运行自动化安全扫描器（Snyk、SonarQube）
- [ ] 已手动审阅安全关键代码
- [ ] 代码或配置中无机密信息
- [ ] 没有包含敏感数据的 console.log 语句
- [ ] 安全测试已通过

### 部署前 (Before Deploying)

- [ ] 安全头部已配置（CSP、HSTS 等）
- [ ] TLS/HTTPS 已启用
- [ ] 速率限制已配置
- [ ] 监控和告警已设置
- [ ] 事件响应计划已记录
- [ ] 机密信息已按需轮换

## 资源 (Resources)

### 工具 (Tools)

- **静态分析 (Static Analysis)**：SonarQube、Semgrep、CodeQL
- **依赖扫描 (Dependency Scanning)**：Snyk、Dependabot、npm audit
- **机密扫描 (Secret Scanning)**：git-secrets、truffleHog、GitGuardian
- **运行时保护 (Runtime Protection)**：OWASP ZAP、Burp Suite

### 标准 (Standards)

- **OWASP Top 10**：https://owasp.org/www-project-top-ten/
- **CWE Top 25**：https://cwe.mitre.org/top25/
- **NIST Guidelines**：https://www.nist.gov/cybersecurity

### 学习资源 (Learning)

- **OWASP Cheat Sheets**：https://cheatsheetseries.owasp.org/
- **PortSwigger Web Security Academy**：https://portswigger.net/web-security
- **Secure Code Warrior**：https://www.securecodewarrior.com/

## 结论 (Conclusion)

智能体工作流中的安全性需要保持警惕和分层防御。通过遵循这些最佳实践——审阅智能体输出、使用安全相关的智能体和钩子、维护安全引导文件以及保护 MCP 服务器——你可以在利用 AI 智能体强大能力的同时，保持强大的安全态势。

请记住：智能体是放大你能力的工具，但安全仍然是你的责任。信任但验证，使用纵深防御，并始终在开发工作流中优先考虑安全性。

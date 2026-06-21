| name | description |
|------|-------------|
| cloud-infrastructure-security | 在云平台部署、基础设施配置、IAM 策略管理、日志/监控设置、CI/CD 管道实施时请使用此技能。它提供遵循最佳实践的云安全清单。 |

# 云与基础设施安全技能

此技能确保云基础设施、CI/CD 管道和部署配置遵循安全最佳实践并符合行业标准。

## 启用时机

- 将应用程序部署到云平台（AWS、Vercel、Railway、Cloudflare）时
- 配置 IAM 角色和权限时
- 设置 CI/CD 管道时
- 实施基础设施即代码（Infrastructure as Code，Terraform、CloudFormation）时
- 配置日志记录和监控时
- 在云环境中管理机密（Secret）时
- 设置 CDN 和边缘安全时
- 实施灾难恢复和备份策略时

## 云安全清单

### 1. IAM 与访问控制

#### 最小权限原则

```yaml
# PASS: CORRECT: Minimal permissions
iam_role:
  permissions:
    - s3:GetObject  # Only read access
    - s3:ListBucket
  resources:
    - arn:aws:s3:::my-bucket/*  # Specific bucket only

# FAIL: WRONG: Overly broad permissions
iam_role:
  permissions:
    - s3:*  # All S3 actions
  resources:
    - "*"  # All resources
```

#### 多因素认证（MFA, Multi-Factor Authentication）

```bash
# ALWAYS enable MFA for root/admin accounts
aws iam enable-mfa-device \
  --user-name admin \
  --serial-number arn:aws:iam::123456789:mfa/admin \
  --authentication-code1 123456 \
  --authentication-code2 789012
```

#### 确认步骤

- [ ] 生产环境中不使用根账户
- [ ] 所有特权账户已启用 MFA
- [ ] 服务账户使用角色而非长期凭证
- [ ] IAM 策略遵循最小权限原则
- [ ] 定期进行访问审查
- [ ] 轮换或移除未使用的凭证

### 2. 机密管理（Secrets Management）

#### 云机密管理器（Cloud Secrets Manager）

```typescript
// PASS: CORRECT: Use cloud secrets manager
import { SecretsManager } from '@aws-sdk/client-secrets-manager';

const client = new SecretsManager({ region: 'us-east-1' });
const secret = await client.getSecretValue({ SecretId: 'prod/api-key' });
const apiKey = JSON.parse(secret.SecretString).key;

// FAIL: WRONG: Hardcoded or in environment variables only
const apiKey = process.env.API_KEY; // Not rotated, not audited
```

#### 机密轮换

```bash
# Set up automatic rotation for database credentials
aws secretsmanager rotate-secret \
  --secret-id prod/db-password \
  --rotation-lambda-arn arn:aws:lambda:region:account:function:rotate \
  --rotation-rules AutomaticallyAfterDays=30
```

#### 确认步骤

- [ ] 所有机密已存储在云机密管理器中（AWS Secrets Manager、Vercel Secrets）
- [ ] 数据库凭证已启用自动轮换
- [ ] API 密钥至少每季度轮换一次
- [ ] 代码、日志和错误消息中不包含机密信息
- [ ] 已启用对机密访问的审计日志记录

### 3. 网络安全

#### VPC（Virtual Private Cloud，虚拟私有云）与防火墙配置

```terraform
# PASS: CORRECT: Restricted security group
resource "aws_security_group" "app" {
  name = "app-sg"

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/16"]  # Internal VPC only
  }

  egress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]  # Only HTTPS outbound
  }
}

# FAIL: WRONG: Open to the internet
resource "aws_security_group" "bad" {
  ingress {
    from_port   = 0
    to_port     = 65535
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]  # All ports, all IPs!
  }
}
```

#### 确认步骤

- [ ] 数据库不可公开访问
- [ ] SSH/RDP 端口仅限制到 VPN 或堡垒机（Bastion）
- [ ] 安全组遵循最小权限原则
- [ ] 已配置网络 ACL（Network Access Control List，网络访问控制列表）
- [ ] 已启用 VPC 流日志（Flow Logs）

### 4. 日志记录与监控

#### CloudWatch/日志配置

```typescript
// PASS: CORRECT: Comprehensive logging
import { CloudWatchLogsClient, CreateLogStreamCommand } from '@aws-sdk/client-cloudwatch-logs';

const logSecurityEvent = async (event: SecurityEvent) => {
  await cloudwatch.putLogEvents({
    logGroupName: '/aws/security/events',
    logStreamName: 'authentication',
    logEvents: [{
      timestamp: Date.now(),
      message: JSON.stringify({
        type: event.type,
        userId: event.userId,
        ip: event.ip,
        result: event.result,
        // Never log sensitive data
      })
    }]
  });
};
```

#### 确认步骤

- [ ] 所有服务已启用 CloudWatch/日志记录
- [ ] 已记录失败的认证尝试
- [ ] 管理员操作已被审计
- [ ] 已配置日志保留期限（为满足合规要求至少 90 天）
- [ ] 已配置可疑活动告警
- [ ] 日志已集中管理并具备防篡改能力

### 5. CI/CD 管道安全

#### 安全管道配置

```yaml
# PASS: CORRECT: Secure GitHub Actions workflow
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read  # Minimal permissions

    steps:
      - uses: actions/checkout@v4

      # Scan for secrets
      - name: Secret scanning
        uses: trufflesecurity/trufflehog@6c05c4a00b91aa542267d8e32a8254774799d68d

      # Dependency audit
      - name: Audit dependencies
        run: npm audit --audit-level=high

      # Use OIDC, not long-lived tokens
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789:role/GitHubActionsRole
          aws-region: us-east-1
```

#### 供应链安全

```json
// package.json - Use lock files and integrity checks
{
  "scripts": {
    "deps:install": "npm ci",  // Use ci for reproducible builds
    "audit": "npm audit --audit-level=moderate",
    "check": "npm outdated"
  }
}
```

#### 确认步骤

- [ ] 使用 OIDC（OpenID Connect）而非长期凭证
- [ ] 管道中已配置机密扫描
- [ ] 已进行依赖项漏洞扫描
- [ ] 已进行容器镜像扫描（如适用）
- [ ] 已应用分支保护规则
- [ ] 合并前必须进行代码审查
- [ ] 已强制要求签名提交

### 6. Cloudflare 与 CDN 安全

#### Cloudflare 安全配置

```typescript
// PASS: CORRECT: Cloudflare Workers with security headers
export default {
  async fetch(request: Request): Promise<Response> {
    const response = await fetch(request);

    // Add security headers
    const headers = new Headers(response.headers);
    headers.set('X-Frame-Options', 'DENY');
    headers.set('X-Content-Type-Options', 'nosniff');
    headers.set('Referrer-Policy', 'strict-origin-when-cross-origin');
    headers.set('Permissions-Policy', 'geolocation=(), microphone=()');

    return new Response(response.body, {
      status: response.status,
      headers
    });
  }
};
```

#### WAF 规则（Web Application Firewall，Web 应用防火墙）

```bash
# Enable Cloudflare WAF managed rules
# - OWASP Core Ruleset
# - Cloudflare Managed Ruleset
# - Rate limiting rules
# - Bot protection
```

#### 确认步骤

- [ ] 已启用 WAF（OWASP 规则集）
- [ ] 已配置速率限制（Rate Limiting）
- [ ] 已启用机器人保护（Bot Protection）
- [ ] 已启用 DDoS（分布式拒绝服务）防护
- [ ] 已配置安全标头（Security Headers）
- [ ] 已启用 SSL/TLS 严格模式

### 7. 备份与灾难恢复

#### 自动备份

```terraform
# PASS: CORRECT: Automated RDS backups
resource "aws_db_instance" "main" {
  allocated_storage     = 20
  engine               = "postgres"

  backup_retention_period = 30  # 30 days retention
  backup_window          = "03:00-04:00"
  maintenance_window     = "mon:04:00-mon:05:00"

  enabled_cloudwatch_logs_exports = ["postgresql"]

  deletion_protection = true  # Prevent accidental deletion
}
```

#### 确认步骤

- [ ] 已配置自动每日备份
- [ ] 备份保留期限满足合规要求
- [ ] 已启用时间点恢复（Point-in-Time Recovery）
- [ ] 每季度进行备份恢复测试
- [ ] 已编写灾难恢复计划文档
- [ ] 已定义并测试 RPO（Recovery Point Objective，恢复点目标）和 RTO（Recovery Time Objective，恢复时间目标）

## 部署前云安全清单

所有生产环境云部署之前：

- [ ] **IAM**：不使用根账户、启用 MFA、遵循最小权限策略
- [ ] **机密（Secrets）**：所有机密已存储在云机密管理器中并配置轮换
- [ ] **网络**：安全组已限制、无公开数据库
- [ ] **日志记录**：CloudWatch/日志记录已启用并配置保留期限
- [ ] **监控**：已配置异常行为告警
- [ ] **CI/CD**：OIDC 认证、机密扫描、依赖项审计
- [ ] **CDN/WAF**：已启用 Cloudflare WAF（OWASP 规则集）
- [ ] **加密**：传输中和静态数据均已加密
- [ ] **备份**：自动备份并经过恢复测试
- [ ] **合规性**：满足 GDPR/HIPAA 要求（如适用）
- [ ] **文档**：基础设施已文档化、已编写运行手册
- [ ] **事件响应**：已制定安全事件响应计划

## 常见的云安全错误配置

### S3 存储桶暴露

```bash
# FAIL: WRONG: Public bucket
aws s3api put-bucket-acl --bucket my-bucket --acl public-read

# PASS: CORRECT: Private bucket with specific access
aws s3api put-bucket-acl --bucket my-bucket --acl private
aws s3api put-bucket-policy --bucket my-bucket --policy file://policy.json
```

### RDS 公开访问

```terraform
# FAIL: WRONG
resource "aws_db_instance" "bad" {
  publicly_accessible = true  # NEVER do this!
}

# PASS: CORRECT
resource "aws_db_instance" "good" {
  publicly_accessible = false
  vpc_security_group_ids = [aws_security_group.db.id]
}
```

## 参考资料

- [AWS Security Best Practices](https://aws.amazon.com/security/best-practices/)
- [CIS AWS Foundations Benchmark](https://www.cisecurity.org/benchmark/amazon_web_services)
- [Cloudflare Security Documentation](https://developers.cloudflare.com/security/)
- [OWASP Cloud Security](https://owasp.org/www-project-cloud-security/)
- [Terraform Security Best Practices](https://www.terraform.io/docs/cloud/guides/recommended-practices/)

**请记住**：云错误配置是数据泄露的主要原因。一个暴露的 S3 存储桶或过度宽松的 IAM 策略就可能危及整个基础设施。始终遵循最小权限原则和纵深防御策略。

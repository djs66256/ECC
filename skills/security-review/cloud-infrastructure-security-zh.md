name | description
|------|-------------|
| cloud-infrastructure-security | 在部署到云平台、配置基础设施、管理 IAM 策略、设置日志记录/监控或实施 CI/CD 流水线时使用此技能。提供遵循最佳实践的云安全清单。 |

# 云端与基础设施安全技能 (Cloud & Infrastructure Security Skill)

本技能确保云基础设施、CI/CD 流水线和部署配置遵循安全最佳实践并符合行业标准。

## 何时激活 (When to Activate)

- 将应用部署到云平台 (AWS, Vercel, Railway, Cloudflare)
- 配置 IAM 角色和权限
- 设置 CI/CD 流水线
- 实施基础设施即代码 (Terraform, CloudFormation)
- 配置日志记录和监控
- 在云环境中管理密钥
- 设置 CDN 和边缘安全
- 实施灾难恢复和备份策略

## 云安全清单 (Cloud Security Checklist)

### 1. IAM 与访问控制 (IAM & Access Control)

#### 最小权限原则 (Principle of Least Privilege)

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

#### 多因素认证 (Multi-Factor Authentication, MFA)

```bash
# ALWAYS enable MFA for root/admin accounts
aws iam enable-mfa-device \
  --user-name admin \
  --serial-number arn:aws:iam::123456789:mfa/admin \
  --authentication-code1 123456 \
  --authentication-code2 789012
```

#### 验证步骤 (Verification Steps)

- [ ] 生产环境中不使用 root 账户
- [ ] 所有特权账户已启用 MFA
- [ ] 服务账户使用角色，而非长期凭证
- [ ] IAM 策略遵循最小权限原则
- [ ] 定期进行访问审查
- [ ] 轮换或删除未使用的凭证

### 2. 密钥管理 (Secrets Management)

#### 云密钥管理器 (Cloud Secrets Managers)

```typescript
// PASS: CORRECT: Use cloud secrets manager
import { SecretsManager } from '@aws-sdk/client-secrets-manager';

const client = new SecretsManager({ region: 'us-east-1' });
const secret = await client.getSecretValue({ SecretId: 'prod/api-key' });
const apiKey = JSON.parse(secret.SecretString).key;

// FAIL: WRONG: Hardcoded or in environment variables only
const apiKey = process.env.API_KEY; // Not rotated, not audited
```

#### 密钥轮换 (Secrets Rotation)

```bash
# Set up automatic rotation for database credentials
aws secretsmanager rotate-secret \
  --secret-id prod/db-password \
  --rotation-lambda-arn arn:aws:lambda:region:account:function:rotate \
  --rotation-rules AutomaticallyAfterDays=30
```

#### 验证步骤 (Verification Steps)

- [ ] 所有密钥存储在云密钥管理器 (AWS Secrets Manager, Vercel Secrets)
- [ ] 为数据库凭证启用自动轮换
- [ ] API 密钥至少每季度轮换一次
- [ ] 代码、日志或错误消息中不包含密钥
- [ ] 为密钥访问启用审计日志

### 3. 网络安全 (Network Security)

#### VPC 与防火墙配置 (VPC and Firewall Configuration)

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

#### 验证步骤 (Verification Steps)

- [ ] 数据库不可公开访问
- [ ] SSH/RDP 端口仅限 VPN 或堡垒机访问
- [ ] 安全组遵循最小权限原则
- [ ] 已配置网络 ACL
- [ ] 已启用 VPC 流日志

### 4. 日志记录与监控 (Logging & Monitoring)

#### CloudWatch/日志配置 (CloudWatch/Logging Configuration)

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

#### 验证步骤 (Verification Steps)

- [ ] 为所有服务启用 CloudWatch/日志记录
- [ ] 记录失败的认证尝试
- [ ] 审计管理员操作
- [ ] 配置日志保留期（合规要求 90 天以上）
- [ ] 为可疑活动配置告警
- [ ] 日志集中化且防篡改

### 5. CI/CD 流水线安全 (CI/CD Pipeline Security)

#### 安全流水线配置 (Secure Pipeline Configuration)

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
        uses: trufflesecurity/trufflehog@main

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

#### 供应链安全 (Supply Chain Security)

```json
// package.json - Use lock files and integrity checks
{
  "scripts": {
    "install": "npm ci",  // Use ci for reproducible builds
    "audit": "npm audit --audit-level=moderate",
    "check": "npm outdated"
  }
}
```

#### 验证步骤 (Verification Steps)

- [ ] 使用 OIDC 而非长期凭证
- [ ] 流水线中包含密钥扫描
- [ ] 依赖项漏洞扫描
- [ ] 容器镜像扫描（如适用）
- [ ] 实施分支保护规则
- [ ] 合并前需要进行代码审查
- [ ] 强制要求签名提交

### 6. Cloudflare 与 CDN 安全 (Cloudflare & CDN Security)

#### Cloudflare 安全配置 (Cloudflare Security Configuration)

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

#### WAF 规则 (WAF Rules)

```bash
# Enable Cloudflare WAF managed rules
# - OWASP Core Ruleset
# - Cloudflare Managed Ruleset
# - Rate limiting rules
# - Bot protection
```

#### 验证步骤 (Verification Steps)

- [ ] 启用含 OWASP 规则的 WAF
- [ ] 配置速率限制
- [ ] 启用机器人保护
- [ ] 启用 DDoS 防护
- [ ] 配置安全标头
- [ ] 启用 SSL/TLS 严格模式

### 7. 备份与灾难恢复 (Backup & Disaster Recovery)

#### 自动备份 (Automated Backups)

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

#### 验证步骤 (Verification Steps)

- [ ] 配置每日自动备份
- [ ] 备份保留期满足合规要求
- [ ] 启用时间点恢复
- [ ] 每季度执行备份恢复测试
- [ ] 制定灾难恢复计划文档
- [ ] 定义并测试恢复点目标 (RPO) 和恢复时间目标 (RTO)

## 部署前云安全清单 (Pre-Deployment Cloud Security Checklist)

在**任何**生产环境云部署之前：

- [ ] **IAM**：不使用 root 账户、启用 MFA、最小权限策略
- [ ] **密钥 (Secrets)**：所有密钥存储在云密钥管理器中并启用轮换
- [ ] **网络 (Network)**：安全组受限、数据库不公开
- [ ] **日志记录 (Logging)**：启用 CloudWatch/日志记录并配置保留期
- [ ] **监控 (Monitoring)**：为异常行为配置告警
- [ ] **CI/CD**：OIDC 认证、密钥扫描、依赖项审计
- [ ] **CDN/WAF**：启用含 OWASP 规则的 Cloudflare WAF
- [ ] **加密 (Encryption)**：数据传输和存储均加密
- [ ] **备份 (Backups)**：自动备份并测试恢复
- [ ] **合规 (Compliance)**：满足 GDPR/HIPAA 要求（如适用）
- [ ] **文档 (Documentation)**：基础设施文档化、创建运行手册
- [ ] **事件响应 (Incident Response)**：制定安全事件响应计划

## 常见云安全配置错误 (Common Cloud Security Misconfigurations)

### S3 存储桶暴露 (S3 Bucket Exposure)

```bash
# FAIL: WRONG: Public bucket
aws s3api put-bucket-acl --bucket my-bucket --acl public-read

# PASS: CORRECT: Private bucket with specific access
aws s3api put-bucket-acl --bucket my-bucket --acl private
aws s3api put-bucket-policy --bucket my-bucket --policy file://policy.json
```

### RDS 公开访问 (RDS Public Access)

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

## 参考资料 (Resources)

- [AWS 安全最佳实践 (AWS Security Best Practices)](https://aws.amazon.com/security/best-practices/)
- [CIS AWS 基础基准 (CIS AWS Foundations Benchmark)](https://www.cisecurity.org/benchmark/amazon_web_services)
- [Cloudflare 安全文档 (Cloudflare Security Documentation)](https://developers.cloudflare.com/security/)
- [OWASP 云安全 (OWASP Cloud Security)](https://owasp.org/www-project-cloud-security/)
- [Terraform 安全最佳实践 (Terraform Security Best Practices)](https://www.terraform.io/docs/cloud/guides/recommended-practices/)

**请记住**：云配置错误是数据泄露的主要原因。一个暴露的 S3 存储桶或过度宽松的 IAM 策略就可能导致整个基础设施受损。请始终遵循最小权限原则和纵深防御策略。

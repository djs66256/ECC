| name | description |
|------|-------------|
| cloud-infrastructure-security | 在部署到云平台、配置基础设施、管理 IAM 策略、设置日志记录/监控、实施 CI/CD 流水线时使用此技能。提供符合最佳实践的云安全清单。 |

# 云与基础设施安全技能

此技能确保云基础设施、CI/CD 流水线和部署配置遵循安全最佳实践，并符合行业标准。

## 启用时机

- 将应用程序部署到云平台（AWS、Vercel、Railway、Cloudflare）
- 配置 IAM 角色与权限
- 设置 CI/CD 流水线
- 将基础设施作为代码实现（Terraform、CloudFormation）
- 配置日志记录与监控
- 管理云环境中的机密
- 配置 CDN 与边缘安全
- 实施灾难恢复与备份策略

## 云安全清单

### 1. IAM 与访问控制

#### 最小权限原则

```yaml
# PASS: 正确：最小权限
iam_role:
  permissions:
    - s3:GetObject  # 仅读取访问
    - s3:ListBucket
  resources:
    - arn:aws:s3:::my-bucket/*  # 仅特定存储桶

# FAIL: 错误：权限过于宽泛
iam_role:
  permissions:
    - s3:*  # 所有 S3 操作
  resources:
    - "*"  # 所有资源
```

#### 多因素认证 (MFA, Multi-Factor Authentication)

```bash
# 始终为 root/管理员账户启用 MFA
aws iam enable-mfa-device \
  --user-name admin \
  --serial-number arn:aws:iam::123456789:mfa/admin \
  --authentication-code1 123456 \
  --authentication-code2 789012
```

#### 验证步骤

- [ ] 不在生产环境中使用 root 账户
- [ ] 为所有特权账户启用 MFA
- [ ] 服务账户使用角色而非长期凭证
- [ ] IAM 策略遵循最小权限原则
- [ ] 定期进行访问审查
- [ ] 轮换或删除未使用的凭证

### 2. 机密管理 (Secrets Management)

#### 云机密管理器

```typescript
// PASS: 正确：使用云机密管理器
import { SecretsManager } from '@aws-sdk/client-secrets-manager';

const client = new SecretsManager({ region: 'us-east-1' });
const secret = await client.getSecretValue({ SecretId: 'prod/api-key' });
const apiKey = JSON.parse(secret.SecretString).key;

// FAIL: 错误：硬编码或仅使用环境变量
const apiKey = process.env.API_KEY; // 无法轮换，无法审计
```

#### 机密轮换 (Secret Rotation)

```bash
# 设置数据库凭证自动轮换
aws secretsmanager rotate-secret \
  --secret-id prod/db-password \
  --rotation-lambda-arn arn:aws:lambda:region:account:function:rotate \
  --rotation-rules AutomaticallyAfterDays=30
```

#### 验证步骤

- [ ] 将所有机密存储在云机密管理器中（AWS Secrets Manager、Vercel Secrets）
- [ ] 启用数据库凭证自动轮换
- [ ] API 密钥至少每季度轮换一次
- [ ] 代码、日志、错误消息中不包含机密
- [ ] 启用机密访问的审计日志

### 3. 网络安全

#### VPC 与防火墙配置

```terraform
# PASS: 正确：受限的安全组
resource "aws_security_group" "app" {
  name = "app-sg"

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["10.0.0.0/16"]  # 仅内部 VPC
  }

  egress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]  # 仅 HTTPS 出站
  }
}

# FAIL: 错误：暴露在互联网上
resource "aws_security_group" "bad" {
  ingress {
    from_port   = 0
    to_port     = 65535
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]  # 所有端口、所有 IP！
  }
}
```

#### 验证步骤

- [ ] 数据库不可公开访问
- [ ] SSH/RDP 端口仅限 VPN/bastion（堡垒机）
- [ ] 安全组遵循最小权限原则
- [ ] 配置网络 ACL
- [ ] 启用 VPC 流日志 (Flow Logs)

### 4. 日志记录与监控

#### CloudWatch/日志配置

```typescript
// PASS: 正确：全面日志记录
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
        // 不在日志中记录敏感数据
      })
    }]
  });
};
```

#### 验证步骤

- [ ] 为所有服务启用 CloudWatch/日志记录
- [ ] 记录失败的认证尝试
- [ ] 审计管理员操作
- [ ] 设置日志保留期限（合规要求 90 天以上）
- [ ] 设置可疑活动的警报
- [ ] 集中管理日志并防止篡改

### 5. CI/CD 流水线安全

#### 安全流水线配置

```yaml
# PASS: 正确：安全的 GitHub Actions 工作流
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read  # 最小权限

    steps:
      - uses: actions/checkout@v4

      # 扫描机密
      - name: Secret scanning
        uses: trufflesecurity/trufflehog@main

      # 依赖审计
      - name: Audit dependencies
        run: npm audit --audit-level=high

      # 使用 OIDC 而非长期令牌
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789:role/GitHubActionsRole
          aws-region: us-east-1
```

#### 供应链安全 (Supply Chain Security)

```json
// package.json - 使用锁文件与完整性检查
{
  "scripts": {
    "install": "npm ci",  // 使用 ci 实现可重现构建
    "audit": "npm audit --audit-level=moderate",
    "check": "npm outdated"
  }
}
```

#### 验证步骤

- [ ] 使用 OIDC 而非长期凭证
- [ ] 在流水线中扫描机密
- [ ] 扫描依赖项漏洞
- [ ] 扫描容器镜像（如适用）
- [ ] 强制执行分支保护规则
- [ ] 合并前需要代码审查
- [ ] 强制执行签名提交

### 6. Cloudflare 与 CDN 安全

#### Cloudflare 安全设置

```typescript
// PASS: 正确：带安全标头的 Cloudflare Workers
export default {
  async fetch(request: Request): Promise<Response> {
    const response = await fetch(request);

    // 添加安全标头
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

#### WAF 规则

```bash
# 启用 Cloudflare WAF 管理规则
# - OWASP Core Ruleset
# - Cloudflare Managed Ruleset
# - 速率限制规则
# - 机器人保护
```

#### 验证步骤

- [ ] 启用带有 OWASP 规则的 WAF
- [ ] 配置速率限制
- [ ] 启用机器人保护
- [ ] 启用 DDoS 保护
- [ ] 配置安全标头
- [ ] 启用 SSL/TLS 严格模式

### 7. 备份与灾难恢复

#### 自动备份

```terraform
# PASS: 正确：自动 RDS 备份
resource "aws_db_instance" "main" {
  allocated_storage     = 20
  engine               = "postgres"

  backup_retention_period = 30  # 保留 30 天
  backup_window          = "03:00-04:00"
  maintenance_window     = "mon:04:00-mon:05:00"

  enabled_cloudwatch_logs_exports = ["postgresql"]

  deletion_protection = true  # 防止意外删除
}
```

#### 验证步骤

- [ ] 配置自动每日备份
- [ ] 备份保留满足合规要求
- [ ] 启用时间点恢复 (Point-in-Time Recovery)
- [ ] 每季度进行备份恢复测试
- [ ] 文档化灾难恢复计划
- [ ] 定义并测试 RPO（恢复点目标）和 RTO（恢复时间目标）

## 部署前云安全清单

所有生产环境云部署前：

- [ ] **IAM**：不使用 root 账户、启用 MFA、最小权限策略
- [ ] **机密**：所有机密存储到支持轮换的云机密管理器中
- [ ] **网络**：限制安全组、无公开数据库
- [ ] **日志记录**：启用带保留期限的 CloudWatch/日志
- [ ] **监控**：设置异常警报
- [ ] **CI/CD**：OIDC 认证、机密扫描、依赖审计
- [ ] **CDN/WAF**：启用带 OWASP 规则的 Cloudflare WAF
- [ ] **加密**：加密静态和传输中的数据
- [ ] **备份**：自动备份并测试恢复
- [ ] **合规**：满足 GDPR/HIPAA 要求（如适用）
- [ ] **文档**：文档化基础设施、创建 runbook（操作手册）
- [ ] **事件响应**：制定安全事件响应计划

## 常见云安全配置错误

### S3 存储桶暴露

```bash
# FAIL: 错误：公开存储桶
aws s3api put-bucket-acl --bucket my-bucket --acl public-read

# PASS: 正确：带特定访问权限的私有存储桶
aws s3api put-bucket-acl --bucket my-bucket --acl private
aws s3api put-bucket-policy --bucket my-bucket --policy file://policy.json
```

### RDS 公开访问

```terraform
# FAIL: 错误
resource "aws_db_instance" "bad" {
  publicly_accessible = true  # 绝对不要这样做！
}

# PASS: 正确
resource "aws_db_instance" "good" {
  publicly_accessible = false
  vpc_security_group_ids = [aws_security_group.db.id]
}
```

## 资源

- [AWS Security Best Practices](https://aws.amazon.com/security/best-practices/)
- [CIS AWS Foundations Benchmark](https://www.cisecurity.org/benchmark/amazon_web_services)
- [Cloudflare Security Documentation](https://developers.cloudflare.com/security/)
- [OWASP Cloud Security](https://owasp.org/www-project-cloud-security/)
- [Terraform Security Best Practices](https://www.terraform.io/docs/cloud/guides/recommended-practices/)

**请记住**：云配置错误是数据泄露的主要原因。一个暴露的 S3 存储桶或过于宽松的 IAM 策略可能危及整个基础设施。始终遵循最小权限原则和纵深防御策略。

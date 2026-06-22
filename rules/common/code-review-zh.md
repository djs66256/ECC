# 代码审查标准

## 目的

代码审查（Code Review）确保代码在合并前的质量、安全性和可维护性。本规则定义了何时以及如何进行代码审查。

## 何时审查

**必须审查的触发条件：**

- 编写或修改代码后
- 在提交到共享分支之前
- 当安全敏感代码发生变更时（认证、支付、用户数据）
- 当架构变更时
- 在合并拉取请求（Pull Request）之前

**审查前的要求：**

在请求审查之前，确保：

- 所有自动化检查（CI/CD）均已通过
- 合并冲突已解决
- 分支已与目标分支保持同步

## 审查检查清单

在标记代码完成之前：

- [ ] 代码可读性好且命名规范
- [ ] 函数职责单一（少于 50 行）
- [ ] 文件内聚性强（少于 800 行）
- [ ] 无深层嵌套（不超过 4 层）
- [ ] 错误已显式处理
- [ ] 无硬编码的密钥或凭证
- [ ] 无 console.log 或调试语句
- [ ] 新功能有相应测试
- [ ] 测试覆盖率至少达到 80%

## 安全审查触发条件

**遇到以下情况时，停止并使用安全审查（security-reviewer）代理：**

- 身份验证或授权代码
- 用户输入处理
- 数据库查询
- 文件系统操作
- 外部 API 调用
- 加密操作
- 支付或金融相关代码

## 审查严重级别

| 级别 | 含义 | 操作 |
|-------|---------|--------|
| CRITICAL | 安全漏洞或数据丢失风险 | **BLOCK（阻止）** - 合并前必须修复 |
| HIGH | 错误或重大质量问题 | **WARN（警告）** - 建议在合并前修复 |
| MEDIUM | 可维护性问题 | **INFO（提示）** - 考虑修复 |
| LOW | 风格或次要建议 | **NOTE（注意）** - 可选 |

## 代理使用

使用以下代理进行代码审查：

| 代理 | 用途 |
|-------|---------|
| **code-reviewer** | 通用代码质量、模式、最佳实践 |
| **security-reviewer** | 安全漏洞、OWASP Top 10 |
| **typescript-reviewer** | TypeScript/JavaScript 相关问题 |
| **python-reviewer** | Python 相关问题 |
| **go-reviewer** | Go 相关问题 |
| **rust-reviewer** | Rust 相关问题 |

## 审查工作流

```
1. Run git diff to understand changes
2. Check security checklist first
3. Review code quality checklist
4. Run relevant tests
5. Verify coverage >= 80%
6. Use appropriate agent for detailed review
```

## 需关注的常见问题

### 安全

- 硬编码凭证（API 密钥、密码、令牌）
- SQL 注入（查询中的字符串拼接）
- XSS 漏洞（未转义的用户输入）
- 路径遍历（未经清理的文件路径）
- CSRF 防护缺失
- 身份验证绕过

### 代码质量

- 大函数（超过 50 行）——拆分为更小的函数
- 大文件（超过 800 行）——提取为模块
- 深层嵌套（超过 4 层）——使用提前返回
- 缺失错误处理——显式处理错误
- 可变模式——优先使用不可变操作
- 缺少测试——补充测试覆盖

### 性能

- N+1 查询——使用 JOIN 或批处理
- 缺少分页——为查询添加 LIMIT
- 无界查询——添加约束条件
- 缺少缓存——缓存开销大的操作

## 批准标准

- **批准（Approve）**：无 CRITICAL 或 HIGH 级别问题
- **警告（Warning）**：仅有 HIGH 级别问题（谨慎合并）
- **阻止（Block）**：发现 CRITICAL 级别问题

## 与其他规则的集成

本规则与以下规则配合使用：

- [testing.md](testing.md) ——测试覆盖率要求
- [security.md](security.md) ——安全检查清单
- [git-workflow.md](git-workflow.md) ——提交标准
- [agents.md](agents.md) ——代理委派

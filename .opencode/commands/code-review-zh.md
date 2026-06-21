---
description: 审查代码的质量、安全性和可维护性 (Review code for quality, security, and maintainability)
agent: everything-claude-code:code-reviewer
subtask: true
translated_from: code-review.md
translated_at: 2026-06-21
---

# 代码审查命令 (Code Review Command)

审查代码变更的质量、安全性和可维护性：$ARGUMENTS

## 你的任务

1. **获取变更文件**：运行 `git diff --name-only HEAD`
2. **分析每个文件**中的问题
3. **生成结构化报告**
4. **提供可操作的建议**

## 检查类别

### 安全问题（严重）(Security Issues — CRITICAL)

- [ ] 硬编码的凭证、API 密钥、令牌 (Hardcoded credentials, API keys, tokens)
- [ ] SQL 注入漏洞 (SQL injection vulnerabilities)
- [ ] XSS 漏洞 (XSS vulnerabilities)
- [ ] 缺少输入验证 (Missing input validation)
- [ ] 不安全的依赖 (Insecure dependencies)
- [ ] 路径遍历风险 (Path traversal risks)
- [ ] 认证/授权缺陷 (Authentication/authorization flaws)

### 代码质量（高）(Code Quality — HIGH)

- [ ] 函数超过 50 行 (Functions > 50 lines)
- [ ] 文件超过 800 行 (Files > 800 lines)
- [ ] 嵌套深度超过 4 层 (Nesting depth > 4 levels)
- [ ] 缺少错误处理 (Missing error handling)
- [ ] console.log 语句 (console.log statements)
- [ ] TODO/FIXME 注释 (TODO/FIXME comments)
- [ ] 公共 API 缺少 JSDoc (Missing JSDoc for public APIs)

### 最佳实践（中）(Best Practices — MEDIUM)

- [ ] 变异模式（改用不可变）(Mutation patterns — use immutable instead)
- [ ] 不必要的复杂度 (Unnecessary complexity)
- [ ] 新代码缺少测试 (Missing tests for new code)
- [ ] 可访问性问题（a11y）(Accessibility issues — a11y)
- [ ] 性能问题 (Performance concerns)

### 风格（低）(Style — LOW)

- [ ] 不一致的命名 (Inconsistent naming)
- [ ] 缺少类型注解 (Missing type annotations)
- [ ] 格式问题 (Formatting issues)

## 报告格式

对每个发现的问题：

```
**[SEVERITY]** file.ts:123
Issue: [Description]
Fix: [How to fix]
```

## 决策

- **严重或高优先级问题（CRITICAL 或 HIGH）**：阻止提交，要求修复
- **中等问题（MEDIUM）**：建议在合并前修复
- **低等问题（LOW）**：可选的改进

---

**重要**：切勿批准存在安全漏洞的代码！

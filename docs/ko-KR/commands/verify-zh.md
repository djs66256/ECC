---
translated_from: verify.md
translated_at: 2026-06-21
---

# 验证命令 (verify)

对当前代码库状态执行全面的验证。

## 使用说明

请严格按照以下顺序执行验证：

1. **构建检查**
   - 执行本项目的构建命令
   - 如果失败，报告错误并中止

2. **类型检查**
   - 运行 TypeScript/类型检查器
   - 按 文件:行号 格式报告所有错误

3. **代码检查**
   - 运行 linter（代码检查工具）
   - 报告警告和错误

4. **运行测试**
   - 执行所有测试
   - 报告通过/失败数量
   - 报告覆盖率百分比

5. **密钥扫描**
   - 在源文件中搜索 API 密钥、令牌、机密值等模式
   - 报告发现位置

6. **Console.log 审计**
   - 在源文件中搜索 console.log
   - 报告位置

7. **Git 状态**
   - 显示未提交的变更
   - 显示自上次提交以来修改的文件

## 输出

生成简洁的验证报告：

```
VERIFICATION: [PASS/FAIL]

Build:    [OK/FAIL]
Types:    [OK/X errors]
Lint:     [OK/X issues]
Tests:    [X/Y passed, Z% coverage]
Secrets:  [OK/X found]
Logs:     [OK/X console.logs]

Ready for PR: [YES/NO]
```

如果有致命问题，请列出并附带修改建议。

## 参数

$ARGUMENTS:
- `quick` - 仅构建 + 类型检查
- `full` - 所有检查（默认值）
- `pre-commit` - 与提交相关的检查
- `pre-pr` - 全面检查 + 安全扫描

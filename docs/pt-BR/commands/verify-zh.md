# Verification 命令

对代码库当前状态运行全面检查。

## 说明

按以下确切顺序执行检查：

1. **Build Check**
   - 运行此项目的构建命令
   - 如果失败，报告错误并停止

2. **Type Check**
   - 运行 TypeScript/类型检查器
   - 报告所有错误及其 file:line

3. **Lint Check**
   - 运行 linter
   - 报告警告和错误

4. **Test Suite**
   - 运行所有测试
   - 报告通过/失败计数
   - 报告覆盖率百分比

5. **Console.log Audit**
   - 在源代码文件中搜索 console.log
   - 报告位置

6. **Git Status**
   - 显示未提交的更改
   - 显示自上次提交以来修改的文件

## 输出

生成简洁的检查报告：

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

如果存在严重问题，请列出问题并附带修正建议。

## 参数

$ARGUMENTS 可以是：
- `quick` - 仅构建 + 类型检查
- `full` - 所有检查（默认）
- `pre-commit` - 与提交相关的检查
- `pre-pr` - 完整检查外加安全扫描

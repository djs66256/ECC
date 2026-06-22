# 验证命令 (Verification Komutu)

对当前代码库状态运行全面验证。

## 指令 (Talimatlar)

严格按照此顺序执行验证：

1. **构建检查 (Build Kontrolu)**
   - 运行此项目的构建命令
   - 如果失败，报告错误并停止

2. **类型检查 (Tip Kontrolu)**
   - 运行 TypeScript/类型检查器
   - 以 文件:行 格式报告所有错误

3. **代码检查 (Lint Kontrolu)**
   - 运行代码检查器 (Linter)
   - 报告警告和错误

4. **测试套件 (Test Paketi)**
   - 运行所有测试
   - 报告通过/失败数量
   - 报告覆盖率百分比

5. **Console.log 检查 (Console.log Denetimi)**
   - 在源文件中搜索 console.log
   - 报告位置

6. **Git 状态 (Git Durumu)**
   - 显示未提交的更改
   - 显示自上次提交以来修改的文件

## 输出 (Cikti)

生成摘要验证报告：

```
DOĞRULAMA: [GEÇTİ/BAŞARISIZ]

Build:    [TAMAM/BAŞARISIZ]
Tipler:   [TAMAM/X hata]
Lint:     [TAMAM/X sorun]
Testler:  [X/Y geçti, Z% kapsama]
Gizli:    [TAMAM/X bulundu]
Loglar:   [TAMAM/X console.log]

PR için Hazır: [EVET/HAYIR]
```

如果存在任何关键问题，请列出并附上修复建议。

## 参数 (Argumanlar)

$ARGUMENTS 可以是：
- `quick` - 仅构建 + 类型
- `full` - 所有检查（默认）
- `pre-commit` - 与提交相关的检查
- `pre-pr` - 安全扫描加完整检查

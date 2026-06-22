# Code Review

对未提交更改进行全面的安全与质量审查：

1. 获取变更文件：`git diff --name-only HEAD`

2. 针对每个变更文件，检查以下内容：

**安全漏洞（严重 - KRITIK）：**
- 硬编码的凭据、API 密钥、令牌 (token)
- SQL 注入漏洞
- XSS 漏洞
- 缺少输入验证 (input validation)
- 不安全的依赖项
- 路径遍历 (path traversal) 风险

**代码质量（高 - YÜKSEK）：**
- 超过 50 行的函数
- 超过 800 行的文件
- 超过 4 层的嵌套深度
- 缺少错误处理
- `console.log` 表达式
- TODO/FIXME 注释
- 公共 API 缺少 JSDoc

**最佳实践（中 - ORTA）：**
- 突变模式 (mutation patterns) —— 请使用不可变 (immutable) 方式
- 代码/注释中使用 emoji
- 新代码缺少测试
- 可访问性问题 (accessibility, a11y)

3. 生成包含以下内容的报告：
   - 严重程度：严重 (KRITIK)、高 (YÜKSEK)、中 (ORTA)、低 (DÜŞÜK)
   - 文件位置和行号
   - 问题描述
   - 建议的修复方案

4. 如果发现严重或高等级问题，阻止提交

切勿批准包含安全漏洞的代码！

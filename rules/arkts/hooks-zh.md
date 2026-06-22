---
paths:
  - "**/*.ets"
  - "**/*.ts"
  - "**/module.json5"
  - "**/oh-package.json5"
translated_from: hooks.md
translated_at: 2026-06-22
---

# HarmonyOS / ArkTS 钩子 (Hooks)

> 本文在 [common/hooks.md](../common/hooks.md) 的基础上，增加了 HarmonyOS 专有的构建和验证钩子。

## 构建命令

### HAP 包构建

```bash
# Build HAP package (global hvigor environment)
hvigorw assembleHap -p product=default

# Build with specific module
hvigorw assembleHap -p module=entry -p product=default

# Clean build
hvigorw clean
```

### DevEco Studio 命令行

```bash
# Check project structure
hvigorw --version

# Install dependencies
ohpm install

# Update dependencies
ohpm update
```

## 推荐的 PostToolUse 钩子

### 编辑 .ets/.ts 文件后

运行 hvigor 构建以检查 ArkTS 编译错误：

```json
{
  "type": "PostToolUse",
  "matcher": {
    "tool": ["Edit", "Write"],
    "filePath": ["**/*.ets", "**/*.ts"]
  },
  "hooks": [
    {
      "command": "hvigorw assembleHap -p product=default 2>&1 | tail -20",
      "async": true,
      "timeout": 60000
    }
  ]
}
```

### 编辑 module.json5 后

验证权限和 Ability 声明：

```json
{
  "type": "PostToolUse",
  "matcher": {
    "tool": "Edit",
    "filePath": "**/module.json5"
  },
  "hooks": [
    {
      "command": "echo '[HarmonyOS] module.json5 modified - verify permissions and abilities'",
      "async": false
    }
  ]
}
```

### 编辑 oh-package.json5 后

重新安装依赖：

```json
{
  "type": "PostToolUse",
  "matcher": {
    "tool": "Edit",
    "filePath": "**/oh-package.json5"
  },
  "hooks": [
    {
      "command": "ohpm install 2>&1 | tail -10",
      "async": true,
      "timeout": 30000
    }
  ]
}
```

## PreToolUse 钩子

### V1 装饰器防护

当代码包含 V1 状态管理装饰器时发出警告：

```json
{
  "type": "PreToolUse",
  "matcher": {
    "tool": ["Write", "Edit"],
    "filePath": "**/*.ets"
  },
  "hooks": [
    {
      "command": "echo '[HarmonyOS] Reminder: Use @ComponentV2 / @Local / @Param - V1 decorators (@State, @Prop, @Link) are prohibited'"
    }
  ]
}
```

## 验证清单

每个实现周期结束后，请验证以下内容：

- [ ] `hvigorw assembleHap` 完成无错误
- [ ] 新增或修改的 `.ets` 文件中无 V1 装饰器
- [ ] 新增或修改的文件中无 `@ohos.router` 导入
- [ ] 所有 API 权限已在 `module.json5` 中声明
- [ ] 所有依赖已在 `oh-package.json5` 中列出
- [ ] 资源字符串已添加到所有 i18n 目录
- [ ] 为新的颜色资源提供了深色主题色

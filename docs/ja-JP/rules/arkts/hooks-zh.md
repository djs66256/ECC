---
paths:
  - "**/*.ets"
  - "**/*.ts"
  - "**/module.json5"
  - "**/oh-package.json5"
translated_from: hooks.md
translated_at: 2026-06-21
---

# HarmonyOS / ArkTS 钩子

> 本文通过 HarmonyOS 特有的构建和验证钩子扩展了 [common/hooks.md](../common/hooks.md)。

## 构建命令

### HAP 包构建

```bash
# HAP パッケージをビルドする（グローバル hvigor 環境）
hvigorw assembleHap -p product=default

# 特定のモジュールでビルドする
hvigorw assembleHap -p module=entry -p product=default

# クリーンビルド
hvigorw clean
```

### DevEco Studio CLI

```bash
# プロジェクト構造を確認する
hvigorw --version

# 依存関係をインストールする
ohpm install

# 依存関係を更新する
ohpm update
```

## 推荐的 PostToolUse 钩子

### .ets/.ts 文件编辑后

执行 hvigor 构建以检查 ArkTS 编译错误：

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

### module.json5 编辑后

验证权限和能力声明：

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

### oh-package.json5 编辑后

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

### V1 装饰器守卫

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

## 验证检查清单

每个实现周期后，确认以下事项：

- [ ] `hvigorw assembleHap` 无错误完成
- [ ] 新增或修改的 `.ets` 文件不包含 V1 装饰器
- [ ] 新增或修改的文件没有导入 `@ohos.router`
- [ ] 所有 API 权限已在 `module.json5` 中声明
- [ ] 所有依赖已在 `oh-package.json5` 中列出
- [ ] 资源字符串已添加到所有 i18n 目录
- [ ] 新的颜色资源已提供深色主题颜色

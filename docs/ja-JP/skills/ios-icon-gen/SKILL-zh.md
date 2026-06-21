---
name: ios-icon-gen
description: 从 SF Symbols（Apple 原生 5,000 多个）或 Iconify API（来自 200 多个集合的 275,000 多个开源图标）生成 Xcode 资源目录所需的 PNG 图像集，作为 iOS 应用图标。适用于生成图标、创建图标资源、向资源目录添加图标或搜索 iOS 项目图标时使用。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# iOS Icon Generator

从 2 个来源为 Xcode 资源目录生成 PNG 图标图像集。

## 激活时机

- 为 iOS/macOS Xcode 项目生成图标资源
- 在整个开源集合中搜索图标
- 创建资源目录用的 PNG 图像集（1x、2x、3x）
- 将占位图标替换为生产质量资源
- 匹配 Xcode 项目中现有图标的风格

## 核心原则

### 1. 两个来源，同一输出格式
两个来源均生成相同的 Xcode 兼容图像集。根据需要选择即可。

| 来源 | 图标数量 | 要求 | 最佳用途 |
|--------|----------|------|-----------|
| **Iconify API** | 来自 200 多个集合的 275,000 多个 | 网络连接 | 广泛选择、特定风格、开源图标 |
| **SF Symbols** | 5,000 多个 Apple 符号 | 仅 macOS | Apple 原生风格、离线使用 |

### 2. 始终匹配现有风格
生成前，请检查项目中现有图标的尺寸、颜色和粗细是否一致。

### 3. 输出结构
两种方法都会生成完整的 Xcode 图像集。

```
<output-dir>/<asset-name>.imageset/
  Contents.json
  <asset-name>.png        # 1x（默认 68px）
  <asset-name>@2x.png     # 2x（默认 136px）
  <asset-name>@3x.png     # 3x（默认 204px）
```

## 使用示例

### 步骤 1：确认需求

确定图标需求。图标所代表的内容、偏好的风格、目标颜色和尺寸。

如果项目中已有图标，请检查现有风格。
```bash
# 检查现有图标尺寸
sips -g pixelWidth -g pixelHeight path/to/existing@2x.png
```

### 步骤 2：搜索图标

**Iconify API（推荐用于广泛选择）:**
```bash
# 搜索所有集合
$SKILL_DIR/scripts/iconify_gen.sh search "receipt"

# 在特定集合内搜索
$SKILL_DIR/scripts/iconify_gen.sh search "business card" --prefix mdi

# 列出可用集合
$SKILL_DIR/scripts/iconify_gen.sh collections
```

**SF Symbols（用于 Apple 原生风格）:**
参考 SF Symbols 应用程序或确认常用名称。

| 使用场景 | 符号名称 |
|-------------|-----------|
| 文档 | `doc.text`, `doc.fill` |
| 收据 | `doc.text.below.ecg`, `receipt` |
| 人物 | `person.crop.rectangle`, `person.text.rectangle` |
| 相机 | `camera`, `camera.fill` |
| 扫描 | `doc.viewfinder`, `qrcode.viewfinder` |
| 设置 | `gearshape`, `slider.horizontal.3` |

### 步骤 3：预览（可选）

```bash
# Iconify 预览
$SKILL_DIR/scripts/iconify_gen.sh preview mdi:receipt-text-outline
```

### 步骤 4：生成

**Iconify API:**
```bash
# 基本生成
$SKILL_DIR/scripts/iconify_gen.sh mdi:receipt-text-outline editTool_expenseReport

# 自定义颜色和输出位置
$SKILL_DIR/scripts/iconify_gen.sh mdi:receipt-text-outline myIcon --color 007AFF --output ./Assets.xcassets/icons
```

选项：`--size <pt>`（默认：68）、`--color <hex>`（默认：8E8E93）、`--output <dir>`（默认：/tmp/icons）

**SF Symbols:**
```bash
# 基本生成
swift $SKILL_DIR/scripts/generate_icons.swift doc.text.below.ecg editTool_expenseReport

# 自定义颜色、粗细和输出
swift $SKILL_DIR/scripts/generate_icons.swift person.crop.rectangle myIcon --color 007AFF --weight regular --output ./Assets.xcassets/icons
```

选项：`--size <pt>`（默认：68）、`--color <hex>`（默认：8E8E93）、`--weight <name>`（默认：thin）、`--output <dir>`（默认：/tmp/icons）

### 步骤 5：确认与集成

1. 加载生成的 @2x PNG 进行视觉确认
2. 如未直接输出到目标位置，则复制到资源目录。
   ```bash
   cp -r /tmp/icons/<name>.imageset path/to/Assets.xcassets/<group>/
   ```
3. 构建项目，确认 Xcode 识别新资源

## 热门 Iconify 集合

| 前缀 | 名称 | 数量 | 风格 |
|-------------|------|------|---------|
| `mdi` | Material Design Icons | 7,400 多个 | 填充 + 轮廓变体 |
| `ph` | Phosphor | 9,000 多个 | 每个图标 6 种粗细 |
| `solar` | Solar | 7,400 多个 | Bold、Linear、Outline |
| `tabler` | Tabler Icons | 6,000 多个 | 统一描边宽度 |
| `lucide` | Lucide | 1,700 多个 | 干净、极简 |
| `ri` | Remix Icon | 3,100 多个 | 填充 + 线性变体 |
| `carbon` | Carbon | 2,400 多个 | IBM 设计语言 |
| `heroicons` | HeroIcons | 1,200 多个 | Tailwind CSS 配套图标 |

浏览全部：<https://icon-sets.iconify.design/>

## 脚本参考

| 脚本 | 来源 | 路径 |
|-----------|--------|------|
| `iconify_gen.sh` | Iconify API（275,000 多个图标） | `$SKILL_DIR/scripts/iconify_gen.sh` |
| `generate_icons.swift` | SF Symbols（5,000 多个图标） | `$SKILL_DIR/scripts/generate_icons.swift` |

## 最佳实践

- **生成前先搜索** -- 浏览可用图标以找到最合适的
- **匹配现有项目风格** -- 生成新图标前检查现有图标的尺寸、颜色和粗细
- **多样性使用 Iconify** -- 从 200 多个集合中找到所需风格
- **Apple 一致性使用 SF Symbols** -- 与系统 UI 完全一致
- **直接生成到资源目录** -- 使用 `--output ./Assets.xcassets/icons` 避免手动复制
- **进行视觉确认** -- 提交前务必预览 @2x PNG

## 反模式

- 未检查现有项目图标风格就生成图标
- 项目已定义调色板却使用默认颜色
- 使用错误的尺寸生成（先检查现有图标）
- 在未进行视觉确认的情况下提交生成的图标

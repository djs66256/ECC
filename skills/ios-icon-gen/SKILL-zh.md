---
name: ios-icon-gen
description: 为 Xcode 资源目录（asset catalog）从 SF Symbols（SF Symbols，Apple 系统符号库，5000+ 个 Apple 原生符号）或 Iconify API（Iconify API，开源图标查询接口，来自 200+ 个图标集的 275k+ 个开源图标）生成 PNG 格式的 iOS 应用图标 imageset。适用于生成图标、创建图标资源、向资源目录添加图标或为 iOS 项目搜索图标时使用。
translated_from: "community"
translated_at: "2026-06-22"
metadata:
  origin: community
---

# iOS 图标生成器 (iOS Icon Generator)

从两个来源为 Xcode 资源目录（asset catalog）生成 PNG 图标 imageset。

## 何时启用 (When to Activate)

- 为 iOS/macOS Xcode 项目生成图标资源
- 跨开源图标集搜索图标
- 为资源目录创建 PNG imageset（1x、2x、3x）
- 用生产级资源替换占位图标
- 匹配 Xcode 项目中现有的图标样式

## 核心原则 (Core Principles)

### 1. 两个来源，统一输出格式
两个来源都生成相同的 Xcode 兼容 imageset。根据需求选择：

| 来源 | 图标数量 | 依赖条件 | 适用场景 |
|--------|-------|----------|----------|
| **Iconify API**（开源图标查询接口） | 275,000+ 个，来自 200+ 个图标集 | 互联网 | 广泛选择、特定风格、开源图标 |
| **SF Symbols**（Apple 系统符号库） | 5,000+ 个 Apple 符号 | 仅 macOS | Apple 原生风格、离线使用 |

### 2. 始终匹配现有样式
生成之前，先检查项目现有图标的大小、颜色和粗细（weight）是否一致。

### 3. 输出结构
两种方法都生成完整的 Xcode imageset：

```
<output-dir>/<asset-name>.imageset/
  Contents.json
  <asset-name>.png        # 1x (默认 68px)
  <asset-name>@2x.png     # 2x (默认 136px)
  <asset-name>@3x.png     # 3x (默认 204px)
```

## 示例 (Examples)

### 第 1 步：评估需求

确定图标需求：图标所代表的内容、偏好的风格、目标颜色和大小。

如果项目已有图标，检查现有样式：
```bash
# Check dimensions of existing icon
sips -g pixelWidth -g pixelHeight path/to/existing@2x.png
```

### 第 2 步：搜索图标

**Iconify API（推荐用于广泛选择）：**
```bash
# Search all collections
$SKILL_DIR/scripts/iconify_gen.sh search "receipt"

# Search within a specific collection
$SKILL_DIR/scripts/iconify_gen.sh search "business card" --prefix mdi

# List available collections
$SKILL_DIR/scripts/iconify_gen.sh collections
```

**SF Symbols（用于 Apple 原生风格）：**
浏览 SF Symbols 应用或参考常用名称：

| 使用场景 | 符号名称 |
|----------|-------------|
| 文档 (Document) | `doc.text`, `doc.fill` |
| 收据 (Receipt) | `doc.text.below.ecg`, `receipt` |
| 人物 (Person) | `person.crop.rectangle`, `person.text.rectangle` |
| 相机 (Camera) | `camera`, `camera.fill` |
| 扫描 (Scan) | `doc.viewfinder`, `qrcode.viewfinder` |
| 设置 (Settings) | `gearshape`, `slider.horizontal.3` |

### 第 3 步：预览（可选）

```bash
# Iconify preview
$SKILL_DIR/scripts/iconify_gen.sh preview mdi:receipt-text-outline
```

### 第 4 步：生成

**Iconify API：**
```bash
# Basic generation
$SKILL_DIR/scripts/iconify_gen.sh mdi:receipt-text-outline editTool_expenseReport

# Custom color and output location
$SKILL_DIR/scripts/iconify_gen.sh mdi:receipt-text-outline myIcon --color 007AFF --output ./Assets.xcassets/icons
```

选项：`--size <pt>`（默认：68），`--color <hex>`（默认：8E8E93），`--output <dir>`（默认：/tmp/icons）

**SF Symbols：**
```bash
# Basic generation
swift $SKILL_DIR/scripts/generate_icons.swift doc.text.below.ecg editTool_expenseReport

# Custom color, weight, and output
swift $SKILL_DIR/scripts/generate_icons.swift person.crop.rectangle myIcon --color 007AFF --weight regular --output ./Assets.xcassets/icons
```

选项：`--size <pt>`（默认：68），`--color <hex>`（默认：8E8E93），`--weight <name>`（默认：thin），`--output <dir>`（默认：/tmp/icons）

### 第 5 步：验证并集成

1. 读取生成的 @2x PNG 进行视觉验证
2. 如果没有直接输出到资源目录，则复制过去：
   ```bash
   cp -r /tmp/icons/<name>.imageset path/to/Assets.xcassets/<group>/
   ```
3. 构建项目，验证 Xcode 能识别新资源

## 常用 Iconify 图标集 (Popular Iconify Collections)

| Prefix | Name | Count | Style |
|--------|------|-------|-------|
| `mdi` | Material Design Icons | 7400+ | 填充 + 轮廓变体 |
| `ph` | Phosphor | 9000+ | 每个图标 6 种粗细 |
| `solar` | Solar | 7400+ | 粗体、线性、轮廓 |
| `tabler` | Tabler Icons | 6000+ | 一致的描边宽度 |
| `lucide` | Lucide | 1700+ | 简洁、极简 |
| `ri` | Remix Icon | 3100+ | 填充 + 线性变体 |
| `carbon` | Carbon | 2400+ | IBM 设计语言 |
| `heroicons` | HeroIcons | 1200+ | Tailwind CSS 配套图标 |

浏览全部：<https://icon-sets.iconify.design/>

## 脚本参考 (Scripts Reference)

| 脚本 | 来源 | 路径 |
|--------|--------|------|
| `iconify_gen.sh` | Iconify API（275k+ 个图标） | `$SKILL_DIR/scripts/iconify_gen.sh` |
| `generate_icons.swift` | SF Symbols（5k+ 个图标） | `$SKILL_DIR/scripts/generate_icons.swift` |

## 最佳实践 (Best Practices)

- **生成前先搜索** -- 浏览可用图标以找到最匹配的
- **匹配项目现有样式** -- 生成新图标前检查现有图标的尺寸、颜色和粗细
- **使用 Iconify 获取多样性** -- 200+ 个图标集意味着你能找到所需的精确风格
- **使用 SF Symbols 保持 Apple 一致性** -- 它们与系统 UI 完美匹配
- **直接生成到资源目录** -- 使用 `--output ./Assets.xcassets/icons` 跳过手动复制
- **进行视觉验证** -- 提交前始终预览 @2x PNG

## 反模式 (Anti-Patterns)

- 未检查项目现有图标样式就生成图标
- 项目已定义调色板时仍使用默认颜色
- 以错误尺寸生成（先检查现有图标）
- 未进行视觉验证就提交生成的图标

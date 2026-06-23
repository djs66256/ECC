---
name: repo-scan
description: 跨技术栈源代码资产审计——对每个文件进行分类，检测嵌入的第三方库，按模块提供可执行的四级评估结论，并生成交互式 HTML 报告。
metadata:
  origin: community
translated_from: "skills/repo-scan/SKILL.md"
translated_at: "2026-06-22"
---

# repo-scan

> 每个生态系统都有自己的依赖管理器，但没有一个工具能跨 C++、Android、iOS 和 Web 告诉你：有多少代码真正属于你，哪些是第三方代码，哪些是累赘。

## 何时使用 (When to Use)

- 接手大型遗留代码库，需要获取结构概览时
- 重大重构之前——识别哪些是核心代码、哪些是重复代码、哪些是死代码
- 审计直接嵌入在源码中的第三方依赖（未在包管理器中声明）
- 为单体仓库重组准备架构决策记录

## 安装 (Installation)

```bash
# Fetch only the pinned commit for reproducibility
mkdir -p ~/.claude/skills/repo-scan
git init repo-scan
cd repo-scan
git remote add origin https://github.com/haibindev/repo-scan.git
git fetch --depth 1 origin 2742664
git checkout --detach FETCH_HEAD
cp -r . ~/.claude/skills/repo-scan
```

> 在安装任何 Agent Skill 之前，请先审查源代码。

## 核心能力 (Core Capabilities)

| 能力 (Capability) | 描述 (Description) |
|---|---|
| **跨技术栈扫描 (Cross-stack scanning)** | 一次性扫描 C/C++、Java/Android、iOS (OC/Swift)、Web (TS/JS/Vue) |
| **文件分类 (File classification)** | 每个文件标记为项目代码、第三方代码或构建产物 |
| **库检测 (Library detection)** | 检测 50+ 种已知库（FFmpeg、Boost、OpenSSL……），并提取版本信息 |
| **四级评估 (Four-level verdicts)** | 核心资产 (Core Asset) / 提取并合并 (Extract & Merge) / 重建 (Rebuild) / 弃用 (Deprecate) |
| **HTML 报告 (HTML reports)** | 交互式深色主题页面，支持逐级下钻导航 |
| **单体仓库支持 (Monorepo support)** | 分层扫描，提供概要 + 子项目报告 |

## 分析深度级别 (Analysis Depth Levels)

| 级别 (Level) | 读取文件数 (Files Read) | 适用场景 (Use Case) |
|---|---|---|
| `fast` | 每模块 1-2 个 | 大型目录快速盘点 |
| `standard` | 每模块 2-5 个 | 默认审计，包含完整依赖 + 架构检查 |
| `deep` | 每模块 5-10 个 | 增加线程安全、内存管理、API 一致性检查 |
| `full` | 所有文件 | 合并前全面审查 |

## 工作原理 (How It Works)

1. **对仓库表面进行分类 (Classify the repo surface)**：枚举所有文件，将每个文件标记为项目代码、嵌入的第三方代码或构建产物。
2. **检测嵌入的库 (Detect embedded libraries)**：检查目录名、头文件、许可证文件和版本标记，识别打包的依赖及其可能的版本。
3. **对每个模块评分 (Score each module)**：按模块或子系统对文件进行分组，然后根据所有权、重复度和维护成本分配四个评估等级之一。
4. **突出结构风险 (Highlight structural risks)**：指出冗余产物、重复的封装层、过时的供应商代码，以及应当提取、重建或弃用的模块。
5. **生成报告 (Produce the report)**：返回简洁的摘要以及交互式 HTML 输出，支持按模块逐级下钻，便于异步审查审计结果。

## 示例 (Examples)

在一个包含 50,000 个文件的 C++ 单体仓库中：
- 发现仍在使用 FFmpeg 2.x（2015 年版本）
- 发现同一个 SDK 封装层重复了 3 次
- 识别出 636 MB 已提交的 Debug/ipch/obj 构建产物
- 分类结果：3 MB 项目代码 vs 596 MB 第三方代码

## 最佳实践 (Best Practices)

- 首次审计从 `standard` 深度开始
- 对于包含 100 个以上模块的单体仓库，使用 `fast` 深度快速盘点
- 对标记为需重构的模块，增量运行 `deep` 深度
- 审查跨模块分析结果，检测子项目间的重复代码

## 链接 (Links)

- [GitHub 仓库 (GitHub Repository)](https://github.com/haibindev/repo-scan)

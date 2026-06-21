---
name: repo-scan
description: 跨技术栈源码资产审计——对每个文件进行分类，检测嵌入的第三方库，并为每个模块提供实用的四阶段判定及交互式 HTML 报告。
origin: community
translated_from: SKILL.md
translated_at: 2026-06-21
---

# repo-scan

> 每个生态系统都有自己的依赖管理器，但还没有一个工具能跨越 C++、Android、iOS、Web 告诉你「哪些代码真正属于自己、哪些是第三方、哪些是多余的负担」。

## 适用场景

* 接手大型遗留代码库，需要全面了解整体结构时
* 大规模重构前——识别核心代码、重复代码和废弃代码
* 审计未经包管理器声明而直接嵌入源码的第三方依赖
* 为单体仓库（monorepo）重组准备架构决策记录

## 安装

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

> 在安装 Agent 技能前，请先审查源代码。

## 核心功能

| 功能 | 说明 |
|---|---|
| **跨技术栈扫描** | 一次性扫描 C/C++、Java/Android、iOS（OC/Swift）、Web（TS/JS/Vue） |
| **文件分类** | 将每个文件标记为项目代码、第三方代码或构建产物 |
| **库检测** | 识别 50 多种已知库（FFmpeg、Boost、OpenSSL……）并提取版本号 |
| **四阶段判定** | 核心资产 / 提取与整合 / 重构 / 废弃 |
| **HTML 报告** | 支持分层下钻导航的交互式深色主题页面 |
| **单体仓库支持** | 通过分层扫描生成汇总 + 子项目报告 |

## 分析深度级别

| 级别 | 每个模块读取文件数 | 适用场景 |
|---|---|---|
| `fast` | 每个模块 1~2 个 | 大型目录快速盘点 |
| `standard` | 每个模块 2~5 个 | 默认审计，完整的依赖 + 架构检查 |
| `deep` | 每个模块 5~10 个 | 额外检查线程安全性、内存管理、API 一致性 |
| `full` | 所有文件 | 整合前的全面审查 |

## 工作原理

1. **分类仓库表面**：枚举文件，将每个文件标记为项目代码、嵌入的第三方代码或构建产物。
2. **检测嵌入的库**：检查目录名、头文件、许可证文件和版本标记，识别捆绑的依赖及其可能的版本。
3. **对每个模块评分**：将文件分组到模块或子系统，根据所有权、重复度和维护成本分配四个判定之一。
4. **突出结构风险**：指出冗余的构建产物、重复的封装层、过时的供应商代码以及需要提取、重构或废弃的模块。
5. **生成报告**：返回简洁摘要和交互式 HTML 输出，通过按模块下钻可异步审查审计结果。

## 示例

在一个 50,000 文件的 C++ 单体仓库中：

* 发现仍在使用的 FFmpeg 2.x（2015 年版）
* 发现同一 SDK 封装层重复了 3 次
* 识别出 636 MB 已提交的 Debug/ipch/obj 构建产物
* 分类结果：3 MB 项目代码 vs 596 MB 第三方代码

## 最佳实践

* 首次审计从 `standard` 深度开始
* 包含 100 个以上模块的单体仓库，先用 `fast` 快速盘点
* 对被标记为需要重构的模块逐步运行 `deep`
* 审查跨模块分析结果，检测子项目间的重复代码

## 链接

* [GitHub 仓库](https://github.com/haibindev/repo-scan)

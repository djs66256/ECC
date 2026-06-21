---
name: nextjs-turbopack
description: Next.js 16+ 与 Turbopack — 增量打包、文件系统缓存、开发速度、何时选择 Turbopack 或 webpack。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Next.js 与 Turbopack

Next.js 16+ 在本地开发中默认使用 Turbopack。Turbopack 是用 Rust 编写的增量打包器 (Incremental Bundler)，可大幅加速开发启动时间和热更新。

## 使用时机

- **Turbopack（默认开发）**: 用于日常开发。特别是在大型应用中，冷启动和 HMR 速度更快。
- **Webpack（传统开发）**: 仅在遇到 Turbopack 的 bug 或依赖仅支持 webpack 的插件时使用。通过 `--webpack`（或根据 Next.js 版本使用 `--no-turbopack`）禁用 Turbopack。请查阅发行文档。
- **生产环境**: 生产构建的行为（`next build`）可能因 Next.js 版本而异，使用 Turbopack 或 webpack。请查阅所用版本的官方 Next.js 文档。

适用场景: 开发或调试 Next.js 16+ 应用时、诊断开发启动或 HMR 延迟时、或优化生产环境打包时。

## 工作原理

- **Turbopack**: Next.js 开发的增量打包器。使用文件系统缓存 (Filesystem Caching)，因此重启速度大幅提升（大型项目中可达 5~14 倍）。
- **开发默认**: 从 Next.js 16 开始，`next dev` 默认使用 Turbopack 运行，除非显式禁用。
- **文件系统缓存**: 重启时会复用上次的工作成果。缓存通常位于 `.next` 目录下。基本使用无需额外配置。
- **打包分析器 (Bundle Analyzer)（Next.js 16.1+）**: 实验性的打包分析器，用于检查输出并发现体积较大的依赖。通过配置或实验性标志启用（请参阅所用版本的 Next.js 文档）。

## 示例

### 命令

```bash
next dev
next build
next start
```

### 使用方法

本地开发时使用 Turbopack 运行 `next dev`。使用打包分析器（参阅 Next.js 文档）优化代码分割并减少大型依赖。作为最佳实践 (Best Practice)，尽可能使用 App Router 和服务器组件。

## 最佳实践

- 保持使用最新的 Next.js 16.x，以获得稳定的 Turbopack 和缓存行为。
- 如果开发速度较慢，请确认正在使用 Turbopack（默认），且缓存未被不必要地清除。
- 对于生产环境打包体积问题，请使用当前版本的官方 Next.js 打包分析工具。

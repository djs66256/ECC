---
name: nextjs-turbopack
description: Next.js 16+ 和 Turbopack — 增量打包、文件系统缓存、开发速度，以及何时使用 Turbopack 与 webpack
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Next.js 与 Turbopack

Next.js 16+ 默认使用 Turbopack 进行本地开发：这是一个用 Rust 编写的增量打包器（incremental bundler），能显著加快开发启动速度和热更新速度。

## 何时使用

- **Turbopack（默认开发模式）**：用于日常开发。冷启动和 HMR（热模块替换，Hot Module Replacement）速度更快，尤其是在大型应用中。
- **Webpack（传统开发模式）**：仅当遇到 Turbopack 的 Bug 或在开发中依赖仅 Webpack 支持的插件时使用。可通过 `--webpack`（或 `--no-turbopack`，具体取决于你的 Next.js 版本；请查阅对应版本的文档）来禁用它。
- **生产构建**：生产构建行为（`next build`）可能使用 Turbopack 或 Webpack，具体取决于 Next.js 版本；请查阅与你版本对应的官方 Next.js 文档。

适用场景：开发或调试 Next.js 16+ 应用、排查开发启动慢或 HMR 慢的问题，或优化生产构建产物。

## 工作原理

- **Turbopack**：Next.js 开发的增量打包器。利用文件系统缓存（file-system caching），重启速度显著提升（在大型项目中约提升 5–14 倍）。
- **开发模式默认启用**：从 Next.js 16 开始，`next dev` 默认使用 Turbopack 运行，除非显式禁用。
- **文件系统缓存**：重启时会复用之前的编译结果；缓存通常位于 `.next` 目录下；基本使用无需额外配置。
- **Bundle Analyzer（Next.js 16.1+）**：实验性的 Bundle Analyzer（包分析器），用于检查构建输出并发现体积过大的依赖；可通过配置或实验性标志启用（请查阅与你版本对应的 Next.js 文档）。

## 示例

### 命令

```bash
next dev
next build
next start
```

### 用法

运行 `next dev` 使用 Turbopack 进行本地开发。使用 Bundle Analyzer（包分析器，请参阅 Next.js 文档）来优化代码分割（code-splitting）并减少大型依赖。尽可能优先使用 App Router 和服务端组件（Server Components）。

## 最佳实践

- 保持在较新的 Next.js 16.x 版本，以获得稳定的 Turbopack 和缓存行为。
- 如果开发速度慢，请确认你正在使用 Turbopack（默认模式），且缓存没有被不必要地清除。
- 对于生产环境中包体积过大的问题，请使用与你版本对应的官方 Next.js 包分析工具。

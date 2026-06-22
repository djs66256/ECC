---
name: nextjs-turbopack
description: Next.js 16+ 与 Turbopack——增量打包、文件系统缓存、开发速度，以及何时使用 Turbopack 对比 webpack。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-22
---

# Next.js 与 Turbopack

Next.js 16+ 在本地开发中默认使用 Turbopack：一个用 Rust 编写的增量打包器 (incremental bundler)，可显著加快开发启动和热更新 (hot update) 的速度。

## 何时使用

- **Turbopack（默认开发模式）**：用于日常开发。特别是在大型应用中，冷启动和 HMR (Hot Module Replacement) 速度更快。
- **Webpack（传统开发模式）**：仅在遇到 Turbopack 的 bug 或在开发中依赖 webpack 专有插件时使用。使用 `--webpack` 禁用（或根据您的 Next.js 版本使用 `--no-turbopack`；请查阅您版本的文档）。
- **生产环境**：生产构建行为（`next build`）可能根据 Next.js 版本使用 Turbopack 或 webpack；请查阅您版本的官方 Next.js 文档。

在以下场景使用：开发或调试 Next.js 16+ 应用、诊断开发启动速度慢或 HMR 问题、优化生产包 (production bundle)。

## 工作原理

- **Turbopack**：Next.js 开发的增量打包器 (incremental bundler)。使用文件系统缓存 (filesystem cache)，因此重启速度更快（例如大型项目中快 5-14 倍）。
- **开发环境默认**：从 Next.js 16 开始，`next dev` 除非被禁用，否则会使用 Turbopack 运行。
- **文件系统缓存**：重启时重用之前的工作；缓存通常在 `.next` 目录下；基本使用无需额外配置。
- **Bundle Analyzer（Next.js 16.1+）**：用于检查输出并发现大型依赖的实验性 Bundle Analyzer；通过配置或实验性标志启用（请查阅您版本的 Next.js 文档）。

## 示例

### 命令

```bash
next dev
next build
next start
```

### 使用

运行 `next dev` 以使用 Turbopack 进行本地开发。使用 Bundle Analyzer 优化代码分割 (code-splitting) 并精简大型依赖（请查阅 Next.js 文档）。尽可能优先使用 App Router 和服务器组件 (server component)。

## 最佳实践

- 保持使用最新的 Next.js 16.x 版本，以获得稳定的 Turbopack 和缓存行为。
- 如果开发模式较慢，请确保您使用的是 Turbopack（默认）并且缓存没有被不必要地清除。
- 对于生产环境包 (production bundle) 大小问题，请使用适用于您版本的官方 Next.js 包分析工具。

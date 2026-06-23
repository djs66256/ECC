---
name: vite-patterns
description: Vite 构建工具模式，涵盖配置、插件、HMR、环境变量、代理设置、SSR、库模式、依赖预打包和构建优化。在处理 vite.config.ts、Vite 插件或基于 Vite 的项目时激活。
metadata:
  origin: ECC
  translated_from: en
  translated_at: 2026-06-22
---

# Vite 模式 (Vite Patterns)

面向 Vite 8+ 项目的构建工具和开发服务器模式。涵盖配置、环境变量、代理设置、库模式、依赖预打包和常见生产陷阱。

## 何时使用 (When to Use)

- 配置 `vite.config.ts` 或 `vite.config.js`
- 设置环境变量或 `.env` 文件
- 配置用于 API 后端的开发服务器代理
- 优化构建输出（代码块分割、压缩、资源文件）
- 使用 `build.lib` 发布库
- 排查依赖预打包或 CJS/ESM 互操作问题
- 调试 HMR、开发服务器或构建错误
- 选择或排序 Vite 插件

## 工作原理 (How It Works)

- **开发模式** 将源文件作为原生 ESM 提供 — 不进行打包。按需对每个模块请求进行转换，这就是冷启动快速且 HMR 精确的原因。
- **构建模式** 使用 Rolldown（v7+）或 Rollup（v5-v6）为生产环境打包应用，支持 tree-shaking、代码分割和基于 Oxc 的压缩。
- **依赖预打包** 通过 esbuild 将 CJS/UMD 依赖转换为 ESM（仅一次），并将结果缓存到 `node_modules/.vite`，从而跳过后续启动的这项工作。
- **插件** 在开发和生产环境共享统一接口 — 同一个插件对象同时适用于开发服务器的按需转换和生产流水线。
- **环境变量** 在构建时静态内联。`VITE_` 前缀的变量成为打包产物中的公共常量；无前缀的变量对客户端代码不可见。

## 示例 (Examples)

### 配置结构 (Config Structure)

#### 基础配置 (Basic Config)

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: { '@': new URL('./src', import.meta.url).pathname },
  },
})
```

#### 条件配置 (Conditional Config)

```typescript
// vite.config.ts
import { defineConfig, loadEnv } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig(({ command, mode }) => {
  const env = loadEnv(mode, process.cwd())   // 仅 VITE_ 前缀（安全）

  return {
    plugins: [react()],
    server: command === 'serve' ? { port: 3000 } : undefined,
    define: {
      __API_URL__: JSON.stringify(env.VITE_API_URL),
    },
  }
})
```

#### 关键配置选项 (Key Config Options)

| 键 (Key) | 默认值 (Default) | 描述 (Description) |
|-----|---------|-------------|
| `root` | `'.'` | 项目根目录（`index.html` 所在位置） |
| `base` | `'/'` | 部署资源的公共基础路径 |
| `envPrefix` | `'VITE_'` | 暴露给客户端的环境变量前缀 |
| `build.outDir` | `'dist'` | 输出目录 |
| `build.minify` | `'oxc'` | 压缩工具（`'oxc'`、`'terser'` 或 `false`） |
| `build.sourcemap` | `false` | `true`、`'inline'` 或 `'hidden'` |

### 插件 (Plugins)

#### 必备插件 (Essential Plugins)

大多数插件需求由少数几个维护良好的包即可满足。在编写自己的插件之前，请优先考虑这些。

| 插件 (Plugin) | 用途 (Purpose) | 何时使用 (When to use) |
|--------|---------|-------------|
| `@vitejs/plugin-react-swc` | 通过 SWC 实现 React HMR + Fast Refresh | React 应用的默认选择（比 Babel 变体更快） |
| `@vitejs/plugin-react` | 通过 Babel 实现 React HMR + Fast Refresh | 仅当需要 Babel 插件时（emotion、MobX 装饰器） |
| `@vitejs/plugin-vue` | Vue 3 SFC 支持 | Vue 应用 |
| `vite-plugin-checker` | 在工作线程中运行 `tsc` + ESLint，带有 HMR 覆盖层 | **任意 TypeScript 应用** — Vite 在 `vite build` 期间不进行类型检查 |
| `vite-tsconfig-paths` | 遵守 `tsconfig.json` 中的 `paths` 别名 | 任何时候已在 `tsconfig.json` 中配置别名时 |
| `vite-plugin-dts` | 在库模式下生成 `.d.ts` 文件 | 发布 TypeScript 库 |
| `vite-plugin-svgr` | 将 SVG 作为 React 组件导入 | 使用 SVG 作为组件的 React 应用 |
| `rollup-plugin-visualizer` | 打包产物树图/旭日图报告 | 定期打包体积审计（使用 `enforce: 'post'`） |
| `vite-plugin-pwa` | 零配置 PWA + Workbox | 支持离线功能的应用 |

**关键提醒：** `vite build` 会进行转译，但**不会**进行类型检查。除非添加 `vite-plugin-checker` 或在 CI 中运行 `tsc --noEmit`，否则类型错误会静默地发布到生产环境。

#### 编写自定义插件 (Authoring Custom Plugins)

编写自定义插件的情况很少见 — 大多数需求已有现有插件覆盖。当你确实需要时，从 `vite.config.ts` 中内联编写开始，仅在复用时才提取出来。

```typescript
// vite.config.ts — minimal inline plugin
function myPlugin(): Plugin {
  return {
    name: 'my-plugin',                       // 必需，必须唯一
    enforce: 'pre',                           // 'pre' | 'post'（可选）
    apply: 'build',                           // 'build' | 'serve'（可选）
    transform(code, id) {
      if (!id.endsWith('.custom')) return
      return { code: transformCustom(code), map: null }
    },
  }
}
```

**关键钩子 (hooks)：** `transform`（修改源码）、`resolveId` + `load`（虚拟模块）、`transformIndexHtml`（注入 HTML）、`configureServer`（添加开发中间件）、`hotUpdate`（自定义 HMR — 在 v7+ 中替代已弃用的 `handleHotUpdate`）。

**虚拟模块 (Virtual modules)** 使用 `\0` 前缀约定 — `resolveId` 返回 `'\0virtual:my-id'` 以便其他插件跳过它。用户代码使用 `import 'virtual:my-id'` 导入。

完整插件 API 请参阅 [vite.dev/guide/api-plugin](https://vite.dev/guide/api-plugin)。开发期间使用 `vite-plugin-inspect` 调试转换流水线。

### HMR API

框架插件（`@vitejs/plugin-react`、`@vitejs/plugin-vue` 等）会自动处理 HMR。仅在构建需要跨更新持久化状态的自定义状态存储、开发工具或框架无关的工具时，才直接使用 `import.meta.hot`。

```typescript
// src/store.ts — manual HMR for a vanilla module
if (import.meta.hot) {
  // Persist state across updates (must MUTATE, never reassign .data)
  import.meta.hot.data.count = import.meta.hot.data.count ?? 0

  // Cleanup side effects before module is replaced
  import.meta.hot.dispose((data) => clearInterval(data.intervalId))

  // Accept this module's own updates
  import.meta.hot.accept()
}
```

所有 `import.meta.hot` 代码在生产构建中会被 tree-shaking 移除 — 无需额外防护。

### 环境变量 (Environment Variables)

Vite 按以下顺序加载 `.env`、`.env.local`、`.env.[mode]` 和 `.env.[mode].local`（后面的覆盖前面的）；`*.local` 文件被 gitignore 忽略，用于存放本地密钥。

#### 客户端访问 (Client-Side Access)

只有 `VITE_` 前缀的变量暴露给客户端代码：

```typescript
import.meta.env.VITE_API_URL   // string
import.meta.env.MODE            // 'development' | 'production' | custom
import.meta.env.BASE_URL        // base config value
import.meta.env.DEV             // boolean
import.meta.env.PROD            // boolean
import.meta.env.SSR             // boolean
```

#### 在配置中使用环境变量 (Using Env in Config)

```typescript
// vite.config.ts
import { defineConfig, loadEnv } from 'vite'

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd())          // 仅 VITE_ 前缀（安全）
  return {
    define: {
      __API_URL__: JSON.stringify(env.VITE_API_URL),
    },
  }
})
```

### 安全 (Security)

#### `VITE_` 前缀不是安全边界 (`VITE_` Prefix is NOT a Security Boundary)

任何以 `VITE_` 为前缀的变量都**在构建时静态内联到客户端打包产物中**。压缩、base64 编码和禁用 source map 都**不能**隐藏它。坚定的攻击者可以从已发布的 JavaScript 中提取出任何 `VITE_` 变量。

**规则：** 只有公开值（API URL、功能开关、公钥）才能放入 `VITE_` 变量。密钥（API 令牌、数据库 URL、私钥）**必须**在服务端通过 API 或无服务器函数处理。

#### `loadEnv('')` 陷阱 (The `loadEnv('')` Trap)

```typescript
// 错误：传入 '' 作为第三个参数会加载所有环境变量——包括服务器密钥——
// 并使其可通过 `define` 内联到客户端代码中。
const env = loadEnv(mode, process.cwd(), '')

// 正确：明确指定前缀列表
const env = loadEnv(mode, process.cwd(), ['VITE_', 'APP_'])
```

#### 生产环境中的 Source Map (Source Maps in Production)

生产环境的 source map 会泄露原始源代码。除非你上传到错误跟踪平台（Sentry、Bugsnag）并在本地删除，否则请禁用它们：

```typescript
build: {
  sourcemap: false,                                  // 默认值——保持这样
}
```

#### `.gitignore` 清单 (`.gitignore` Checklist)

- `.env.local`、`.env.*.local` — 本地密钥覆盖
- `dist/` — 构建输出
- `node_modules/.vite` — 预打包缓存（过期条目会导致幽灵错误）

### 服务器代理 (Server Proxy)

```typescript
// vite.config.ts — server.proxy
server: {
  proxy: {
    '/foo': 'http://localhost:4567',                    // 字符串简写

    '/api': {
      target: 'http://localhost:8080',
      changeOrigin: true,                               // 虚拟主机后端需要
      rewrite: (path) => path.replace(/^\/api/, ''),
    },
  },
}
```

对于 WebSocket 代理，在路由配置中添加 `ws: true`。

### 构建优化 (Build Optimization)

#### 手动代码块分割 (Manual Chunks)

```typescript
// vite.config.ts — build.rolldownOptions
build: {
  rolldownOptions: {
    output: {
      // 对象形式：对特定包进行分组
      manualChunks: {
        'react-vendor': ['react', 'react-dom'],
        'ui-vendor': ['@radix-ui/react-dialog', '@radix-ui/react-popover'],
      },
    },
  },
}
```

```typescript
// 函数形式：按启发式规则分割
manualChunks(id) {
  if (id.includes('node_modules/react')) return 'react-vendor'
  if (id.includes('node_modules')) return 'vendor'
}
```

### 性能 (Performance)

#### 避免桶文件 (Avoid Barrel Files)

桶文件（`index.ts` 重新导出目录中所有内容）会强制 Vite 加载所有重新导出的文件，即使你只导入一个符号。这是官方文档指出的导致开发服务器变慢的**头号**原因。

```typescript
// 错误——导入一个工具方法会强制 Vite 加载整个桶文件
import { slash } from '@/utils'

// 正确——直接导入，只加载这一个文件
import { slash } from '@/utils/slash'
```

#### 明确指定导入扩展名 (Be Explicit with Import Extensions)

每次隐式扩展名会通过 `resolve.extensions` 触发多达 6 次文件系统检查。在大型代码库中，这会累积成性能问题。

```typescript
// 错误
import Component from './Component'

// 正确
import Component from './Component.tsx'
```

将 `tsconfig.json` 中的 `allowImportingTsExtensions` 和 `resolve.extensions` 限制为你实际使用的扩展名。

#### 预热热路径路由 (Warm-Up Hot-Path Routes)

`server.warmup.clientFiles` 在浏览器请求之前预先转换已知的热门入口 — 消除大型应用中的冷加载请求瀑布效应。

```typescript
// vite.config.ts
server: {
  warmup: {
    clientFiles: ['./src/main.tsx', './src/routes/**/*.tsx'],
  },
}
```

#### 分析慢速开发服务器 (Profiling Slow Dev Servers)

当 `vite dev` 感觉缓慢时，先运行 `vite --profile`，与应用交互，然后按 `p+enter` 保存 `.cpuprofile` 文件。将其加载到 [Speedscope](https://www.speedscope.app) 中，找出是哪些插件消耗了时间 — 通常是社区插件中的 `buildStart`、`config` 或 `configResolved` 钩子。

### 库模式 (Library Mode)

发布 npm 包时，使用 `build.lib`。有两个陷阱比配置细节更重要：

1. **不会生成类型声明** — 添加 `vite-plugin-dts` 或单独运行 `tsc --emitDeclarationOnly`。
2. **对等依赖必须外部化** — 未列出的对等依赖会被打包到你的库中，导致使用方出现重复运行时错误。

```typescript
// vite.config.ts
build: {
  lib: {
    entry: 'src/index.ts',
    formats: ['es', 'cjs'],
    fileName: (format) => `my-lib.${format}.js`,
  },
  rolldownOptions: {
    external: ['react', 'react-dom', 'react/jsx-runtime'],  // 每个对等依赖
  },
}
```

### SSR 外部化 (SSR Externals)

裸 `createServer({ middlewareMode: true })` 设置属于框架作者领域。大多数应用应使用 Nuxt、Remix、SvelteKit、Astro 或 TanStack Start 替代。作为框架用户，你通常会调整的是当依赖在 SSR 中出问题时的外部化配置：

```typescript
// vite.config.ts — ssr 选项
ssr: {
  external: ['node-native-package'],           // 在 SSR 打包产物中保留为 require()
  noExternal: ['esm-only-package'],            // 强制打包到 SSR 输出中（修复大多数 SSR 错误）
  target: 'node',                              // 'node' 或 'webworker'
}
```

### 依赖预打包 (Dependency Pre-Bundling)

Vite 预打包依赖以将 CJS/UMD 转换为 ESM 并减少请求数量。

```typescript
// vite.config.ts — optimizeDeps
optimizeDeps: {
  include: [
    'lodash-es',                              // 强制预打包已知的重型依赖
    'cjs-package',                            // 导致互操作问题的 CJS 依赖
    'deep-lib/components/**',                 // 深层导入的 glob 模式
  ],
  exclude: ['local-esm-package'],             // 如果排除则必须是有效的 ESM
  force: true,                                // 忽略缓存，重新优化（临时调试用）
}
```

### 常见陷阱 (Common Pitfalls)

#### 开发环境与构建环境不一致 (Dev Does Not Match Build)

开发环境使用 esbuild/Rolldown 进行转换；构建环境使用 Rolldown 进行打包。CJS 库在两者之间可能表现不同。在部署前务必使用 `vite build && vite preview` 进行验证。

#### 部署后的陈旧代码块 (Stale Chunks After Deployment)

新构建会产生新的代码块哈希值。有活跃会话的用户请求不再存在的旧文件名。Vite 没有内置解决方案。缓解措施：

- 在部署窗口期内保留旧的 `dist/assets/` 文件
- 在路由器中捕获动态导入错误并强制页面重新加载

#### Docker 和容器 (Docker and Containers)

Vite 默认绑定到 `localhost`，从容器外部无法访问：

```typescript
// vite.config.ts — Docker/容器设置
server: {
  host: true,                                  // 绑定 0.0.0.0
  hmr: { clientPort: 3000 },                   // 如果位于反向代理之后
}
```

#### 单仓库文件访问 (Monorepo File Access)

Vite 将文件服务限制在项目根目录内。根目录外的包会被阻止：

```typescript
// vite.config.ts — 单仓库文件访问
server: {
  fs: {
    allow: ['..'],                             // 允许父目录（工作区根目录）
  },
}
```

### 反模式 (Anti-Patterns)

```typescript
// 错误：将 envPrefix 设置为 '' 会向客户端暴露所有环境变量（包括密钥）
envPrefix: ''

// 错误：假设在应用源码中可以使用 require() — Vite 优先使用 ESM
const lib = require('some-lib')                // 请使用 import

// 错误：将每个 node_module 分割成独立的代码块——会创建数百个小文件
manualChunks(id) {
  if (id.includes('node_modules')) {
    return id.split('node_modules/')[1].split('/')[0]   // 每个包一个代码块
  }
}

// 错误：在库模式下未外部化对等依赖——会导致重复运行时错误
// build.lib 未配置 rolldownOptions.external

// 错误：使用已弃用的 esbuild 压缩工具
build: { minify: 'esbuild' }                  // 使用 'oxc'（默认）或 'terser'

// 错误：通过重新赋值来修改 import.meta.hot.data
import.meta.hot.data = { count: 0 }           // 错误：必须修改属性，不能重新赋值
import.meta.hot.data.count = 0                 // 正确
```

**流程反模式：**

- **`vite preview` 不是生产服务器** — 它是对构建产物的冒烟测试。将 `dist/` 部署到真正的静态主机（NGINX、Cloudflare Pages、Vercel 静态部署）或使用多阶段 Dockerfile。
- **期望 `vite build` 进行类型检查** — 它只进行转译。类型错误会静默地发布到生产环境。添加 `vite-plugin-checker` 或在 CI 中运行 `tsc --noEmit`。
- **默认包含 `@vitejs/plugin-legacy`** — 它会使打包产物膨胀约 40%，破坏 source-map 打包产物分析器，并且对于 95% 以上使用现代浏览器的用户来说是不必要的。基于真实分析数据来决定是否启用，而不是凭假设。
- **手动编写 30 多个与 `tsconfig.json` 路径重复的 `resolve.alias` 条目** — 改用 `vite-tsconfig-paths`。在 Excalidraw 和 PostHog 中观察到这种情况；新项目中应避免。
- **依赖变更后未清理陈旧的 `node_modules/.vite`** — 预打包缓存会导致幽灵错误。切换分支或修补依赖后请清除它。

## 快速参考 (Quick Reference)

| 模式 (Pattern) | 何时使用 (When to Use) |
|---------|-------------|
| `defineConfig` | 始终使用 — 提供类型推断 |
| `loadEnv(mode, root, ['VITE_'])` | 在配置中访问环境变量（明确前缀） |
| `vite-plugin-checker` | 任意 TypeScript 应用（填补类型检查缺口） |
| `vite-tsconfig-paths` | 替代手动编写的 `resolve.alias` |
| `optimizeDeps.include` | 导致互操作问题的 CJS 依赖 |
| `server.proxy` | 在开发中将 API 请求路由到后端 |
| `server.host: true` | Docker、容器、远程访问 |
| `server.warmup.clientFiles` | 预转换热路径路由 |
| `build.lib` + `external` | 发布 npm 包 |
| `manualChunks`（对象形式） | 供应商打包产物分割 |
| `vite --profile` | 调试慢速开发服务器 |
| `vite build && vite preview` | 本地冒烟测试生产打包产物（不是生产服务器） |

## 相关技能 (Related Skills)

- `frontend-patterns` — React 组件模式
- `docker-patterns` — 使用 Vite 的容器化开发
- `nextjs-turbopack` — Next.js 的替代打包工具

---
name: vite-patterns
description: Vite 构建工具模式，包括配置、插件、HMR、环境变量、代理设置、SSR、库模式、依赖预打包和构建优化。在处理 vite.config.ts、Vite 插件或基于 Vite 的项目时激活。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Vite 模式

Vite 8+ 项目的构建工具和开发服务器模式。涵盖配置、环境变量、代理设置、库模式、依赖预打包和常见生产环境陷阱。

## 使用时机

- 配置 `vite.config.ts` 或 `vite.config.js` 时
- 设置环境变量或 `.env` 文件时
- 为 API 后端配置开发服务器代理时
- 优化构建输出（块、压缩、资源）时
- 通过 `build.lib` 发布库时
- 排查依赖预打包或 CJS/ESM 互操作问题时
- 调试 HMR、开发服务器或构建错误时
- 选择或排序 Vite 插件时

## 工作原理

- **开发模式**将源文件作为原生 ESM 提供（无需打包）。转换按模块请求按需进行，因此冷启动速度快且 HMR 精确。
- **构建模式**使用 Rolldown（v7+）或 Rollup（v5-v6），通过 Tree Shaking、代码分割和基于 Oxc 的压缩为生产环境打包应用。
- **依赖预打包**通过 esbuild 将 CJS/UMD 依赖一次性转换为 ESM，并将结果缓存到 `node_modules/.vite`。后续启动可跳过此处理。
- **插件**在开发和构建之间共享统一接口。同一插件对象既可作用于开发服务器的按需转换，也可作用于生产流水线。
- **环境变量**在构建时静态内联。带有 `VITE_` 前缀的变量会成为打包后的公共常量，无前缀的变量对客户端代码不可见。

## 示例

### 配置结构

#### 基本配置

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

#### 条件配置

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

#### 主要配置选项

| 键 | 默认值 | 说明 |
|-----|---------|-------------|
| `root` | `'.'` | 项目根目录（`index.html` 所在位置） |
| `base` | `'/'` | 已部署资源的公共基础路径 |
| `envPrefix` | `'VITE_'` | 暴露给客户端的环境变量前缀 |
| `build.outDir` | `'dist'` | 输出目录 |
| `build.minify` | `'oxc'` | 压缩工具（`'oxc'`、`'terser'` 或 `false`） |
| `build.sourcemap` | `false` | `true`、`'inline'` 或 `'hidden'` |

### 插件

#### 推荐插件

大多数插件需求可通过少数几个维护良好的包来满足。在编写自定义插件之前，请先考虑这些。

| 插件 | 用途 | 使用时机 |
|--------|---------|-------------|
| `@vitejs/plugin-react-swc` | 通过 SWC 的 React HMR + Fast Refresh | React 应用默认（比 Babel 变体更快） |
| `@vitejs/plugin-react` | 通过 Babel 的 React HMR + Fast Refresh | 仅当需要 Babel 插件时（emotion、MobX 装饰器） |
| `@vitejs/plugin-vue` | Vue 3 SFC 支持 | Vue 应用 |
| `vite-plugin-checker` | 在工作线程中运行 `tsc` + ESLint，带 HMR 覆盖层 | **所有 TypeScript 应用** — Vite 在 `vite build` 期间不进行类型检查 |
| `vite-tsconfig-paths` | 遵循 `tsconfig.json` 的 `paths` 别名 | 当 `tsconfig.json` 中已有别名时 |
| `vite-plugin-dts` | 在库模式下输出 `.d.ts` 文件 | 发布 TypeScript 库时 |
| `vite-plugin-svgr` | 将 SVG 作为 React 组件导入 | 将 SVG 作为组件使用的 React 应用 |
| `rollup-plugin-visualizer` | 打包文件的树图/旭日图报告 | 定期打包大小审计（使用 `enforce: 'post'`） |
| `vite-plugin-pwa` | 零配置 PWA + Workbox | 离线可用应用 |

**重要提示：** `vite build` 会进行转译，但不进行类型检查。除非添加 `vite-plugin-checker` 或在 CI 中运行 `tsc --noEmit`，否则类型错误会静默地进入生产环境。

#### 创建自定义插件

创建自定义插件的情况比较少见。大多数需求可通过现有插件满足。如需创建，先在 `vite.config.ts` 中以内联形式开始编写，仅在需要复用时才抽取出来。

```typescript
// vite.config.ts — 最小内联插件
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

**主要钩子：** `transform`（修改源码）、`resolveId` + `load`（虚拟模块）、`transformIndexHtml`（注入 HTML）、`configureServer`（添加开发中间件）、`hotUpdate`（自定义 HMR — v7+ 中替代已弃用的 `handleHotUpdate`）。

**虚拟模块**使用 `\0` 前缀约定 — `resolveId` 返回 `'\0virtual:my-id'` 可使其他插件跳过处理。用户代码导入 `'virtual:my-id'`。

完整插件 API 请参见 [vite.dev/guide/api-plugin](https://vite.dev/guide/api-plugin)。开发中使用 `vite-plugin-inspect` 调试转换流水线。

### HMR API

框架插件（如 `@vitejs/plugin-react`、`@vitejs/plugin-vue` 等）会自动处理 HMR。仅在构建自定义状态存储、开发工具或需要在更新间保持状态的框架无关工具时，才直接使用 `import.meta.hot`。

```typescript
// src/store.ts — 纯模块的手动 HMR
if (import.meta.hot) {
  // 在更新间保持状态（不要重新赋值 .data，必须原地修改）
  import.meta.hot.data.count = import.meta.hot.data.count ?? 0

  // 在模块被替换前清理副作用
  import.meta.hot.dispose((data) => clearInterval(data.intervalId))

  // 接受此模块自身的更新
  import.meta.hot.accept()
}
```

所有 `import.meta.hot` 代码会在生产构建中被 Tree Shaking 移除 — 无需删除守卫条件。

### 环境变量

Vite 按顺序加载 `.env`、`.env.local`、`.env.[mode]`、`.env.[mode].local`（后者覆盖前者）。`*.local` 文件已被 gitignore，用于本地密钥。

#### 客户端访问

只有带有 `VITE_` 前缀的变量会暴露给客户端代码：

```typescript
import.meta.env.VITE_API_URL   // string
import.meta.env.MODE            // 'development' | 'production' | 自定义
import.meta.env.BASE_URL        // base 配置值
import.meta.env.DEV             // boolean
import.meta.env.PROD            // boolean
import.meta.env.SSR             // boolean
```

#### 在配置中使用环境变量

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

### 安全

#### `VITE_` 前缀不是安全边界

带有 `VITE_` 前缀的变量在**构建时被静态内联到客户端打包文件中**。压缩、Base64 编码或禁用 Source Map 都无法隐藏它们。恶意攻击者可以从已发布的 JavaScript 中提取任意 `VITE_` 变量。

**规则：** 只将公开值（API URL、功能开关、公钥）放入 `VITE_` 变量中。密钥（API 令牌、数据库 URL、私钥）必须放在 API 或无服务器函数背后的服务端。

#### `loadEnv('')` 的陷阱

```typescript
// 错误：传递 '' 作为第三个参数会加载所有环境变量（包括服务器密钥），
// 并可能通过 `define` 内联到客户端代码中。
const env = loadEnv(mode, process.cwd(), '')

// 正确：明确的变量前缀列表
const env = loadEnv(mode, process.cwd(), ['VITE_', 'APP_'])
```

#### 生产环境 Source Map

生产环境的 Source Map 会泄露原始源代码。除非上传到错误追踪工具（Sentry、Bugsnag）后本地删除，否则请禁用它：

```typescript
build: {
  sourcemap: false,                                  // 默认值 — 保持此设置
}
```

#### `.gitignore` 检查清单

- `.env.local`、`.env.*.local` — 本地密钥覆盖
- `dist/` — 构建输出
- `node_modules/.vite` — 预打包缓存（过期条目会导致幽灵错误）

### 服务器代理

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

WebSocket 代理需要在路由配置中添加 `ws: true`。

### 构建优化

#### 手动分块

```typescript
// vite.config.ts — build.rolldownOptions
build: {
  rolldownOptions: {
    output: {
      // 对象形式：将特定包分组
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

### 性能

#### 避免桶文件

桶文件 (barrel files)（从目录重新导出所有内容的 `index.ts`）即使只导入一个符号，也会强制加载所有被重新导出的文件。这是官方文档指出的开发服务器速度下降的主要原因。

```typescript
// 错误 — 导入一个工具函数会导致 Vite 加载整个桶文件
import { slash } from '@/utils'

// 正确 — 直接导入，只加载该文件
import { slash } from '@/utils/slash'
```

#### 显式指定导入扩展名

隐式扩展名会通过 `resolve.extensions` 强制最多进行 6 次文件系统检查。在大型代码库中会累积影响。

```typescript
// 错误
import Component from './Component'

// 正确
import Component from './Component.tsx'
```

将 `tsconfig.json` 的 `allowImportingTsExtensions` 和 `resolve.extensions` 限制为实际使用的扩展名。

#### 热路径路由预热

`server.warmup.clientFiles` 会在浏览器请求之前预转换已知的热点入口。这消除了大型应用中冷加载请求的瀑布效应。

```typescript
// vite.config.ts
server: {
  warmup: {
    clientFiles: ['./src/main.tsx', './src/routes/**/*.tsx'],
  },
}
```

#### 慢速开发服务器分析

如果 `vite dev` 感觉缓慢，从 `vite --profile` 开始，操作应用后按 `p+enter` 保存 `.cpuprofile`。在 [Speedscope](https://www.speedscope.app) 中加载，查看哪些插件消耗了时间（通常是社区插件的 `buildStart`、`config` 或 `configResolved` 钩子）。

### 库模式

发布 npm 包时使用 `build.lib`。配置细节之外有两个重要陷阱：

1. **不会输出类型声明** — 请添加 `vite-plugin-dts` 或单独运行 `tsc --emitDeclarationOnly`。
2. **peer 依赖必须外部化** — 如果未列出的 peer 依赖被打包进库中，会导致使用者出现重复运行时错误。

```typescript
// vite.config.ts
build: {
  lib: {
    entry: 'src/index.ts',
    formats: ['es', 'cjs'],
    fileName: (format) => `my-lib.${format}.js`,
  },
  rolldownOptions: {
    external: ['react', 'react-dom', 'react/jsx-runtime'],  // 所有 peer 依赖
  },
}
```

### SSR 外部化

裸的 `createServer({ middlewareMode: true })` 设置适用于框架作者。大多数应用应使用 Nuxt、Remix、SvelteKit、Astro 或 TanStack Start。作为框架使用者，仅需在依赖在 SSR 中损坏时调整外部化设置：

```typescript
// vite.config.ts — SSR 选项
ssr: {
  external: ['node-native-package'],           // 在 SSR 打包中保持为 require()
  noExternal: ['esm-only-package'],            // 强制打包到 SSR 输出中（修复大多数 SSR 错误）
  target: 'node',                              // 'node' 或 'webworker'
}
```

### 依赖预打包

Vite 会预打包依赖，将 CJS/UMD 转换为 ESM 并减少请求数量。

```typescript
// vite.config.ts — optimizeDeps
optimizeDeps: {
  include: [
    'lodash-es',                              // 强制预打包重型依赖
    'cjs-package',                            // 导致互操作问题的 CJS 依赖
    'deep-lib/components/**',                 // 深层导入的 glob 模式
  ],
  exclude: ['local-esm-package'],             // 排除的必须是有效的 ESM
  force: true,                                // 忽略缓存并重新优化（临时调试用）
}
```

### 常见陷阱

#### 开发与构建不一致

开发使用 esbuild/Rolldown 进行转换，构建使用 Rolldown 进行打包。CJS 库在这两种模式下可能行为不同。部署前务必用 `vite build && vite preview` 验证。

#### 部署后过期的块

新构建会生成新的块哈希。活跃会话中的用户会请求已不存在的旧文件名。Vite 没有内置解决方案。缓解措施：

- 在部署窗口期间保留旧的 `dist/assets/` 文件
- 在路由器中捕获动态导入错误并重新加载页面

#### Docker 与容器

Vite 默认绑定到 `localhost`，容器外部无法访问：

```typescript
// vite.config.ts — Docker/容器配置
server: {
  host: true,                                  // 绑定到 0.0.0.0
  hmr: { clientPort: 3000 },                   // 经过反向代理时使用
}
```

#### 单体仓库文件访问

Vite 限制对项目根目录的文件提供。根目录外的包会被阻止：

```typescript
// vite.config.ts — 单体仓库文件访问
server: {
  fs: {
    allow: ['..'],                             // 允许父目录（工作区根目录）
  },
}
```

### 反模式

```typescript
// 错误：将 envPrefix 设为 '' 会向客户端暴露所有环境变量（包括密钥）
envPrefix: ''

// 错误：假设应用源码中可以使用 require() — Vite 以 ESM 优先
const lib = require('some-lib')                // 应使用 import

// 错误：将每个 node_module 拆分为独立块 — 产生成百上千个小文件
manualChunks(id) {
  if (id.includes('node_modules')) {
    return id.split('node_modules/')[1].split('/')[0]   // 每个包一个块
  }
}

// 错误：库模式下未外部化 peer 依赖 — 导致重复运行时错误
// 使用 build.lib 但未设置 rolldownOptions.external

// 错误：使用已弃用的 esbuild 压缩工具
build: { minify: 'esbuild' }                  // 应使用 'oxc'（默认）或 'terser'

// 错误：通过重新赋值修改 import.meta.hot.data
import.meta.hot.data = { count: 0 }           // 错误：应修改属性而非重新赋值
import.meta.hot.data.count = 0                 // 正确
```

**流程反模式：**

- **`vite preview` 不是生产服务器** — 它只是对构建后打包文件的冒烟测试。请将 `dist/` 部署到实际静态主机（NGINX、Cloudflare Pages、Vercel 静态）或使用多阶段 Dockerfile。
- **期望 `vite build` 进行类型检查** — 它只进行转译。类型错误会静默地进入生产环境。请添加 `vite-plugin-checker` 或在 CI 中运行 `tsc --noEmit`。
- **默认引入 `@vitejs/plugin-legacy`** — 会使打包文件膨胀约 40%，破坏 Source Map 打包分析器，且对 95% 以上的现代浏览器用户来说不必要。请基于实际分析数据而非假设来决定是否使用。
- **手动通过重复的 30+ 个 `resolve.alias` 条目管理 `tsconfig.json` 路径** — 请使用 `vite-tsconfig-paths` 替代。由于 Excalidraw 和 PostHog 中已观察到此问题，新项目中请避免。
- **依赖变更后留下过期的 `node_modules/.vite`** — 预打包缓存的陈旧条目会导致幽灵错误。切换分支或修补依赖后请清除缓存。

## 快速参考

| 模式 | 使用时机 |
|---------|-------------|
| `defineConfig` | 始终使用 — 提供类型推断 |
| `loadEnv(mode, root, ['VITE_'])` | 在配置中访问环境变量（明确前缀） |
| `vite-plugin-checker` | TypeScript 应用（填补类型检查缺口） |
| `vite-tsconfig-paths` | 替代手动 `resolve.alias` |
| `optimizeDeps.include` | 导致互操作问题的 CJS 依赖 |
| `server.proxy` | 开发期间将 API 请求路由到后端 |
| `server.host: true` | Docker、容器、远程访问 |
| `server.warmup.clientFiles` | 预转换热路径路由 |
| `build.lib` + `external` | 发布 npm 包 |
| `manualChunks`（对象形式）| 分割供应商打包文件 |
| `vite --profile` | 调试慢速开发服务器 |
| `vite build && vite preview` | 生产打包文件的本地冒烟测试（非生产服务器） |

## 相关技能

- `frontend-patterns` — React 组件模式
- `docker-patterns` — 使用 Vite 的容器化开发
- `nextjs-turbopack` — Next.js 替代打包工具

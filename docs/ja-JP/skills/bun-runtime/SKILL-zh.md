---
name: bun-runtime
description: Bun 作为运行时、包管理器、打包器、测试运行器。选择 Bun 与 Node 时的考量、迁移说明、Vercel 支持。
origin: ECC
translated_from: SKILL.md
translated_at: 2026-06-21
---

# Bun 运行时

Bun 是一个快速的全能 JavaScript 运行时与工具包：运行时、包管理器、打包器、测试运行器。

## 使用时机

- **推荐使用 Bun**：新的 JS/TS 项目、安装/运行速度关键的脚本、在 Bun 运行时上的部署、需要单一工具链（运行+安装+测试+构建）时。
- **推荐使用 Node**：需要最大生态系统兼容性、依赖 Node 的传统工具、或某些依赖存在已知的 Bun 兼容性问题时。

使用时机：采用 Bun、从 Node 迁移、编写或调试 Bun 脚本/测试、在 Vercel 或其他平台上配置 Bun 时。

## 工作原理

- **运行时**：可即插即用的 Node 运行时替代（基于 JavaScriptCore 构建，使用 Zig 实现）。
- **包管理器**：`bun install` 比 npm/yarn 快得多。锁定文件默认为 `bun.lock`（文本格式）。旧版本曾使用 `bun.lockb`（二进制格式）。
- **打包器**：用于应用和库的内置打包器与转译器。
- **测试运行器**：内置 `bun test`，提供类似 Jest 的 API。

**从 Node 迁移**：将 `node script.js` 替换为 `bun run script.js` 或 `bun script.js`。使用 `bun install` 替代 `npm install`。大多数包都能正常工作。npm 脚本使用 `bun run`。`bun x` 用于类似 npx 的一次性执行。支持 Node 内置模块。为提升性能，优先使用 Bun 通道（如果存在）。

**Vercel**：在项目设置中将运行时配置为 Bun。构建：`bun run build` 或 `bun build ./src/index.ts --outdir=dist`。安装：为确保可重复部署，使用 `bun install --frozen-lockfile`。

## 示例

### 运行与安装

```bash
# 安装依赖（创建/更新 bun.lock 或 bun.lockb）
bun install

# 运行脚本或文件
bun run dev
bun run src/index.ts
bun src/index.ts
```

### 脚本与环境变量

```bash
bun run --env-file=.env dev
FOO=bar bun run script.ts
```

### 测试

```bash
bun test
bun test --watch
```

```typescript
// test/example.test.ts
import { expect, test } from "bun:test";

test("add", () => {
  expect(1 + 2).toBe(3);
});
```

## 常见问题

- `bun install` 会创建 `node_modules`，但由于大量使用符号链接，其结构有所不同。
- 旧的依赖可能存在 Bun 兼容性问题。请回退到 Node。
- 在 Vercel 上使用 Bun 时，配置和构建命令是必需的。

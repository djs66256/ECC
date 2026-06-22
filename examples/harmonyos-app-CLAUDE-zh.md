# HarmonyOS 应用项目 CLAUDE.md

这是一个面向 HarmonyOS（鸿蒙操作系统）应用程序的项目级 CLAUDE.md 示例。请将其放置于项目根目录。

## 项目概览

[简要描述您的应用——功能、目标设备、API 级别]

## 核心规则

### 1. 技术栈约束

- 平台：HarmonyOS (ArkTS/TypeScript)，优先使用最新的稳定官方 API
- 状态管理：**仅限 V2**（`@ComponentV2`、`@Local`、`@Param`、`@Event`、`@Provider`、`@Consumer`、`@Monitor`、`@Computed`）
- 路由：**仅限 Navigation**（`Navigation` + `NavPathStack` + `NavDestination`）
- 架构：MVVM（Model-View-ViewModel）加模块化分层——视图层仅负责渲染，所有业务逻辑放在 ViewModel 中
- 组件优先级：模块内可复用组件 > 跨模块共享组件 > 第三方库

### 2. 代码组织

- 宁多小文件，勿少大文件
- 高内聚、低耦合
- 每文件目标 200-400 行，最多 800 行
- 按特性/领域组织，而非按类型

### 3. 代码风格

- 代码、注释和文档中不使用 emoji
- 不可变性——绝不直接修改对象
- 字符串使用双引号；必须加分号
- 绝不使用 `var`——优先用 `const`，其次 `let`
- 不使用 `any` 类型——所有方法、参数、返回值均需完整的类型注解
- 命名规范：变量/函数使用 `camelCase`（驼峰命名），类/接口使用 `PascalCase`（帕斯卡命名），常量使用 `UPPER_SNAKE_CASE`（大写蛇形命名）
- 文件头：`@file` + `@author`；所有方法需要 JSDoc，包含 `@param` 和 `@returns`

### 4. 布局与交互

- 使用 `layoutWeight(1)` 实现均匀分布——避免使用 `SpaceAround`/`SpaceBetween`
- 使用百分比/布局权重/自适应单位——不硬编码固定尺寸（图标除外）
- 将 UI 常量定义为资源，通过 `$r()` 引用
- 新增颜色资源需同时支持浅色和深色主题

### 5. 构建与验证

```bash
# 构建 HAP 包
hvigorw assembleHap -p product=default
```

- 每次实现后运行构建以验证编译
- 不确定的 API 用法请查阅华为官方开发者文档——切勿猜测

### 6. 测试

- TDD（测试驱动开发）：先编写测试
- 工具函数和 ViewModel 编写单元测试
- 关键用户流程编写 UI 测试
- 业务逻辑覆盖率最低 80%

### 7. 安全

- 不硬编码密钥
- 使用系统 API 前，在 `module.json5` 中确认权限
- 验证所有用户输入
- 所有网络请求使用 HTTPS

## 文件结构

```
src/
|-- entry/            # 应用入口，框架初始化
|-- core/             # 核心框架层
|-- shared/           # 共享契约层
|-- packages/         # 业务特性包
```

## 可用命令

- `/plan` — 创建实现计划
- `/code-review` — 代码质量审查
- `/build-fix` — 修复构建错误

## Git 工作流

- 常规提交（Conventional Commits）：`feat:`、`fix:`、`refactor:`、`docs:`、`test:`
- 不直接提交到 main 分支
- 拉取请求（PR）需要审查
- 合并前所有测试必须通过

---
translated_from: patterns.md
translated_at: 2026-06-21
---

> 此文件使用 Web 特有的模式扩展了 [common/patterns.md](../common/patterns.md)。

# Web 模式

## 组件组合

### 复合组件 (Compound Components)

当相关 UI 共享状态和交互语义时，使用复合组件 (Compound Components)：

```tsx
<Tabs defaultValue="overview">
  <Tabs.List>
    <Tabs.Trigger value="overview">Overview</Tabs.Trigger>
    <Tabs.Trigger value="settings">Settings</Tabs.Trigger>
  </Tabs.List>
  <Tabs.Content value="overview">...</Tabs.Content>
  <Tabs.Content value="settings">...</Tabs.Content>
</Tabs>
```

- 父组件拥有状态
- 子组件通过 context 消费
- 在复杂 widget 中优先使用此模式而非 props 逐级传递

### 渲染属性 (Render Props) / 插槽 (Slots)

- 当行为共享但需要改变标记时，使用渲染属性 (Render Props) 或插槽 (Slots) 模式
- 将键盘处理、ARIA、焦点逻辑保持在无头 (headless) 层

### 容器/表示分离 (Container/Presentation Separation)

- 容器组件 (Container Component) 负责数据加载和副作用
- 表示组件 (Presentation Component) 接收 props 并渲染 UI
- 表示组件应保持纯粹

## 状态管理

分别处理以下类别：

| 关注意点 | 工具 |
|---------|------|
| 服务器状态 | TanStack Query、SWR、tRPC |
| 客户端状态 | Zustand、Jotai、signals |
| URL 状态 | search params、route segments |
| 表单状态 | React Hook Form 或同类方案 |

- 不要将服务器状态复制到客户端 store 中
- 应推导值而非存储冗余的计算状态

## URL 作为状态

将可共享的状态持久化到 URL：
- 筛选
- 排序顺序
- 分页
- 活动标签页
- 搜索查询

## 数据获取

### Stale-While-Revalidate

- 立即返回缓存数据
- 后台重新验证
- 优先使用现有库而非自行实现

### 乐观更新 (Optimistic Updates)

- 拍摄当前状态的快照
- 应用乐观更新
- 失败时回滚
- 回滚时提供可见的错误反馈

### 并行加载 (Parallel Loading)

- 并行获取独立的数据
- 避免父子请求的水瀑 (waterfall) 效应
- 在有充分理由时，预取下一个路由或状态

> 本文扩展了 [common/patterns.md](../common/patterns.md) 中与 Web 相关的模式。

# Web 模式

## 组件组合

### 复合组件

当相关 UI 共享状态和交互语义时，使用复合组件：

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
- 对于复杂组件，优先使用此模式而非 prop drilling

### 渲染属性 / 插槽

- 当行为共享但标记结构必须变化时，使用渲染属性（Render Props）或插槽模式
- 将键盘处理、ARIA 和焦点逻辑保持在无头层（headless layer）中

### 容器 / 展示分离

- 容器组件负责数据加载和副作用
- 展示组件接收 props 并渲染 UI
- 展示组件应保持纯粹

## 状态管理

将这些分开处理：

| 关注点 | 工具 |
|---------|------|
| 服务端状态 | TanStack Query、SWR、tRPC |
| 客户端状态 | Zustand、Jotai、signals |
| URL 状态 | search params、route segments |
| 表单状态 | React Hook Form 或同类工具 |

- 不要将服务端状态复制到客户端存储中
- 推导值而非存储冗余的计算状态

## URL 即状态

将可共享的状态持久化到 URL 中：
- 筛选条件
- 排序顺序
- 分页
- 活动标签页
- 搜索查询

## 数据获取

### Stale-While-Revalidate（过时重新验证）

- 立即返回缓存数据
- 后台重新验证
- 优先使用现有库，而非自行实现

### 乐观更新

- 快照当前状态
- 应用乐观更新
- 失败时回滚
- 回滚时发出可见的错误反馈

### 并行加载

- 并行获取独立数据
- 避免父子请求瀑布（request waterfalls）
- 在合理的情况下预取可能的下一路由或状态

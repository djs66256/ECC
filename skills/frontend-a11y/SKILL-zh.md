---
name: frontend-a11y
description: >
  React 和 Next.js 的无障碍模式 (Accessibility Patterns) — 语义化 HTML (Semantic HTML)、
  ARIA 属性、表单标签、键盘导航 (Keyboard Navigation)、焦点管理 (Focus Management)
  以及屏幕阅读器支持 (Screen Reader Support)。
  在构建任何交互式 UI 组件或表单时使用。
metadata:
  origin: community
translated_from: frontend-a11y/SKILL.md
translated_at: 2026-06-22
---

# 前端无障碍模式 (Frontend Accessibility Patterns)

React 和 Next.js 的实用无障碍模式 (Accessibility Patterns)。涵盖代码审查中最常被指出的问题：缺少表单标签、ARIA 用法不正确、非语义化交互元素以及键盘导航 (Keyboard Navigation) 失效。

## 何时使用 (When to Activate)

- 构建或审查表单组件（`<input>`、`<select>`、`<textarea>`）
- 创建交互式元素（模态框、下拉菜单、工具提示、标签页）
- 使用带 `onClick` 的 `<div>` 或 `<span>`
- 为任何元素添加 `aria-*` 属性
- 实现键盘导航或焦点管理 (Focus Management)
- 收到来自代码审查工具（CodeRabbit、ESLint a11y）的无障碍反馈
- 构建必须支持屏幕阅读器 (Screen Reader) 的组件

## 表单无障碍 (Form Accessibility)

缺少 `htmlFor` / `id` 配对以及未关联的错误消息是代码审查中最常被指出的问题。

### 标签关联 (Label Connection)

```tsx
// BAD: label has no connection to input — screen readers cannot associate them
<label>Email</label>
<input type="email" />

// GOOD: htmlFor matches input id
<label htmlFor="email">Email</label>
<input id="email" type="email" />
```

### 必填字段 (Required Fields)

```tsx
// BAD: visual-only asterisk conveys nothing to screen readers
<label htmlFor="email">Email *</label>
<input id="email" type="email" />

// GOOD: required enables native browser validation; aria-required signals it to screen readers
<label htmlFor="email">
  Email <span aria-hidden="true">*</span>
</label>
<input id="email" type="email" required aria-required="true" />
```

### 错误消息 (Error Messages)

```tsx
// BAD: error text exists visually but is not linked to the input
<input id="email" type="email" />
<span className="error">Invalid email address</span>

// GOOD: aria-describedby connects input to its error message
// aria-invalid signals the invalid state to screen readers
<input
  id="email"
  type="email"
  aria-describedby="email-error"
  aria-invalid={!!error}
/>
{error && (
  <span id="email-error" role="alert">
    {error}
  </span>
)}
```

### 完整无障碍表单 (Complete Accessible Form)

```tsx
interface LoginFormProps {
  onSubmit: (email: string, password: string) => void;
}

export function LoginForm({ onSubmit }: LoginFormProps) {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [errors, setErrors] = useState<{ email?: string; password?: string }>({});

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    const newErrors: typeof errors = {};
    if (!email) newErrors.email = 'Email is required';
    if (!password) newErrors.password = 'Password is required';
    if (Object.keys(newErrors).length) {
      setErrors(newErrors);
      return;
    }
    onSubmit(email, password);
  };

  return (
    <form onSubmit={handleSubmit} noValidate>
      <div>
        <label htmlFor="email">
          Email <span aria-hidden="true">*</span>
        </label>
        <input
          id="email"
          type="email"
          value={email}
          onChange={e => setEmail(e.target.value)}
          aria-required="true"
          aria-describedby={errors.email ? 'email-error' : undefined}
          aria-invalid={!!errors.email}
          autoComplete="email"
        />
        {errors.email && (
          <span id="email-error" role="alert">
            {errors.email}
          </span>
        )}
      </div>

      <div>
        <label htmlFor="password">
          Password <span aria-hidden="true">*</span>
        </label>
        <input
          id="password"
          type="password"
          value={password}
          onChange={e => setPassword(e.target.value)}
          aria-required="true"
          aria-describedby={errors.password ? 'password-error' : undefined}
          aria-invalid={!!errors.password}
          autoComplete="current-password"
        />
        {errors.password && (
          <span id="password-error" role="alert">
            {errors.password}
          </span>
        )}
      </div>

      <button type="submit">Log in</button>
    </form>
  );
}
```

## 语义化 HTML (Semantic HTML)

使用与意图匹配的元素。屏幕阅读器 (Screen Reader) 和键盘用户依赖原生语义 (Native Semantics)。

```tsx
// BAD: div has no role, no keyboard support, no accessible name
<div onClick={handleClick}>Submit</div>

// GOOD: button is focusable, activates on Enter/Space, announces as "button"
<button type="button" onClick={handleClick}>Submit</button>
```

```tsx
// BAD: non-semantic navigation
<div onClick={() => navigate('/home')}>Home</div>

// GOOD: anchor supports right-click, middle-click, and keyboard navigation
<a href="/home">Home</a>
```

```tsx
// BAD: heading hierarchy skipped (h1 to h4)
<h1>Dashboard</h1>
<h4>Recent Activity</h4>

// GOOD: sequential heading levels
<h1>Dashboard</h1>
<h2>Recent Activity</h2>
```

## ARIA 属性 (ARIA Attributes)

仅在原生 HTML 语义 (Native HTML Semantics) 不足时使用 ARIA。错误的 ARIA 比没有 ARIA 更糟糕。

### aria-label 与 aria-labelledby

```tsx
// aria-label: inline string label — use when no visible label text exists
<button aria-label="Close modal">
  <XIcon />
</button>

// aria-labelledby: references another element's text — use when a visible label exists
<section aria-labelledby="section-title">
  <h2 id="section-title">Recent Orders</h2>
  {/* content */}
</section>
```

### aria-describedby

```tsx
// Provides supplementary description beyond the label
<button
  aria-describedby="delete-warning"
  onClick={handleDelete}
> Delete account
</button>
<p id="delete-warning">This action cannot be undone.</p>
```

### 动态内容的 aria-live (aria-live for Dynamic Content)

```tsx
// Use aria-live to announce content that updates without a page reload
// polite: waits for user to finish current action before announcing
// assertive: interrupts immediately — use only for urgent errors

export function StatusMessage({ message, isError }: { message: string; isError?: boolean }) {
  return (
    <div role="status" aria-live={isError ? 'assertive' : 'polite'} aria-atomic="true">
      {message}
    </div>
  );
}
```

### aria-expanded 和 aria-controls

```tsx
export function Accordion({ title, children }: { title: string; children: React.ReactNode }) {
  const [isOpen, setIsOpen] = useState(false);
  const contentId = useId();

  return (
    <div>
      <button aria-expanded={isOpen} aria-controls={contentId} onClick={() => setIsOpen(prev => !prev)}>
        {title}
      </button>
      <div id={contentId} hidden={!isOpen}>
        {children}
      </div>
    </div>
  );
}
```

## 键盘导航 (Keyboard Navigation)

每个交互式元素必须能够仅通过键盘 (Keyboard) 到达和操作。

### 自定义下拉菜单 (Custom Dropdown)

```tsx
export function Dropdown({ options, onSelect }: { options: string[]; onSelect: (value: string) => void }) {
  const [isOpen, setIsOpen] = useState(false);
  const [activeIndex, setActiveIndex] = useState(0);
  const listId = useId();

  if (!options.length) return null;

  const handleKeyDown = (e: React.KeyboardEvent) => {
    switch (e.key) {
      case 'ArrowDown':
        e.preventDefault();
        setActiveIndex(i => Math.min(i + 1, options.length - 1));
        break;
      case 'ArrowUp':
        e.preventDefault();
        setActiveIndex(i => Math.max(i - 1, 0));
        break;
      case 'Enter':
      case ' ':
        e.preventDefault();
        if (isOpen) onSelect(options[activeIndex]);
        setIsOpen(prev => !prev);
        break;
      case 'Escape':
        setIsOpen(false);
        break;
    }
  };

  return (
    <div
      role="combobox"
      aria-expanded={isOpen}
      aria-haspopup="listbox"
      aria-controls={listId}
      tabIndex={0}
      onKeyDown={handleKeyDown}
      onClick={() => setIsOpen(prev => !prev)}
    >
      <span>{options[activeIndex]}</span>
      {isOpen && (
        <ul id={listId} role="listbox">
          {options.map((option, index) => (
            <li
              key={option}
              role="option"
              aria-selected={index === activeIndex}
              onClick={() => {
                onSelect(option);
                setIsOpen(false);
              }}
            >
              {option}
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

## 焦点管理 (Focus Management)

当 UI 状态发生变化时，焦点 (Focus) 必须逻辑地移动——尤其是对于模态框和路由切换。

### 模态框焦点恢复 (Modal Focus Restoration)

> 此示例涵盖初始焦点和恢复。如需完整的焦点陷阱（Tab/Shift+Tab 在模态框内循环），请使用 [`focus-trap-react`](https://github.com/focus-trap/focus-trap-react) 等库，它处理了动态内容和嵌套 Portal 等边界情况。

```tsx
export function Modal({ isOpen, onClose, title, children }: { isOpen: boolean; onClose: () => void; title: string; children: React.ReactNode }) {
  const modalRef = useRef<HTMLDivElement>(null);
  const previousFocusRef = useRef<HTMLElement | null>(null);

  useEffect(() => {
    if (isOpen) {
      // Save currently focused element and move focus into modal
      previousFocusRef.current = document.activeElement as HTMLElement;
      modalRef.current?.focus();
    } else {
      // Restore focus to the element that opened the modal
      previousFocusRef.current?.focus();
    }
  }, [isOpen]);

  if (!isOpen) return null;

  return (
    <div ref={modalRef} role="dialog" aria-modal="true" aria-labelledby="modal-title" tabIndex={-1} onKeyDown={e => e.key === 'Escape' && onClose()}>
      <h2 id="modal-title">{title}</h2>
      {children}
      <button onClick={onClose}>Close</button>
    </div>
  );
}
```

## 图片和图标 (Images and Icons)

```tsx
// BAD: decorative icon announced as unlabeled image
<img src="/icon.svg" />

// GOOD: decorative image hidden from screen readers
<img src="/decoration.png" alt="" aria-hidden="true" />

// GOOD: meaningful image with descriptive alt text
<img src="/chart.png" alt="Monthly revenue increased 23% from January to March" />

// GOOD: icon button with accessible label
<button aria-label="Delete item">
  <TrashIcon aria-hidden="true" />
</button>
```

## 减少动效 (Reduced Motion)

尊重用户在操作系统设置中请求的减少动效偏好。

```tsx
export function useReducedMotion(): boolean {
  const [prefersReduced, setPrefersReduced] = useState(false);

  useEffect(() => {
    const mq = window.matchMedia('(prefers-reduced-motion: reduce)');
    setPrefersReduced(mq.matches);
    const handler = (e: MediaQueryListEvent) => setPrefersReduced(e.matches);
    mq.addEventListener('change', handler);
    return () => mq.removeEventListener('change', handler);
  }, []);

  return prefersReduced;
}

// Usage
export function AnimatedCard({ children }: { children: React.ReactNode }) {
  const reduceMotion = useReducedMotion();

  return (
    <div
      style={{
        transition: reduceMotion ? 'none' : 'transform 300ms ease'
      }}
    >
      {children}
    </div>
  );
}
```

## 反模式 (Anti-Patterns)

```tsx
// BAD: onClick on non-interactive element with no keyboard support
<div onClick={handleClick}>Click me</div>

// BAD: aria-label on a div that has no role
<div aria-label="Navigation">...</div>

// BAD: placeholder used as a substitute for label
<input placeholder="Enter your email" />

// BAD: positive tabIndex creates unpredictable tab order
<button tabIndex={3}>Submit</button>

// BAD: aria-hidden on a focusable element — keyboard users get trapped
<button aria-hidden="true">Open</button>

// BAD: role="button" on div without keyboard handler
<div role="button" onClick={handleClick}>Submit</div>
// Missing: tabIndex={0}, onKeyDown for Enter/Space
```

## 检查清单 (Checklist)

在提交任何交互式组件进行审查之前：

- [ ] 每个 `<input>`、`<select>` 和 `<textarea>` 都通过 `htmlFor`/`id` 关联了 `<label>`
- [ ] 错误消息通过 `aria-describedby` 关联，并标记了 `role="alert"`
- [ ] 没有在 `<div>` 或 `<span>` 上使用 `onClick` 而不带 `role`、`tabIndex` 和 `onKeyDown`
- [ ] 纯图标按钮带有 `aria-label`
- [ ] 装饰性图片使用 `alt=""` 和 `aria-hidden="true"`
- [ ] 模态框在关闭时恢复焦点（如需带 Tab/Shift+Tab 循环的完整焦点捕获，请使用 `focus-trap-react` 等库）
- [ ] 动态内容更新使用 `aria-live`
- [ ] 动画效果尊重 `prefers-reduced-motion`

## 相关技能 (Related Skills)

- `frontend-patterns` — 通用 React 组件和状态模式
- `design-system` — 设计令牌和组件一致性
- `motion-ui` — 考虑无障碍性的动画模式

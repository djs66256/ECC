---
name: design-system
description: 使用此技能生成或审核设计系统、检查视觉一致性、审查涉及样式的 PR。
metadata:
  origin: ECC
translated_from: design-system/SKILL.md
translated_at: 2026-06-22
---

# 设计系统 (Design System) — 生成与审核视觉系统 (Visual System)

## 何时使用 (When to Use)

- 启动需要设计系统的新项目
- 审核现有代码库的视觉一致性
- 在重新设计之前 — 了解现有状况
- 当界面看起来"不对劲"但说不清原因时
- 审查涉及样式 (Styling) 的 PR

## 工作原理 (How It Works)

### 模式 1：生成设计系统 (Generate Design System)

分析你的代码库并生成一套统一的设计系统：

```
1. Scan CSS/Tailwind/styled-components for existing patterns
2. Extract: colors, typography, spacing, border-radius, shadows, breakpoints
3. Research 3 competitor sites for inspiration (via browser MCP)
4. Propose a design token set (JSON + CSS custom properties)
5. Generate DESIGN.md with rationale for each decision
6. Create an interactive HTML preview page (self-contained, no deps)
```

输出：`DESIGN.md` + `design-tokens.json` + `design-preview.html`

### 模式 2：视觉审核 (Visual Audit)

从 10 个维度对你的界面进行评分（每个维度 0-10 分）：

```
1. Color consistency — are you using your palette or random hex values?
2. Typography hierarchy — clear h1 > h2 > h3 > body > caption?
3. Spacing rhythm — consistent scale (4px/8px/16px) or arbitrary?
4. Component consistency — do similar elements look similar?
5. Responsive behavior — fluid or broken at breakpoints?
6. Dark mode — complete or half-done?
7. Animation — purposeful or gratuitous?
8. Accessibility — contrast ratios, focus states, touch targets
9. Information density — cluttered or clean?
10. Polish — hover states, transitions, loading states, empty states
```

每个维度都会获得评分、具体示例及带有精确文件:行号的修复建议。

### 模式 3：AI 粗糙设计检测 (AI Slop Detection)

识别常见的 AI 生成设计模式：

```
- Gratuitous gradients on everything
- Purple-to-blue defaults
- "Glass morphism" cards with no purpose
- Rounded corners on things that shouldn't be rounded
- Excessive animations on scroll
- Generic hero with centered text over stock gradient
- Sans-serif font stack with no personality
```

## 示例 (Examples)

**为 SaaS 应用生成设计系统：**
```
/design-system generate --style minimal --palette earth-tones
```

**审核现有界面：**
```
/design-system audit --url http://localhost:3000 --pages / /pricing /docs
```

**检查 AI 粗糙设计：**
```
/design-system slop-check
```

# KodNest Premium Build System - Quick Reference

## CSS Custom Properties

```css
/* Colors */
--color-background: #F7F6F3
--color-text-primary: #111111
--color-accent: #8B0000
--color-success: #4A6741
--color-warning: #B8860B

/* Spacing */
--space-xs: 8px
--space-sm: 16px
--space-md: 24px
--space-lg: 40px
--space-xl: 64px

/* Typography */
--font-serif: 'Crimson Pro', 'Georgia', serif
--font-sans: 'Inter', sans-serif
--font-size-body: 16px
--line-height-body: 1.7
--text-max-width: 720px

/* Transitions */
--transition-standard: 150ms ease-in-out

/* Layout */
--workspace-width: 70%
--panel-width: 30%
```

## Component Classes

### Layout
```html
<div class="app-container">
  <header class="top-bar">...</header>
  <section class="context-header">...</section>
  <main class="main-content">
    <div class="primary-workspace">...</div>
    <aside class="secondary-panel">...</aside>
  </main>
  <footer class="proof-footer">...</footer>
</div>
```

### Buttons
```html
<button class="btn btn--primary">Primary</button>
<button class="btn btn--secondary">Secondary</button>
<button class="btn btn--success">Success</button>
```

### Cards
```html
<div class="card">
  <h3 class="card__title">Title</h3>
  <div class="card__content">Content</div>
</div>
```

### Inputs
```html
<input type="text" class="input" placeholder="Text">
<textarea class="input" placeholder="Textarea"></textarea>
```

### Prompt Box
```html
<div class="prompt-box">
  <div class="prompt-box__content">Prompt text here</div>
</div>
```

### Error State
```html
<div class="error-state">
  <h4 class="error-state__title">What went wrong</h4>
  <p class="error-state__message">Explanation</p>
  <p class="error-state__solution">How to fix</p>
</div>
```

### Empty State
```html
<div class="empty-state">
  <h3 class="empty-state__title">Nothing here yet</h3>
  <p class="empty-state__message">Why it's empty</p>
  <button class="btn btn--primary">Take action</button>
</div>
```

### Status Badges
```html
<div class="top-bar__status top-bar__status--not-started">Not Started</div>
<div class="top-bar__status top-bar__status--in-progress">In Progress</div>
<div class="top-bar__status top-bar__status--shipped">Shipped</div>
```

### Proof Checklist
```html
<ul class="proof-checklist">
  <li class="proof-checklist__item">
    <div class="proof-checklist__checkbox"></div>
    <span>UI Built</span>
  </li>
</ul>
```

## Utility Classes

```css
.text-center          /* Center align text */
.mb-sm, .mb-md, .mb-lg   /* Margin bottom */
.mt-sm, .mt-md, .mt-lg   /* Margin top */
```

## Typography Scale

```
H1: 48px (serif)
H2: 36px (serif)
H3: 24px (serif)
H4: 18px (serif)
Body: 16px (sans-serif)
Small: 14-15px (sans-serif)
```

## Spacing Scale

```
8px  → Small gaps, icon spacing
16px → Standard padding, button spacing
24px → Card padding, section gaps
40px → Page margins, large sections
64px → Hero sections, major divisions
```

## Color Usage

```
#F7F6F3 → Background (always)
#111111 → Primary text
#8B0000 → Accent (sparingly: primary buttons, important states)
#4A6741 → Success states
#B8860B → Warning states
```

## Rules to Remember

1. **Never use random spacing** — stick to 8/16/24/40/64px
2. **Maximum 4 colors** — no exceptions
3. **Serif for headings** — Crimson Pro
4. **Sans-serif for body** — Inter
5. **Text max-width** — 720px for readability
6. **Transitions** — 150-200ms, ease-in-out only
7. **No gradients** — solid colors only
8. **No shadows** — subtle borders instead
9. **Background** — always #F7F6F3, never white
10. **Accent red** — use intentionally, not everywhere

## Import Fonts

```html
<link href="https://fonts.googleapis.com/css2?family=Crimson+Pro:wght@400;600&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

## Import Design System

```html
<link rel="stylesheet" href="src/styles/design-system.css">
```

---

**Everything must feel like one mind designed it.**

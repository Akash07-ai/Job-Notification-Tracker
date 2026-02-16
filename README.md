# KodNest Premium Build System
## Design System Documentation

---

## Design Philosophy

**Calm. Intentional. Coherent. Confident.**

This is not a flashy product. This is a serious B2C tool built for professionals who value clarity over noise.

### What We Are:
- Calm and intentional in every interaction
- Coherent across all touchpoints
- Confident in our design decisions

### What We Are Not:
- Flashy or loud
- Playful or hackathon-style
- Gradient-heavy or glassmorphic
- Animation-heavy or distracting

---

## Color System

**Maximum 4 colors across the entire system.**

```css
Background:    #F7F6F3  (off-white, never pure white)
Primary Text:  #111111  (near black)
Accent:        #8B0000  (deep red, used sparingly)
Success:       #4A6741  (muted green)
Warning:       #B8860B  (muted amber)
```

### Usage Rules:
- Background is always #F7F6F3
- Text is always #111111 or rgba(17, 17, 17, 0.7) for secondary
- Accent red is for primary actions and important states only
- No gradients, no overlays, no color mixing

---

## Typography

### Font Families:
- **Headings:** Crimson Pro (serif) — large, confident, generous spacing
- **Body:** Inter (sans-serif) — clean, readable, professional

### Font Sizes:
```
H1: 48px
H2: 36px
H3: 24px
H4: 18px
Body: 16px
Small: 14-15px
```

### Typography Rules:
- Line height for body text: 1.6–1.8
- Maximum width for text blocks: 720px
- Letter spacing for headings: -0.02em
- No decorative fonts
- No random sizes outside the scale

---

## Spacing System

**Consistent scale only. Never use random values.**

```
8px   (--space-xs)   Small gaps, icon spacing
16px  (--space-sm)   Standard padding, button spacing
24px  (--space-md)   Card padding, section gaps
40px  (--space-lg)   Page margins, large sections
64px  (--space-xl)   Hero sections, major divisions
```

### Rules:
- Never use 13px, 27px, or any value outside this scale
- Whitespace is part of the design
- More space = more confidence

---

## Global Layout Structure

Every page follows this exact structure:

```
[Top Bar]
    ↓
[Context Header]
    ↓
[Primary Workspace (70%) | Secondary Panel (30%)]
    ↓
[Proof Footer]
```

### 1. Top Bar
- **Left:** Project name (serif, 18px)
- **Center:** Progress indicator (Step X / Y)
- **Right:** Status badge (Not Started / In Progress / Shipped)
- **Height:** Auto, padding 16px 40px
- **Border:** 1px bottom, rgba(17, 17, 17, 0.1)

### 2. Context Header
- **Purpose:** Large serif headline + 1-line subtext
- **Padding:** 64px 40px
- **No hype language:** Clear, direct purpose statement
- **Border:** 1px bottom

### 3. Primary Workspace (70% width)
- Main product interaction area
- Clean cards with consistent padding (24px)
- Predictable components
- No crowding

### 4. Secondary Panel (30% width)
Contains:
- Step explanation (short, clear)
- Copyable prompt box
- Action buttons: Copy, Build in Lovable, It Worked, Error, Add Screenshot
- Calm styling, no visual noise

### 5. Proof Footer
- Persistent bottom section
- Checklist style: □ UI Built □ Logic Working □ Test Passed □ Deployed
- Each checkbox requires user proof input
- Padding: 24px 40px
- Border: 1px top

---

## Component Library

### Buttons

**Primary Button:**
```css
Background: #8B0000 (deep red)
Text: #F7F6F3
Border: 1px solid #8B0000
Padding: 16px 24px
Border radius: 4px
Hover: #6D0000
```

**Secondary Button:**
```css
Background: transparent
Text: #111111
Border: 1px solid #111111
Padding: 16px 24px
Border radius: 4px
Hover: Background #111111, Text #F7F6F3
```

**Success Button:**
```css
Background: #4A6741
Text: #F7F6F3
Border: 1px solid #4A6741
Hover: #3A5233
```

### Cards
```css
Padding: 24px
Border: 1px solid rgba(17, 17, 17, 0.1)
Border radius: 4px
Background: #F7F6F3
No shadows
Margin bottom: 24px
```

### Inputs
```css
Width: 100%
Padding: 16px
Border: 1px solid rgba(17, 17, 17, 0.2)
Border radius: 4px
Font size: 15px
Focus: Border color #8B0000
No heavy shadows
```

### Prompt Box
```css
Background: rgba(17, 17, 17, 0.03)
Border: 1px solid rgba(17, 17, 17, 0.1)
Padding: 24px
Font: Courier New, monospace
Font size: 14px
Border radius: 4px
```

---

## Interaction Rules

### Transitions:
- Duration: 150–200ms
- Easing: ease-in-out
- No bounce, no parallax, no spring animations

### Hover States:
- Buttons: Background color change only
- Links: Underline or color change
- Cards: No hover effect (cards are not clickable containers)

### Focus States:
- Inputs: Border color changes to accent red
- Buttons: Subtle outline
- No glow effects

---

## Error & Empty States

### Error States:
```
Structure:
- Title: What went wrong (serif, 18px, red)
- Message: Clear explanation
- Solution: How to fix it

Style:
- Border: 1px solid #8B0000
- Background: rgba(139, 0, 0, 0.05)
- Padding: 24px
- Never blame the user
```

### Empty States:
```
Structure:
- Title: What's missing (serif, 24px)
- Message: Why it's empty
- Action: Clear next step button

Style:
- Centered text
- Padding: 64px
- Never feel dead or abandoned
```

---

## Status Badges

```css
Not Started:
  Border: 1px solid rgba(17, 17, 17, 0.2)
  Color: rgba(17, 17, 17, 0.6)

In Progress:
  Border: 1px solid #8B0000
  Color: #8B0000

Shipped:
  Border: 1px solid #4A6741
  Color: #4A6741

All badges:
  Padding: 8px 16px
  Border radius: 4px
  Font size: 14px
  Font weight: 500
```

---

## Design Consistency Checklist

Before shipping any component or page, verify:

- [ ] Background is #F7F6F3, not pure white
- [ ] Headings use Crimson Pro (serif) with generous spacing
- [ ] Body text uses Inter (sans-serif), 16px, line-height 1.7
- [ ] Accent color #8B0000 is used sparingly
- [ ] Spacing uses only 8/16/24/40/64px scale
- [ ] Maximum 4 colors used across entire UI
- [ ] No gradients, no glassmorphism, no neon
- [ ] Transitions are 150–200ms, ease-in-out
- [ ] Text blocks max width is 720px
- [ ] All borders are 1px, subtle
- [ ] No drop shadows on cards
- [ ] Button hover states are consistent
- [ ] Error messages explain + provide solution
- [ ] Empty states provide next action

---

## File Structure

```
KodNest-Premium-Build-System/
├── index.html                          # Demo page
├── src/
│   ├── styles/
│   │   └── design-system.css          # Core design system
│   └── components/
│       └── (component files)
└── README.md                           # This file
```

---

## Usage Guidelines

### For Developers:
1. Import design-system.css in every page
2. Use CSS custom properties (--space-md, --color-accent, etc.)
3. Never override spacing or colors with inline styles
4. Follow the layout structure exactly
5. Test on off-white background, not white

### For Designers:
1. Every design must pass the consistency checklist
2. When in doubt, add more whitespace
3. Use serif for headlines, sans-serif for body
4. Accent red is precious — use it intentionally
5. This is not a playground — stay calm and coherent

---

## Version
1.0.0 — Initial Design System

---

**Remember:** Everything must feel like one mind designed it. No visual drift. No exceptions.

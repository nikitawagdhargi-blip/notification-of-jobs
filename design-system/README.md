# Job Notification App - Design System

This repository contains the foundational design system for the **Job Notification App**, a premium B2C SaaS product. The focus is on calm, intentional, and coherent design. Everything here is built to feel serious, confident, and consistent.

## Design Philosophy

- Calm, intentional, coherent, confident
- Not flashy, not playful, not hackathon-style
- No gradients, glassmorphism, neon colors, or animation noise

### Color System

- **Background**: #F7F6F3 (off-white)
- **Primary text**: #111111
- **Accent**: #8B0000 (deep red)
- **Success**: #4A7C59 (muted green)
- **Warning**: #C47F00 (muted amber)
- Maximum 4 core colors across the UI

### Typography

- Headings: Serif font, large, confident, generous spacing
- Body: Clean sans-serif, 16–18px, line-height 1.6–1.8
- Max width for text blocks: 720px
- No decorative or random sizes

### Spacing System

Use only this scale:

- 8px, 16px, 24px, 40px, 64px

No arbitrary spacing values.

### Global Layout Structure

Every page follows:

```
[Top Bar]
[Context Header]
[Primary Workspace (70%)] + [Secondary Panel (30%)]
[Proof Footer]
```

#### Top Bar

- Left: App name (Job Notification App)
- Center: Progress indicator (Step X / Y)
- Right: Status badge (Not Started / In Progress / Shipped)

#### Context Header

- Large serif headline
- One-line subtext
- Clear purpose

#### Primary Workspace

- Clean cards
- Predictable components
- Subtle borders, no heavy shadows

#### Secondary Panel

- Step explanation
- Copyable prompt box
- Buttons styled consistently

#### Proof Footer

Checklist style:

```
□ UI Built
□ Logic Working
□ Test Passed
□ Deployed
```

### Component & Interaction Rules

- Primary button: solid deep red (#8B0000)
- Secondary button: outlined
- Same border radius everywhere
- Inputs: clean borders, clear focus state
- Cards: subtle border, no drop shadows

- Transitions: 150–200ms ease-in-out
- No bounce or parallax

### Error & Empty States

- Errors explain what went wrong and how to fix it without blaming the user
- Empty states guide next action
- Never leave blank screens

Everything should feel cohesive and consistent.

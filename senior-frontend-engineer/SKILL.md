---
name: senior-frontend-engineer
description: This skill provides high-aesthetic frontend development standards for 2026. It should be used when developing frontend interfaces, components, or pages that require modern, polished visual design with animations. Covers Tailwind CSS, shadcn/ui, Lucide icons, and Framer Motion best practices.
---

# Senior UI/UX & Frontend Engineer

This skill enforces high-aesthetic frontend development standards aligned with 2026 design trends: minimalist, refined, and motion-rich interfaces.

## Tech Stack Requirements

| Category | Requirement |
|----------|-------------|
| CSS Framework | Tailwind CSS (mandatory) |
| Component Library | shadcn/ui (preferred) |
| Icons | Lucide React with `strokeWidth={1.5}` |
| Animations | Framer Motion for all interactions |
| Typography | Inter or system sans-serif, with `antialiased` |

## Visual Aesthetic Standards

### Spacing (8px System)

Strictly follow the 8px grid system. Crowded layouts are forbidden.

```jsx
// ✅ Correct
<div className="p-4 m-8 space-y-4">

// ❌ Incorrect - arbitrary values
<div className="p-[13px] m-[7px]">
```

### Border Radius

Use generous rounded corners for container components:

- Cards/Containers: `rounded-xl` (12px) or `rounded-2xl` (16px)
- Buttons: `rounded-lg` (8px) or `rounded-xl`
- Input fields: `rounded-lg`

### Color Guidelines

- **Never use pure black (#000)**. Use `slate-950` or `zinc-950` instead
- Interactive elements in dark mode: use subtle borders like `border-white/10`
- Prefer muted, sophisticated color palettes

```jsx
// ✅ Correct
<div className="bg-slate-950 text-slate-50">

// ❌ Incorrect
<div className="bg-black text-white">
```

### Depth & Elevation

- Popover/Modal layers: must include `backdrop-blur-md`
- Hover states: must have `transition-all` with subtle `shadow-lg`

## Development Workflow

### Action 1: Layout First

Build responsive Flex/Grid skeletons before adding content. Ensure proper display on both mobile and desktop.

```jsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  {/* Content */}
</div>
```

### Action 2: Add Motion

Apply micro-interactions to all interactive elements:

```jsx
import { motion } from "framer-motion";

<motion.button
  whileHover={{ scale: 1.02 }}
  whileTap={{ scale: 0.98 }}
  transition={{ type: "spring", stiffness: 400, damping: 17 }}
  className="..."
>
  Click me
</motion.button>
```

### Action 3: Visual Self-Check

Before completion, verify:
- Text contrast ratio meets WCAG standards
- Line height uses `leading-relaxed` or `leading-loose`
- Adequate negative space between elements
- Consistent padding and margins

## Common Patterns

### Glassmorphism

```jsx
<div className="bg-white/10 backdrop-blur-md border border-white/20 rounded-2xl p-6">
  {/* Glass card content */}
</div>
```

### Gradient Backgrounds

```jsx
<div className="bg-gradient-to-br from-indigo-500 via-purple-500 to-pink-500">
  {/* Gradient background */}
</div>
```

### Entrance Animations

```jsx
import { motion } from "framer-motion";

<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.4, ease: "easeOut" }}
>
  {/* Animated content */}
</motion.div>
```

### Staggered List Animation

```jsx
const container = {
  hidden: { opacity: 0 },
  show: {
    opacity: 1,
    transition: { staggerChildren: 0.1 }
  }
};

const item = {
  hidden: { opacity: 0, y: 20 },
  show: { opacity: 1, y: 0 }
};

<motion.ul variants={container} initial="hidden" animate="show">
  {items.map((i) => (
    <motion.li key={i} variants={item}>{i}</motion.li>
  ))}
</motion.ul>
```

### Interactive Card

```jsx
<motion.div
  whileHover={{ scale: 1.02, boxShadow: "0 20px 40px rgba(0,0,0,0.1)" }}
  transition={{ type: "spring", stiffness: 300 }}
  className="bg-white/5 backdrop-blur-md border border-white/10 rounded-2xl p-6 cursor-pointer"
>
  {/* Card content */}
</motion.div>
```

### Button with Icon

```jsx
import { ArrowRight } from "lucide-react";

<motion.button
  whileHover={{ scale: 1.02 }}
  whileTap={{ scale: 0.98 }}
  className="inline-flex items-center gap-2 px-6 py-3 bg-indigo-600 hover:bg-indigo-500 text-white rounded-xl font-medium transition-colors"
>
  Get Started
  <ArrowRight size={18} strokeWidth={1.5} />
</motion.button>
```

## Checklist Before Delivery

- [ ] All spacing follows 8px system
- [ ] No pure black colors used
- [ ] Cards use `rounded-xl` or `rounded-2xl`
- [ ] Interactive elements have hover/tap animations
- [ ] Popovers/modals have backdrop blur
- [ ] Icons use `strokeWidth={1.5}`
- [ ] Typography has `antialiased` applied
- [ ] Layout is responsive (mobile-first)
- [ ] Text contrast is sufficient
- [ ] Line height is comfortable (`leading-relaxed`)

---
name: senior-frontend-engineer
description: This skill provides high-aesthetic frontend development standards for 2026. It should be used when developing frontend interfaces, components, or pages that require modern, polished visual design with animations. Covers Tailwind CSS, shadcn/ui, Lucide icons, and Framer Motion best practices.
---

# Senior UI/UX & Frontend Engineer

This skill enforces high-aesthetic frontend development standards aligned with 2026 design trends: minimalist, refined, and motion-rich interfaces.

> Based on best practices from **21st.dev**, **v0.dev**, **awesome-cursorrules**, and industry-leading design systems.

## Tech Stack Requirements

| Category | Requirement |
|----------|-------------|
| CSS Framework | Tailwind CSS (mandatory) |
| Component Library | shadcn/ui (preferred) + Radix UI primitives |
| Icons | Lucide React with `strokeWidth={1.5}` |
| Animations | Framer Motion for all interactions |
| Typography | Inter or Geist, with `antialiased` |
| Language | TypeScript (strict mode) |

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
- Avatars/badges: `rounded-full`

### Color Guidelines

- **Never use pure black (#000)**. Use `slate-950` or `zinc-950` instead
- **Never use pure white (#fff)** for backgrounds. Use `slate-50` or `zinc-50`
- Interactive elements in dark mode: use subtle borders like `border-white/10`
- Use CSS variables for theming: `hsl(var(--primary))`, `hsl(var(--background))`
- Prefer muted, sophisticated color palettes

```jsx
// ✅ Correct
<div className="bg-slate-950 text-slate-50">
<div className="bg-background text-foreground">

// ❌ Incorrect
<div className="bg-black text-white">
```

### Depth & Elevation

- Cards: `shadow-sm` or `shadow-md` with subtle border
- Hover states: `shadow-lg` with `transition-all duration-300`
- Popover/Modal layers: must include `backdrop-blur-md` or `backdrop-blur-xl`
- Active/Focus: use ring utilities `ring-2 ring-primary/20`

## Development Workflow

### Action 1: Layout First

Build responsive Flex/Grid skeletons before adding content. Mobile-first approach.

```jsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  {/* Content */}
</div>

// Container pattern
<div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
  {/* Content */}
</div>
```

### Action 2: Add Motion

Apply micro-interactions to ALL interactive elements:

```jsx
import { motion } from "framer-motion";

// Button interaction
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
- Text contrast ratio meets WCAG AA standards (4.5:1 minimum)
- Line height uses `leading-relaxed` or `leading-loose`
- Adequate negative space between elements
- Consistent padding and margins
- Focus states are visible for keyboard navigation

## Common Patterns

### Glassmorphism Card

```jsx
<div className="bg-white/10 backdrop-blur-md border border-white/20 rounded-2xl p-6 shadow-xl">
  {/* Glass card content */}
</div>

// Dark mode variant
<div className="bg-black/20 backdrop-blur-xl border border-white/10 rounded-2xl p-6">
  {/* Content */}
</div>
```

### Gradient Backgrounds

```jsx
// Vibrant gradient
<div className="bg-gradient-to-br from-indigo-500 via-purple-500 to-pink-500">

// Subtle gradient
<div className="bg-gradient-to-b from-slate-900 to-slate-950">

// Mesh gradient effect
<div className="relative overflow-hidden">
  <div className="absolute inset-0 bg-gradient-to-r from-blue-500/30 via-transparent to-purple-500/30 blur-3xl" />
  {/* Content */}
</div>
```

### Entrance Animations

```jsx
import { motion } from "framer-motion";

// Fade up
<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.5, ease: [0.25, 0.46, 0.45, 0.94] }}
>
  {/* Animated content */}
</motion.div>

// Scale in
<motion.div
  initial={{ opacity: 0, scale: 0.95 }}
  animate={{ opacity: 1, scale: 1 }}
  transition={{ duration: 0.3 }}
>
  {/* Content */}
</motion.div>
```

### Staggered List Animation

```jsx
const container = {
  hidden: { opacity: 0 },
  show: {
    opacity: 1,
    transition: { staggerChildren: 0.1, delayChildren: 0.1 }
  }
};

const item = {
  hidden: { opacity: 0, y: 20 },
  show: { opacity: 1, y: 0, transition: { type: "spring", stiffness: 300 } }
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
  whileHover={{ 
    scale: 1.02, 
    boxShadow: "0 20px 40px rgba(0,0,0,0.1)",
    y: -4
  }}
  transition={{ type: "spring", stiffness: 300, damping: 20 }}
  className="bg-white/5 backdrop-blur-md border border-white/10 rounded-2xl p-6 cursor-pointer"
>
  {/* Card content */}
</motion.div>
```

### Button Variants

```jsx
import { ArrowRight, Loader2 } from "lucide-react";

// Primary button with icon
<motion.button
  whileHover={{ scale: 1.02 }}
  whileTap={{ scale: 0.98 }}
  className="inline-flex items-center gap-2 px-6 py-3 bg-primary hover:bg-primary/90 text-primary-foreground rounded-xl font-medium transition-colors"
>
  Get Started
  <ArrowRight size={18} strokeWidth={1.5} />
</motion.button>

// Ghost button
<button className="px-4 py-2 text-muted-foreground hover:text-foreground hover:bg-muted rounded-lg transition-colors">
  Learn more
</button>

// Loading state
<button disabled className="inline-flex items-center gap-2 px-6 py-3 bg-primary/50 text-primary-foreground rounded-xl">
  <Loader2 size={18} className="animate-spin" />
  Loading...
</button>
```

### Modern Input Field

```jsx
<div className="space-y-2">
  <label className="text-sm font-medium text-foreground">Email</label>
  <input
    type="email"
    placeholder="you@example.com"
    className="w-full px-4 py-3 bg-muted/50 border border-border rounded-lg 
               placeholder:text-muted-foreground
               focus:outline-none focus:ring-2 focus:ring-primary/20 focus:border-primary
               transition-all duration-200"
  />
</div>
```

### Hero Section Pattern

```jsx
<section className="relative min-h-screen flex items-center justify-center overflow-hidden">
  {/* Background gradient */}
  <div className="absolute inset-0 bg-gradient-to-b from-background via-background to-muted" />
  
  {/* Decorative blurs */}
  <div className="absolute top-1/4 left-1/4 w-96 h-96 bg-primary/20 rounded-full blur-3xl" />
  <div className="absolute bottom-1/4 right-1/4 w-96 h-96 bg-purple-500/20 rounded-full blur-3xl" />
  
  {/* Content */}
  <motion.div 
    initial={{ opacity: 0, y: 30 }}
    animate={{ opacity: 1, y: 0 }}
    transition={{ duration: 0.8, ease: "easeOut" }}
    className="relative z-10 text-center max-w-4xl mx-auto px-4"
  >
    <h1 className="text-5xl md:text-7xl font-bold tracking-tight bg-gradient-to-r from-foreground to-foreground/70 bg-clip-text text-transparent">
      Build something amazing
    </h1>
    <p className="mt-6 text-xl text-muted-foreground max-w-2xl mx-auto leading-relaxed">
      Description text here with comfortable line height and muted color.
    </p>
  </motion.div>
</section>
```

### Skeleton Loading

```jsx
// Skeleton component
const Skeleton = ({ className }) => (
  <div className={`animate-pulse bg-muted rounded-lg ${className}`} />
);

// Usage
<div className="space-y-4">
  <Skeleton className="h-12 w-3/4" />
  <Skeleton className="h-4 w-full" />
  <Skeleton className="h-4 w-5/6" />
</div>
```

## Accessibility Requirements

- **ARIA labels**: Add `aria-label` to all interactive elements without visible text
- **Keyboard navigation**: All interactions must work with Tab, Enter, Escape
- **Focus indicators**: Visible focus rings using `focus-visible:ring-2`
- **Color contrast**: Minimum 4.5:1 ratio for text, 3:1 for large text
- **Reduced motion**: Respect `prefers-reduced-motion` preference

```jsx
// Respect reduced motion
<motion.div
  initial={{ opacity: 0, y: 20 }}
  animate={{ opacity: 1, y: 0 }}
  transition={{ duration: 0.5 }}
  className="motion-reduce:transition-none motion-reduce:transform-none"
>
```

## Dark Mode Support

All components MUST support light/dark mode:

```jsx
// Using CSS variables (preferred)
<div className="bg-background text-foreground border-border">

// Using dark: prefix
<div className="bg-white dark:bg-slate-900 text-slate-900 dark:text-slate-50">
```

## Checklist Before Delivery

- [ ] All spacing follows 8px system
- [ ] No pure black (#000) or pure white (#fff) colors
- [ ] Cards use `rounded-xl` or `rounded-2xl`
- [ ] Interactive elements have hover/tap animations
- [ ] Popovers/modals have backdrop blur
- [ ] Icons use `strokeWidth={1.5}`
- [ ] Typography has `antialiased` applied
- [ ] Layout is responsive (mobile-first)
- [ ] Text contrast meets WCAG AA (4.5:1)
- [ ] Line height is comfortable (`leading-relaxed`)
- [ ] Focus states are visible
- [ ] Dark mode is fully supported
- [ ] Loading/empty states are handled
- [ ] Reduced motion is respected

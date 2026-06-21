# Design Bible — Vehicle Maintenance Tracker

**Version:** 1.0  
**Last Updated:** 2026-06-21  
**Source of truth for:** all visual decisions, token values, component styling rules

---

## Design Philosophy

- **Premium but approachable.** Clean white space, clear hierarchy, smooth transitions.
- **Mobile-first.** Every design decision starts at 375px and expands upward.
- **Card-based layout.** Information lives in cards, not tables or raw lists.
- **Status-driven color.** Color is always meaningful. Never decorative-only.
- **One primary action per screen.** Visual hierarchy guides the user to one clear next step.

---

## Design Tokens

All tokens are defined in `src/app/globals.css` using Tailwind v4's `@theme` block. They auto-generate Tailwind utility classes.

Token naming convention: `--color-{name}` → utilities `bg-{name}`, `text-{name}`, `border-{name}`, `ring-{name}`.

---

### Light Mode Tokens (default)

| Token | CSS Variable | Value | Tailwind Class |
|---|---|---|---|
| Background | `--color-background` | `#ffffff` | `bg-background` |
| Foreground | `--color-foreground` | `#0f0f0f` | `text-foreground` |
| Card | `--color-card` | `#f8f8f8` | `bg-card` |
| Card Foreground | `--color-card-foreground` | `#0f0f0f` | `text-card-foreground` |
| Muted | `--color-muted` | `#f1f1f1` | `bg-muted` |
| Muted Foreground | `--color-muted-foreground` | `#6b7280` | `text-muted-foreground` |
| Border | `--color-border` | `#e5e7eb` | `border-border` |
| Input | `--color-input` | `#ffffff` | `bg-input` |
| Ring | `--color-ring` | `#3b82f6` | `ring-ring` |
| Primary | `--color-primary` | `#3b82f6` | `bg-primary` |
| Primary Foreground | `--color-primary-foreground` | `#ffffff` | `text-primary-foreground` |
| Primary Hover | `--color-primary-hover` | `#2563eb` | `bg-primary-hover` |

---

### Dark Mode Token Overrides (`.dark` on `<html>`)

| Token | Dark Value |
|---|---|
| background | `#0a0a0a` |
| foreground | `#fafafa` |
| card | `#141414` |
| card-foreground | `#fafafa` |
| muted | `#1f1f1f` |
| muted-foreground | `#9ca3af` |
| border | `#27272a` |
| input | `#141414` |

Primary and ring remain the same in dark mode.

---

### Status Color Tokens

Status colors serve the Green/Orange/Red/Blue system. They have three variants: base, light background, and foreground text.

#### Success (Green — vehicle is healthy)
| Token | Light Value | Dark Value |
|---|---|---|
| `--color-success` | `#22c55e` | `#22c55e` |
| `--color-success-light` | `#dcfce7` | `#14532d` |
| `--color-success-foreground` | `#166534` | `#bbf7d0` |

#### Warning (Orange — due soon)
| Token | Light Value | Dark Value |
|---|---|---|
| `--color-warning` | `#f97316` | `#f97316` |
| `--color-warning-light` | `#ffedd5` | `#7c2d12` |
| `--color-warning-foreground` | `#9a3412` | `#fed7aa` |

#### Danger (Red — overdue)
| Token | Light Value | Dark Value |
|---|---|---|
| `--color-danger` | `#ef4444` | `#ef4444` |
| `--color-danger-light` | `#fee2e2` | `#7f1d1d` |
| `--color-danger-foreground` | `#991b1b` | `#fecaca` |

#### Info (Blue — neutral / informational)
| Token | Light Value | Dark Value |
|---|---|---|
| `--color-info` | `#3b82f6` | `#3b82f6` |
| `--color-info-light` | `#dbeafe` | `#1e3a5f` |
| `--color-info-foreground` | `#1e40af` | `#bfdbfe` |

**Usage rule:** Never use status colors directly on arbitrary elements. Route them through `StatusBadge` or the `Badge` component's `variant` prop. This ensures consistent treatment and easy theme swapping.

---

### Radius Scale

| Token | CSS Variable | Value | When to Use |
|---|---|---|---|
| Small | `--radius-sm` | `0.375rem` (6px) | Badges, pills, small chips |
| Medium | `--radius-md` | `0.625rem` (10px) | Inputs, buttons, small cards |
| Large | `--radius-lg` | `1rem` (16px) | Cards, modals, bottom sheets |
| Extra Large | `--radius-xl` | `1.5rem` (24px) | Hero cards (VehicleHealthCard) |
| Full | `--radius-full` | `9999px` | Circular buttons, avatar rings |

---

### Spacing Scale Extensions

These extend Tailwind's default spacing scale:

| Token | CSS Variable | Value | When to Use |
|---|---|---|---|
| 18 | `--spacing-18` | `4.5rem` (72px) | Large vertical gaps |
| 22 | `--spacing-22` | `5.5rem` (88px) | Bottom navigation slot height |

---

### Shadow Tokens

| Token | CSS Variable | When to Use |
|---|---|---|
| Card shadow | `--shadow-card` | All card surfaces |
| Modal shadow | `--shadow-modal` | Modals and drawers |

Values:
- `--shadow-card`: `0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1)`
- `--shadow-modal`: `0 20px 60px -10px rgb(0 0 0 / 0.3)`

---

### Typography

| Token | CSS Variable | Value |
|---|---|---|
| Sans font | `--font-sans` | `'Inter', system-ui, sans-serif` |
| Mono font | `--font-mono` | `'JetBrains Mono', monospace` |

#### Type Scale

| Token | CSS Variable | px equivalent | Usage |
|---|---|---|---|
| 2xs | `--font-size-2xs` | 10px | Captions, fine print |
| xs | `--font-size-xs` | 12px | Labels, metadata |
| sm | `--font-size-sm` | 14px | Body secondary, form labels |
| base | `--font-size-base` | 16px | Body primary |
| lg | `--font-size-lg` | 18px | Card titles |
| xl | `--font-size-xl` | 20px | Section headings |
| 2xl | `--font-size-2xl` | 24px | Page headings |
| 3xl | `--font-size-3xl` | 30px | Hero numbers (odometer, health score) |

#### Font Weight Rules
- `font-normal` (400) — body text, descriptions
- `font-medium` (500) — labels, nav items, secondary headings
- `font-semibold` (600) — card titles, section headings
- `font-bold` (700) — page headings, hero numbers, CTAs

---

## Layout Breakpoints

| Breakpoint | Width | Layout |
|---|---|---|
| Mobile (default) | < 1024px | Full-width, single column, BottomNavigation |
| Desktop | ≥ 1024px | 240px fixed sidebar + fluid main content area |

No intermediate breakpoints are used in Phase 1. Mobile and desktop are the only two states.

---

## Component Styling Rules

### Cards
- Background: `bg-card`
- Text: `text-card-foreground`
- Border: `border border-border`
- Shadow: use `shadow-card` token (not arbitrary Tailwind shadow)
- Radius: `rounded-lg` (maps to `--radius-lg`) for standard cards, `rounded-xl` for hero cards

### Buttons
- Primary: `bg-primary text-primary-foreground` + hover `bg-primary-hover`
- Destructive: `bg-danger text-danger-foreground`
- Outline: `border border-border bg-transparent text-foreground`
- Ghost: `bg-transparent text-foreground hover:bg-muted`
- Radius: `rounded-md`
- Minimum touch target: 44px height on mobile

### Inputs
- Background: `bg-input`
- Border: `border border-border`
- Focus ring: `ring-2 ring-ring`
- Label: `text-sm font-medium text-foreground`
- Placeholder: `text-muted-foreground`
- Radius: `rounded-md`
- Height: `h-10` (40px) minimum
- Error state: `border-danger text-danger-foreground`

### Badges
- Use semantic variant props: `success`, `warning`, `danger`, `info`, `muted`, `default`
- Background: `bg-{variant}-light`
- Text: `text-{variant}-foreground`
- Radius: `rounded-full`
- Font: `text-xs font-medium`
- Padding: `px-2 py-0.5`

### Navigation
- Active item color: `text-primary`
- Inactive item color: `text-muted-foreground`
- Bottom nav background: `bg-background border-t border-border`
- Web sidebar background: `bg-card border-r border-border`

---

## Status Color Usage Rules

| Context | Component to Use |
|---|---|
| Vehicle health status label | `StatusBadge` component |
| Reminder urgency indicator | `ReminderCard` uses `StatusBadge` internally |
| Document expiry warning | `DocumentExpiryCard` uses `Badge` with `warning` or `danger` variant |
| General categorization | `Badge` with explicit variant prop |

**Never apply `text-green-500`, `text-red-500`, etc.** These bypass the token system and break dark mode.

---

## Dark Mode Rules

1. Dark mode is toggled by adding `.dark` class to `<html>`.
2. The `.dark` class is set synchronously by a blocking `<script>` in `<head>` before hydration (prevents flash).
3. Token CSS variables override automatically in `.dark` — no extra Tailwind `dark:` classes needed for color.
4. Use `dark:` prefix only for structural/layout overrides: `dark:hidden`, `dark:flex`, `dark:block`.
5. All color must come from tokens. If you find yourself writing `dark:text-white`, stop — that's a token gap. Define the token instead.

---

## Icon System

Library: **Lucide React**  
Usage: Always use named imports. Never import the entire library.

```tsx
import { Bell, Car, Wrench } from "lucide-react";
```

Size convention:
- `size={16}` — inline icons in text/badges
- `size={20}` — button icons, list item icons
- `size={24}` — nav icons, card icons
- `size={32}` — hero section icons, empty state icons

Color: Always inherit from text color (`currentColor` — Lucide default). Never set icon color directly.

---

## Animation Rules

- Use CSS transitions, not JavaScript animations.
- Duration: `150ms` for hover/focus states, `200ms` for card interactions, `300ms` for modals.
- Easing: `ease-in-out` for all transitions.
- No animation on first load (avoid janky mount animations).
- Respect `prefers-reduced-motion`. Add `motion-safe:` prefix on all transitions.

---

## Spacing Conventions

- Page horizontal padding: `px-4` on mobile, `px-6` on desktop
- Section vertical gap: `gap-4` between cards in a list, `gap-6` between sections
- Card internal padding: `p-4` standard, `p-5` for hero cards
- Form field gap: `gap-4` between fields, `gap-6` between field groups

---

## VehicleHealthCard — Hero Component Rules

This is the most important component in the app. It carries the brand impression.

- Radius: `rounded-xl` (extra large)
- Padding: `p-5`
- Always shows: vehicle name, vehicle type icon, current odometer, health status badge
- Health status drives the card's accent color on the left border or top stripe
- Loading state: skeleton shimmer (same card dimensions)
- Empty state: not applicable (card only renders when a vehicle exists)
- Must look premium. It is the first thing users see on the dashboard.

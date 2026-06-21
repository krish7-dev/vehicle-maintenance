# Change Log — Vehicle Maintenance Tracker

This file records every significant product, design, or architecture decision. Update this file whenever a decision is made or changed. Include the date, what changed, and why.

---

## Format

```
### [YYYY-MM-DD] — Category: Short title

**Changed:** What was decided or changed.  
**Reason:** Why this decision was made.  
**Impact:** Which docs, components, or screens are affected.
```

Categories: `Product`, `Design`, `Architecture`, `Screen`, `Component`

---

## Log

---

### [2026-06-21] — Architecture: Project initialized

**Changed:** Greenfield Next.js project created in `g:\Vehicle-Maintenance`. Step 0 documentation written before any code.  
**Reason:** Doc-first workflow ensures all coding agents have a shared source of truth before implementation begins.  
**Impact:** All docs in `/docs/`, agent rules in `.claude/CLAUDE.md`.

---

### [2026-06-21] — Product: Phase 1 scope locked to UI + localStorage

**Changed:** Phase 1 delivers a fully functional UI with mock/localStorage data only. No backend.  
**Reason:** Validate UX and design quality before investing in backend infrastructure.  
**Impact:** `frontend-spec.md` — no Zustand, no API calls, no auth in Phase 1.

---

### [2026-06-21] — Architecture: No Zustand in Phase 1

**Changed:** Rejected Zustand for state management. Using entity hooks + `useLocalStorage` only.  
**Reason:** localStorage IS the state in Phase 1. Adding a store creates a dual source of truth problem. Entity hooks' API is stable — backend can be added by swapping internal implementation without touching components.  
**Impact:** `frontend-spec.md` — hooks layer is the canonical state management approach.

---

### [2026-06-21] — Architecture: Mock data strictly isolated

**Changed:** `lib/mock-data/` files are consumed ONLY by `lib/mock-data/seed.ts`. No component or page may import mock data directly.  
**Reason:** When Phase 2 backend arrives, deleting `lib/mock-data/` must not break anything else.  
**Impact:** `frontend-spec.md`, `CLAUDE.md`.

---

### [2026-06-21] — Architecture: Layout folder added

**Changed:** `src/components/layout/` added for `AppShell`, `MobileLayout`, `WebLayout`. Navigation UI components (`BottomNavigation`, `WebSidebar`) stay in `src/components/app/navigation/`.  
**Reason:** Shell/layout files are structural containers, not navigation UI. Separation makes it trivial to add new layout types (e.g., tablet) without touching navigation components.  
**Impact:** `component-spec.md`, `frontend-spec.md`.

---

### [2026-06-21] — Design: Tailwind v4 CSS-first token system adopted

**Changed:** All design tokens defined in `src/app/globals.css` via `@theme {}` block. No `tailwind.config.js`.  
**Reason:** Tailwind v4 CSS-first approach. Tokens auto-generate all Tailwind utilities. Centralized, no duplication.  
**Impact:** `design-bible.md` — full token reference. `CLAUDE.md` — no hardcoded colors rule.

---

### [2026-06-21] — Design: Status color system defined

**Changed:** 4-status color system: Green (good), Orange (due soon), Red (overdue), Blue (info). All three token variants defined: base, light background, foreground text.  
**Reason:** Status must be visually unambiguous. 3-token pattern ensures consistent treatment in both light and dark mode.  
**Impact:** `design-bible.md`, `component-spec.md` (Badge, StatusBadge, VehicleHealthCard).

---

### [2026-06-21] — Component: VehicleHealthCard is the hero component

**Changed:** `VehicleHealthCard` is designated the most important component in the app. It is the first thing users see and carries the brand impression.  
**Reason:** This is the core value proposition made visual — vehicle health at a glance.  
**Impact:** `component-spec.md` — VehicleHealthCard has the most detailed spec of all components. `CLAUDE.md` — must implement all states (loading, good/due-soon/overdue/unknown, mobile, desktop, light, dark).

---

### [2026-06-21] — Product: 7-day threshold for "due soon" status

**Changed:** A reminder is considered "due soon" if it is within 7 calendar days of its due date.  
**Reason:** Industry standard for reminder urgency. Long enough to act on (schedule service), short enough to feel urgent.  
**Impact:** `frontend-spec.md` (`use-vehicle-health.ts` hook logic), `product-bible.md`.

---

### [2026-06-21] — Architecture: Visual QA rule established

**Changed:** After each major screen is implemented, a screenshot comparison against Figma/reference at 375px and 1280px is mandatory before moving to the next screen.  
**Reason:** Prevent visual regression and spacing drift from accumulating across screens.  
**Impact:** `CLAUDE.md` — Visual QA Rule section.

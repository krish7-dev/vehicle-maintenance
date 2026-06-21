# Vehicle Maintenance Tracker — Agent Rules

These rules are non-negotiable. Read this file at the start of every session.

---

## ALWAYS DO BEFORE ANY CODE CHANGE

1. Read `docs/product-bible.md` — understand the feature you are touching
2. Read `docs/design-bible.md` — understand the visual rules before touching styles
3. Read `docs/component-spec.md` — check if the component you need already exists
4. Read `docs/screen-map.md` — understand the screen you are implementing
5. If a product or design decision changes: update `docs/change-log.md` + relevant doc FIRST, then update code

---

## Design Rules

- **Do NOT redesign any UI that has been marked as locked or approved.** Ask the user first.
- **Do NOT hardcode hex color values in className strings.** Ever. No exceptions.
- Use semantic theme token utilities only: `bg-background`, `text-foreground`, `bg-card`, `text-danger-foreground`, `border-border`, etc.
- Status colors (success / warning / danger / info) must flow through the `StatusBadge` or `Badge` variant prop system — never applied directly as raw color classes.
- Dark mode is token-automatic. Do not write `dark:bg-...` or `dark:text-...` overrides for colors that already have semantic token coverage.
- The `dark:` prefix is allowed only for layout/display overrides (e.g., `dark:hidden`, `dark:flex`).

---

## Architecture Rules

- **Pages** (`src/app/**/page.tsx`) compose components. They must not contain large JSX blocks.
  - A page file should read like an outline: import components, call hooks, arrange layout.
  - If a UI block is longer than ~10 lines of JSX, it belongs in a component.
- **Every repeated or reusable UI pattern must be extracted to `src/components/`.**
- `src/components/ui/` — base primitives. No business logic. No imports from `@/types`.
- `src/components/app/` — domain components. May import from `@/types`. May use hooks.
- `src/components/layout/` — layout shells (`AppShell`, `MobileLayout`, `WebLayout`). No business logic.

---

## Data Rules

- **NEVER call `localStorage` directly in a component or page.**
- All data reads and writes go through hooks (`use-vehicles`, `use-records`, `use-reminders`, `use-documents`).
- **NEVER import from `lib/mock-data/` in any component or page.**
  - `lib/mock-data/` is consumed only by `lib/mock-data/seed.ts`.
  - `seed.ts` is the only file allowed to bridge mock data and storage.
- All localStorage key constants live only in `lib/storage/keys.ts`. Never type a key string inline.

---

## Code Quality Rules

- Named exports on all components. Default exports only on Next.js pages (framework requirement).
- Props interfaces named `ComponentNameProps`.
- No `any`. Use `unknown` and narrow properly.
- `noUncheckedIndexedAccess` is enabled — all array access returns `T | undefined`. Handle it.
- Do not write comments that describe what the code does. Only comment non-obvious WHY.

---

## Component State Requirements

Every component listed below must implement all applicable states before being considered complete:

| Component | Mobile | Desktop | Empty State | Loading State | Light Mode | Dark Mode |
|---|---|---|---|---|---|---|
| VehicleHealthCard | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| ReminderCard | ✓ | ✓ | — | ✓ | ✓ | ✓ |
| DocumentExpiryCard | ✓ | ✓ | — | ✓ | ✓ | ✓ |
| MaintenanceTimelineItem | ✓ | ✓ | — | ✓ | ✓ | ✓ |
| AddVehicleForm | ✓ | ✓ (centered, max-w) | — | ✓ | ✓ | ✓ |
| AddServiceRecordForm | ✓ | ✓ (centered, max-w) | — | ✓ | ✓ | ✓ |
| Dashboard page | ✓ | ✓ (sidebar + wide grid) | ✓ | ✓ | ✓ | ✓ |

---

## Visual QA Rule

After each major screen is implemented:
1. Take a screenshot at **375px** (mobile) and **1280px** (desktop)
2. Compare against the Figma/reference design
3. Do NOT advance to the next screen if any of the following differ visibly:
   - Spacing or padding
   - Typography (size, weight, color)
   - Layout at either viewport
   - Status colors
   - Dark mode token application
4. Fix all QA issues first. Log gaps discovered in `docs/change-log.md`.

---

## Build Order

Never skip phases. Each phase must be complete before the next begins.

```
Phase A — Foundation (types, utils, storage keys, cn utility)
Phase B — Base UI Library (src/components/ui/ — ALL primitives)
Phase C — Data Layer (storage modules, mock data, hooks)
Phase D — Theme + Layout Shell (globals.css tokens, ThemeProvider, AppShell, layouts)
Phase E — Navigation Components (BottomNavigation, WebSidebar, NavItem)
Phase F — Domain Components (src/components/app/ — in dependency order)
Phase G — Pages (one at a time, visual QA between each)
```

Docs (`/docs/`) are written before Phase A and updated continuously.

# Frontend Spec — Vehicle Maintenance Tracker

**Version:** 1.0  
**Last Updated:** 2026-06-21  
**Phase:** 1 (UI MVP with localStorage, no backend)

---

## Tech Stack

| Technology | Version | Role |
|---|---|---|
| Next.js | ^14.x | Framework (App Router) |
| React | ^18 or ^19 | UI library |
| TypeScript | ^5 | Type safety (strict mode) |
| Tailwind CSS | ^4.x | Styling (CSS-first, `@theme` tokens) |
| @tailwindcss/postcss | ^4.x | PostCSS integration |
| clsx | ^2.x | Conditional class names |
| tailwind-merge | ^3.x | Merge conflicting Tailwind classes |
| lucide-react | latest | Icon library |

---

## Project Structure

```
src/
  app/          Next.js App Router pages + root layout
  components/
    ui/         Base primitives (no business logic)
    layout/     Structural layout shells
    app/        Domain components (vehicle, maintenance, etc.)
  hooks/        Custom React hooks (data access layer)
  lib/
    storage/    localStorage CRUD modules
    mock-data/  Seed data (consumed only by seed.ts)
    utils/      Pure utility functions
  store/        Theme context provider
  types/        TypeScript type definitions
```

Full structure is specified in the Architecture Plan.

---

## TypeScript Configuration

- `strict: true` — all strict checks enabled
- `noUncheckedIndexedAccess: true` — array access returns `T | undefined`, not `T`
- `paths: { "@/*": ["./src/*"] }` — `@/` alias for all src imports

**Naming conventions:**
- Files: `kebab-case.tsx` / `kebab-case.ts`
- Component exports: `PascalCase` named exports (never default exports, except Next.js pages)
- Hook exports: `camelCase` with `use` prefix
- Type/interface names: `PascalCase`
- Props interface: `ComponentNameProps`
- Use `type` for unions and primitives, `interface` for object shapes

---

## Type System (`src/types/`)

### `common.ts`
```ts
export type ID = string;                     // crypto.randomUUID()
export type ISODateString = string;          // "2026-06-21T10:00:00.000Z"
export type Theme = "light" | "dark" | "system";
export type HealthStatus = "good" | "due-soon" | "overdue" | "unknown";
export type VehicleStatus = "active" | "inactive" | "sold";
```

### `vehicle.ts`
```ts
export type VehicleType = "bike" | "scooter" | "car";
export interface Vehicle {
  id: ID;
  name: string;
  make: string;
  model: string;
  year: number;
  type: VehicleType;
  licensePlate: string;
  color?: string;
  currentOdometer: number;
  purchaseDate?: ISODateString;
  insuranceExpiry?: ISODateString;
  pucExpiry?: ISODateString;
  status: VehicleStatus;
  createdAt: ISODateString;
  updatedAt: ISODateString;
}
```

### `record.ts`
```ts
export type ServiceType =
  | "oil-change" | "tyre-replacement" | "brake-service"
  | "battery-replacement" | "general-service" | "repair"
  | "cleaning" | "other";

export interface MaintenanceRecord {
  id: ID;
  vehicleId: ID;
  serviceType: ServiceType;
  description: string;
  odometer: number;
  cost?: number;
  serviceCenter?: string;
  performedAt: ISODateString;
  nextServiceDue?: ISODateString;
  nextServiceOdometer?: number;
  notes?: string;
  createdAt: ISODateString;
}
```

### `reminder.ts`
```ts
export type ReminderType =
  | "insurance" | "puc" | "service"
  | "tyre-rotation" | "oil-change" | "custom";

export type ReminderStatus = "active" | "snoozed" | "dismissed" | "completed";

export interface Reminder {
  id: ID;
  vehicleId: ID;
  type: ReminderType;
  title: string;
  dueDate: ISODateString;
  dueDateOdometer?: number;
  status: ReminderStatus;
  snoozeUntil?: ISODateString;
  notes?: string;
  createdAt: ISODateString;
}
```

### `document.ts`
```ts
export type DocumentType =
  | "insurance" | "puc" | "rc-book"
  | "service-book" | "warranty" | "other";

export interface VehicleDocument {
  id: ID;
  vehicleId: ID;
  type: DocumentType;
  title: string;
  documentNumber?: string;
  issuedAt?: ISODateString;
  expiresAt?: ISODateString;
  notes?: string;
  createdAt: ISODateString;
}
```

---

## Data Layer

### localStorage Key Constants (`src/lib/storage/keys.ts`)

```ts
export const STORAGE_KEYS = {
  VEHICLES:    "vmt_vehicles",
  RECORDS:     "vmt_records",
  REMINDERS:   "vmt_reminders",
  DOCUMENTS:   "vmt_documents",
  THEME:       "vmt_theme",
  ONBOARDED:   "vmt_onboarded",
  SEED_LOADED: "vmt_seed_loaded",
} as const;
```

**Rule:** Never type a storage key string inline anywhere in the codebase. Always use these constants.

### Core Storage Primitive (`src/lib/storage/storage.ts`)

Three functions — all other storage modules use these:

```ts
storageGet<T>(key: string, fallback: T): T
storageSet<T>(key: string, value: T): void
storageRemove(key: string): void
```

SSR safety: all three return/no-op early when `typeof window === "undefined"`.  
Error safety: `storageGet` catches JSON parse errors, `storageSet` catches `QuotaExceededError`.

### Entity Storage Modules (`src/lib/storage/*.ts`)

One module per entity: `vehicles.ts`, `records.ts`, `reminders.ts`, `documents.ts`.

Each exports: `get{Entity}s()`, `get{Entity}ById(id)`, `save{Entity}(entity)`, `delete{Entity}(id)`.

These are used only by `seed.ts`. All component data access goes through hooks.

### Mock Data (`src/lib/mock-data/`)

Files: `vehicles.ts`, `records.ts`, `reminders.ts` — each exports a plain array of typed objects.  
`seed.ts` — the only file that imports both mock data AND storage. Called once at app boot.

**Isolation rule:**
- `lib/storage/*` never imports from `lib/mock-data/`
- Components and pages never import from `lib/mock-data/`
- `seed.ts` is the only allowed bridge

### Utility Functions (`src/lib/utils/`)

| File | Functions |
|---|---|
| `cn.ts` | `cn(...inputs: ClassValue[])` — clsx + twMerge |
| `id.ts` | `generateId()` — wraps `crypto.randomUUID()` |
| `date.ts` | `formatDate(iso)`, `daysUntil(iso)`, `isOverdue(iso)`, `formatRelativeDate(iso)` |
| `health.ts` | `deriveHealthStatus(vehicleId, reminders)` — returns `HealthStatus` |

---

## Hooks Layer (`src/hooks/`)

### `use-local-storage.ts` — Foundation

```ts
function useLocalStorage<T>(key: string, fallback: T): [T, (value: T | ((prev: T) => T)) => void]
```

- Initializes with lazy `useState(() => storageGet(key, fallback))`
- Writes to localStorage on every set
- Listens to `window.storage` event for cross-tab sync
- All entity hooks are thin wrappers over this

### Entity Hooks Pattern (`use-vehicles.ts`, `use-records.ts`, etc.)

Each returns:
```ts
{
  vehicles: Vehicle[],          // reactive state
  addVehicle(data): Vehicle,    // creates + saves + returns new entity
  updateVehicle(id, data): void,
  deleteVehicle(id): void,
  getVehicleById(id): Vehicle | undefined,
}
```

All mutations set `updatedAt` automatically. `addVehicle` sets `id`, `createdAt`, `updatedAt`.

### `use-vehicle-health.ts`

```ts
function useVehicleHealth(vehicleId: string, reminders: Reminder[]): HealthStatus
```

Checks reminders for a vehicle. Returns:
- `"overdue"` if any active reminder's `dueDate` is in the past
- `"due-soon"` if any active reminder's `dueDate` is within 7 days
- `"good"` if all reminders are > 7 days away
- `"unknown"` if no active reminders

### `use-theme.ts`

```ts
function useTheme(): { theme: Theme, setTheme: (t: Theme) => void }
```

Reads/writes `vmt_theme` from localStorage. `useEffect` applies `.dark` class to `document.documentElement` on theme change.

### `use-media-query.ts`

```ts
function useMediaQuery(query: string): boolean
```

SSR-safe. Initializes to `false` (mobile-first default). Attaches `MediaQueryList` listener on mount.

---

## Theme System

### Tailwind v4 CSS-First Configuration

No `tailwind.config.js`. All tokens in `src/app/globals.css` under `@theme {}`.

```css
@import "tailwindcss";

@theme {
  --color-background: #ffffff;
  /* ... all tokens ... */
}

.dark {
  --color-background: #0a0a0a;
  /* ... dark overrides ... */
}
```

Full token values are specified in `docs/design-bible.md`.

### Dark Mode Flash Prevention

In `src/app/layout.tsx`, add a blocking `<script>` inside `<head>`:

```tsx
<script
  dangerouslySetInnerHTML={{
    __html: `
      (function() {
        var t = localStorage.getItem('vmt_theme');
        var sys = window.matchMedia('(prefers-color-scheme: dark)').matches;
        if (t === 'dark' || (!t && sys) || (t === 'system' && sys)) {
          document.documentElement.classList.add('dark');
        }
      })();
    `,
  }}
/>
```

This runs synchronously before React hydrates, preventing the flash.

### `suppressHydrationWarning`

Required on `<html>` in `layout.tsx` because the blocking script may add `.dark` before hydration, causing a class mismatch:

```tsx
<html lang="en" suppressHydrationWarning>
```

---

## Routing

Next.js App Router (file-based routing in `src/app/`).

**Route protection:** "Soft" auth — no server-side guards. Protected routes check `vmt_onboarded` in `AppShell` via `useEffect` + `router.replace("/onboarding")`. Acceptable flash for Phase 1.

**Root redirect:**
```tsx
// src/app/page.tsx
"use client";
// useEffect → storageGet(ONBOARDED) → router.replace(...)
```

**Dynamic routes:**
- `/vehicles/[vehicleId]` — `params.vehicleId` passed to `useVehicles().getVehicleById()`
- `/records/add?vehicleId=...` — `searchParams.vehicleId` pre-selects vehicle in form

---

## Layout Architecture

```
src/app/layout.tsx         Server Component — imports ThemeProvider + AppShell
src/store/theme-context.tsx  ThemeProvider — "use client", seeds data, manages theme
src/components/layout/
  app-shell.tsx            "use client" — selects mobile or web layout
  mobile-layout.tsx        children + BottomNavigation
  web-layout.tsx           WebSidebar + children
```

The seeder (`lib/mock-data/seed.ts`) is called inside `ThemeProvider`'s `useEffect` — client-only, runs once.

---

## State Management

**Phase 1:** No external state library.

| Concern | Solution |
|---|---|
| All data (vehicles, records, etc.) | Entity hooks → `useLocalStorage` → localStorage |
| Theme | `useThemeContext()` → React Context → localStorage |
| Form state | Local `useState` inside form components |
| UI state (modal open, active tab) | Local `useState` in the component that owns it |

**Phase 2 migration path:** Entity hooks' public API is stable. When backend arrives, replace `useLocalStorage` inside hooks with `fetch` / `useQuery`. No component or page changes.

---

## Page Composition Pattern

Pages must follow this pattern:

```tsx
// src/app/dashboard/page.tsx
"use client";

import { PageHeader } from "@/components/ui/page-header";
import { VehicleHealthCard } from "@/components/app/vehicle/vehicle-health-card";
import { EmptyState } from "@/components/ui/empty-state";
import { useVehicles } from "@/hooks/use-vehicles";
import { useReminders } from "@/hooks/use-reminders";

export default function DashboardPage() {
  const { vehicles } = useVehicles();
  const { reminders } = useReminders();

  return (
    <main className="px-4 pt-6 max-w-lg mx-auto lg:max-w-none">
      <PageHeader title="My Garage" />
      {vehicles.length === 0 ? (
        <EmptyState title="No vehicles yet" action={{ label: "Add Vehicle", href: "/vehicles/add" }} />
      ) : (
        vehicles.map((v) => <VehicleHealthCard key={v.id} vehicle={v} reminders={reminders} />)
      )}
    </main>
  );
}
```

If a page's `return` block exceeds ~30 lines, extract sections into components.

---

## `postcss.config.mjs`

```js
export default {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

Tailwind v4 uses `@tailwindcss/postcss`, not the legacy `tailwindcss` PostCSS plugin.

---

## `next.config.ts`

```ts
import type { NextConfig } from "next";
const nextConfig: NextConfig = { reactStrictMode: true };
export default nextConfig;
```

---

## Dependencies

### `dependencies`
```json
{
  "next": "^14.x",
  "react": "^19.x",
  "react-dom": "^19.x",
  "clsx": "^2.1.1",
  "tailwind-merge": "^3.x",
  "lucide-react": "latest"
}
```

### `devDependencies`
```json
{
  "@tailwindcss/postcss": "^4.x",
  "@types/node": "^20",
  "@types/react": "^19",
  "@types/react-dom": "^19",
  "tailwindcss": "^4.x",
  "typescript": "^5"
}
```

---

## Mobile-First Rules

- All CSS starts at the smallest viewport (375px) and expands with responsive prefixes.
- Use `lg:` prefix (1024px+) for desktop overrides.
- No intermediate breakpoints (`sm:`, `md:`) unless explicitly needed.
- Touch targets: minimum 44×44px on all interactive elements.
- Bottom navigation slot: `pb-22` (88px) on `<main>` on mobile.
- Desktop: `ml-60` (240px sidebar offset) on `<main>`.

---

## Safari / iOS Rules

- `viewport-fit=cover` in Next.js `metadata.viewport`
- Bottom nav: `padding-bottom: env(safe-area-inset-bottom)`
- Avoid `100vh` — use `100dvh` or `min-h-screen` (Tailwind handles this)
- Test tap targets and scroll behavior on iOS Safari before marking screens complete

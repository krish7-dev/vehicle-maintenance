# Component Spec — Vehicle Maintenance Tracker

**Version:** 1.0  
**Last Updated:** 2026-06-21

Before creating any new component, check this file. If the component you need is already specced, implement the spec exactly. If you need to add a component, update this doc first.

---

## Organization

```
src/components/
  ui/           Base primitives — no business logic, no @/types imports
  layout/       Structural shells — AppShell, MobileLayout, WebLayout
  app/
    navigation/ Bottom nav and web sidebar UI
    vehicle/    Vehicle-specific display components
    maintenance/ Service record components
    reminders/  Reminder components
    documents/  Document components
    dashboard/  Dashboard-specific components
    forms/      Form components
    shared/     Cross-domain app components (StatusBadge)
```

---

## Base UI Components (`src/components/ui/`)

---

### Button

**File:** `src/components/ui/button.tsx`  
**Export:** `Button`  
**Props interface:** `ButtonProps`

```ts
interface ButtonProps {
  variant?: "primary" | "secondary" | "outline" | "ghost" | "danger"
  size?: "sm" | "md" | "lg"
  isLoading?: boolean
  disabled?: boolean
  fullWidth?: boolean
  leftIcon?: React.ReactNode
  rightIcon?: React.ReactNode
  children: React.ReactNode
  className?: string
  // plus all native <button> HTML attributes
}
```

**Variants:**
- `primary`: `bg-primary text-primary-foreground` hover `bg-primary-hover`
- `secondary`: `bg-muted text-foreground`
- `outline`: `border border-border bg-transparent text-foreground`
- `ghost`: `bg-transparent text-foreground hover:bg-muted`
- `danger`: `bg-danger text-danger-foreground`

**Sizes:**
- `sm`: `h-8 px-3 text-sm`
- `md`: `h-10 px-4 text-sm` (default)
- `lg`: `h-12 px-6 text-base`

**Loading state:** Shows `Spinner` inside button, text hidden but space preserved. Button is disabled while loading.

**Full width:** `w-full` when `fullWidth={true}`.

---

### Input

**File:** `src/components/ui/input.tsx`  
**Export:** `Input`  
**Props interface:** `InputProps`

```ts
interface InputProps {
  label?: string
  error?: string
  hint?: string
  leftElement?: React.ReactNode
  rightElement?: React.ReactNode
  // plus all native <input> HTML attributes
}
```

**States:** default, focus (ring), error (`border-danger`), disabled (opacity-50).  
**Label:** renders above input as `<label>` element when provided.  
**Error:** renders below input in `text-danger-foreground text-sm`.  
**Hint:** renders below input in `text-muted-foreground text-sm` (only when no error).

---

### Select

**File:** `src/components/ui/select.tsx`  
**Export:** `Select`  
**Props interface:** `SelectProps`

```ts
interface SelectProps {
  label?: string
  error?: string
  options: { value: string; label: string }[]
  placeholder?: string
  // plus all native <select> HTML attributes
}
```

Styled to match `Input`. Chevron icon on right side.

---

### Textarea

**File:** `src/components/ui/textarea.tsx`  
**Export:** `Textarea`  
**Props interface:** `TextareaProps`

```ts
interface TextareaProps {
  label?: string
  error?: string
  hint?: string
  rows?: number
  // plus all native <textarea> HTML attributes
}
```

Same styling pattern as `Input`.

---

### Card

**File:** `src/components/ui/card.tsx`  
**Exports:** `Card`, `CardHeader`, `CardContent`, `CardFooter`

```ts
interface CardProps {
  className?: string
  children: React.ReactNode
}
```

`Card`: `bg-card text-card-foreground border border-border rounded-lg shadow-card`  
`CardHeader`: `p-4 pb-0 flex items-center justify-between`  
`CardContent`: `p-4`  
`CardFooter`: `p-4 pt-0 flex items-center`

---

### Badge

**File:** `src/components/ui/badge.tsx`  
**Export:** `Badge`  
**Props interface:** `BadgeProps`

```ts
interface BadgeProps {
  variant?: "default" | "success" | "warning" | "danger" | "info" | "muted"
  size?: "sm" | "md"
  children: React.ReactNode
  className?: string
}
```

**Variant → classes mapping:**
- `default`: `bg-muted text-muted-foreground`
- `success`: `bg-success-light text-success-foreground`
- `warning`: `bg-warning-light text-warning-foreground`
- `danger`: `bg-danger-light text-danger-foreground`
- `info`: `bg-info-light text-info-foreground`
- `muted`: `bg-muted text-muted-foreground`

Base: `inline-flex items-center rounded-full font-medium`  
`sm`: `px-2 py-0.5 text-xs`  
`md`: `px-2.5 py-1 text-sm`

---

### Modal

**File:** `src/components/ui/modal.tsx`  
**Exports:** `Modal`, `ModalHeader`, `ModalBody`, `ModalFooter`

```ts
interface ModalProps {
  isOpen: boolean
  onClose: () => void
  title?: string
  children: React.ReactNode
  size?: "sm" | "md" | "lg"
}
```

Rendered with a backdrop overlay. Centered on screen. `rounded-xl` container. Closes on backdrop click and Escape key.

---

### Drawer

**File:** `src/components/ui/drawer.tsx`  
**Export:** `Drawer`

```ts
interface DrawerProps {
  isOpen: boolean
  onClose: () => void
  title?: string
  children: React.ReactNode
  side?: "bottom" | "right"
}
```

`bottom`: slides up from bottom (mobile sheet). `right`: slides in from right (desktop panel).  
Default: `bottom` on mobile, `right` on desktop — determined inside the component via `useMediaQuery`.

---

### Tabs

**File:** `src/components/ui/tabs.tsx`  
**Exports:** `Tabs`, `TabList`, `Tab`, `TabPanel`

```ts
interface TabsProps {
  defaultTab: string
  children: React.ReactNode
}

interface TabProps {
  value: string
  children: React.ReactNode
}

interface TabPanelProps {
  value: string
  children: React.ReactNode
}
```

Active tab: underline style with `text-primary border-b-2 border-primary`.  
Inactive tab: `text-muted-foreground`.

---

### EmptyState

**File:** `src/components/ui/empty-state.tsx`  
**Export:** `EmptyState`

```ts
interface EmptyStateProps {
  icon?: React.ReactNode
  title: string
  description?: string
  action?: {
    label: string
    href?: string
    onClick?: () => void
  }
  className?: string
}
```

Centered layout. Icon at top (optional, 32px). Title `text-lg font-semibold`. Description `text-muted-foreground text-sm`. Action renders as `Button variant="primary"`.

---

### SectionHeader

**File:** `src/components/ui/section-header.tsx`  
**Export:** `SectionHeader`

```ts
interface SectionHeaderProps {
  title: string
  action?: React.ReactNode
  className?: string
}
```

`text-base font-semibold text-foreground` + optional right-aligned action slot.

---

### PageHeader

**File:** `src/components/ui/page-header.tsx`  
**Export:** `PageHeader`

```ts
interface PageHeaderProps {
  title: string
  backHref?: string
  rightAction?: React.ReactNode
  className?: string
}
```

Shows back arrow (Lucide `ChevronLeft`) when `backHref` provided. Title in `text-xl font-bold`. Right slot for icons (edit, add, etc).

---

### ThemeToggle

**File:** `src/components/ui/theme-toggle.tsx`  
**Export:** `ThemeToggle`

```ts
interface ThemeToggleProps {
  className?: string
}
```

Icon button that cycles: Light → Dark → System. Reads and writes via `useThemeContext()`.  
Icons: `Sun` (light), `Moon` (dark), `Monitor` (system).

---

### Spinner

**File:** `src/components/ui/spinner.tsx`  
**Export:** `Spinner`

```ts
interface SpinnerProps {
  size?: "sm" | "md" | "lg"
  className?: string
}
```

SVG spinner. `sm`: 16px, `md`: 24px, `lg`: 32px. Color inherits from `currentColor`.

---

## Layout Components (`src/components/layout/`)

---

### AppShell

**File:** `src/components/layout/app-shell.tsx`  
**Export:** `AppShell` (`"use client"`)

Reads `useMediaQuery("(min-width: 1024px)")` and `usePathname()`.  
Renders `MobileLayout` on mobile, `WebLayout` on desktop.  
Hides nav entirely on `/onboarding`.

```ts
interface AppShellProps {
  children: React.ReactNode
}
```

---

### MobileLayout

**File:** `src/components/layout/mobile-layout.tsx`  
**Export:** `MobileLayout` (`"use client"`)

```ts
interface MobileLayoutProps {
  children: React.ReactNode
}
```

Structure:
```
<div className="flex flex-col min-h-screen">
  <main className="flex-1 pb-22">{children}</main>
  <BottomNavigation />
</div>
```

`pb-22` creates space for the fixed bottom nav (88px slot).

---

### WebLayout

**File:** `src/components/layout/web-layout.tsx`  
**Export:** `WebLayout` (`"use client"`)

```ts
interface WebLayoutProps {
  children: React.ReactNode
}
```

Structure:
```
<div className="flex min-h-screen">
  <WebSidebar />
  <main className="flex-1 ml-60 p-6">{children}</main>
</div>
```

---

## Navigation Components (`src/components/app/navigation/`)

---

### NavItem

**File:** `src/components/app/navigation/nav-item.tsx`  
**Export:** `NavItem`

```ts
interface NavItemProps {
  href: string
  label: string
  icon: React.ReactNode
  isActive: boolean
  variant?: "bottom" | "sidebar"
}
```

`bottom` variant: vertical stack (icon above label), `text-xs`.  
`sidebar` variant: horizontal (icon left, label right), `text-sm`.  
Active: `text-primary`. Inactive: `text-muted-foreground`.

---

### BottomNavigation

**File:** `src/components/app/navigation/bottom-navigation.tsx`  
**Export:** `BottomNavigation` (`"use client"`)

5-tab bottom nav. Fixed at `bottom-0 left-0 right-0`. `h-16`. `bg-background border-t border-border`.  
Center tab (index 2) is a raised FAB: `bg-primary text-primary-foreground rounded-full w-14 h-14 -mt-5`.  
Adds `pb-[env(safe-area-inset-bottom)]` for iPhone home indicator.

---

### WebSidebar

**File:** `src/components/app/navigation/web-sidebar.tsx`  
**Export:** `WebSidebar` (`"use client"`)

Fixed left. `w-60`. `bg-card border-r border-border h-screen`.  
Logo + app name at top (`p-4`).  
Nav items in middle (vertical list).  
`ThemeToggle` pinned at bottom (`p-4`).

---

## Vehicle Components (`src/components/app/vehicle/`)

---

### VehicleHealthCard

**File:** `src/components/app/vehicle/vehicle-health-card.tsx`  
**Export:** `VehicleHealthCard`

The hero component. Most important in the app.

```ts
interface VehicleHealthCardProps {
  vehicle: Vehicle
  reminders: Reminder[]
  isLoading?: boolean
  onClick?: () => void
}
```

**Layout (mobile):**
```
[Left accent border (4px, health color)] [Card body]
  Top row: VehicleTypeIcon | Vehicle name + model | StatusBadge
  Middle row: Odometer reading (large number) + "km" label
  Bottom row: Next due reminder (if any) + days remaining
```

**Health color mapping:**
- `good` → `border-l-4 border-success`
- `due-soon` → `border-l-4 border-warning`
- `overdue` → `border-l-4 border-danger`
- `unknown` → `border-l-4 border-muted`

**Loading state:** Full-card skeleton (same height, shimmer animation).  
**Radius:** `rounded-xl`.  
**Clickable:** entire card links to `/vehicles/[vehicleId]`.

---

### VehicleCard

**File:** `src/components/app/vehicle/vehicle-card.tsx`  
**Export:** `VehicleCard`

```ts
interface VehicleCardProps {
  vehicle: Vehicle
  onClick?: () => void
}
```

Compact version used in vehicle list. Shows: vehicle type icon, name, license plate, status badge.

---

### OdometerCard

**File:** `src/components/app/vehicle/odometer-card.tsx`  
**Export:** `OdometerCard`

```ts
interface OdometerCardProps {
  vehicleId: string
  currentOdometer: number
  lastUpdated: ISODateString
  onUpdate?: (newOdometer: number) => void
}
```

Displays current odometer in large `text-3xl font-bold`. "Last updated" date in `text-muted-foreground text-xs`. Optional inline update button.

---

### VehicleTypeIcon

**File:** `src/components/app/vehicle/vehicle-type-icon.tsx`  
**Export:** `VehicleTypeIcon`

```ts
interface VehicleTypeIconProps {
  type: VehicleType
  size?: number
  className?: string
}
```

Maps `bike | scooter | car` → appropriate Lucide icon or custom SVG. Renders at specified size.

---

## Maintenance Components (`src/components/app/maintenance/`)

---

### MaintenanceTimelineItem

**File:** `src/components/app/maintenance/maintenance-timeline-item.tsx`  
**Export:** `MaintenanceTimelineItem`

```ts
interface MaintenanceTimelineItemProps {
  record: MaintenanceRecord
  vehicleName?: string
  isFirst?: boolean
  isLast?: boolean
}
```

Timeline layout: vertical line on left, dot at record position, card content on right.  
Shows: service type badge, date, odometer, cost, service center (if present), description.  
`isFirst` / `isLast` control the top/bottom line cap.

---

### AddServiceRecordForm

**File:** `src/components/app/maintenance/add-service-record-form.tsx`  
**Export:** `AddServiceRecordForm`

```ts
interface AddServiceRecordFormProps {
  vehicles: Vehicle[]
  defaultVehicleId?: string
  onSubmit: (record: Omit<MaintenanceRecord, "id" | "createdAt">) => void
  isSubmitting?: boolean
}
```

All form fields per screen-map spec. Controlled component — no internal state management.  
Validation: vehicleId, serviceType, date, odometer are required. Inline errors.

---

### ServiceTypeBadge

**File:** `src/components/app/maintenance/service-type-badge.tsx`  
**Export:** `ServiceTypeBadge`

```ts
interface ServiceTypeBadgeProps {
  type: ServiceType
}
```

Maps `ServiceType` → human-readable label + `Badge` with `info` variant.

---

## Reminder Components (`src/components/app/reminders/`)

---

### ReminderCard

**File:** `src/components/app/reminders/reminder-card.tsx`  
**Export:** `ReminderCard`

```ts
interface ReminderCardProps {
  reminder: Reminder
  vehicleName: string
  onComplete: (id: string) => void
  onSnooze: (id: string, until: ISODateString) => void
  onDelete: (id: string) => void
  isLoading?: boolean
}
```

Shows: reminder title, vehicle name, due date, days remaining (or "X days overdue"), `StatusBadge`.  
Action row: "Complete" button, "Snooze" button (opens snooze drawer), delete icon.  
Status-driven left border (same pattern as VehicleHealthCard).

---

## Document Components (`src/components/app/documents/`)

---

### VehicleDocumentCard

**File:** `src/components/app/documents/vehicle-document-card.tsx`  
**Export:** `VehicleDocumentCard`

```ts
interface VehicleDocumentCardProps {
  document: VehicleDocument
  vehicleName: string
  onDelete?: (id: string) => void
}
```

Shows: document type icon, title, document number (if present), issued/expiry dates, expiry badge.

---

### DocumentExpiryCard

**File:** `src/components/app/documents/document-expiry-card.tsx`  
**Export:** `DocumentExpiryCard`

```ts
interface DocumentExpiryCardProps {
  document: VehicleDocument
  vehicleName: string
}
```

Compact card designed for the "Expiring Soon" section at the top of the Documents screen. Highlights expiry date prominently with appropriate status color.

---

## Dashboard Components (`src/components/app/dashboard/`)

---

### QuickActionButton

**File:** `src/components/app/dashboard/quick-action-button.tsx`  
**Export:** `QuickActionButton`

```ts
interface QuickActionButtonProps {
  label: string
  icon: React.ReactNode
  href: string
  className?: string
}
```

Square card with icon centered on top, label below. `bg-card border border-border rounded-lg`. Tappable link.

---

## Forms (`src/components/app/forms/`)

---

### AddVehicleForm

**File:** `src/components/app/forms/add-vehicle-form.tsx`  
**Export:** `AddVehicleForm`

```ts
interface AddVehicleFormProps {
  onSubmit: (vehicle: Omit<Vehicle, "id" | "createdAt" | "updatedAt">) => void
  isSubmitting?: boolean
  defaultValues?: Partial<Vehicle>
}
```

All fields per screen-map spec. Vehicle type selector rendered as 3 card-style options (Bike, Scooter, Car) — not a dropdown.  
Validation: name, make, model, year, licensePlate, type, currentOdometer are required.

---

## Shared Components (`src/components/app/shared/`)

---

### StatusBadge

**File:** `src/components/app/shared/status-badge.tsx`  
**Export:** `StatusBadge`

```ts
interface StatusBadgeProps {
  status: HealthStatus
  className?: string
}
```

Maps `HealthStatus` → `Badge` variant and human-readable label:

| status | label | variant |
|---|---|---|
| `good` | "Good" | `success` |
| `due-soon` | "Due Soon" | `warning` |
| `overdue` | "Overdue" | `danger` |
| `unknown` | "No Data" | `muted` |

This is the canonical way to display health status everywhere. Never replicate this logic inline.

---

## Component Index (`src/components/ui/index.ts`)

Must re-export all base UI components:
```ts
export { Button } from "./button";
export { Input } from "./input";
export { Select } from "./select";
export { Textarea } from "./textarea";
export { Card, CardHeader, CardContent, CardFooter } from "./card";
export { Badge } from "./badge";
export { Modal, ModalHeader, ModalBody, ModalFooter } from "./modal";
export { Drawer } from "./drawer";
export { Tabs, TabList, Tab, TabPanel } from "./tabs";
export { EmptyState } from "./empty-state";
export { SectionHeader } from "./section-header";
export { PageHeader } from "./page-header";
export { ThemeToggle } from "./theme-toggle";
export { Spinner } from "./spinner";
```

Keep this file updated as new primitives are added.

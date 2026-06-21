# Screen Map — Vehicle Maintenance Tracker

**Version:** 1.0  
**Last Updated:** 2026-06-21

---

## Route Overview

| # | Screen | Route | File | Layout |
|---|---|---|---|---|
| 1 | Onboarding | `/onboarding` | `app/onboarding/page.tsx` | Full-screen (no nav) |
| 2 | Home Dashboard | `/dashboard` | `app/dashboard/page.tsx` | Mobile + Web |
| 3 | Add Vehicle | `/vehicles/add` | `app/vehicles/add/page.tsx` | Mobile + Web |
| 4 | Vehicle Detail | `/vehicles/[vehicleId]` | `app/vehicles/[vehicleId]/page.tsx` | Mobile + Web |
| 5 | Edit Vehicle | `/vehicles/[vehicleId]/edit` | `app/vehicles/[vehicleId]/edit/page.tsx` | Mobile + Web |
| 6 | Vehicle List | `/vehicles` | `app/vehicles/page.tsx` | Web only (sidebar entry) |
| 7 | Maintenance History | `/records` | `app/records/page.tsx` | Mobile + Web |
| 8 | Add Service Record | `/records/add` | `app/records/add/page.tsx` | Mobile + Web |
| 9 | Reminders | `/reminders` | `app/reminders/page.tsx` | Mobile + Web |
| 10 | Documents | `/documents` | `app/documents/page.tsx` | Mobile + Web |
| 11 | Profile / Settings | `/profile` | `app/profile/page.tsx` | Mobile + Web |
| — | Root redirect | `/` | `app/page.tsx` | None |

---

## Navigation Flow

```
/ (root)
  ├── vmt_onboarded = false → /onboarding
  │     └── Complete onboarding → /dashboard (sets vmt_onboarded = true)
  │
  └── vmt_onboarded = true → /dashboard
        ├── Tap vehicle card → /vehicles/[vehicleId]
        │     └── Tap edit → /vehicles/[vehicleId]/edit
        ├── Quick Action: Add Service → /records/add
        ├── Quick Action: Add Vehicle → /vehicles/add
        ├── Quick Action: Documents → /documents
        └── Quick Action: Reminders → /reminders
```

---

## Screen Specifications

---

### 1. Onboarding (`/onboarding`)

**Purpose:** Welcome new users, communicate the app's value, and guide them to add their first vehicle.

**Layout:** Full-screen, no navigation shell. Centered content with illustration.

**Mobile (375px):**
- Hero illustration or SVG (vehicle-related)
- App name and tagline: *"Your vehicle's memory — so you don't have to use yours."*
- 3 brief benefit bullets (icons + text):
  - Remind me before service is due
  - Track insurance and PUC expiry
  - Keep all vehicle history in one place
- Primary CTA button: **"Add My First Vehicle"** → `/vehicles/add`
- Skip link: **"I'll do this later"** → `/dashboard` (skips onboarding, sets onboarded flag)

**Desktop (1280px):** Same content, centered at max-w-md, vertically centered on screen.

**States:** Only one state — no loading, no empty state.

**Completion action:** Sets `vmt_onboarded = true` in localStorage.

---

### 2. Home Dashboard (`/dashboard`)

**Purpose:** Central hub showing vehicle health at a glance with quick access to key actions.

**Primary Action:** "Add Vehicle" when no vehicles exist; "Add Service Record" when vehicles exist.

**Mobile layout:**
- `PageHeader`: "My Garage" + theme toggle icon (top right)
- Vehicle health cards list (`VehicleHealthCard` per vehicle) — vertical stack
- "Quick Actions" row below cards: 2×2 grid of `QuickActionButton`
  - Add Service, Add Vehicle, Documents, Reminders
- `EmptyState` when no vehicles: title "No vehicles yet", CTA "Add your first vehicle"

**Desktop layout:**
- Same content in wider grid
- VehicleHealthCards in a 2-column grid (≥ 1280px)
- Quick actions in a single horizontal row

**Components used:**
- `PageHeader`, `VehicleHealthCard`, `QuickActionButton`, `EmptyState`, `SectionHeader`

**States:**
- Loading: skeleton cards (same dimensions as VehicleHealthCard)
- Empty: `EmptyState` with CTA to `/vehicles/add`
- Populated: vehicle health cards

---

### 3. Add Vehicle (`/vehicles/add`)

**Purpose:** Collect details to create a new vehicle record.

**Primary Action:** "Save Vehicle" button (form submit).

**Mobile layout:**
- `PageHeader`: "Add Vehicle" with back arrow
- `AddVehicleForm` component (full form)
  - Vehicle Type selector (Bike / Scooter / Car) — visual card-style selector, not a dropdown
  - Make (text input)
  - Model (text input)
  - Year (number input)
  - License Plate (text input, uppercase)
  - Color (optional, text input)
  - Current Odometer (number input, km)
  - Purchase Date (optional, date picker)
  - Insurance Expiry (optional, date picker)
  - PUC Expiry (optional, date picker)
- Primary button: "Save Vehicle"
- Secondary button: "Cancel"

**Desktop layout:** Form centered at max-w-lg, same field structure.

**States:**
- Default: empty form
- Loading (submit): button shows spinner, fields disabled
- Error: inline field validation messages (`text-danger-foreground`)
- Success: redirects to `/dashboard`

---

### 4. Vehicle Detail (`/vehicles/[vehicleId]`)

**Purpose:** Deep dive into a single vehicle — health overview, maintenance history, documents.

**Primary Action:** "Add Service Record" button.

**Mobile layout:**
- `PageHeader`: vehicle name + back arrow + edit icon (top right → `/vehicles/[vehicleId]/edit`)
- `VehicleHealthCard` (hero, full-width at top)
- `OdometerCard` — current odometer reading with last updated date
- Tabs: **Overview | History | Documents**
  - **Overview tab:** Active reminders list (`ReminderCard` per reminder)
  - **History tab:** Maintenance timeline (`MaintenanceTimelineItem` per record)
  - **Documents tab:** Document cards (`VehicleDocumentCard` per document)
- FAB or sticky button: "Add Service Record" → `/records/add?vehicleId={id}`

**Desktop layout:** Two-column — left: health card + odometer; right: tabs content.

**States:**
- Loading: skeleton for health card
- Empty history: `EmptyState` in History tab
- Empty documents: `EmptyState` in Documents tab
- Empty reminders: `EmptyState` in Overview tab

---

### 5. Edit Vehicle (`/vehicles/[vehicleId]/edit`)

**Purpose:** Update existing vehicle details.

**Layout:** Same as Add Vehicle form, pre-filled with existing data.

**Additional action:** "Delete Vehicle" (destructive, shown at bottom, styled as ghost/danger).

**Delete flow:** Confirmation modal → delete → redirect to `/dashboard`.

---

### 6. Vehicle List (`/vehicles`)

**Purpose:** Web-only list of all vehicles. Used as a secondary navigation entry from the web sidebar.

**Mobile:** This route is accessible but redirects to `/dashboard` on mobile (mobile uses dashboard as the vehicle overview).

**Desktop layout:**
- `PageHeader`: "All Vehicles"
- Grid of `VehicleCard` components (2 columns)
- "+ Add Vehicle" button (top right)
- `EmptyState` when no vehicles

---

### 7. Maintenance History (`/records`)

**Purpose:** Chronological list of all service records across all vehicles.

**Primary Action:** "Add Service Record" button.

**Mobile layout:**
- `PageHeader`: "Service History" + add button (top right)
- Vehicle filter chips (horizontal scroll): "All", then one chip per vehicle
- Timeline of `MaintenanceTimelineItem` components, filtered by selected vehicle
- `EmptyState` when no records

**Desktop layout:** Same with wider timeline cards.

**States:**
- Loading: skeleton timeline items
- Empty (no records): `EmptyState` with CTA to `/records/add`
- Empty (filtered): "No records for this vehicle" message with clear filter option

---

### 8. Add Service Record (`/records/add`)

**Purpose:** Log a new maintenance or service event.

**Primary Action:** "Save Record" button.

**Mobile layout:**
- `PageHeader`: "Add Service Record" + back arrow
- `AddServiceRecordForm` component:
  - Vehicle selector (dropdown — required)
  - Service Type (select: Oil Change, Tyre Replacement, Brake Service, Battery Replacement, General Service, Repair, Cleaning, Other)
  - Date of service (date picker — required)
  - Odometer at service (number input — required)
  - Cost (optional, number input, ₹)
  - Service Center (optional, text input)
  - Description (optional, textarea)
  - Next service date (optional, date picker)
  - Next service odometer (optional, number input)
  - Notes (optional, textarea)
- "Save Record" primary button
- "Cancel" secondary button

**Pre-fill:** If navigated from `/vehicles/[vehicleId]`, the vehicle selector is pre-selected.

---

### 9. Reminders (`/reminders`)

**Purpose:** View and manage all reminders across all vehicles.

**Mobile layout:**
- `PageHeader`: "Reminders"
- Filter tabs: **Active | Due Soon | Overdue | Snoozed | Completed**
- List of `ReminderCard` components filtered by tab
- Each card: vehicle name, reminder type, due date, days remaining, status badge, snooze + complete actions
- `EmptyState` per tab when no reminders match

**Desktop layout:** Same in wider format.

**Actions per reminder card:**
- Mark as Completed
- Snooze (7 days / custom date)
- Delete

---

### 10. Documents (`/documents`)

**Purpose:** View all stored document metadata with expiry status.

**Mobile layout:**
- `PageHeader`: "Documents"
- Vehicle filter (same as Records screen)
- List of `VehicleDocumentCard` components
- Expiring Soon section at top (pinned) — shows docs expiring within 30 days
- `EmptyState` when no documents

**Desktop layout:** 2-column card grid.

**Document types displayed:** Insurance, PUC, RC Book, Service Book, Warranty, Other.

---

### 11. Profile / Settings (`/profile`)

**Purpose:** App preferences and account-level settings.

**Mobile layout:**
- `PageHeader`: "Profile & Settings"
- Theme section:
  - Theme toggle: Light / Dark / System (3-way selector)
- About section:
  - App version
  - Privacy policy link (placeholder)
- Danger zone:
  - "Clear All Data" (destructive) — confirmation modal → clears all localStorage

**Desktop layout:** Same content, centered at max-w-md.

---

## Empty States Summary

| Screen | Empty State Message | CTA |
|---|---|---|
| Dashboard | "No vehicles yet. Add your first vehicle to get started." | Add Vehicle |
| Vehicle Detail — Overview | "No reminders set. Add a service record to auto-create reminders." | Add Service Record |
| Vehicle Detail — History | "No service records yet. Log your first service." | Add Service Record |
| Vehicle Detail — Documents | "No documents stored. Add your insurance, PUC, or RC book." | Add Document |
| Records | "No service records yet. Start tracking your vehicle maintenance." | Add Service Record |
| Reminders — Active | "No active reminders. Good news — everything is on track!" | — |
| Reminders — Overdue | "No overdue reminders." | — |
| Documents | "No documents stored yet. Add your vehicle documents to track expiry." | Add Document |

---

## Mobile Navigation Map

| Tab | Label | Icon | Route | Active Condition |
|---|---|---|---|---|
| 1 | Home | `House` | `/dashboard` | path === `/dashboard` |
| 2 | Records | `ClipboardList` | `/records` | path starts with `/records` |
| 3 | Add | `PlusCircle` (FAB) | `/records/add` | path === `/records/add` |
| 4 | Reminders | `Bell` | `/reminders` | path === `/reminders` |
| 5 | Profile | `User` | `/profile` | path === `/profile` |

The center "Add" tab is rendered as a raised FAB (floats above the nav bar, circular, filled `bg-primary`).

---

## Web Sidebar Navigation Map

| Item | Icon | Route | Active Condition |
|---|---|---|---|
| Dashboard | `LayoutDashboard` | `/dashboard` | path === `/dashboard` |
| Vehicles | `Car` | `/vehicles` | path starts with `/vehicles` |
| Maintenance Records | `Wrench` | `/records` | path starts with `/records` |
| Reminders | `Bell` | `/reminders` | path === `/reminders` |
| Documents | `FileText` | `/documents` | path === `/documents` |
| Settings | `Settings` | `/profile` | path === `/profile` |

Sidebar also contains:
- App logo + name at top
- Theme toggle at bottom

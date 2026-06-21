# Product Bible — Vehicle Maintenance Tracker

**Version:** 1.0  
**Last Updated:** 2026-06-21  
**Phase:** 1 (UI MVP with localStorage)

---

## Vision

A digital health record and smart maintenance assistant for personal vehicles — bikes, scooters, and cars. The app removes the mental burden of tracking service schedules, document renewals, and maintenance history. Users should feel: **"I don't need to remember anything about my vehicle anymore. This app will remind me."**

---

## Core Problem

Vehicle owners forget:
- When the next service is due (by date or odometer)
- When insurance expires
- When pollution certificate (PUC) expires
- What was done in the last service and at what odometer
- Where they stored the RC book, warranty card, or service receipts

The result is late renewals (fines), skipped services (breakdowns), and zero visibility into vehicle health.

---

## Key Differentiator

**UI/UX quality.** This is not a boring form-based utility app. It must feel premium, clean, and mobile-first — closer to a personal health app than a government portal. The visual design and interaction quality are the product's primary competitive advantage.

---

## Target Users

### Primary: The Everyday Commuter
- Age 22–40, urban
- Owns 1–2 vehicles (usually a bike/scooter + car)
- Handles their own vehicle admin (not a fleet manager)
- Forgets service dates, often renews insurance only when reminded by agent
- Not tech-averse, uses apps daily
- Pain: no single place to track everything; relies on memory or WhatsApp reminders from service centers

### Secondary: The Organized Owner
- Already keeps a physical service book or Excel sheet
- Wants a cleaner, always-accessible digital version
- Values history tracking and document storage

---

## User Stories

### Onboarding
- As a new user, I want to understand what the app does in under 30 seconds so I can decide whether to set it up.
- As a new user, I want to add my first vehicle quickly so I can start using the app immediately.

### Vehicle Management
- As a user, I want to see all my vehicles on a single dashboard so I know their overall health at a glance.
- As a user, I want to add a new vehicle with its type, make, model, year, license plate, and current odometer.
- As a user, I want to edit vehicle details and delete vehicles I no longer own.

### Reminders
- As a user, I want to be reminded when my insurance is about to expire so I don't get caught without coverage.
- As a user, I want to be reminded when my PUC certificate is about to expire so I avoid fines.
- As a user, I want to be reminded when a service is due (by date or odometer) so my vehicle stays maintained.
- As a user, I want to snooze a reminder for a few days when I can't act on it immediately.
- As a user, I want to mark a reminder as completed after I've handled it.

### Maintenance History
- As a user, I want to log a service record (type, date, odometer, cost, service center) so I have a history.
- As a user, I want to see a timeline of all past services for each vehicle.
- As a user, I want to set the next service due date or odometer when logging a record.

### Documents
- As a user, I want to store metadata for key vehicle documents (insurance, PUC, RC book, warranty) so I can find them quickly.
- As a user, I want to see which documents are expiring soon so I can renew them in time.

### Vehicle Health
- As a user, I want each vehicle to show a health status (Good / Due Soon / Overdue) based on pending reminders.
- As a user, I want the health status to be visual and immediately understandable (color-coded).

### Settings
- As a user, I want to toggle between light and dark mode.
- As a user, I want to export my data (future phase).

---

## Feature List — Phase 1 (UI MVP)

### In Scope
- Add / edit / delete vehicles (bike, scooter, car)
- Vehicle health status derived from reminders
- Odometer tracking per vehicle
- Maintenance history — add and view service records
- Reminders — insurance, PUC, service (date-based and odometer-based)
- Reminder status: active, due soon, overdue, snoozed, completed
- Vehicle documents — metadata storage with expiry tracking
- Home dashboard with vehicle health cards and quick actions
- Responsive layout: mobile (bottom nav) and web (sidebar)
- Light mode and dark mode with theme toggle
- Onboarding screen for first-time users
- Mock/seed data for demo experience
- localStorage persistence (no backend)

### Out of Scope — Phase 1
- User accounts / authentication
- Cloud sync or multi-device support
- File/image upload for documents
- Push notifications (browser or native)
- Odometer-based reminder triggers (UI shows them but logic is date-only in Phase 1)
- Data export / import
- Spring Boot / PostgreSQL backend
- Multi-user / family vehicle sharing

---

## Status Color System

| Status | Color | Meaning |
|---|---|---|
| Good | Green | All reminders are > 7 days away |
| Due Soon | Orange | At least one reminder is within 7 days |
| Overdue | Red | At least one reminder is past due date |
| Unknown | Muted gray | No reminders set — vehicle has no tracked data |

This system applies to: VehicleHealthCard, ReminderCard, DocumentExpiryCard, StatusBadge.

---

## Navigation Structure

### Mobile (< 1024px) — Bottom Navigation
| Tab | Icon | Route |
|---|---|---|
| Home | House | `/dashboard` |
| Records | Clipboard | `/records` |
| Add | Plus (FAB) | `/records/add` |
| Reminders | Bell | `/reminders` |
| Profile | User | `/profile` |

### Web (≥ 1024px) — Left Sidebar
| Item | Route |
|---|---|
| Dashboard | `/dashboard` |
| Vehicles | `/vehicles` |
| Maintenance Records | `/records` |
| Reminders | `/reminders` |
| Documents | `/documents` |
| Settings | `/profile` |

---

## UX Principles

1. **One clear primary action per screen.** Never overwhelm with choices.
2. **Empty states must always have a CTA.** A blank screen is a dead end.
3. **Status must be instantly readable.** Color + label, never color alone.
4. **Mobile-first.** Every screen is designed for 375px first, then expanded for desktop.
5. **Card-based.** Information is grouped in cards. No raw table or list UI on dashboard.
6. **Avoid form-heavy screens.** Break long forms into clear sections with good field labels.
7. **No government-portal aesthetics.** No gray backgrounds, small text, or cramped inputs.

---

## Product Decisions Log

| Date | Decision | Reason |
|---|---|---|
| 2026-06-21 | Phase 1 is UI-only with localStorage | Validate UX before investing in backend |
| 2026-06-21 | No file upload for documents in Phase 1 | Avoid localStorage quota issues; metadata is enough to validate concept |
| 2026-06-21 | Health status uses 7-day threshold for "due soon" | Industry standard for reminder urgency |
| 2026-06-21 | No Zustand in Phase 1 | localStorage IS state; adding a store creates dual source of truth |

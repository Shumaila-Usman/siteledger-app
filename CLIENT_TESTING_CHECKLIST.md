# SiteLedger — Client Testing Checklist

Use this checklist when testing the APK or Expo build before client handoff.

**Demo account (after running `npm run seed` locally):**  
`demo@siteledger.app` / `Demo1234`

**Production APK** connects to: `https://app-backend-eight-chi.vercel.app/api`

---

## Authentication

- [ ] **Signup** — Create a new account; keyboard stays open while typing all fields
- [ ] **Login** — Sign in with email/phone and password
- [ ] **Token persists** — Close app completely, reopen; still logged in
- [ ] **Logout** — Profile → Logout; returns to login screen

---

## Projects

- [ ] **Add Project** — Create project with name, client, budget, dates
- [ ] **Projects list** — New project appears with financial metrics
- [ ] **Project Detail** — Open project; summary cards show correct values
- [ ] **Project tabs** — Payments, Contractors, Labour, Material, etc. load without crash
- [ ] **Team** — Manage team members on a project

---

## Entities (Contractors / Suppliers)

- [ ] **Add Entity** — Add Contractor, Labour, Material, etc.
- [ ] **Entity list** — Filter by category; search works
- [ ] **Entity Detail** — Shows multi-project breakdown when entity has payments on multiple sites
- [ ] **Edit Entity** — Update name, phone, category, notes

---

## Payments

- [ ] **Add Client Payment** — Incoming payment; project budget/progress updates
- [ ] **Add Outgoing Payment** — Select project → category → entity → amounts
- [ ] **Remaining & status** — Live calculation; paid cannot exceed total
- [ ] **Upload Receipt** — Attach image from gallery when adding payment
- [ ] **Open Receipt** — Payment Detail → tap receipt → full Payment Receipt screen
- [ ] **Edit Payment** — Change amount, method, notes, or receipt
- [ ] **Delete Payment** — Confirm delete; dashboard/project summary updates after refresh

---

## Dashboard & Reports

- [ ] **Dashboard** — Metrics load; no crash on empty data
- [ ] **Client Payments card** — Opens filtered list
- [ ] **Paid / Pending cards** — Open correct screens
- [ ] **Quick actions** — Add Payment, Add Contractor, Entities navigate correctly
- [ ] **Reports tab** — Summary metrics and report cards display
- [ ] **Report Detail** — Each report type opens with data or empty state

---

## General UX

- [ ] **Splash & onboarding** — Logo displays; onboarding flow works for new install
- [ ] **Forms scroll** — Long forms (Add Payment, Signup) scroll; keyboard does not hide fields
- [ ] **Loading states** — Spinners show while fetching
- [ ] **Empty states** — Friendly messages when no data
- [ ] **Error states** — Network errors show retry option
- [ ] **Receipt images** — Load from Cloudinary (production) or local server (dev)

---

## Notes for tester

1. Production APK requires internet; backend must be deployed on Vercel with MongoDB + Cloudinary configured.
2. For local testing with Expo Go, phone and PC must be on the same Wi‑Fi; backend runs with `npm run dev`.
3. Report any crash with the screen name and steps to reproduce.

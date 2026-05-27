# FLEETRO — Next.js

Production-ready Next.js (App Router) implementation of the Fleetro website.

## Quick start
```bash
npm install
npm run dev          # http://localhost:3000
```

## Deploy to Vercel
1. Push to GitHub.
2. Import the repo in Vercel — the defaults work (framework auto-detected).
3. Done.

## Structure
- `app/` — App Router pages (Home, About, Services, Payments, Contact)
- `components/` — Shared sections grouped by page
- `lib/` — Centralized COPY (i18n strings) + the language hook
- `public/assets/` — All images
- `app/globals.css` — Full Fleetro design system (CSS variables + section styles)

## Languages
The site supports EN/ES with a localStorage-backed store. Toggle via the EN/ES
button in the navbar or the Tweaks panel.

## Notes
- All forms are wired up with proper submit lifecycle (idle → submitting → success/error → reset).
- Payment processor integration points are marked with comments — drop your
  Stripe call into `components/payments.jsx` at the marked TODO.
- Tailwind is configured but the existing design system is pure CSS in
  `app/globals.css`. You can mix Tailwind utilities freely.

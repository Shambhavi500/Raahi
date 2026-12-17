# Raahi

**Your daily commute, handled.** Raahi is a recurring commute platform for students, women passengers and working professionals. Subscribe once to a college or office ride; a verified fleet confirms every trip, and if your driver can't make it, an eligible backup is assigned automatically. A Women-Only booking is never silently switched to Standard.

## Features

- **Recurring ride plans** — set pickup, drop, days and times once
- **Fleet-backed reliability** — operators assign drivers and backups are dispatched automatically
- **Women-Only service** — eligibility is enforced during matching and driver substitution
- **Three apps in one** — passenger, driver and fleet-operator views
- **Live map** — Leaflet + OpenStreetMap with a moving driver marker
- **Phone OTP login** — demo mode shows the code on screen

## Tech Stack

Next.js · React · TypeScript · SQLite (built into Node 24) · Leaflet

## Getting Started

Requires **Node.js 24** or newer.

```bash
cd raahi
npm install
npm run dev
```

Open http://localhost:3000 and use `/demo` to see all three apps side by side. No accounts or API keys are needed.

See [raahi/README.md](raahi/README.md) for the page list, the full demo script and a code map.

## Repository Structure

```
Raahi/
├── docs/PRD.md     # Product requirements document (v2.0)
└── raahi/          # Next.js app
    ├── app/        # Pages and API routes
    ├── components/ # Passenger, driver, operator and map UI
    └── lib/        # Business rules, SQLite schema, shared types
```

## Documentation

The [Product Requirements Document](docs/PRD.md) covers the vision, user journeys, Women-Only policy, pricing, state machines, data model and MVP plan.

## Author

Shambhavi Patil

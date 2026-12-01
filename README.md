# Fade & Co. — Barbershop Booking App

A full-stack appointment booking app for a barbershop. Customers sign up, pick a service and a free time slot, and manage their bookings, while the owner sees the daily schedule. An optional AI feature lets customers book in plain language, e.g. *"haircut and beard next Friday after 2pm"*.

🔗 **Live demo:** [salon-booking-tau-ten.vercel.app](https://salon-booking-tau-ten.vercel.app)

![Fade & Co. booking app](docs/screenshot.png)

---

## Features

- **Accounts & auth** — email and password sign-up, passwords hashed with bcrypt, database-backed sessions in an `httpOnly` cookie
- **Real-time availability** — free slots calculated from opening hours, service length and existing bookings, in the `Europe/Belgrade` time zone with DST handling
- **No double bookings** — every booking runs in a Postgres transaction with a table lock and a re-check of the slot
- **My appointments** — customers see and cancel their bookings, with optimistic UI that rolls back if the server refuses
- **Admin day view** — the owner sees all bookings for a day, protected by role-based access
- **AI booking (optional)** — Claude turns a free-text request into a service, day and time window; the model only interprets the request, while availability always comes from the app's own logic

## Tech stack

| Area           | Technology                                          |
| -------------- | --------------------------------------------------- |
| Framework      | Next.js 16 (App Router), React 19                   |
| Language       | TypeScript                                          |
| Data fetching  | TanStack Query v5                                   |
| Styling        | Tailwind CSS v4                                     |
| Database       | PostgreSQL via `pg`, PGlite (Postgres in WASM) locally |
| Validation     | Zod                                                 |
| AI             | Anthropic Claude API (`@anthropic-ai/sdk`)          |
| Testing        | Vitest (unit), Playwright (end-to-end)              |
| CI/CD          | GitHub Actions                                      |
| Deployment     | Vercel + Neon Postgres                              |

## Design decisions

- **Plain SQL instead of an ORM** — full control over queries, transactions and locking
- **Zero-setup local database** — PGlite runs Postgres in WASM, so the app works locally without installing a database
- **Slot logic as a pure function** — availability calculation is isolated and covered by unit tests
- **Server is the source of truth** — the client never decides whether a slot is free
- **Secure sessions** — only SHA-256 hashes of session tokens are stored in the database
- **AI is optional and constrained** — its output is validated with Zod and the endpoint requires login

## Project structure

```
src/
├── app/          # App Router pages and API route handlers (app/api)
├── components/   # Client components: booking flow, lists, forms
├── hooks/        # TanStack Query hooks and query keys
├── db/           # Database connection (pg / PGlite) and SQL schema
└── lib/          # Auth, booking rules, slot calculation, time zones, AI
e2e/              # Playwright end-to-end tests
.github/workflows # CI pipeline
```

## Getting started

```bash
# install dependencies
npm install

# create your local env file
cp .env.example .env.local

# start the dev server at http://localhost:3000
npm run dev
```

Local data is stored in `./.pglite`. Delete that folder to reset the database.

### Environment variables

| Variable            | Required | Description                                                    |
| ------------------- | -------- | -------------------------------------------------------------- |
| `DATABASE_URL`      | No (local) | Neon pooled connection string; PGlite is used when it's empty |
| `ADMIN_EMAIL`       | No       | Creates or promotes an admin user on startup                   |
| `ADMIN_PASSWORD`    | No       | Password for the admin user                                    |
| `ANTHROPIC_API_KEY` | No       | Enables AI booking                                             |

## Testing

```bash
npm test           # Vitest: slot and time zone logic
npm run test:e2e   # Playwright: builds the app and runs it against a fresh in-memory database
```

## Deployment

The app is deployed on **Vercel** with a **Neon** Postgres database. Set the environment variables above in your Vercel project; tables and the service list are created automatically on the first request.

## Authors

Built by [Web Majstori](https://webmajstori.vercel.app):

- **Aleksandar Mijailović** — [GitHub](https://github.com/ArlenStog) · [Portfolio](https://aleksandar-mijailovic.vercel.app/)
- **Vojin Krstić** — [GitHub](https://github.com/VojinKrstic) · [Portfolio](https://vojin-portfolio.vercel.app/)

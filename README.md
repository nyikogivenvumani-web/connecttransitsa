# ConnectTransit SA

[![CI](https://github.com/nyikogivenvumani-web/connecttransitsa/actions/workflows/ci.yml/badge.svg)](https://github.com/nyikogivenvumani-web/connecttransitsa/actions/workflows/ci.yml)

South African commuter incident reporting platform.

## Live links

| What | Link |
|------|------|
| Web portals (Admin, SAPS, System Admin) | Not deployed yet (Phase 10) |
| Android preview APK | Not published yet (Phase 10) |
| Source | https://github.com/nyikogivenvumani-web/connecttransitsa |

## Screens

These are the screen designs that the app is built from (`docs/DESIGN.md`, Section 7 of the plan). Screenshots of the running app will be added once it is deployed.

| Sign in (S1) | Home and SOS (S2) | Report incident (S3) |
|:---:|:---:|:---:|
| <img src="docs/designs/S1.png" width="220" alt="Sign in screen"> | <img src="docs/designs/S2.png" width="220" alt="Home dashboard"> | <img src="docs/designs/S3.png" width="220" alt="Report incident form"> |
| **Case tracker (S4)** | **Settings (S5)** | **Report sent (S7)** |
| <img src="docs/designs/S4.png" width="220" alt="Case tracker"> | <img src="docs/designs/S5.png" width="220" alt="Settings and profile"> | <img src="docs/designs/S7.png" width="220" alt="Report success"> |

| Admin case dashboard (A1) | Admin case resolution (A2) |
|:---:|:---:|
| <img src="docs/designs/A1.png" width="420" alt="Admin case dashboard"> | <img src="docs/designs/A2.png" width="420" alt="Admin case resolution"> |

## What the app does

- **Commuters (Android app):** sign up with email or phone and a South African ID number (16+), report a transport incident with plate, category, description, photos and voice notes (works offline, drafts are saved and retried), track their cases and see the admin's decision, answer evidence requests from admins, search a plate for public case outcomes, and trigger a **Silent SOS** (3 taps in 2.5 s) that shares live location with SAPS every 10 seconds until stopped.
- **Transport admins (web):** see their organisation's reports with the reporter's identity masked ("Anonymized Commuter"), decide cases with a reason, request more evidence.
- **SAPS (web):** queue of severe reports escalated automatically, acknowledge cases, and a live map of active SOS sessions.
- **System admin (web):** manage organisations and admin accounts, tag reports for oversight.
- **Backend (Supabase):** 8 migrations, row-level security on every table and bucket, views that hide commuter identity, Edge Functions for push/SMS dispatch, SAPS webhook with retries, SOS start, and admin creation. POPIA retention rules (SAPS copy removed 12 months after account deletion).

## Status: built and unfinished

Built and merged (Phases 1 to 9): database and security, sign-up and login, reporting, case tracking and evidence replies, admin portal, SAPS and System Admin portals, Silent SOS, POPIA and privacy checks.

**Tested automatically:** 289 mobile tests, 119 web tests, 397 database assertions in 18 files (`npx supabase test db` on a real local Supabase stack), TypeScript and ESLint clean, secretlint clean.

**Not finished or not verified yet:**
- Phase 10 (release): no hosted Supabase project, signed APK or Vercel deployment yet; the app runs against local Supabase.
- Integration tests (`npm run test:integration`), Maestro phone flows and Playwright web flows are written but have not all been run against a real stack.
- No real SMS or SAPS endpoint: Clickatell keys and the SAPS webhook are placeholders (a mock SAPS endpoint is in `scripts/mock-saps.ts`).
- Background SOS location, biometrics, push and SMS need a development build on a real device; Expo Go cannot run them.
- Manual checks (3-second load, SOS timing on mobile data, GPS removal from photos) are not done.

## Stack

- **Commuter app:** React Native + Expo (SDK 58), Expo Router, NativeWind
- **Web portals:** Next.js 16 (App Router), Tailwind CSS v4
- **Backend:** Supabase (PostgreSQL 15, Auth, Storage, Edge Functions)

## Prerequisites

- Node.js 24 LTS
- Docker Desktop (running) — required for local Supabase
- Android Studio with one Android emulator
- Maestro CLI (`brew install maestro` or see https://maestro.mobile.dev)
- Playwright browsers: `npx playwright install`

## Setup

1. Clone the repo and copy the env file:
```sh
cp .env.example .env
# Fill in the values from `npx supabase status` after starting the backend
```

2. Install dependencies (a clean `npm ci` works in all three places):
```sh
npm ci
cd mobile && npm ci && cd ..
cd web && npm ci && cd ..
```
`mobile/.npmrc` and `web/.npmrc` set `legacy-peer-deps=true`. This is deliberate: `expo-router` and the Babel 8 presets declare optional peer ranges that newer packages do not satisfy, and without it npm stops with an ERESOLVE version conflict.

3. Start the local backend:
```sh
npx supabase start
npx supabase db reset   # runs migrations + seed
```

4. Fill `.env` with the URLs and keys printed by `npx supabase status`.

5. Serve Edge Functions:
```sh
npx supabase functions serve --env-file supabase/.env.local
```

## Running the apps

```sh
cd mobile && npx expo start          # commuter app
cd web && npm run dev                # web portals (http://localhost:3000)
```

## Tests

| Command | What it runs |
|---------|-------------|
| `cd mobile && npm test` | Unit + component tests (Jest + RNTL) |
| `cd web && npm test` | Unit + component tests (Jest + RTL) |
| `npx supabase test db` | Database + RLS tests (pgTAP) |
| `npm run test:integration` | Integration tests against local Supabase |
| `maestro test mobile/.maestro/` | Mobile E2E (needs emulator + dev build) |
| `cd web && npx playwright test` | Web E2E |
| `npm run check` | Full check: lint + typecheck + all unit/component/db/integration tests |

**CI:** `.github/workflows/ci.yml` runs on every pull request and every push to `main`: lint, typecheck and unit/component tests for `mobile/` and `web/`, a secret scan, and the pgTAP database tests on a Supabase stack started inside the runner.

## Test accounts (after seed)

`supabase db reset` creates the accounts with unusable passwords. Set real ones with the seed script
(needs `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY` and `SEED_TEST_PASSWORD` in the root `.env`):

```sh
npx supabase db reset
npm run seed:storage
```

| Role | Email | Password |
|------|-------|----------|
| Commuter | thabo@example.co.za | `$SEED_TEST_PASSWORD` |
| Commuter | lerato@example.co.za | `$SEED_TEST_PASSWORD` |
| Transport Admin (DORLJOTA) | sipho@example.co.za | `$SEED_TEST_PASSWORD` |
| Transport Admin (Metrobus) | nomsa@example.co.za | `$SEED_TEST_PASSWORD` |
| SAPS | saps.dispatch@example.co.za | `$SEED_TEST_PASSWORD` |
| System Admin | sysadmin@example.co.za | `$SEED_TEST_PASSWORD` |

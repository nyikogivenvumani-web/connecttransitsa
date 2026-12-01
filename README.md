# ConnectTransit SA

South African commuter incident reporting platform.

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

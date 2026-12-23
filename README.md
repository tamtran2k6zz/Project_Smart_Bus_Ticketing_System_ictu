# SmartBus

[![CI](https://github.com/tamtran2k6zz/Project_Smart_Bus_Ticketing_System_ictu/actions/workflows/ci.yml/badge.svg)](https://github.com/tamtran2k6zz/Project_Smart_Bus_Ticketing_System_ictu/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**SmartBus is a web application for booking bus tickets and managing bus operations in Vietnam.** Passengers can search for a trip, reserve a seat, pay and show a QR ticket when they board. Drivers, dispatchers and finance staff work from the same trip and payment records.

[Open SmartBus](https://smart-bus-ticketing-system.vercel.app/) · [Run locally](#quick-start) · [Report an issue](https://github.com/tamtran2k6zz/Project_Smart_Bus_Ticketing_System_ictu/issues) · [Hotline: 0932397894](tel:0932397894)

## What problem does it solve?

Two passengers can see the same empty seat seconds apart. A bank transfer can arrive after a reservation expires. A driver still needs to know who can board. SmartBus connects seat availability, payment confirmation and QR validation so each decision uses the current booking record.

For example, when a passenger holds seat A01, the API reserves it for ten minutes. A second passenger must choose another seat or wait for the hold to expire. Reporting a bank transfer leaves the booking pending until a staff member verifies the deposit. The driver can then scan the issued ticket against the assigned trip.

## Who uses SmartBus?

**Current use.** N5 Innovators (Team 5) uses SmartBus for coursework, demonstrations and software testing at the [University of Information and Communication Technology (ICTU), Thai Nguyen University](https://en.ictu.edu.vn/). The team built it for the 2026 foundational internship project. Use by a bus operator in production remains unverified.

**Intended users.** The Vietnamese interface uses VND and the `Asia/Ho_Chi_Minh` time zone. The API checks the user's current role, record ownership and trip assignments where applicable.

| User                                | Role        | What they can do                                                                                     |
| ----------------------------------- | ----------- | ---------------------------------------------------------------------------------------------------- |
| Passengers                          | `PASSENGER` | Find trips, book seats, manage QR tickets, track a bus, buy a route pass and request refunds.        |
| Drivers and onboard staff           | `DRIVER`    | View assigned trips, check tickets, share location updates and report delays or incidents.           |
| Dispatchers and operations managers | `MANAGER`   | Manage routes, fares, timetables, buses and crews. Review eligibility, support requests and reports. |
| Finance staff                       | `FINANCE`   | Reconcile transfers, process withdrawals, manage promotions and review revenue.                      |
| Marketing staff                     | `MARKETING` | Manage promotions and vouchers.                                                                      |
| Administrators                      | `ADMIN`     | Manage accounts, permissions, operational settings and audit records.                                |

![SmartBus home page with a trip search and bus tracking in Vietnamese](frontend/docs/previews/smartbus-hero-1440.png)

[Quick start](#quick-start) · [Workflows](#how-ticketing-works) · [Architecture](#architecture) · [Setup](#run-with-postgresql) · [Tests](#testing) · [Deployment](#deployment) · [Project status](#project-status) · [Documentation](#documentation) · [Team](#team) · [Contributing](#contributing) · [License](#license)

## Quick start

Use **Node.js 22.12 or later** and npm. CI uses Node.js 22. The examples below use PowerShell. You can try the interface with sample data before configuring a database or payment provider.

```powershell
git clone --branch Develop https://github.com/tamtran2k6zz/Project_Smart_Bus_Ticketing_System_ictu.git
Set-Location Project_Smart_Bus_Ticketing_System_ictu
npm --prefix frontend ci
$env:VITE_APP_MODE = 'demo'
npm --prefix frontend run dev
```

Open [the local login page](http://localhost:3000/login) and choose a sample passenger account. Search for a trip, select a seat and place a hold. Demo mode stores data in this browser's `localStorage`. Use the [PostgreSQL setup](#run-with-postgresql) to test concurrent bookings across browsers.

To switch to the API, stop Vite with Ctrl+C and run `Remove-Item Env:VITE_APP_MODE` in the same terminal before restarting it.

## How ticketing works

### From a seat hold to boarding

```mermaid
sequenceDiagram
    actor P as Passenger
    participant UI as Web app
    participant API as Express API
    participant DB as PostgreSQL
    actor F as Finance or admin
    participant G as VNPay
    P->>UI: Select a trip and seat
    UI->>API: POST /holds
    API->>DB: Lock the seat and create a ten-minute hold
    API-->>UI: Hold ID and expiry
    UI->>API: POST /bookings
    API-->>UI: Booking ID
    UI->>API: POST /payments
    alt SmartBus wallet
        API->>DB: Check balance, debit wallet and issue ticket atomically
    else Techcombank QR transfer
        API-->>UI: QR code, amount and payment reference
        P->>UI: Report a transfer
        F->>API: Confirm the deposit
        API->>DB: Record payment and issue ticket
    else VNPay
        API-->>UI: Signed payment URL
        UI->>G: Redirect passenger to VNPay
        G->>API: Send payment notification
        API->>DB: Record verified payment and issue ticket
    end
    UI->>API: Read booking status
    API-->>UI: QR ticket when eligible
```

- **Seat holds.** The API sets the fare and expiry. Reloading the page leaves the expiry unchanged. Booking drafts belong to the signed-in passenger.
- **Wallet.** The wallet must be active and cover the full fare. The API records the debit, ledger entry, seat allocation and ticket in one transaction. Retrying a settled booking does not charge it twice.
- **Techcombank.** Each transfer has an amount and reference. Finance staff or an administrator checks the deposit manually. The [reconciliation process](docs/TECHCOMBANK_TRANSFER.md) handles late or mismatched deposits as wallet credits.
- **VNPay.** The API checks the notification signature, amount and transaction reference. Returning to the website alone cannot confirm payment or credit a wallet.
- **Boarding.** Staff scan the QR code for their assigned trip. Validation rejects unpaid, cancelled or invalid tickets. A repeat scan cannot count another boarding.

**MoMo and ZaloPay are paused for new transactions.** The booking, pass and wallet screens hide both options. The API defaults to `PAYMENT_PAUSED_METHODS=MOMO,ZALOPAY` and still processes callbacks and refunds for existing orders. Reopening either method requires updates to both the API configuration and the interface.

### Passes, refunds and withdrawals

A monthly pass covers **one selected route for 30 days**. A passenger can board an eligible trip on that route while the pass is valid and capacity remains. The pass does not reserve a seat. Renewing an active pass adds 30 days to its expiry.

Passengers can pay for passes with VNPay or their wallet. Automatic renewal requires consent, a spending limit, sufficient funds and a running scheduler. Wallet top-ups use VNPay. Staff review cancellation and change requests against ticket conditions and departure time. An approved cancellation releases the seat and credits the passenger's wallet. A bank withdrawal requires a separate request and a manual transfer by finance staff or an administrator.

### Trip operations

Dispatchers schedule departures, assign buses and crews, and adjust timetables. The web app polls for locations and estimated arrival times, displays the age of each update and supports stop alerts. Drivers can report delays and incidents. The cleanup job completes eligible trips after their scheduled arrival. Archiving removes completed trips from the operations list while preserving ticket, crew and revenue history.

## Architecture

```mermaid
flowchart LR
    Browser[Browser] --> Web[React and Vite]
    Web --> API[Express API]
    API --> DB[(PostgreSQL on Supabase)]
    API --> Redis[(Optional Redis)]
    API --> Mail[SMTP]
    API --> Payments[Payment gateway]
    API --> Invoices[Invoice provider]
    Scheduler[Scheduled jobs] --> API
```

| Layer                    | Implementation                                                                               |
| ------------------------ | -------------------------------------------------------------------------------------------- |
| Web                      | React 19, TypeScript, Vite 8, React Router, TanStack Query, Zustand, React Hook Form and Zod |
| Maps, charts and exports | Leaflet, Recharts, ExcelJS and jsPDF                                                         |
| API                      | Express, TypeScript, `pg`, JWT, bcrypt and Nodemailer                                        |
| Storage                  | PostgreSQL transactions and row locks, with optional Redis locks and caching                 |
| Tests                    | Jest, Vitest, Testing Library, Playwright and PGlite                                         |
| Delivery                 | GitHub Actions, Vercel, Docker Compose and Nginx                                             |

The [API entry point](backend/src/app.ts) mounts the web application's routes under `/api/smartbus/v1`. The [frontend router](frontend/src/routes/AppRouter.tsx) maps pages to roles. Express validates application JWTs against the current account and permissions. The application uses its own sign-in flow and accesses PostgreSQL through `pg`. Monthly pass QR validation uses HMAC-SHA-256 and a timing-safe comparison.

## Run with PostgreSQL

Use a dedicated development database. The migrations target Supabase PostgreSQL. Run the following commands from the repository root in a fresh checkout. Skip the frontend install if you already completed the quick start.

```powershell
npm ci
npm --prefix backend ci
npm --prefix frontend ci
Copy-Item .env.example backend/.env
Copy-Item frontend/.env.example frontend/.env.local
node -e "console.log(require('node:crypto').randomBytes(32).toString('base64'))"
```

Set `JWT_SECRET` in `backend/.env` to the generated value. Replace the sample connection strings with your development database credentials. Set `DATABASE_URL` for application queries and `DIRECT_URL` for migrations. Use a direct connection or the session pooler on port 5432 for migrations. The runner rejects the transaction pooler on port 6543.

Keep these settings in `frontend/.env.local` to run the current interface with the API.

```dotenv
VITE_APP_MODE=api
VITE_API_BASE_URL=/api/smartbus/v1
VITE_LEGACY_APP=false
```

### Create the schema and first administrator

In **terminal 1**, use PowerShell 7 for masked input. Substitute an email address you control.

```powershell
Set-Location backend
npm run db:migrate
$env:ADMIN_EMAIL = 'admin@example.com'
$env:ADMIN_PASSWORD = Read-Host 'Admin password (at least 12 characters)' -MaskInput
try {
  npm run db:create-admin
} finally {
  Remove-Item Env:ADMIN_PASSWORD
  Remove-Item Env:ADMIN_EMAIL
}
npm run start:express
```

In **terminal 2**, start the frontend from the repository root.

```powershell
npm --prefix frontend run dev
```

Open the [web app](http://localhost:3000) and check [API health](http://localhost:5000/api/health). Vite proxies `/api` to port 5000. Migrations create schema and roles. Add stops, routes, fares, buses, seats, staff assignments and departures before testing bookings. Configure SMTP for passenger email verification and password recovery.

### Configuration

See the [backend template](.env.example) and [frontend template](frontend/.env.example). Keep real environment files out of Git. The browser can read every `VITE_*` value.

| Area           | Settings                                                                                                  | Purpose                                                         |
| -------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Database       | `DATABASE_URL`, `DIRECT_URL`, `DB_POOL_MAX`                                                               | Runtime queries, migrations and connection limits               |
| API            | `NODE_ENV`, `PORT`, `JWT_SECRET`, `CORS_ORIGIN`                                                           | Runtime environment, authentication and allowed origins         |
| Email          | `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASSWORD`, `SMTP_FROM`, `FRONTEND_PUBLIC_URL` | Account verification, password reset, tickets and receipts      |
| Payments       | `PAYMENT_PAUSED_METHODS`, `PAYMENT_PUBLIC_BASE_URL`, `VNPAY_*`, `MOMO_*`, `ZALOPAY_*`                     | Provider credentials, public callbacks and payment availability |
| Invoices       | `INVOICE_MODE`, `INVOICE_API_URL`, `INVOICE_API_TOKEN`, `INVOICE_SELLER_NAME`                             | Electronic invoice provider or a development simulation         |
| Jobs and cache | `PAYMENT_CRON_SECRET` or `CRON_SECRET`, `REDIS_URL`                                                       | Scheduled requests and optional Redis access                    |
| Web app        | `VITE_APP_MODE`, `VITE_API_BASE_URL`, `VITE_LEGACY_APP`                                                   | Data source, API path and interface selection                   |

External payment notifications need a publicly reachable callback URL. Use provider sandbox credentials for testing. `INVOICE_MODE=demo` is limited to non-production environments. A simulated receipt or exported PDF cannot establish that a provider issued a tax invoice.

### Database changes

The [SQL migrations](supabase/migrations/) define the schema. The [ER diagram](docs/ERD_SMART_BUS_TICKETING_SYSTEM.md) describes the original model. Check later migrations for additions such as wallet transactions, bank transfers and pass check-ins.

The [migration runner](backend/scripts/migrate-postgres.cjs) applies SQL files in filename order inside a transaction with an advisory lock. It records checksums in `smartbus_private.migrations` and checks Supabase migration history where available. Add a new migration for each schema change. Editing an applied file will cause a checksum failure.

## Testing

Run these checks from the repository root after installing all three sets of dependencies. The [CI workflow](.github/workflows/ci.yml) lists the checks that run on pushes and pull requests.

```powershell
npm --prefix backend run typecheck
npm run lint
npm test
npm run build
npm --prefix backend run test:postgres
npm --prefix backend run test:trip-cleanup
npm --prefix backend run test:serverless
npm --prefix backend run test:sprint4
```

### Browser tests

The default Playwright suite starts Vite in demo mode. Stop other Vite sessions on port 3000 first or set `PLAYWRIGHT_PORT` to an unused port. Install Chromium once or point `PLAYWRIGHT_EXECUTABLE_PATH` at a compatible browser.

```powershell
Push-Location frontend
npx playwright install chromium
npm run test:e2e
Pop-Location
```

The [API browser suite](frontend/playwright.demo.config.ts) expects a separate frontend and a seeded test API. Its default web URL is `http://127.0.0.1:3010`. With that fixture running, use `npx playwright test --config playwright.demo.config.ts` from `frontend/`.

### Isolated load tests

The [Sprint 4 test plan](docs/SPRINT4_TEST_PLAN.md) covers 200 concurrent trip searches and two scenarios where 50 passengers compete for one seat. The runner uses disposable PostgreSQL and Redis services on loopback ports 6544 and 6381. It needs a backend build and Docker Compose.

```powershell
npm --prefix backend run build
docker compose --profile sprint4 up -d --wait sprint4-postgres sprint4-redis
npm --prefix backend run test:load
docker compose --profile sprint4 stop sprint4-postgres sprint4-redis
docker compose --profile sprint4 rm -f sprint4-postgres sprint4-redis
```

Name both services to start only the test infrastructure. Running the profile without service names also starts the application. Avoid `docker compose down -v` when cleaning up tests because it can delete the application's Redis volume.

## Deployment

### Docker Compose

[The Compose file](docker-compose.yml) starts Nginx with the frontend on port 3000, Express on port 5000 and Redis with the persistent `redis_data` volume. The application connects to an external PostgreSQL database. The `sprint4` services are isolated test fixtures.

For a new deployment, copy `.env.example` to `.env` at the repository root. Set the deployment environment, replace the sample `DATABASE_URL` and `JWT_SECRET`, and apply the migrations to the target database first. Check which variables Compose passes to the backend before enabling SMTP or other integrations.

```powershell
docker compose up --build -d
docker compose ps
```

### Vercel and scheduled jobs

Use the repository root as the Vercel project directory. [vercel.json](vercel.json) builds both packages, serves `frontend/dist`, routes API requests to `api/index.js` and falls back to the single-page app. Use separate preview and production databases. Check that `/api/health` returns HTTP 200 and reports a working database connection after deployment.

The scheduled endpoint `/api/v1/ticketing/release-expired` releases expired holds, completes overdue trips and processes eligible wallet renewals. Configure the bearer secret for the scheduler. Vercel runs this job daily at 00:00 UTC (07:00 in Vietnam). Use an external scheduler for more frequent runs. The long-running [Express server](backend/src/server.ts) runs cleanup every 60 seconds. WebSocket connections require a persistent server.

## Project status

**Academic project under test.** The [Sprint 4 review of 20 October 2026](docs/SPRINT4_RELEASE_READINESS_2026-10-20.md) approved a source snapshot for QA. Formal staging acceptance of all 24 stories and the v1.0.0 release were still pending at that review.

The five project goals cover digital ticket sales, bus operations, passenger information, revenue and discounts, and demand analysis. The [acceptance matrix](docs/SPRINT4_ACCEPTANCE_MATRIX.md) maps each story to its tests and remaining checks.

| Stories | Scope                                                                           |
| ------- | ------------------------------------------------------------------------------- |
| 01–05   | Trip search, seat selection, timed holds, QR tickets, cancellations and changes |
| 06–08   | Payments, emailed receipts, invoices and refunds                                |
| 09–11   | Location tracking, stop alerts, incidents and delays                            |
| 12–15   | Routes, stops, fares, schedules, crew assignments and boarding                  |
| 16–18   | Monthly passes, discount eligibility and vouchers                               |
| 19–21   | Revenue, occupancy and Excel/PDF exports                                        |
| 22–24   | Access control, audit records and passenger feedback                            |

### Recorded test results

The local run on 20 October 2026 at [`d44edc8`](https://github.com/tamtran2k6zz/Project_Smart_Bus_Ticketing_System_ictu/commit/d44edc82a77dfe1f9a3c5dcf2de1b0fca603d096) passed 97 backend unit tests, 116 frontend tests, 561 API checks and 21 Chromium scenarios. Type checks, lint and builds also passed. The API checks used PGlite and simulated providers. The browser scenarios used local demo data. The three separate API browser scenarios were outside that run.

Later checks covered the Compose services at `6856aaa` and 22 checkout and wallet tests at `3e7f683`. See the [technical report](docs/SPRINT_4_TECHNICAL_REPORT.md) and [defect log](docs/sprint4/BUG_LOG.md) for the load tests, mobile measurements and remaining issues.

### Before a production rollout

- Repeat load and mobile performance tests against the agreed targets. Validate demand forecasts against real ridership data before using them to set service frequency.
- Verify merchant callbacks, refunds, bank reconciliation, provider invoices and email delivery with the selected providers.
- Test QR scanning, GPS and notifications on physical phones with intermittent connectivity. The scanner runs in the browser.
- Review TLS certificate verification in the migration and administrator scripts. Exercise scheduled jobs, database backups and recovery on staging.

## Documentation

Most supporting documents are in Vietnamese. Dated reports describe the version tested at the time.

| Topic               | References                                                                                                                                                      |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Walkthrough         | [15-minute demo](docs/DEMO_2026-10-13.md) · [Earlier implementation review](docs/IMPLEMENTATION_READINESS_2026-10-12.md)                                        |
| Passenger accounts  | [Password recovery](docs/PASSWORD_RECOVERY_2026-10-13.md) · [Booking drafts by account](docs/BOOKING_DRAFT_ISOLATION_2026-10-16.md)                             |
| Payments            | [Wallet and automatic renewals](docs/WALLET.md) · [Wallet checkout](docs/WALLET_TICKET_CHECKOUT_2026-10-16.md) · [Bank transfers](docs/TECHCOMBANK_TRANSFER.md) |
| Operations          | [Overdue trips](docs/TRIP_CLEANUP_2026-10-13.md) · [Trip archive](docs/TRIP_ARCHIVE.md)                                                                         |
| Sprint 1 coursework | [Report (Word)](docs/Bao_Cao_Sprint_1_Smart_Bus_Ticketing_System.docx) · [Slides (PowerPoint)](docs/Slide_Thuyet_Trinh_Sprint_1_Smart_Bus.pptx)                 |

### Repository layout

| Path                                           | Contents                                     |
| ---------------------------------------------- | -------------------------------------------- |
| [`api/`](api/)                                 | Serverless entry point                       |
| [`backend/src/`](backend/src/)                 | Express routes, configuration and services   |
| [`backend/scripts/`](backend/scripts/)         | Database tools, test fixtures and API checks |
| [`frontend/src/`](frontend/src/)               | Pages, feature modules, components and state |
| [`frontend/tests/`](frontend/tests/)           | Browser scenarios                            |
| [`supabase/migrations/`](supabase/migrations/) | PostgreSQL schema history                    |
| [`docs/`](docs/)                               | Design notes, test plans and reports         |

Find npm scripts in the [root](package.json), [backend](backend/package.json) and [frontend](frontend/package.json) manifests.

## Team

**N5 Innovators · Team 5 · ICTU · 2026**

| Contributor        | Role                       | Focus                                                     |
| ------------------ | -------------------------- | --------------------------------------------------------- |
| Trần Đặng Công Tâm | Team lead and Scrum Master | Sprint planning, cloud deployment, Docker and code review |
| Nguyễn Hoàng Đức   | Frontend                   | Authentication, sign-in and role-based access             |
| Hà Quang Vinh      | Frontend                   | Route management and stop ordering                        |
| Triệu Văn Thiệp    | Frontend                   | Landing page, trip search and results                     |
| La Công Tuấn       | Backend                    | API architecture, booking, seat maps and QR tickets       |
| Tào Hoàng Minh Vũ  | Backend                    | PostgreSQL, Supabase migrations and UTF-8 support         |
| Nguyễn Minh Đức    | Backend                    | Trip search API and query performance                     |
| Mạch Thị Ngọc Ánh  | QA                         | Test design and QR boarding                               |
| Đinh Hữu Phúc      | QA                         | Functional, API and interface tests                       |
| Hoàng Quốc Toản    | QA                         | Performance, security and acceptance criteria             |

## Contributing

Start a branch from the latest `Develop`. Include a migration for schema changes, update the relevant documentation and run the affected tests. Open a pull request to `Develop` describing the change, verification steps and deployment impact. The team promotes reviewed changes to `main` through a separate pull request.

Use [GitHub Issues](https://github.com/tamtran2k6zz/Project_Smart_Bus_Ticketing_System_ictu/issues) for bugs and feature requests. Report security issues privately to the maintainers. Keep credentials, tokens, connection strings and personal data out of public reports.

## License

Copyright © 2026 N5 Innovators. SmartBus is available under the [MIT License](LICENSE), [approved by the Open Source Initiative](https://opensource.org/license/mit). Third-party components retain their own licenses, including the [SIL Open Font License for Be Vietnam Pro](frontend/public/fonts/OFL.txt).

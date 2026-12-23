# CA Munim

WhatsApp-first practice management for Indian Chartered Accountant firms: clients, compliance tasks, documents, reminders and billing in one place.

**Live:** https://ca-munim.vercel.app

## Features

- **Clients:** profiles, Excel import, and a vault for portal credentials and DSC records
- **Tasks:** list, Kanban and calendar views, checklists, bulk and recurring task generation
- **Documents:** token-based upload links that clients use without logging in
- **WhatsApp:** message templates, bulk sending, delivery status and received messages (Meta Cloud API)
- **Reminders:** scheduled task reminders over WhatsApp, with email through Resend
- **Billing:** GST invoices, payment recording and fee tracking
- **Reports:** receivables ageing, pending work, compliance status and calendar, client ledger, staff productivity, FY summary
- **Penalty calculator:** late fee estimates for statutory filings. Verify figures against official sources before relying on them.
- **Administration:** admin and staff roles, audit trail, data export, Razorpay subscriptions
- **Mobile:** dedicated mobile screens, PWA and an Android build through Capacitor

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query |
| Backend | Supabase (Postgres, Auth, Storage, Row Level Security, Edge Functions) |
| Integrations | WhatsApp Cloud API, Razorpay, Resend, Sentry |
| Testing | Vitest, Testing Library, Playwright |
| Hosting | Vercel |

## Getting started

### Prerequisites

- Node.js 20.19+ or 22.12+
- A Supabase project that already has the CA Munim base schema

> The migrations in `supabase/migrations` are incremental. They do not create the core tables, so they cannot build an empty database on their own.

### Run locally

```bash
git clone https://github.com/Sonu1590/CA-Munim.git
cd CA-Munim
npm install
```

Create `.env` in the project root:

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
VITE_SENTRY_DSN=          # optional
```

```bash
npm run dev               # http://localhost:8080
```

## Edge Functions

| Function | Purpose |
| --- | --- |
| `send-whatsapp` | Sends WhatsApp template messages |
| `whatsapp-webhook` | Receives Meta webhook events |
| `whatsapp-test-connection` | Checks the WhatsApp configuration |
| `send-task-reminders` | Scheduled reminders |
| `generate-recurring-tasks` | Scheduled task generation |
| `create-razorpay-order` | Creates a payment order |
| `verify-razorpay-payment` | Verifies a payment |

Set these as Supabase secrets. Never commit their values.

```
CRON_SECRET
RAZORPAY_KEY_ID
RAZORPAY_KEY_SECRET
RESEND_API_KEY
RESEND_FROM_EMAIL
WHATSAPP_ACCESS_TOKEN
WHATSAPP_PHONE_NUMBER_ID
WHATSAPP_APP_SECRET
WHATSAPP_WEBHOOK_VERIFY_TOKEN
```

Deploy with `supabase functions deploy <name>`. The webhook and the two scheduled functions authenticate requests themselves, so deploy them with `--no-verify-jwt`. The scheduled jobs also need a `cron_secret` entry in Supabase Vault that matches `CRON_SECRET`.

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Production build |
| `npm run lint` | Run ESLint |
| `npm test` | Unit and component tests |
| `npm run test:coverage` | Tests with coverage |
| `npm run test:e2e` | Playwright end-to-end tests |
| `npm run cap:sync` | Build and sync the Android project |

Unit tests need the two `VITE_SUPABASE_*` variables set.

### End-to-end tests

Copy `e2e/.env.test.example` to `e2e/.env.test` and add a test account. The tests write data, so point them at a test Supabase project, not production.

## Project structure

```
src/
  pages/        Route-level screens
  components/   UI, grouped by feature
  data/         Supabase data access
  hooks/        React hooks
  lib/          Tax, penalty and utility logic
  test/         Unit and component tests
e2e/            Playwright specs
supabase/       Migrations and Edge Functions
android/        Capacitor Android project
```

# Personal Bonus Roadmap Web App

## Summary
Build a local-first personal web app for tracking bank, credit card, brokerage, and related bonus opportunities. V1 uses the web interface as the intake point: paste a source URL, extract offer terms into a reviewed draft, approve the record, and let the app update the roadmap, reminders, ledger, and dashboard.

The system should be built around a service-based architecture from the start, so future intake channels like a Hermes agent on Telegram or WhatsApp can plug into the same backend without changing the core product.

## Core Architecture
Use these internal services/modules as the backbone of the app:

- `Web Dashboard`: the main authenticated UI for review, editing, roadmap visibility, ledger tracking, stats, and account status.
- `Ingestion Service`: accepts source inputs, initially from the web UI. It stores URLs, raw source text, linked fine print, PDFs/disclosures where available, and extraction status.
- `Extraction Engine`: converts source material into structured bonus terms, including bonus amount, direct deposit requirements, deadlines, monthly fees, early closure fees, hold periods, payout timing, eligibility restrictions, and uncertainty notes.
- `Planning Engine`: calculates direct deposit sequencing, next account to open, paycheck timing, switch reminders, estimated fees, close eligibility, expected net value, and total bonus progress.
- `Database`: Supabase Postgres with relational tables, user ownership, RLS policies, source records, offer records, account instances, ledger entries, roadmap actions, and tax-form tracking.
- `Auth Layer`: Firebase Google sign-in for V1, with Supabase row-level security protecting user-owned records.

## Implementation Changes
- Scaffold a clean Next.js App Router app with TypeScript, Tailwind, Firebase Auth, Supabase helpers, Zod validation, and a responsive dashboard UI.
- Use hosted Supabase Postgres for V1 because this machine does not currently have Docker or the Supabase CLI installed.
- Keep the app local-only initially, with `.env.local` for Firebase, Supabase, and extraction provider secrets.
- Build the ingestion flow through the web UI first: paste URL, fetch page/disclosure content, run extraction, show reviewed draft, then approve into the roadmap.
- Keep extraction provider swappable. The initial implementation can use OpenAI, Gemini, Anthropic, or a free/local stack later without changing the dashboard or planning engine.
- Store extraction confidence, source snippets, and unresolved fields so finance terms are never treated as authoritative without review.

## Product Behavior
- `Dashboard`: next actions, active bonus progress, upcoming direct deposit switches, money currently parked, and projected bonus value.
- `Offer Inbox`: source URL intake, extraction drafts, confidence review, and approval workflow.
- `Roadmap`: ordered schedule of accounts/cards/brokerages to open, fund, switch, hold, close, or skip.
- `Accounts`: opened/closed accounts, bonus status, DD progress, fee exposure, closure eligibility, and 1099 status.
- `Ledger`: manual tracking for deposits, transfers, bonus payouts, balances, and destination accounts.
- `Stats`: total bonuses collected, pending bonuses, estimated fees, net expected value, and missing 1099s.
- `Settings`: paycheck amount, pay cadence, next payday, preferred destination account, and app configuration.

## Hermes Future Work
Add Hermes only after the web-based ingestion and core engines are stable.

- Hermes becomes an alternate intake and reminder layer, not a replacement for the dashboard.
- Hermes should call the same backend services as the web app: `Ingestion Service`, `Extraction Engine`, `Planning Engine`, and database APIs.
- Telegram should be the preferred first Hermes channel because it is simpler to test and operate than WhatsApp.
- Future Hermes tools should include `add_offer_from_url`, `show_next_actions`, `record_account_opened`, `record_bonus_received`, `record_transfer`, `recalculate_roadmap`, and `create_reminder`.
- Hermes responses should be short summaries, while the dashboard remains the source of truth for review, editing, and full roadmap visibility.

## Data Model / Interfaces
- Core tables:
  - `profiles`
  - `offer_sources`
  - `extraction_runs`
  - `offers`
  - `bonus_instances`
  - `paycheck_settings`
  - `direct_deposit_events`
  - `ledger_entries`
  - `roadmap_actions`
  - `tax_forms`
- Core backend interfaces:
  - `POST /api/ingest/url`
  - `POST /api/extract/:sourceId`
  - `POST /api/offers/:id/approve`
  - CRUD/server actions for accounts, ledger entries, roadmap actions, paycheck settings, and tax-form status.
- Future Hermes adapter:
  - receives Telegram/WhatsApp messages
  - normalizes them into ingestion requests
  - calls the same backend APIs
  - returns concise summaries and reminders

## Test Plan
- Unit test the planning engine for one-paycheck DD completion, multi-paycheck completion, switch timing, fee accrual, early closure warnings, close eligibility, and net bonus calculations.
- Unit test extraction validation with mocked provider output, missing fields, uncertain terms, and source-snippet references.
- Integration test authenticated data access so one user cannot read another user’s records.
- UI smoke test sign-in, URL ingestion, draft review, offer approval, account creation, ledger entry, roadmap update, and stats update.
- Later, test Hermes message parsing separately from the core engines so chat intake cannot corrupt approved financial data.

## Assumptions
- V1 ingestion is through the web interface only.
- V1 ledger tracking is manual; bank API sync is future work.
- V1 reminders are in-app plus downloadable calendar events; email and Hermes reminders are future work.
- AI extraction always creates drafts requiring review before approved roadmap use.
- The system is designed for personal use first, but the schema keeps user ownership so multi-user support can be added later.

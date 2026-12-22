# Rebuild Plan — Alshaabi Billing & Receipts System

**Date:** 2026-12-22
**Prepared for:** the project lead (repository owner)
**Status:** proposal for review. No implementation has started; nothing in this plan is built until the lead accepts it and the open decisions in §22 / `docs/DECISIONS.md` are settled.

**Related documents**

- `docs/SPEC.md` — the product specification: every requirement of the legacy system (from the Arabic application guide `docs/sources/system-explanation-ar.pdf`, verified against `index.html`), with stable requirement IDs.
- `DESIGN.md` — the visual design system to preserve (colours, typography, components, print templates).
- `docs/LEGACY_AUDIT.md` — the audit of the legacy single-file app (bugs, security, data-loss risks).
- `docs/DECISIONS.md` — the living decision register (D-01 … D-15).
- `AGENTS.md` — how agents work in this repository (skills, git rules, gates).
- `README.md` — human entry point.

---

## 1. Executive summary

The legacy system is one 1.04 MB `index.html` (6,881 lines, 393 functions) that stores everything in the browser's `localStorage` and syncs by overwriting a single Firebase Firestore blob. It is feature-rich and the staff rely on it daily, but its data model makes concurrent use unsafe, its permissions are cosmetic, and it has several data-loss traps.

We rebuild it from scratch as a **separate frontend and backend** while preserving every screen, workflow, print layout, colour, and the Al Ameen Soft export contract:

- **Frontend:** React 19 + TypeScript + Vite + Tailwind CSS v4, installable PWA, offline-first for field documents, with the current design rebuilt as reusable tokens and components (`DESIGN.md`).
- **Backend:** Node.js + TypeScript + NestJS 12 REST API with OpenAPI, owned auth, and server-enforced permissions.
- **Database:** PostgreSQL 18 with Prisma 7 migrations — relational, transactional, backup-friendly, and easy to query for reports.
- **Sync:** the server is the single source of truth. Reps work offline in the field from an IndexedDB mirror with an outbox; documents sync as discrete records with idempotent retries and reserved number blocks. Reports and admin screens work online.
- **Legacy data:** migrated with a reconciling importer, not by seeding over it. The Firebase project is exported and retired after cutover.
- **Hosting:** web stays on Netlify; API + PostgreSQL run on a container host or VPS of our choice (not tied to any provider), all containerised so it can move.

The build is split into six phases (§20). Phase 0 sets up the workspace, gates, design tokens, API skeleton, and auth. Phase 1 brings master data and admin. Phase 2 delivers the core field flow (invoice/return creation, printing, offline sync) — the first demo path. Phases 3–5 add vouchers/journals/entries, stock/statements/accounts/reports, then Al Ameen exports, legacy migration, hardening, and cutover.

---

## 2. What the product is

Alshaabi Group trades dates (تمر) and packaging. Field sales reps (مندوبين) move between customers creating documents on the spot; the office keeps customers, items, accounts, stock, statements, journals, and reports; at the end of the day documents are exported as **TXT** for **Al Ameen Soft** (برنامج الأمين) and as **Excel** tables.

| Actor | Main jobs |
|---|---|
| Field rep (مندوب) | Create sales invoices and returns from a phone, print or share a receipt, take cash (including Sham Cash and mixed-currency payment), issue receipt/payment vouchers, check their stock balance and customer statements |
| Office employee | Master data, vouchers, journals (سند يومية), journal entries (سند قيد), stock movements, reports, exports |
| Manager / admin | Users and permissions, reps and warehouses, document numbering, exchange rates, company settings, final reports |
| Accountant | Imports the daily TXT / Excel output into Al Ameen Soft; reviews statements and ledger |

**Core document semantics that must survive the rebuild**

- Sales invoice / return invoice (فاتورة مبيعات / فاتورة مرتجع) with per-rep numbering, sales "patterns" (أنماط), line-level gifts (هدايا), discounts (حسم % and قيمة الحسم), additions (قيمة الإضافة), invoice-level discount, cash / credit / Sham Cash payment, USD and SYP currencies, mixed-currency cash payment with exchange rate, automatic cash-box account (131 SYP / 132 USD).
- Vouchers (سند قبض / سند دفع) with Sham Cash variant, exchange-rate equivalent against the customer's account currency, amount in words, and automatic posting into the rep's daily journal.
- Daily journals (سند يومية) per rep and currency with auto lines from mixed payments and vouchers; manual journal entries (سند قيد) in double-entry form.
- Rep-warehouse stock movements (تحميل / تفريغ), stock balance, and low-stock warning on invoice save.
- Customer statements, chart of accounts tree (4,344 seeded accounts), ledger (دفتر الأستاذ), price list (نشرة الأسعار).
- Reports: daily yield, rep summary, top items, top customers, rep detail report, dashboard KPIs.

---

## 3. Goals, non-goals, principles

### Goals

1. **Multi-user by construction.** Any number of employees create documents at the same time without overwriting each other.
2. **Functional parity.** Every feature, calculation, screen, print layout, and export in the legacy app exists in the rebuild (inventory in §5).
3. **Design preserved.** Same colours, typography, layout, RTL Arabic, print templates, thermal receipts (`DESIGN.md`).
4. **Correctness and trust.** Server-enforced permissions, exact money arithmetic, audit trail for edits/deletes, validated imports, reliable numbering.
5. **Field-ready.** Installable PWA, offline creation of invoices/returns/vouchers/stock moves, visible sync state, automatic retry, no lost work.
6. **A clean, maintainable codebase.** Modular TypeScript, typed API contract, tests that lock business rules and export formats, CI gates, documentation.
7. **Al Ameen compatibility.** The TXT export contract is frozen and verified against legacy output before cutover.

### Non-goals for v1

- No visual redesign, no new colour palette, no English UI (Arabic only, with strings centralised for future translation).
- No full general-ledger re-architecture beyond what the legacy system already does (statements remain derived from documents as today; the chart of accounts, ledger, journals and entries keep their current semantics).
- No iOS/Android native app (the PWA covers phones).
- No e-commerce, no purchase/supplier cycle, no multi-company tenancy.

### Principles

- The server owns invariants: numbering, permissions, totals validation, automatic receipts/journal lines, stock checks. Clients never decide these alone.
- Money is never a float. All amounts are integer minor units (×100) in the database and in shared code.
- Documents are discrete records with stable IDs; sync never sends "the whole database".
- The legacy app is a specification and a test oracle, not code to port line by line. Where it has bugs, the rebuild implements the intended behaviour and records the decision.
- Offline only where the field needs it; office/report screens require a connection and say so clearly.

---

## 4. Legacy system: keep, fix, drop

**Keep (as product decisions):** the screen set and Arabic labels, document types and naming, per-rep numbering intent, rep-warehouse stock model, account codes, customer/item seed data, permission flag names and meanings, print layouts, thermal 80 mm mode, Al Ameen TXT columns and preview/edit step, Excel tables, automatic receipts for Sham Cash, automatic journal line for mixed-currency cash payments, derived customer statements, dashboard/report definitions.

**Fix (from `docs/LEGACY_AUDIT.md`):**

| Legacy issue | Rebuild fix |
|---|---|
| Whole-DB last-write-wins Firestore sync; reload on remote change; lost invoices | Server source of truth; per-record sync (§12) |
| Whole-DB localStorage, 5 MB quota, silent `saveDB` failures | IndexedDB mirror + server; storage failures surfaced |
| Permissions in the browser only; `edit` permission bypassed | Server guards + row scopes on every endpoint; UI mirrors only |
| No-PIN accounts, weak hash, hard-coded owner emails / guest approval | Own auth (Argon2id, JWT + rotating refresh), admin-created accounts, no hard-coded identities, no public signup |
| Destructive seeds (`accounts-seed.js`, `custSeedV2`) wipe existing customers/items | Non-destructive seed loader into an empty database only; legacy data via importer |
| Document numbers / rep names injected into `onclick` (stored XSS, broken buttons) | React escaping, no inline handlers, server-side validation |
| UTC `todayISO()` → wrong date 00:00–03:00 Damascus | Local calendar dates (`date` columns; YYYY-MM-DD from local date, no `toISOString`) |
| Per-rep numbering wrong for rep accounts and fast typists | Server transactions + offline number blocks (§10.3) |
| Multiple monkey-patches wrapping `saveInvoice` etc. | Explicit domain services + document-effects pipeline inside one DB transaction |
| Excel export ignores rep tab; SpreadsheetML `.xls`; sheet/file names unsanitised | Server-side queries with same filters; real `.xlsx` via ExcelJS; sanitised names (D-08) |
| Raster PDF via SVG/canvas; print depends on Google Fonts | Dedicated print routes + browser print-to-PDF; self-hosted fonts (D-09) |
| Journal/voucher auto-post keeps whole journal rewritten on load; fragile keys | Effects computed transactionally on document save/delete |
| Missing PWA assets; CDN dependencies without pinning | Built-in PWA (Workbox), self-hosted fonts, no runtime CDN |
| Leftover `window.claude` hook, dead code, no docs/tests/git flow | Removed; README, AGENTS, ADR/proposal records, tests, CI |

**Drop:** Firebase/Firestore sync, Google sign-in and guest-approval flow, `localStorage` as the database, `wipeAll` from the client, inline `onclick` handlers, Google Fonts runtime dependency, and the pdf.js CDN (pdf.js is bundled locally instead — customer PDF import stays in scope, `CUS-02`).

---

## 5. Functional inventory → new information architecture

Every legacy screen maps to a React route. Route names are proposals; sections, controls and labels follow the legacy screens.

| Legacy screen | New route(s) | Main capabilities |
|---|---|---|
| `scrLogin` / `scrSetup` | `/login`, `/setup` (first admin only) | Username + password login; first-run admin creation |
| `scrHome` | `/` | Today KPIs, period chips (today/7 days/month/all), currency toggle, 14-day chart, receivables, cash boxes (131/132), by-rep table, top items, top customers, recent invoices, section tiles with editable colours/shapes; mobile rep home tiles |
| `scrInvoice` | `/invoices/new`, `/invoices/:id`, `/returns/new`, `/returns/:id` | Header fields, merged code+name item grid with suggestions, gift rows and gift qty, discounts and additions, **editing a line total back-calculates the unit price** (permission `price`), auto-added blank row, invoice discount, mixed payment, stock warning, TXT/Excel row import, copy last invoice for customer, prev/next/first/last navigation, save/delete, print A4, thermal, PDF, Excel, TXT; sales-pattern (itype) hub tabs; **two-copy printing (customer copy + rep copy)**; automatic Sham Cash voucher and mixed-payment journal line |
| `scrList` | `/invoices`, `/returns` | Date range, customer search, rep tabs, grouped rows, returns block, totals per currency (cash/credit), Excel export, edit/print/thermal/delete |
| `scrReceipts` | `/vouchers/new`, `/vouchers/:id`, `/vouchers` | Receipt/payment voucher, Sham Cash method, customer/any-account suggestions, exchange rate + equivalent, amount in words, save/print A4/thermal/PDF/Excel, list with filters and totals, daily vouchers Excel, saved-voucher tabs (entry, journal SYP/USD, custom voucher types) |
| `scrJournal` | `/journals/:id?` | Daily journal per rep/currency, auto lines (read-only), manual lines, previous/running/final balance, navigation by number, save/delete/print A4 landscape, export TXT by date range, saved list |
| `scrEntry` | `/entries/:id?` | Double-entry journal entry, debit/credit balance check, account suggestions, save/delete/print A4 landscape, saved list, navigation |
| `scrStock` | `/stock` | Load/unload movement form, rep warehouse, main warehouse (add new), rows with paste from Excel, total pieces, save/print/new, balance table for rep, movements log, print and Excel export of balance |
| `scrAccounts` | `/statements`, `/statements/:key` | Customer list with balances (filters, currency, sort, zero toggle), totals, currency choice, statement detail (currency, date range, show cash invoices, show items), print landscape, open source document |
| `scrChart` | `/chart` (tabs: الدليل، الزبائن، دفتر الأستاذ، نشرة الأسعار) | Accounts tree with rollups, add/edit/delete account card (parent, currency, customer link, manual balance), search; customer directory; ledger per account with date range and print; price list |
| `scrCustomers` | `/customers` | Add/search/edit/delete, Excel/CSV/TSV/TXT and paste import, customer PDF import (pdf.js bundled locally), PDF export of list, customer groups by parent account, assign rep |
| `scrItems` | `/items` (tabs: الدليل، حركة مادة، حركة الفواتير حسب المستودع) | Add/search/edit/delete, paste and Excel/CSV import, unit, reference price, auto-learned first price; **item movement report** (per item with optional date range/warehouse: in, out, running balance, totals) and **invoice movement by warehouse** (counts, quantities, net values, clickable invoice list) |
| `scrReports` | `/reports` | Date range + rep filter, summary, daily yield, rep summary, top 15 items, top 10 customers per currency, rep detail report (print), quick customer statement by name/account over the report range (print), daily TXT export by type and combined |
| `scrAdmin` | `/admin` | Document-type management (invoice/voucher types), TXT export per rep, TXT edit permission, TXT column config, links to settings |
| `scrSettings` | `/settings` | Logo + watermark, next numbers, reps + warehouses + per-rep counters + cash-box accounts (`boxS`/`boxD`) + customer groups, current username, section colours/shapes, users + permissions + PIN/password, backup/restore, danger zone (admin only, with server confirmation + automatic backup) |
| print outputs | `/print/...` routes | A4 invoice/return **in two copies (نسخة الزبون، نسخة المندوب)**, thermal 80 mm invoice/return (two copies), A4 voucher, thermal voucher, journal, entry, stock movement, stock balance, statement, ledger, rep report, account card |
| global | shell | Top bar, sub-nav, ribbon, hub tabs, mobile bottom nav + more sheet, suggestions, keyboard shortcuts (Alt+1..0, Ctrl+S, Ctrl+P, Alt+N, Ins, Ctrl+F, modal keys), Android back behaviour mapped to router history |

**Permissions** (same 15 legacy flags; enforced server-side):

| Legacy key | Meaning |
|---|---|
| `inv` | Invoices (create and view) |
| `ret` | Returns |
| `rc` | Vouchers (receipts and payments) |
| `vall` | See other vouchers (entry, journal, other voucher types) |
| `rep` | Reports |
| `mas` | Master data (customers and items) |
| `stk` | Stock |
| `del` | Delete documents |
| `rall` | See all reps (otherwise own rep only) |
| `radd` | Add invoices/returns inside a rep pattern |
| `edit` | Edit saved invoices |
| `price` | Edit item prices in an invoice |
| `exp` | Export tables and files |
| `txe` | Edit TXT before export |
| `own` | See only documents one created |

Row visibility rule (identical to legacy `vis()`): admin sees all; `own` → documents created by the user; otherwise `!rall` → created by the user OR rep equals the user's rep; otherwise all. Rep-only users are linked to a rep record and have their rep and warehouse fields locked.

---

## 6. Architecture overview

```
┌───────────────────────────────────────────────────────────────────────┐
│  apps/web — React 19 + Vite + Tailwind v4 PWA (Netlify, static CDN)   │
│                                                                       │
│  Screens (routes)   Component kit (DESIGN.md)   Print routes          │
│  ─────────────────  ─────────────────────────   ────────────          │
│  Local-first data layer: Dexie (IndexedDB) mirror + outbox + sync     │
│  Online-only data: reports, statements, ledger via TanStack Query     │
└───────────────▲───────────────────────────────────────┬──────────────┘
                │  HTTPS / REST /api/v1 (OpenAPI, JWT)   │
┌───────────────┴───────────────────────────────────────▼──────────────┐
│  apps/api — NestJS 12 (Node.js 24 LTS, TypeScript)                   │
│  Modules: auth · users · reps · customers · items · accounts          │
│           invoices · vouchers · journals · entries · stock            │
│           statements · reports · exports · sync · admin               │
│  Guards: JWT → permissions → row scope · Zod validation · idempotency │
│  Services: NumberingService · DocumentEffectsService · AuditService   │
└───────────────▲──────────────────────────────────────────────────────┘
                │  Prisma 7 (SQL, transactions, migrations)
┌───────────────┴──────────────────────────────────────────────────────┐
│  PostgreSQL 18 — single source of truth (constraints + unique keys)  │
│  Backups: nightly pg_dump to object storage + pre-migration dumps    │
└──────────────────────────────────────────────────────────────────────┘
```

- One repository (pnpm workspaces) so shared domain rules and API types change atomically.
- No BaaS in the runtime path: no Firebase, no Supabase. Auth, permissions, business rules, exports, and reports all live in the NestJS API.
- Web and API are independently deployable.

---

## 7. Stack research and choices

Versions below are the current releases on npm as of **2026-12-22**; exact pins and lockfile are set when Phase 0 scaffolds the workspace.

### 7.1 Frontend

| Concern | Choice | Version | Rationale / alternatives considered |
|---|---|---|---|
| UI library | React | 19.3.1 | Lead's expertise; largest ecosystem for complex forms and tables |
| Language | TypeScript | 7.1.2 | Type safety across shared domain/API types (5.x/6.x compatible; pin whatever `@nestjs` + Vite toolchain supports cleanly — check at scaffold) |
| Build tool | Vite | 8.4.5 | Fast, simple SPA/PWA builds, first-class Tailwind v4 plugin |
| Styling | Tailwind CSS + `@tailwindcss/vite` | 4.3.5 | Lead's expertise; CSS-first `@theme` maps `DESIGN.md` tokens directly |
| Routing | React Router | 8.5.5 | Stable, file/deep-link friendly; data-mode loaders not required — we keep data in the local layer + TanStack Query. (TanStack Router 1.171 is an alternative; not needed.) |
| Server state (online screens) | TanStack Query | 5.108.9 | Caching, retries, invalidation for reports/statements/admin calls |
| Local data / offline | Dexie + `dexie-react-hooks` | 4.4.7 / 4.4.0 | IndexedDB mirror + outbox + live queries; handles the ~4k accounts/customers comfortably |
| Forms & validation | React Hook Form + Zod (+ resolvers) | 7.94.0 / 4.6.7 / 7.0.25 | Dense invoice/journal forms without re-render churn; Zod schemas shared with API |
| UI primitives | Radix UI (unstyled) + Tailwind | 1.9.x | Accessible dialogs, popovers, tabs, selects without imposing a visual style |
| Icons | lucide-react | 1.95.0 | Consistent lightweight icons (legacy emoji icons can remain where they are part of print/branding) |
| Fonts | `@fontsource/ibm-plex-sans-arabic`, `@fontsource/amiri` | 5.3.1 | Self-hosted; removes Google Fonts dependency from screen and print |
| Toasts | sonner | 2.0.8 | Accessible notifications (sync status, save confirmations) |
| Dates | `date-fns` (or plain helpers) | 4.4.0 | Local calendar dates, no UTC drift |
| Charts | Recharts (or the legacy-style custom SVG) | 3.11.3 | Dashboard bar chart; custom SVG acceptable to keep identical look |
| PWA | `vite-plugin-pwa` (Workbox) | 2.0.0 | Precache app shell + fonts, installable, update flow |
| Tests | Vitest, Testing Library, Playwright, `fake-indexeddb` | 5.1.2 / 16.3.3 / 1.66.1 / 6.2.9 | Unit, component, E2E incl. offline sync scenarios |
| Lint/format | ESLint 10 (flat) + typescript-eslint + Prettier | 10.17.0 / 3.10.3 | Same tooling family as the lead's other repo |

**Not chosen:** Next.js (no SSR/SEO need; the app is an authenticated SPA and Netlify static hosting is ideal), shadcn/ui as a dependency (we build the small kit in-repo from Tailwind tokens to match `DESIGN.md` exactly; Radix primitives under the hood), Redux (unnecessary with Dexie + TanStack Query + local component state).

### 7.2 Backend

| Concern | Choice | Version | Rationale / alternatives considered |
|---|---|---|---|
| Runtime | Node.js 24 LTS | 24.15.0 (`.nvmrc`) | Matches this workstation; active LTS; supported by all libraries below |
| Framework | NestJS 12 (`@nestjs/platform-express`) | 12.7.6 | Lead's Node.js expertise; same stack family as `fajr-alsham-platform`; modules, DI, guards, interceptors, first-class Swagger/OpenAPI. Alternative: Fastify 5 standalone (lighter, fewer conventions) — not worth diverging from the lead's reference stack |
| Language | TypeScript | 7.1.2 (or 6.x if Nest toolchain needs it at scaffold) | Shared types with web |
| ORM / migrations | Prisma + `@prisma/adapter-pg` | 7.10.1 | Relational modelling, typed client, SQL migrations, transactions. Prisma 8 is still RC — pin 7.10.1. Alternative: Drizzle 0.45 (lighter, SQL-first) — Prisma is already used in the lead's other project |
| Database | PostgreSQL | 17/18 (provider's latest stable) | ACID transactions, unique constraints, `numeric`/`bigint` money, strong reporting SQL, mature backups and tooling — the "real database" the lead asked for |
| Validation | Zod 4 + shared schemas (`nestjs-zod` 5.6 or thin Zod pipe) | 4.6.7 / 5.6.0 | One schema source for client and server; OpenAPI kept in sync |
| Auth | `@nestjs/jwt` 12 + `@node-rs/argon2` 2.2.2 + rotating refresh sessions | — | Owned auth, no BaaS: Argon2id password hashing, short access token in memory, refresh token in httpOnly cookie, session table with revocation |
| API docs | `@nestjs/swagger` 12 + `openapi-typescript` 7.13 for the web client | — | Generated `openapi.json` is the cross-app contract (same pattern as the lead's other repo) |
| Security middleware | `helmet` 9, `@nestjs/throttler` 6.8, CORS allow-list | — | Login rate limits, security headers, locked origins |
| Logging | `nestjs-pino` / `pino` | 5.3.2 / 10.4.0 | Structured logs with request ids |
| File exports | ExcelJS 4.4.0 (`.xlsx`), custom TXT builder in shared package | — | Real Excel files; exact Al Ameen text contract |
| Server PDF (optional, D-09) | Playwright Chromium rendering the same print routes | 1.66.1 | Only if we choose server-generated PDF archives |
| Tests | Vitest 5 + Supertest 7 + real Postgres (Docker/CI service) | — | Integration tests for permissions, numbering, sync, exports |

**Why not Supabase/Firebase now:** the lead wants the backend separated and a proper database. Postgres + our own API gives transactional integrity for numbering and auto-documents, permission enforcement in one place, SQL reporting, no vendor lock-in, and straightforward backups.

### 7.3 Monorepo and tooling

- **pnpm workspaces** (pnpm 12.16.1 installed) with `apps/web`, `apps/api`, `packages/shared`, `packages/config` (optional).
- Root scripts delegate: `dev`, `build`, `lint`, `typecheck`, `test`, `format:check`, `gate`.
- Node pinned via `.nvmrc` (24.15.0); `packageManager` pinned to pnpm.
- Conventional Commits; git workflow per `.agents/skills/git-workflow/SKILL.md` (see `AGENTS.md`).
- Docker Compose for local Postgres (`postgres:18-alpine`) so every developer/tester runs the same database.
- `docker/api.Dockerfile` multi-stage build for deployment.

---

## 8. Repository layout (target)

```
billing-system/
├─ apps/
│  ├─ web/                    React + Vite + Tailwind PWA
│  │  ├─ src/
│  │  │  ├─ app/              router, providers, shell (top bar, sub-nav, ribbon, mobile nav)
│  │  │  ├─ components/ui/    Button, Input, Select, Combobox, Dialog, Table, Tabs, Toast, Card, KpiCard…
│  │  │  ├─ features/         auth, dashboard, invoices, vouchers, journals, entries, stock,
│  │  │  │                    statements, chart, customers, items, reports, admin, settings, sync
│  │  │  ├─ db/               Dexie schema, mirror tables, outbox, sync engine
│  │  │  ├─ print/            print route components + print/thermal styles
│  │  │  ├─ lib/              api client, formatters, permissions, hooks
│  │  │  └─ styles/           tailwind theme (DESIGN.md tokens), fonts, base
│  │  └─ public/              manifest icons, logo
│  └─ api/                    NestJS API
│     ├─ prisma/              schema.prisma, migrations/, seed data JSON
│     ├─ src/
│     │  ├─ modules/          auth, users, reps, document-types, customers, items, accounts,
│     │  │                    invoices, vouchers, journals, entries, stock, statements,
│     │  │                    reports, exports, sync, admin, health
│     │  ├─ common/           guards, pipes, interceptors, filters, money helpers
│     │  └─ openapi/          generated openapi.json
│     ├─ test/                integration + e2e (Supertest)
│     └─ scripts/             migrate-legacy.ts, seed.ts, backup.ts
├─ packages/
│  └─ shared/                 domain rules + contracts used by both apps
│     ├─ src/money/           minor-unit math, totals, rounding, currency conversion
│     ├─ src/documents/       numbering keys, statuses, line calculators, effects types
│     ├─ src/exports/         Al Ameen TXT column definitions + line builders
│     ├─ src/arabic/          amount in words, normalisation, search keys
│     ├─ src/permissions/     flag keys + visibility helpers
│     └─ src/contracts/       Zod schemas, API DTO types, sync command types
├─ docs/
│  ├─ REBUILD_PLAN.md         this document
│  ├─ DESIGN… (root DESIGN.md)
│  ├─ DECISIONS.md            living decision register
│  ├─ LEGACY_AUDIT.md         legacy audit
│  └─ plans/                  per-phase implementation plans (written when each phase starts)
├─ legacy/                    old index.html moved here in Phase 0 (reference only, never built/deployed)
├─ .agents/skills/            installed agent skills
├─ .githooks/pre-push         blocks direct pushes to main
├─ docker-compose.yml         local Postgres
├─ AGENTS.md · README.md · DESIGN.md
└─ .editorconfig · .gitignore · .nvmrc
```

---

## 9. Data model (PostgreSQL via Prisma)

A single-tenant database for Alshaabi Group. All tables carry `id` (UUIDv7 for new records; legacy IDs kept in `legacy_id`), `created_at`, `updated_at`, `created_by`, `updated_by`, `deleted_at` (soft delete), `version` (optimistic concurrency), and `change_seq` (monotonic sequence used by sync pull).

### 9.1 Master data

| Table | Key fields | Notes |
|---|---|---|
| `users` | `username` (citext unique), `password_hash`, `role` (`admin`\|`user`), `permissions` jsonb (15 flags), `rep_id` nullable, `is_active`, `must_change_password`, `legacy_username` | Admin-created only; no public signup; `by` names from legacy are preserved on documents |
| `sessions` | `user_id`, `refresh_token_hash`, `device_label`, `user_agent`, `ip`, `expires_at`, `revoked_at`, `last_used_at` | Refresh rotation + reuse detection; admin can revoke sessions |
| `reps` | `name` citext unique, `warehouse_no`, `user_id` nullable, `box_syp_account_code` (default `131`), `box_usd_account_code` (default `132`), `is_active`, `legacy_name` | Warehouse mapping, per-rep numbering, cash boxes |
| `document_types` | `kind` (`invoice`\|`voucher`), `name`, `rep_id` nullable, `sort`, `icon_key` | Legacy `itypes` (sales patterns) and `vtypes` (custom voucher types) |
| `customers` | `legacy_id`, `account_code` nullable, `name`, `name_norm` (search), `currency` (`USD`\|`SYP`), `rep_id` nullable, `is_active` | Currency becomes explicit (derived once from legacy rule: `$` in name / account 132); `$` remains in the stored name for display parity |
| `items` | `legacy_id`, `code` text unique, `name`, `name_norm`, `unit`, `reference_price_minor` nullable, `is_active` | Codes can be non-numeric (`211مكرر`) — keep text |
| `accounts` | `legacy_id`, `code` text unique, `name`, `parent_code` nullable, `currency`, `is_group`, `customer_id` nullable, `note`, `manual_balance_minor` nullable, `sort_order` | 4,344 seeded rows; uniqueness + parent index; rollups computed on read |
| `exchange_rates` | `date` unique, `usd_syp` numeric(18,6) | Replaces `db.rates` + `mix_rate` localStorage |
| `settings` | `key` unique, `value` jsonb | Company info, logo file reference, watermark, TXT column config, section colours/shapes, document types defaults |

### 9.2 Documents

| Table | Key fields | Notes |
|---|---|---|
| `invoices` | `legacy_id`, `type` (`sale`\|`return`), `doc_no` text, `sequence_no` int, `doc_type_id` nullable, `rep_id`, `customer_id` nullable, `customer_name`, `account_code`, `warehouse_no`, `date` date, `payment` (`cash`\|`credit`\|`sham_cash`), `currency`, `disc_pct` numeric(6,3), `disc_amt_minor` bigint, `subtotal_minor`, `discount_minor`, `net_minor`, `note`, `mix_amt_minor`, `mix_eq_minor`, `exchange_rate` numeric(18,6), `paid_usd_minor`, `paid_syp_minor` | Unique `(type, rep_id, doc_no)` where not deleted; snapshot customer/account names as printed; indexes on `(date)`, `(rep_id, date)`, `(customer_id)` |
| `invoice_lines` | `invoice_id`, `line_no`, `item_id` nullable, `code`, `name`, `unit`, `qty` numeric(14,3), `gift_qty` numeric(14,3), `price_minor`, `disc_pct` numeric(6,3), `disc_val_minor`, `add_val_minor`, `is_gift` bool, `total_minor` | Cascade delete with invoice (hard line delete only when invoice is destroyed by admin retention job) |
| `vouchers` | `legacy_id`, `kind` (`receipt`\|`payment`), `is_sham_cash` bool, `doc_no`, `sequence_no`, `date`, `party_name`, `customer_id` nullable, `account_code`, `rep_id`, `currency`, `amount_minor`, `exchange_rate` numeric(18,6), `equivalent_minor` nullable, `note`, `linked_invoice_id` nullable, `is_auto` bool | Legacy receipts/payments unified; Sham Cash shares the `sham` series; auto receipts carry `linked_invoice_id` and are managed by DocumentEffectsService |
| `journals` + `journal_lines` | header: `legacy_id`, `doc_no`, `sequence_no`, `currency`, `rep_id`, `date`, `rate`, `memo`, `journal_type_id` nullable, `is_auto`; lines: `line_no`, `account_text`, `customer_id` nullable, `note`, `pay_minor`, `rcv_minor`, `rate`, `equivalent_minor`, `line_date`, `is_auto`, `source_invoice_id` nullable, `source_voucher_id` nullable | Per rep/currency/journal type; auto lines linked to their source |
| `entries` + `entry_lines` | header: `legacy_id`, `doc_no`, `sequence_no`, `currency`, `rep_id`, `date`, `rate`, `memo`; lines: `line_no`, `account_text`, `customer_id` nullable, `note`, `debit_minor`, `credit_minor`, `rate`, `equivalent_minor` | Balanced entries enforced by service + DB check (`debit` xor `credit`) |
| `stock_moves` + `stock_move_lines` | header: `legacy_id`, `kind` (`load`\|`unload`), `doc_no`, `sequence_no`, `date`, `rep_id`, `rep_warehouse_no`, `main_warehouse`, `note`, `total_qty`; lines: `line_no`, `code`, `name`, `unit`, `qty` numeric(14,3) | Balance derived, never stored |

### 9.3 Numbering, sync, audit

| Table | Purpose |
|---|---|
| `number_sequences` | `(kind, rep_id)` → `next_value`; row-locked in the same transaction that creates the document. Kinds: `invoice`, `return`, `receipt`, `payment`, `sham`, `stock`, `journal`, `entry` |
| `number_blocks` | Reserved ranges for offline devices: `id`, `kind`, `rep_id`, `device_id`, `start_no`, `end_no`, `next_no`, `status`, `created_at`, `expires_at` |
| `sync_mutations` | Idempotency ledger for pushed offline commands: `user_id`, `mutation_id` unique, `type`, `result` jsonb, `processed_at` |
| `idempotency_keys` | Generic idempotency for online POSTs (`key`, `user_id`, `endpoint`, `response` jsonb, `created_at`) |
| `change_log` | `seq` bigserial, `entity`, `entity_id`, `op` (`upsert`\|`delete`), `changed_at`; every write appends; `/sync/pull` reads ordered by `seq` and filters by caller visibility |
| `audit_log` | `user_id`, `action`, `entity`, `entity_id`, `before` jsonb, `after` jsonb, `ip`, `at` — created for every document create/update/delete, permission/user change, login failure, export |
| `import_batches` | Legacy migration runs: source file hash, stats, reconciliation summary |

**Integrity rules:** money columns are `bigint` minor units; quantities `numeric(14,3)`; rates `numeric(18,6)`; every unique index ignores soft-deleted rows via partial index (`WHERE deleted_at IS NULL`); `check` constraints on non-negative amounts and line exclusivity (debit xor credit, pay xor rcv).

---

## 10. Domain rules locked by tests

The shared package implements these as pure functions; API and web both call the same code. Golden fixtures are generated from the legacy app so the rebuild reproduces existing numbers.

### 10.1 Money and arithmetic

- Amounts stored and exchanged as integer minor units (×100) for USD and SYP; API serialises bigint as decimal strings (`"netMinor": "1250"`); UI formats with legacy `fmt` (en-US grouping, up to 2 decimals).
- Line total = `max(0, qty × price × (1 − disc% / 100) − discValue + addValue)`; a line is either percentage-discounted or value-discounted (entering a value clears the %, entering a % clears the value — legacy `discount-value.js` behaviour); gift lines are price 0, total 0.
- Invoice discount = `min(subtotal, subtotal × discPct / 100 + discAmt)`; net = subtotal − discount.
- Rounding: half-up to minor units per line total, then sums (see D-06). Legacy summed unrounded floats and rounded at display/export; golden tests allow the documented ≤ 0.01 per line tolerance where legacy floats differed, and exact equality on all 2-decimal fixtures.
- Currency conversion: rate = SYP per 1 USD; `convert(amount, from, to, rate) = from === '$' ? amount × rate : amount / rate`, rounded half-up to 2 decimals. Account currency: explicit `customers.currency` (USD when legacy name contained `$` or account `132`).
- Mixed cash payment: `mixAmt` in the other currency, `mixEq` in the invoice currency → rate = `mixAmt / mixEq` (invoice in USD) or `mixEq / mixAmt` (invoice in SYP); the other-currency amount posts as a journal line; statement logic skips the double count (same as legacy `paid` logic).
- Amount in words: port legacy `amountWords` rules (Arabic units, thousands, millions, cents/قرش) with table-driven tests.

### 10.2 Stock

Balance for a rep/item = `loads − unloads − sold − gifts + returns`, computed from `stock_moves` and invoices (excluding the document being edited). Gift row qty counts as gift; `gift_qty` on a paid row counts as gift; return qty + gift qty add back. Invoice save returns a warning list if sale would go negative (same as legacy `stockWarn`); saving remains allowed after confirmation.

### 10.3 Numbering

- Per `(document kind, rep)` sequence; documents with no rep use the global sequence (same intent as legacy `repNext` and `repCounters`).
- Online create: server transaction increments `number_sequences` and inserts the document with `doc_no` = number; unique index `(type, rep_id, doc_no)` is the final guard.
- Offline create: the device asks the server for a block (`POST /sync/numbers/allocate`, default block size 25) when online; offline documents consume numbers from the block. If no block is available, the document is saved as a local draft without an official number and receives one on sync. If a submitted number collides (e.g. admin reset counters), the server assigns the next free number, returns `renumbered: true`, and the UI flags the document for reprint.
- Admin "next number" settings update the sequence (and revoke unused blocks for that kind/rep, with a warning if offline devices hold blocks).
- Migration sets every sequence to `max(legacy max, configured counter)` per kind/rep.

### 10.4 Document effects (replacing the legacy monkey-patch chain)

Executed inside the same transaction as the document save/update/delete:

1. **Sham Cash invoice/return** → create/update/delete its automatic voucher (receipt for sale, payment for return) with `is_auto = true`, `linked_invoice_id`, next number from the `sham` series, note mirroring the invoice (invoice no, rep, currency, amount, "شام كاش").
2. **Mixed-currency cash invoice** → upsert the automatic daily journal for `(other currency, rep)` with the read-only line (rate, receipt for sale / payment for return, account = rep's cash box for the invoice currency); remove on edit away/delete.
3. **Voucher create/update/delete** → resync automatic journal lines for that voucher on the rep's journal for the voucher currency.
4. **Price learning** → when an invoice line is saved with a price and the item's reference price is empty, set the item's reference price/unit (legacy last monkey-patch behaviour).
5. **Audit** → write audit_log before/after; bump `version` and `change_seq`; append change_log.

### 10.5 Statements, ledger, reports

- Statement events are derived exactly like legacy `acctEvents`: invoices (cash invoices show but net zero on the customer balance; credit invoices debit; returns credit), vouchers (auto receipts linked to cash invoices are neutral), journal lines (non-auto), entry lines — converted to the customer's account currency at the stored rate, skipped with a note when no rate exists. Implementation: shared pure event builder + one SQL query loading visible documents in the date range; revisit with a materialised view only if profiling demands it.
- Chart-of-accounts rollup: child balances converted to parent currency at the current rate (legacy `roll()`), computed server-side.
- Reports and dashboard metrics reuse legacy definitions (today/7 days/month/all; per-currency sums; top items by qty; top customers by value converted at rate; cash boxes 131/132; 14-day sales chart).
- Users with restricted visibility get reports over their visible scope only, enforced by the same row-scope rules.

---

## 11. API design

- Base path `/api/v1`; JSON; OpenAPI 3 document generated by NestJS and committed as `apps/api/openapi.json`; web types generated with `openapi-typescript`.
- Auth: `Authorization: Bearer <access token>` (15 min) + `__Host-bs_rt` httpOnly refresh cookie (30 days, rotated on each refresh; reuse revokes the session family). `POST /auth/login` is rate-limited per IP + username; all endpoints check the `PermissionsGuard` and apply row scopes.
- Errors: consistent shape `{ statusCode, code, message, details? }` with Arabic `message` for user-facing failures and stable `code` for clients/tests.
- Idempotency: every offline command and every POST that creates a document accepts a client mutation/idempotency key.
- Pagination: `?page=&pageSize=` or cursor for large lists (customers, accounts, items, invoices); search parameters mirror legacy filters (`from`, `to`, `q`, `repId`).

**Endpoint groups**

| Group | Examples |
|---|---|
| Auth | `POST /auth/login`, `POST /auth/refresh`, `POST /auth/logout`, `GET /auth/me`, `POST /auth/change-password`, `GET/DELETE /auth/sessions` |
| Users & access | `GET/POST/PATCH/DELETE /users`, `PUT /users/:id/permissions`, `POST /users/:id/reset-password` |
| Reps & types | CRUD `/reps`, CRUD `/document-types` |
| Master data | CRUD `/customers` (+ `POST /customers/import`, `POST /customers/bulk`), CRUD `/items`, tree CRUD `/accounts`, `GET /accounts/rollup`, `GET /accounts/ledger`, `GET /price-list`, `/exchange-rates` |
| Invoices | `GET /invoices?type=&from=&to=&q=&repId=` , `GET /invoices/:id`, `POST /invoices`, `PATCH /invoices/:id`, `DELETE /invoices/:id`, `POST /invoices/stock-check`, `GET /invoices/last-for-customer` |
| Vouchers | CRUD `/vouchers`, `GET /vouchers/daily-sheet` |
| Journals & entries | CRUD `/journals`, CRUD `/entries`, `GET /journals/previous-balance` |
| Stock | CRUD `/stock-moves`, `GET /stock/balance?repId=` |
| Statements & reports | `GET /statements`, `GET /statements/:customerKey`, `GET /reports/dashboard`, `/daily-yield`, `/rep-summary`, `/top-items`, `/top-customers`, `/rep-report` |
| Exports | `GET /exports/al-ameen?kind=sale\|ret\|rc\|pay\|all&date=&repId=` (JSON rows + TXT), `POST /exports/tables` (`.xlsx`), `GET /exports/customers` |
| Sync | `POST /sync/push`, `GET /sync/pull?cursor=&limit=`, `POST /sync/numbers/allocate`, `GET /sync/status` |
| Admin | `GET/PUT /settings`, `POST /settings/logo`, `GET /admin/backup` (JSON export), `POST /admin/restore`, `GET /admin/audit` |
| Health | `GET /health` |

---

## 12. Offline-first client and sync engine

This is the heart of the multi-user fix. The legacy app pushed the whole database; the rebuild syncs records.

### 12.1 Client data layer (Dexie / IndexedDB)

- **Mirror tables:** customers, items, accounts, reps, document types, settings, exchange rates, invoices + lines, vouchers, journals + lines, entries + lines, stock moves + lines, and the caller's number blocks. The mirror only ever holds rows the signed-in user is allowed to see, because the server filters `/sync/pull`.
- **Outbox table:** each local change is a command (`invoice.create`, `invoice.update`, `invoice.delete`, `voucher.create`, `voucher.update`, `voucher.delete`, `stock_move.create/update/delete`, `journal.create/update/delete`, `entry.create/update/delete`, `customer.create/update`, `item.create/update`) with client UUID, payload, `baseVersion`, `clientTime`, attempts, and status. New document IDs are client-generated UUIDv7, so no temporary-ID remapping is needed.
- **Meta:** pull cursor, scope version, last sync time, last error.

### 12.2 Push

`POST /sync/push` sends queued commands in order (batch). The server processes each in its own transaction: validates permission + payload, applies the command and its document effects, records the result in `sync_mutations` (idempotent by `mutation_id`), and returns per-command outcomes: `applied` (with official record/number), `conflict` (with current server record), or `rejected` (validation/permission, with Arabic reason). The client removes applied commands, surfaces rejected ones for correction, and opens a conflict dialog for conflicts (keep mine as new edit on latest version / keep server).

### 12.3 Pull

`GET /sync/pull?cursor=<seq>&limit=500` returns change-log entries after the cursor (ordered by `seq`), each with the entity data (or tombstone id) filtered by the caller's visibility at read time. The client applies them to the mirror in one IndexedDB transaction and advances the cursor. When an admin changes a user's permissions or rep link, the server bumps that user's `scope_version`; the client notices on the next pull/status call and performs a full resync (wipe mirror, cursor = 0).

**Triggers:** after each push; on `online`; on window focus / `visibilitychange`; every 20 s while the app is visible and online; manual tap on the sync chip. Instant server-push (SSE via Postgres `LISTEN/NOTIFY`) is a later optimisation, not required for correctness.

### 12.4 UX around sync

- Top-bar sync chip: `متزامن ✓` / `جارٍ المزامنة…` / `غير متصل — N بانتظار الإرسال` / `تعارض يحتاج مراجعة`; tapping forces a sync and opens the queue.
- Server-confirmed documents display a small pending badge until pushed; printing is allowed offline using the reserved number; renumbering after sync is warned with a "أعد الطباعة" banner.
- Reports, statements, ledger and admin screens show a clear "يتطلب اتصالاً بالإنترنت" state when offline.

### 12.5 Authentication offline

Refresh token lasts 30 days with rotation; if it expires offline, the outbox is kept and the user is asked to log in again when back online. Access tokens live only in memory.

---

## 13. Frontend architecture

- **Routes** mirror §5. Each screen is a feature folder with its components, hooks, and Dexie/Query access. Deep links for documents (`/invoices/:id`, `/vouchers/:id`, …) replace legacy screen state variables and make Android back/refresh behave naturally.
- **Shell:** `AppShell` renders the navy top bar, sub-nav tabs, ribbon, and mobile bottom nav; route guards check session + permission flags (using the user's permissions from `GET /auth/me`) and render the same "ليس لديك صلاحية" behaviour.
- **Local reads:** synced screens use `useLiveQuery` over Dexie (instant, offline-safe). **Online reads:** reports/statements/ledger use TanStack Query with `queryKey` per filter set.
- **Forms:** React Hook Form + shared Zod schemas. The invoice screen is a field-array form with uncontrolled cell inputs for performance, keyboard navigation (arrow keys between cells, Enter next field, suggestion list navigation, Insert row, Ctrl+S/P, Alt+N), and client-side calculation via shared domain functions.
- **Suggestion combobox:** one reusable component supports customers (grouped by parent account), items (code or name, numeric prefix matching), reps (with warehouse fill), and accounts (customers + leaf accounts) with the legacy keyboard behaviour and the "+ add new" affordance.
- **Printing:** each print template is a normal React route rendering only the document. "طباعة" opens the route in a hidden iframe or new window, waits for local fonts/images, and calls `window.print()`. `@media print` and `@page` rules live in `print.css`; thermal 80 mm variants use dedicated classes. This removes `document.write`, is testable with Playwright PDF snapshots, and is the base for optional server PDF (D-09).
- **Mobile:** the same routes respond to the legacy breakpoint; rep-only users land on the mobile rep home tiles; invoice entry uses the compact mobile layout with the fixed action bar and net strip.
- **Strings:** Arabic copy lives in typed constants per feature (`ar.ts`) so wording stays exact and future English is a drop-in.
- **Error handling:** an error boundary + toast layer; failed mutations stay in the outbox and show a persistent indicator; no silent `catch {}`.

---

## 14. Design system

`DESIGN.md` is the single source of visual truth: screen ERP tokens (navy/blue), brand/print tokens (green/gold), typography (IBM Plex Sans Arabic + Amiri, self-hosted), radii/shadows, component specs, print templates, and the Tailwind v4 `@theme` mapping. The component kit in `apps/web/src/components/ui` implements those specs once; features compose them. Visual parity is reviewed per screen against the legacy app before a slice is done; no colour, font, or layout change without the lead.

---

## 15. Exports and the Al Ameen Soft contract

- **TXT (invoices and returns) — frozen contract.** The column definitions, ordering, formatting, header option, and per-day/per-rep grouping are ported from legacy `txt-columns.js` and `daySection` into `packages/shared/src/exports`. Default columns: `date, cust, acc, no, wh, code, qty, price, gifts, disc, pay, cur, note, dval, aval`; optional columns `mname, rep, kind`; configurable order/selection and optional header row stored in settings. Dates are `dd/mm/yyyy`; quantities/amounts use legacy rounding; gift lines export qty `0` and gifts count; payment `0` cash / `1` credit; currency as `$` or `ل.س`.
- **Preview/edit step preserved:** generated rows open in the editable preview grid; users with `txe` may edit cells/add/remove rows before download; edits affect the exported file only and are recorded in the audit log.
- **Voucher daily sheet and voucher lists** keep their Excel columns (`التاريخ، المكافئ، التعادل، العملة، البيان، الحساب، مقبوضات، مدفوعات`).
- **Excel tables** move to real `.xlsx` (ExcelJS) with the same headers and sheet names sanitised (D-08). If the accountant needs the legacy `.xls` XML for any report, the exporter can emit it behind a flag.
- **Verification:** before Phase 5 is done we need (a) at least one real exported TXT per document type that currently imports successfully into Al Ameen Soft, (b) the Al Ameen screen/version the accountant uses, (c) the column configuration in production settings. These become golden files in the test suite; the new exporter must produce byte-identical TSV rows for the same data.

---

## 16. Security and operations

- **Authentication:** Argon2id password hashes; minimum password policy; admin-created users; forced change of initial/reset password; no public signup; session list with revoke; login throttling and audit of failures.
- **Authorisation:** permission guard on every route + row-scope helper shared with the legacy `vis()` rule; reports and exports scoped identically; admin-only settings/users/backup. Permissions are never trusted from the client.
- **Input & output:** Zod validation on every payload; Prisma parameterised queries; React escaping (no `dangerouslySetInnerHTML`); CSP on Netlify (`default-src 'self'`, fonts self-hosted, connect-src to API origin); strict CORS; Helmet headers.
- **Secrets:** all secrets in environment variables (`.env` locally, provider secrets in production); nothing secret in the repo; no Firebase keys left in code.
- **Audit and recovery:** `audit_log` for document create/update/delete and admin actions; soft deletes with admin restore; nightly `pg_dump` to S3-compatible storage (e.g., Cloudflare R2) with 30-day retention + pre-migration dumps; documented restore drill before cutover.
- **Decommission legacy:** export the Firebase project (Firestore export + Firestore rules review), revoke the old Google account's access, delete the old Firebase app after the waiting period; rotate the admin Google password and enable 2FA now.

---

## 17. Testing and quality gates

| Layer | Tool | What is locked down |
|---|---|---|
| Shared domain (`packages/shared`) | Vitest | Money arithmetic & rounding, discounts, gifts, mixed payment, currency conversion, amount in words, date helpers, permissions/visibility, Al Ameen TXT builder (golden fixtures from legacy), Arabic normalisation |
| API integration (`apps/api`) | Vitest + Supertest + real Postgres | Every endpoint's permission matrix; row visibility; numbering concurrency (parallel creates get distinct numbers); document effects (Sham Cash auto voucher, mixed journal line, voucher journal posting); stock balance & warning; statement derivation; sync push/pull, idempotency, conflicts, number blocks; exports |
| Web unit/component | Vitest + Testing Library + fake-indexeddb | Sync engine (outbox, pull apply, scope reset), invoice grid calculations/navigation, combobox, route guards |
| End-to-end | Playwright | Login → invoice (cash, credit, Sham Cash, mixed currency, gift, discount) → save → sync → second user sees it; offline create → reconnect → sync; voucher/journal/entry; statement; exports download; print pages screenshots/PDF for A4 + thermal; mobile viewport rep flow; permission-denied flows |
| Legacy oracle | Script comparing legacy `index.html` output with shared builders for fixture data | TXT rows, invoice totals, printed HTML, amount words |

Gates per package (all must pass before a slice is done): `lint`, `typecheck`, `test`, `build`, `format:check`; CI runs them on every PR with a Postgres service container. A change to `openapi.json` runs both web type-check and API tests.

---

## 18. Environments, hosting, deployment

| Environment | Web | API | Database |
|---|---|---|---|
| Local | Vite dev server (`localhost:5173`) proxying `/api` | NestJS watch (`localhost:3000`) | `docker compose up db` (Postgres 18) |
| Staging (recommended) | Netlify branch deploy / preview | separate API service + env | separate staging database or schema |
| Production | Netlify production build (custom domain, HTTPS, CSP headers, SPA redirect) | container host (see below) | managed Postgres or Postgres on the same host |

**Hosting options for API + database** (decision D-03; all containerised, switching is cheap):

| Option | Pros | Cons |
|---|---|---|
| Railway (API + Postgres) | Simple GitHub deploys, managed PG with backups, env secrets, logs | Usage-based cost; region choice matters for latency from Syria |
| Render (API + Postgres) | `render` CLI installed, managed PG, straightforward | Free tier spins down (not suitable); paid instances needed |
| Fly.io (API) + Neon/Render Postgres | Cheap small machines, regions close to users (Frankfurt/Istanbul), scale-to-zero API | More moving parts; Postgres separate |
| VPS (Hetzner/Contabo) + Docker Compose (API, Postgres, Caddy) + R2 backups | Lowest monthly cost, full control, data residency choice | We run OS updates, Postgres tuning, backups, TLS |

Recommendation: **Netlify for web + Railway or Render for the API container + managed Postgres (prefer same provider for private networking; Neon if we want branching/free tier)**. Final choice in Phase 0 after a one-day deploy spike; build the Docker image and `docker-compose.prod.yml` so a VPS move is always possible.

**CI/CD:** GitHub Actions → on PR: install (`pnpm install --frozen-lockfile`), lint, typecheck, unit + integration tests (Postgres service), build, OpenAPI check; on merge to `dev`: deploy staging; release PR `dev → main` triggers production deploy + `prisma migrate deploy`. Database migrations are backward-compatible (expand/contract) and always preceded by a backup.

---

## 19. Data migration and cutover

1. **Collect sources.** Export the Firestore data (`appdata/meta` + chunks `c0…cn`, reassembled JSON) with the owner's Google account; additionally collect Settings → "تنزيل نسخة احتياطية" from every device that may hold unsynced local changes (owner/office PC, each rep phone). Reconcile by document ID, keeping the newest `savedAt` per document and listing every divergence for the lead to decide.
2. **Importer CLI** (`apps/api/scripts/migrate-legacy.ts`): validates the JSON, stages and transforms it in dependency order (accounts → customers → items → reps → users placeholders → document types → settings → exchange rates → invoices+lines → vouchers → journals+lines → entries+lines → stock moves+lines → counters), preserving `legacy_id`, document numbers, `by`/`rep` names, notes and timestamps. Idempotent re-runs; `--dry-run` prints counts and totals.
3. **Reconciliation report:** document counts per type/rep; sums per currency for invoices (sub/disc/net), vouchers, journals, entries, stock; per-rep number continuity; orphan references (account codes, customers, items); flagged anomalies (duplicate numbers created by the old sync, non-numeric numbers, zero/negative values). The lead signs off the report before go-live.
4. **Users:** legacy PIN hashes are not migrated. Create real accounts for active employees with temporary passwords (forced change); preserve legacy usernames on documents for history/visibility. Assign roles, permissions, rep links.
5. **Seeds:** accounts 4,344, customers ~4,005, items 377 from the consolidated JSON seed loader — additive only, skipped when data exists. Customer PDF import (`CUS-02`) stays in scope: bundle pdf.js locally (no CDN) or run text extraction server-side when the customers slice is built.
6. **Cutover:** announce a freeze window → final backup/export → run importer → verify reconciliation → smoke tests on production (login, create invoice, print, export TXT sample, open statement) → employees switch to the new URL. Legacy stays read-only for 30 days (exported JSON + old site), then Firebase is deleted.
7. **Rollback:** if a blocker appears during the freeze window, keep using legacy (no writes lost because legacy writes are frozen); after cutover, rollback means restoring the pre-cutover legacy state and fixing forward — new-system writes since cutover are exported so nothing is lost.

---

## 20. Delivery roadmap

Each phase ends with gates green, a `CHANGELOG.md` entry, and a review with the lead. Slices are shaped into tickets with the `to-tickets` skill when the phase starts. "Demo path" marks slices that directly serve the first end-to-end demo (rep creates an invoice offline, prints it, syncs, office sees it and exports TXT).

### Phase 0 — Foundations
| Slice | Outcome |
|---|---|
| 0.1 Workspace scaffold | pnpm workspaces, `apps/web`, `apps/api`, `packages/shared`, TS/ESLint/Prettier/Vitest configs, `.env.example`, `docker-compose.yml` (Postgres 18), root scripts |
| 0.2 CI & git hooks | GitHub Actions gates, `.githooks/pre-push`, `dev` branch protection, PR template |
| 0.3 API skeleton | NestJS app, Prisma 7 baseline schema + migration, config validation, `/health`, OpenAPI export + web type generation |
| 0.4 Design system & shell | Tailwind `@theme` from `DESIGN.md`, self-hosted fonts, base UI kit, app shell (top bar, sub-nav, ribbon, mobile nav), login screen layout, RTL smoke test |
| 0.5 Auth end-to-end | Login/refresh/logout/me, Argon2id, guards, permissions, change password, sessions; web auth provider + route guards |

### Phase 1 — Master data & admin
| Slice | Outcome |
|---|---|
| 1.1 Schema: master data | Full Prisma schema for users/reps/document types/customers/items/accounts/settings/audit + seed data JSON (consolidated from legacy) + non-destructive seed command |
| 1.2 Users, reps, types API + admin UI | User CRUD, permissions editor, password reset, reps/warehouses/counters, document types; settings screen (logo, watermark, counters, section colours, users) |
| 1.3 Customers & items | CRUD, search, Excel/CSV/paste import, PDF import (bundled pdf.js) and PDF export, groups, rep assignment, price learning field; item-movement and warehouse invoice-movement reports (`CUS-04`) can land in Phase 4 with reports |
| 1.4 Accounts & price list | Account tree CRUD, rollups, customer link, manual balance, price list endpoint/screen |
| 1.5 Audit & backup | Audit log wiring + admin viewer, JSON backup export |

### Phase 2 — Core field flow (demo path)
| Slice | Outcome |
|---|---|
| 2.1 Shared domain + golden tests | Money, totals, discounts, gifts, mixed payment, currency conversion, amount in words, Arabic normalisation, TXT builder; fixtures from legacy |
| 2.2 Invoices API | Create/update/delete/list/get with numbering, document effects, stock warning, audit, idempotency, sync change log |
| 2.3 Invoice screen (desktop + mobile) | Full header, editable grid with combobox cells, gifts, discounts, additions, **line-total back-calculation of unit price** (`price` permission), auto blank row, mixed payment, stock warning, TXT/Excel row import, copy last invoice, navigation, save/edit/delete (SPEC `INV-01`…`INV-23`) |
| 2.4 Print routes | A4 invoice/return **in two copies (customer + rep)**, thermal 80 mm (two copies), print/PDF via print dialog, Ctrl+P, print preview parity review |
| 2.5 Lists & exports | Invoices/returns lists with filters, rep tabs, returns block, totals, `.xlsx` export |
| 2.6 Sync engine v1 | Dexie mirror + outbox + `/sync/push`, `/sync/pull`, number blocks, sync chip, offline E2E scenario |
| 2.7 Demo rehearsal | Rep phone offline → invoice → print → sync → office sees → TXT export sample compared with legacy |

### Phase 3 — Vouchers, journals, entries
| Slice | Outcome |
|---|---|
| 3.1 Vouchers | CRUD, Sham Cash series, exchange-rate equivalent, amount words, A4/thermal print, list/filter/totals, daily vouchers Excel, sync commands |
| 3.2 Journals | Per-rep/currency daily journals, auto lines from vouchers/invoices, balances, navigation, print, TXT export, sync |
| 3.3 Entries | Double-entry journal entry, balance validation, print, navigation, sync |
| 3.4 Custom voucher types | Admin-managed voucher types, hub tabs |

### Phase 4 — Stock, statements, accounts, reports
| Slice | Outcome |
|---|---|
| 4.1 Stock | Movements CRUD, balance, paste rows, print/export, wiring into invoice stock warning |
| 4.2 Statements | List with balances/filters, detail with currency/date/options, print, open document |
| 4.3 Chart, ledger, price list | Accounts tab set, ledger with running balance and print, customer directory, price list; items tabs: item movement & invoice movement by warehouse (`CUS-04`) |
| 4.4 Reports & dashboard | Summary, daily yield, rep summary, top 15 items, top 10 customers per currency, quick statement by name/account, rep report print, daily TXT export, dashboard KPIs/chart/tiles |

### Phase 5 — Exports contract, migration, hardening, cutover
| Slice | Outcome |
|---|---|
| 5.1 Al Ameen exports & TXT config | Column config screen, editable export preview (`txe`), per-rep TXT export, golden tests against real samples |
| 5.2 Legacy migration | Importer CLI, dry-run, reconciliation report, users/permissions migration plan |
| 5.3 PWA & offline polish | Workbox precache, install prompt, update flow, conflict UI, offline states, connectivity copy |
| 5.4 Hardening & UAT | Security review, backup/restore drill, load sanity test, employee UAT fixes, documentation |
| 5.5 Cutover & retirement | Freeze, final migration, smoke tests, switch URL, legacy read-only window, Firebase deletion |

**Optional after v1 (not in scope unless the lead asks):** period locking after Al Ameen export, server-side PDF archive, barcode scanning for items, multi-branch tenancy, English UI.

---

## 21. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Offline sync edge cases (conflicts, renumbering) confuse reps | Wrong or duplicated documents | Number blocks, idempotent push, explicit pending badge, conflict dialog, E2E offline tests, demo rehearsal before cutover |
| Hidden business rules in legacy code are missed | Wrong totals/exports | Golden fixture harness against legacy app; feature inventory checklist; lead/accountant UAT per screen; TXT samples |
| Data migration loses records due to legacy sync divergence | Missing invoices | Collect backups from every device + Firestore, reconcile per document, reconciliation report and sign-off, freeze window |
| Design drifts during rebuild | Lead rejects UI | `DESIGN.md` tokens, parity review each slice, no colour changes without sign-off |
| Hosting cost/access from Syria | Outages | Containerised API + Postgres, provider spike in Phase 0, VPS fallback, Netlify retained for web |
| Scope creep | Delays demo path | Phase order with demo-path slices, non-goals list, lead decides additions through the decision register |
| Single-maintainer risk | Bus factor | README, AGENTS, docs, tests, CI, migrations documentation |

---

## 22. Open decisions for the project lead

The full register with status is `docs/DECISIONS.md`. Each item is **proposed** until the lead accepts it; accepted decisions move into this plan and future ADRs.

| ID | Decision | Recommendation |
|---|---|---|
| D-01 | Backend framework | **NestJS 12 + Express 5** (matches the lead's other repo pattern); alternative Fastify standalone |
| D-02 | ORM | **Prisma 7.10.1** + migrations; alternative Drizzle |
| D-03 | API + database hosting | **Netlify (web) + Railway or Render (API container) + managed Postgres**; final pick after a Phase 0 deploy spike; Docker keeps VPS portable |
| D-04 | Offline scope | **Offline-first for invoices, returns, vouchers, stock moves, customer/item quick-add; online for reports, statements, ledger, admin** |
| D-05 | Authentication | **Username + password (Argon2id), admin-created accounts, rotating refresh sessions; Google sign-in dropped** |
| D-06 | Money representation & rounding | **bigint minor units; half-up per line then sum**; document the ≤ 0.01 legacy tolerance |
| D-07 | Free-text accounts in journals/entries | **Require choosing a customer or account from suggestions** (with quick-add); importer keeps legacy text |
| D-08 | Excel format | **Real `.xlsx` (ExcelJS)** with legacy headers; TXT contract unchanged; optional legacy-XML flag only if Al Ameen needs it |
| D-09 | PDF generation | **Browser print-to-PDF from print routes in v1**; optional server-side PDF archive in a later phase |
| D-10 | Design preservation | **Preserve the current look exactly** per `DESIGN.md`; refinements limited to accessibility/spacing polish |
| D-11 | Monorepo | **One pnpm workspace repo** (`apps/web`, `apps/api`, `packages/shared`) |
| D-12 | Legacy data sources | **Firestore export + per-device backups**, reconciled before import; freeze window for cutover |
| D-13 | Legacy `index.html` | Move to `legacy/` in Phase 0 (reference only, excluded from build/deploy) |
| D-14 | Per-rep numbering migration | **Continue each rep's existing series** (`max(existing no, configured counter) + 1`), never reuse numbers |
| D-15 | Custom domain & environments | Recommended: separate staging; production URLs decided with the lead (`app.…`, `api.…`) |

---

## 23. Immediate next steps

1. **Lead reads this plan, `docs/SPEC.md`, `DESIGN.md`, and `docs/DECISIONS.md`.**
2. **Grilling round** (using the `grilling` skill) on the open decisions — starting with D-01 to D-05 and D-08 — so each becomes `accepted` or is changed before scaffolding.
3. Collect the legacy inputs needed later: latest Firestore export / device backups, sample Al Ameen TXT files, production TXT column settings, list of active employees and reps.
4. Phase 0 begins: scaffold the workspace, tokens, API skeleton, auth; push the first slices through the PR workflow.

---

## Appendix A — Research snapshot (npm, 2026-12-22)

| Package | Version | Package | Version |
|---|---|---|---|
| react / react-dom | 19.3.1 | @nestjs/core / common / platform-express | 12.7.6 |
| vite | 8.4.5 | @nestjs/swagger | 12.2.0 |
| typescript | 7.1.2 | @nestjs/jwt | 12.0.6 |
| tailwindcss / @tailwindcss/vite | 4.3.5 | @nestjs/throttler | 6.8.0 |
| react-router | 8.5.5 | @nestjs/config | 12.1.2 |
| @tanstack/react-query | 5.108.9 | prisma / @prisma/client / adapter-pg | 7.10.1 (8.0 still RC) |
| @tanstack/react-table | 9.3.6 | @node-rs/argon2 | 2.2.2 |
| dexie / dexie-react-hooks | 4.4.7 / 4.4.0 | zod | 4.6.7 |
| react-hook-form | 7.94.0 | nestjs-zod | 5.6.0 |
| @hookform/resolvers | 7.0.25 | helmet | 9.0.0 |
| radix-ui | 1.9.1 | nestjs-pino / pino | 5.3.2 / 10.4.0 |
| lucide-react | 1.95.0 | exceljs | 4.4.0 |
| sonner | 2.0.8 | openapi-typescript | 7.13.0 |
| date-fns | 4.4.0 | pg | 8.23.1 |
| recharts | 3.11.3 | fastify (alternative) | 5.12.10 |
| vite-plugin-pwa | 2.0.0 | drizzle-orm / drizzle-kit (alternative) | 0.45.4 / 0.31.11 |
| vitest / @playwright/test | 5.1.2 / 1.66.1 | eslint / prettier | 10.17.0 / 3.10.3 |
| @fontsource/ibm-plex-sans-arabic / amiri | 5.3.1 | local Node / pnpm | 24.15.0 / 12.16.1 |

## Appendix B — Legacy repository facts

- GitHub `alshaabizabargad123-beep/billing-system`, branch `main`, 2 commits; contents: `index.html` (1,044,937 bytes, 6,881 lines, 45 script blocks, 19 style blocks, 393 functions) and `README.md` (Arabic).
- The inline script contains the same 393 functions as the separately split copy in `D:\projects\alshaabi-organization-reciepts-system\js` — the split is a mechanical extraction of this file, not a newer version.
- The currently hosted Netlify URL serves an older monolithic build (~873 KB HTML) that differs from the repo `index.html`; `docs/LEGACY_AUDIT.md` covers both.
- The company's Arabic application guide (3 pages, `docs/sources/system-explanation-ar.pdf`) is translated into `docs/SPEC.md`. Its full functional inventory matched the repo `index.html`: reverse unit-price calculation from a line total, two-copy invoice printing (customer + rep), item-movement and warehouse invoice-movement tabs on the items screen, top-15 items / top-10 customers per currency, per-rep cash-box accounts (`boxS`/`boxD`), customer PDF import, and the confirmation-intercepting shortcuts. These were folded into §5 and §10 of this plan.
- The legacy file itself remains the specification and test oracle until the new system reaches cutover.

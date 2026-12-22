# Decision Register

Living record of the decisions that shape the rebuild. This file is the status authority; `docs/REBUILD_PLAN.md` explains the reasoning behind each item.

**How a decision moves:** items start as `proposed` with a recommendation. The project lead accepts, changes, or rejects each one (in conversation, a PR review, or a grilling round). An accepted item becomes `accepted`, is reflected in the plan / code, and is only reversed by a new entry that supersedes it.

| Status | Meaning |
|---|---|
| `proposed` | Recommended by the implementer; the project lead has not answered yet. |
| `accepted` | Approved by the project lead; the rebuild follows it. |
| `rejected` | Refused by the project lead; the replacement is recorded here. |
| `superseded` | Replaced by a later decision; the replacement is named. |

**Direction already set by the project lead (2026-12-22):** rebuild from scratch; separate backend and frontend; React + Tailwind CSS frontend; Node.js backend; PostgreSQL-class relational database instead of Firebase/Supabase in the runtime; preserve the current design, colours, and full functionality; repository workflow follows `.agents/skills/git-workflow/SKILL.md`. Framework, ORM, hosting, and the remaining items below are still open.

## Register

| ID | Decision | Recommendation | Consequence if rejected | Needs | Status |
|---|---|---|---|---|---|
| D-01 | Backend framework | NestJS 12 on Express 5 (`@nestjs/platform-express`) — modules, guards, OpenAPI, same family as the lead's other repo | A lighter Fastify 5 service or plain Express with hand-rolled structure; more boilerplate or fewer conventions | Project lead | `proposed` |
| D-02 | ORM and database | Prisma 7.10.1 + `@prisma/adapter-pg` on PostgreSQL 18 (migrations committed, `docker-compose` for local) | Drizzle or raw SQL; another relational engine (MySQL/SQLite) would weaken reporting/constraints | Project lead | `proposed` |
| D-03 | API + database hosting | Netlify keeps the web build; API as a Docker container on Railway or Render (or Fly/VPS), with managed Postgres and nightly off-site backups. Final provider picked after a Phase 0 deploy spike | A specific provider is mandated (e.g. Render-only or VPS-only) | Project lead | `proposed` |
| D-04 | Offline scope | Offline-first for invoices, returns, vouchers, stock moves, and quick customer/item add; online-only for reports, statements, ledger, accounts tree, admin | Everything offline (much larger sync surface) or nothing offline (reps lose offline creation) | Project lead | `proposed` |
| D-05 | Authentication | Own username + password auth: Argon2id, admin-created accounts, forced password change, 15-min access JWT + rotating 30-day refresh session; Google sign-in dropped | Keep Google SSO as an optional second factor/provider, or use email instead of username | Project lead | `proposed` |
| D-06 | Money representation and rounding | `bigint` minor units (×100) in DB and shared code; half-up rounding per line, then sums; API serialises as decimal strings; documented ≤ 0.01 tolerance against legacy float sums | `numeric(18,2)` columns with decimal arithmetic (still exact, different code shape), or exact legacy float replication | Project lead | `proposed` |
| D-07 | Accounts on journal and entry lines | Pick a customer or account from suggestions (with quick-add); legacy free-text values are preserved by the importer | Keep free-text account names in journals/entries with optional resolution | Project lead | `proposed` |
| D-08 | Excel export format | Real `.xlsx` via ExcelJS with legacy headers; TXT contract byte-compatible; legacy-XML flag only if the accountant needs it | Keep SpreadsheetML `.xls` output for all tables | Project lead | `proposed` |
| D-09 | PDF generation | Browser print-to-PDF from dedicated print routes in v1; optional server-side PDF archive (Playwright rendering the same routes) later | Server-side PDF from day one (heavier infrastructure, consistent archived files) | Project lead | `proposed` |
| D-10 | Visual design | Keep the current look exactly: screen navy/blue ERP layer + green/gold brand and print layer, same fonts, layout, and components, rebuilt with Tailwind tokens per `DESIGN.md` | A redesigned UI direction (needs a new design spec from the lead) | Project lead | `accepted` (2026-12-22) |
| D-11 | Repository structure | One pnpm workspace monorepo: `apps/web`, `apps/api`, `packages/shared`, `docs/`, `legacy/` | Two repositories (web + API) with a published shared package | Project lead | `proposed` |
| D-12 | Legacy data source and cutover | Collect Firestore export + per-device backup JSONs, reconcile divergences per document, import with a reconciling CLI; freeze legacy during cutover; 30-day read-only window | Import only from one device, or run both systems in parallel longer | Project lead | `proposed` |
| D-13 | Legacy `index.html` | Move to `legacy/index.html` in Phase 0 as a reference/test oracle; excluded from build and deploy | Delete it from the repo and keep a copy outside | Project lead | `proposed` |
| D-14 | Per-rep numbering on migration | Continue each rep's existing series from `max(existing number, configured counter) + 1`; never reuse numbers | Restart numbering from 1 in the new system (breaks references to old documents) | Project lead | `proposed` |
| D-15 | Domains and environments | Separate staging and production; decide custom domains with the lead (`app.<domain>`, `api.<domain>`) before cutover | Single environment only; provider-assigned URLs | Project lead | `proposed` |

## Change log of decisions

| Date | ID | From → to | Note |
|---|---|---|---|
| 2026-12-22 | D-10 | proposed → accepted | Lead confirmed in conversation: keep the current design and colours. |

# Alshaabi Billing & Receipts System

Arabic-first, RTL billing and receipts system for **Alshaabi Group** (مجموعة الشعبي), a dates-trading company. Field sales reps create sales invoices, return invoices, receipts and payment vouchers on their phones; the office manages customers, items, accounts, stock, statements, journals, and reports; daily documents are exported as **TXT** for **Al Ameen Soft** (برنامج الأمين) and as Excel tables.

> **Status: rebuild planning.** The legacy application is a single `index.html` at the repository root. The rebuild has not started coding; the architecture, design system, and decision register are being reviewed by the project lead.

## What is being built

| Layer | Technology |
|---|---|
| Web (PWA) | React 19 · TypeScript · Vite 8 · Tailwind CSS v4 · React Router 8 · TanStack Query 5 · Dexie (offline mirror + outbox) |
| API | Node.js 24 LTS · NestJS 12 · Prisma 7 · PostgreSQL 18 · Argon2id + JWT/refresh sessions · OpenAPI |
| Shared | `packages/shared` — money and document rules, Arabic helpers, Al Ameen TXT contract, Zod schemas |
| Hosting | Netlify (web) · container host + managed PostgreSQL (API) — provider chosen in Phase 0 |

Core goals: real multi-user concurrency (the legacy app overwrote one shared database blob), offline creation for field reps, server-enforced permissions, exact money arithmetic, an audit trail, and a **complete visual and functional match** with the current app — same navy/blue screens, green/gold print documents, fonts, layouts, and Arabic labels.

## Documents to read

| Document | What it covers |
|---|---|
| [`docs/REBUILD_PLAN.md`](docs/REBUILD_PLAN.md) | **Start here for the build.** Architecture, stack research, data model, API, offline sync, exports, migration, roadmap, risks, open decisions |
| [`docs/SPEC.md`](docs/SPEC.md) | **Product specification.** English translation of the company's Arabic application guide, organised as numbered requirements and verified against the legacy source; original PDF in `docs/sources/` |
| [`DESIGN.md`](DESIGN.md) | Design system to preserve: colour tokens, typography, components, print/thermal templates, Tailwind theme mapping |
| [`docs/DECISIONS.md`](docs/DECISIONS.md) | Living register of decisions (D-01 … D-15) with status and recommendation |
| [`docs/LEGACY_AUDIT.md`](docs/LEGACY_AUDIT.md) | Audit of the legacy single-file app: bugs, security, data-loss risks |
| [`AGENTS.md`](AGENTS.md) | How agents work in this repository: skills, git workflow, rules, gates |

## Repository layout

```
.
├─ index.html          legacy application (reference only; moves to legacy/ in Phase 0)
├─ README.md           this file
├─ AGENTS.md           agent and contributor guide
├─ DESIGN.md           design system
├─ CHANGELOG.md
├─ docs/               spec, rebuild plan, decision register, legacy audit, sources/ (original PDF), future phase plans
├─ .agents/skills/     installed agent skills (git workflow, grilling, handoff, code review, TDD, …)
├─ .githooks/          pre-push hook: direct pushes to main are rejected
└─ (target) apps/web, apps/api, packages/shared, docker-compose.yml
```

## Legacy application

The current production app is the root `index.html` (about 1 MB, all HTML/CSS/JS inline; data in `localStorage`, synced through Firebase Firestore). It remains the functional and visual specification until cutover.

To view the legacy app locally:

```bash
python -m http.server 8000
# open http://localhost:8000
```

Legacy cloud sign-in and sync only activate on `*.netlify.app` hostnames. Do not deploy the legacy file over the new application once Phase 0 begins.

## Development

There is no workspace yet. Phase 0 of the rebuild plan creates it:

```bash
pnpm install
docker compose up -d db     # PostgreSQL 18 for local development
pnpm dev                    # web + API (once scaffolded)
pnpm gate                   # lint, typecheck, test, build, format:check
```

Node `24.15.0` (`.nvmrc`) and pnpm `12.x` are expected. Required tools on the current workstation: git, GitHub CLI (`gh`), Docker, and the `render` CLI (optional, not tied to any host).

## Workflow

- `main` is release-only; `dev` is the integration branch; every change lands through a pull request from a short-lived branch (`feat/…`, `fix/…`, `docs/…`). Merge commits only. Direct pushes to `main` are blocked by `.githooks/pre-push` after `git config core.hooksPath .githooks`.
- Conventional Commits; `CHANGELOG.md` entry under `[Unreleased]` for user-facing changes.
- The full git procedure is in `.agents/skills/git-workflow/SKILL.md`.

## Decisions awaiting the project lead

The rebuild proceeds once the open items in [`docs/DECISIONS.md`](docs/DECISIONS.md) are accepted or changed — most importantly the backend framework (D-01), ORM/database (D-02), API + database hosting (D-03), offline scope (D-04), authentication (D-05), money representation (D-06), and Excel/PDF output formats (D-08, D-09). Visual design preservation (D-10) is already accepted.

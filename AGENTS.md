# AGENTS.md

This repository is the **Alshaabi Billing & Receipts System** (مجموعة الشعبي — نظام الفواتير والسندات): a rebuild of a legacy single-file invoicing app used by a dates-trading company. The target system is a React 19 + Tailwind CSS v4 PWA (`apps/web`), a NestJS 12 API (`apps/api`), shared domain code (`packages/shared`), and PostgreSQL. See `docs/REBUILD_PLAN.md` for the architecture and phases.

**The user is the project lead and owner.** The lead decides scope, stack, money rules, design, and releases. Agents propose with a recommendation and record the outcome in `docs/DECISIONS.md`; they do not silently implement undecided items.

## Sources of truth

Read the pointed document when the condition matches; fix the source rather than copying it elsewhere.

| When | Read |
|---|---|
| Before building, reviewing, or questioning anything | `docs/REBUILD_PLAN.md` (architecture, domain rules, phases) |
| Before deciding what the system must do, or whether a legacy behaviour is in scope | `docs/SPEC.md` (numbered requirements from the Arabic application guide, verified against `index.html`) |
| Before writing or reviewing any UI, print template, or style | `DESIGN.md` (tokens, typography, components, print rules) |
| Before implementing a decision or proposing a new one | `docs/DECISIONS.md` (status of D-01…D-15; `proposed` is not decided) |
| When touching legacy behaviour, exports, or migration | `docs/LEGACY_AUDIT.md` and the legacy `index.html` (kept as reference and test oracle) |
| When committing, pushing, opening or merging a PR, or releasing | `.agents/skills/git-workflow/SKILL.md` and the Git rules below |

## Current state

Docs phase. The legacy `index.html` (one 1.04 MB file) and its Arabic `README.md` are still at the repository root and are **not** the target codebase. No application workspace exists yet: it is created in Phase 0 (`docs/REBUILD_PLAN.md` §20). Do not build features before the lead has accepted the relevant decisions and Phase 0 exists.

## Repository map

- `docs/` — `SPEC.md` (product specification with requirement IDs), `REBUILD_PLAN.md` (the build plan), `DECISIONS.md` (living register), `LEGACY_AUDIT.md` (audit of the old app), `sources/` (original source documents, including the Arabic application guide PDF), `plans/` (per-phase implementation plans, created when a phase starts).
- `DESIGN.md` — visual design system to preserve (root).
- `.agents/skills/` — installed agent skills (table below).
- `.githooks/pre-push` — blocks direct pushes to `main`; activate with `git config core.hooksPath .githooks`.
- `index.html`, `README.md` — legacy app and its original Arabic readme (legacy moves to `legacy/` in Phase 0 per D-13).
- Target layout (to be created): `apps/web/`, `apps/api/`, `packages/shared/`, `docker-compose.yml`, `CHANGELOG.md`.

## Stack (proposed until decided in `docs/DECISIONS.md`)

- Web: React 19, TypeScript, Vite 8, Tailwind CSS v4, React Router 8, TanStack Query 5, Dexie 4 (IndexedDB mirror + outbox), React Hook Form + Zod, Radix primitives, self-hosted fonts, Workbox PWA.
- API: Node.js 24 LTS, NestJS 12 (Express), Prisma 7, PostgreSQL 18, Argon2id + JWT/refresh sessions, Zod validation, OpenAPI generated and committed.
- Shared: `packages/shared` holds money/totals/numbering rules, Arabic helpers, Al Ameen TXT builders, permissions, and Zod contracts used by both apps.
- Tooling: pnpm workspaces, Vitest, Supertest, Playwright, ESLint, Prettier, GitHub Actions.
- No Firebase/Firestore/Supabase in the runtime path.

## Git rules

- `main` is release-only and advances only by tagged release merges from `dev`; `.githooks/pre-push` blocks direct pushes. `dev` is the integration branch; all work lands there via pull requests.
- Work on short-lived branches from `dev`: `feat/<slug>`, `fix/<slug>`, `chore/<slug>`, `docs/<slug>`, `test/<slug>`, `refactor/<slug>`.
- Conventional Commits, imperative, lowercase after the colon, no trailing period, one logical change per commit. Write the message to a file and pass `git commit -F <file>`.
- Merge commits only; never squash, rebase, force-push, or amend a pushed commit. Stage explicit paths only — never `git add -A`. Keep the user's uncommitted files untouched.
- Add a `CHANGELOG.md` entry under `[Unreleased]` for user-facing changes. Load `.agents/skills/git-workflow/SKILL.md` before any git action that writes history.

## Installed skills

| Skill | Use when |
|---|---|
| `git-workflow` | Committing, pushing, opening/merging PRs, cutting a release |
| `grilling` | Stress-testing a plan or decision with rounds of numbered questions and recommendations |
| `grill-with-docs` | Same, while recording ADRs and glossary terms |
| `handoff` | Compacting a session into a handoff document (saved to the OS temp directory) |
| `domain-modeling` | Sharpening domain terminology, glossary, ADRs |
| `code-review` | Reviewing a branch/PR on two axes: Standards and Spec |
| `tdd` | Building features or fixing bugs test-first |
| `pr` | Writing a pull request body |
| `implement-spec` | Implementing a spec/ticket set |
| `to-tickets` | Breaking a plan or spec into tracer-bullet tickets |
| `wayfinder` | Mapping a large chunk of work as decision tickets |
| `prototype` | Throwaway prototype to answer a design question |
| `writing-for-agents` | Creating or editing skills, `AGENTS.md`, or agent-facing docs |

`handoff` and `grill-with-docs` are invoked explicitly by the lead.

## Rules that never bend

- **Design is frozen** (`DESIGN.md`, D-10): screen ERP navy/blue layer + green/gold brand and print layer, IBM Plex Sans Arabic + Amiri, same layout and Arabic copy. No colour, font, layout, or label changes without the lead's approval.
- **Money is integer minor units** (once D-06 is accepted); never floats. Rounding rules live in `packages/shared` and are locked by golden tests against the legacy app.
- **The server owns invariants:** permissions, row visibility, numbering, document effects (automatic receipts and journal lines), stock checks, and audit. The UI mirrors; it never grants.
- **No destructive seeds.** Seeds apply only to an empty database and merge by natural key; never replace existing customers, items, or accounts.
- **The Al Ameen TXT contract is frozen.** Column definitions and formatting change only with a legacy sample proving compatibility.
- **No credentials, production data exports, or secrets in the repo.** Use `.env` files and provider secrets.
- **Legacy `index.html` stays reference-only** and is never built or deployed after Phase 0 moves it to `legacy/`.

## Verification gates

Gates are created in Phase 0. From then on, every slice runs `lint`, `typecheck`, `test`, `build`, and `format:check` for the packages it touches (`pnpm run gate` at the root runs everything), and a slice is not done until they pass. Until the workspace exists there are no gates; documentation changes need only a read-through and link check.

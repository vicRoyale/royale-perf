# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

`royale-perf` ("Royale Transactions – Suivi de performance") is an early-stage
scaffold for a **real estate agency performance-tracking app**: agents log
activity (calls, estimations, mandates, visits, offers, deals), and
role-based dashboards roll those up into KPIs against monthly goals. The
product domain is in **French** — model comments, seed data, enums values
(`COMPROMIS`, `ACTE`, `EN_NEGO`), and UI strings are all French. Preserve
that language when extending the code.

### Current state — read this before assuming a working app exists

This is **not a runnable application yet**. It is a collection of design
artifacts and code fragments, not a wired-up project:

- The `apps/web` Next.js application **was created and then deleted**
  (commit `331d3a4 "Delete apps/web directory"`). Nothing under `apps/`
  exists in the working tree, so `pnpm-workspace.yaml`'s `apps/*` glob
  currently matches nothing.
- Several files at the repo root are **extracts/fragments saved under
  non-standard names** (no extensions, wrong directories). They are
  reference snippets, not files in their canonical location:

  | File in tree            | What it actually is                                   |
  |-------------------------|-------------------------------------------------------|
  | `read/me/last`          | `README.md` ("Lancer en 2 minutes" quick-start)       |
  | `env/example`           | `.env.example`                                         |
  | `docker/compose`        | `docker-compose.yml`                                   |
  | `prisma/perd/ts`        | Mermaid ERD (`erd.mmd`) of the data model             |
  | `prisma/schema`         | Older/flatter copy of `schema.prisma` (ignore; use `schema.prisma`) |
  | `prisma/seed/web`       | Duplicate of `prisma/seed.ts`                          |
  | `login/page/extrait`    | The `(auth)/login/page.tsx` login form                |
  | `tailwind/extrait`      | `globals.css` (Tailwind directives + focus styles)    |

  When asked to "create the app" or "wire this up," treat these as the
  source of truth for what each real file should contain, and place them at
  their canonical paths shown above.

The only files at their proper locations are `prisma/schema.prisma`,
`prisma/seed.ts`, `package.json`, `pnpm-workspace.yaml`, and
`packages/ui/src/components/KPI.tsx`.

## Commands

Package manager is **pnpm 9** (Node 18–20). Only two scripts exist today
(in the root `package.json`):

```bash
pnpm prisma:migrate    # prisma migrate dev — create/apply a dev migration
pnpm db:seed           # tsx prisma/seed.ts — seed teams, users, 90 days of history
```

The README quick-start references commands whose tooling does **not exist
yet** in this tree (`pnpm dev` needs `apps/web`; migrations need a running
Postgres + `DATABASE_URL`):

```bash
pnpm i
pnpm prisma:migrate
pnpm db:seed
pnpm dev               # not yet wired — no apps/web
```

A Postgres instance is expected via `docker/compose` (→ `docker-compose.yml`):
`postgres:16-alpine`, db `royale`, on `localhost:5432`. Copy `env/example`
to `.env` and set `DATABASE_URL`, `NEXTAUTH_SECRET`, `PASSWORD_SALT_ROUNDS`
before running Prisma.

### Tests (from the deleted app — re-establish when rebuilding `apps/web`)

The intended stack was **Vitest** for unit (`src/tests/unit/*.spec.ts`) and
**Playwright** for e2e (`src/tests/e2e/*.spec.ts`). No test runner is
configured at the root today; wiring `apps/web` back up means re-adding
`vitest.config.ts` / `playwright.config.ts` and the corresponding scripts.

## Architecture (intended design)

The full target file tree lives in git history at `apps/web/src/app/page.tsx`
(an "Arborescence" dump) — consult it before scaffolding, as it enumerates
every planned route, component, and lib module. The shape:

- **pnpm + Turborepo monorepo.** `packages/ui` is a shared component library
  (e.g. `KPI.tsx`); `packages/config` holds env/constants; `apps/web` is the
  Next.js 14 App Router application that consumes both.
- **Next.js App Router** with route handlers under `app/api/*` for CRUD on
  every domain entity, CSV/XLSX/PDF exports, and an SSE stream.
- **Auth:** NextAuth with a **Credentials provider** (email + bcrypt hash),
  JWT session strategy. `lib/auth.ts` puts `role` and `teamId` onto the
  token/session so authorization can read them without a DB hit.
- **RBAC** (`lib/rbac.ts`): three roles `ADMIN | MANAGER | AGENT`. A `can.*`
  capability map gates actions, and `routeForRole()` sends each role to its
  own dashboard (`/dashboard/admin|manager|agent`). Login redirects through
  `/redirect` which dispatches by role.
- **Realtime KPIs via SSE** (`lib/sse.ts` client + `api/sse/stream` handler):
  an in-memory `EventEmitter` singleton on `globalThis` broadcasts
  `kpi:update`. Mutations (e.g. creating an Activity) call
  `broadcastKpiUpdate(...)` to push live numbers to dashboards. This is
  **single-instance only** ("OK pour V1 mono-instance") — it will not work
  across multiple server processes without an external pub/sub.
- **KPI computation** (`api/exports/kpi`): KPIs are computed on the fly by
  counting/aggregating rows for the **current month** scoped to the logged-in
  agent (calls, estimations, mandates, offers, compromis, actes, revenue =
  sum of `commission` on `ACTE` deals). The `KpiSnapshot` model exists to
  **historize** these monthly aggregates in denormalized form (one row per
  `period`), separate from the live counts.
- **PDF reports** via `pdf-lib` (`rapports/mensuel`), branded with the royale
  color header.

## Data model (`prisma/schema.prisma`)

PostgreSQL via Prisma, all IDs are `cuid()`. Core flow mirrors the real
estate sales funnel:

```
Lead → Activity(ESTIMATION) → Property + Mandate → Visit → Offer → Deal(COMPROMIS → ACTE)
```

Entities: `User`, `Team`, `Goal`, `Lead`, `Activity`, `Property`, `Mandate`,
`Visit`, `Offer`, `Deal`, `KpiSnapshot`, `AuditLog`. Relationship details
that are easy to get wrong:

- **User ↔ Team has two distinct relations.** Membership is the implicit
  relation (`User.team` / `Team.members`). Management is the **named**
  relation `"TeamManager"` (`User.managedTeams` / `Team.manager`) — kept
  separate to avoid the relation conflict. When adding User↔Team fields,
  pick the correct named/unnamed side.
- **`Goal.scope`** (`GLOBAL | TEAM | USER`) drives whether `teamId`/`userId`
  are set; `period` is the first day of the month. Goals carry a wide set of
  `target*` integer/float columns matched by the KPI counters.
- **Almost every domain row carries `agentId`** (the owning `User`), which is
  what scopes per-agent KPI queries and ownership-based RBAC.
- **`AuditLog`** stores `before`/`after` as `Json?` for change tracking.

The Mermaid ERD in `prisma/perd/ts` is a quick visual reference for these
relations.

### Seed data (`prisma/seed.ts`)

`pnpm db:seed` is idempotent (upserts + `skipDuplicates`). It creates 3 teams,
1 admin, 3 managers, 10 agents, one GLOBAL monthly goal, then **randomly
generates ~90 days of probabilistic funnel history** (activities → leads →
estimations → mandates → visits → offers → deals) so dashboards have data.
Default credentials (bcrypt-hashed with `PASSWORD_SALT_ROUNDS`, default 12):

- `admin@royale-transactions.fr` / `Admin#2025`
- `manager.{nord,sud,prestige}@royale.fr` / `Manager#2025`
- `agent{1..10}@royale.fr` / `Agent#2025`

## Conventions

- **French for all domain-facing text** (comments, UI copy, enum semantics,
  seed names/cities like Orléans). Keep it consistent.
- **Brand theme** is defined as Tailwind colors (`tailwind.config.ts` in
  history): `royale.primary #0C1E5B`, `royale.secondary #C8A968`,
  `royale.dark`, `royale.light`. Components reference them as
  `text-royale.primary`, `bg-royale.light`, etc. Accessibility: focus-visible
  outline uses the secondary gold (`#C8A968`), and form inputs carry
  `aria-label`s.
- **Validation** uses Zod schemas (e.g. login: email + min-6 password), shared
  in `lib/zod-schemas.ts` in the intended layout.
- **Money** is rendered with `Intl.NumberFormat('fr-FR', { currency: 'EUR' })`
  (see `KPI.tsx`).

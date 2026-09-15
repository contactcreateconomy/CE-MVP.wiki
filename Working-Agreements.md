# Working Agreements — the no-context-mismatch protocol

Follow this every dev session, whether you're a human or an AI agent. Full detail lives in [`AGENTS.md`](https://github.com/contactcreateconomy/CE-MVP/blob/001-phase4/AGENTS.md) and [`docs/AGENT-START-HERE.md`](https://github.com/contactcreateconomy/CE-MVP/blob/001-phase4/docs/AGENT-START-HERE.md) — this page is the binding summary.

## Session start ritual (every time)

1. Read [`AGENTS.md`](https://github.com/contactcreateconomy/CE-MVP/blob/001-phase4/AGENTS.md) (repo root).
2. Check [[Progress Tracker]] → take the **top "Next up"** slice (never skip ahead past an unmet dependency).
3. Read the slice's entry in `docs/03-slices/SLICE-CATALOG-PHASE*.md` — scope, deps, files, **verbatim acceptance criteria**.
4. Read the slice's contract `docs/02-contracts/wave-N/CONTRACT-*-FINAL.md` (UI/states/actions) and, if backend-heavy, its module sheet `docs/05-build-sheets/M#-*.md`.
5. Cross-check `docs/06-open-items/OPEN-DECISIONS.md` for open rows touching the slice's CAPs.

## Translation tables (memorize or re-check constantly)

**Paths** — the PRD predates this repo layout:

| Docs say | Reality |
|---|---|
| `PRD/01-product-spec/...` | `docs/01-product-spec/...` |
| `PRD/app` / `cd PRD/app` | repo root |
| `app/admin/...` (slice paths) | `apps/admin/src/app/admin/...` (port 3001; forum `/admin` redirects) |

**Routes** — live names are canonical (00-ROUTES, founder-approved; contracts may use older names — never rename live routes):

| Contract says | Build as |
|---|---|
| `/p/[slug]` | `/discussions/[slug]` |
| `/compose` | `/new-post` |
| `/u/[handle]` | `/users/[handle]` |
| `/settings/profile` | `/profile` + `/settings` |

## Authority rules (who wins a conflict)

1. **Contract** = UI/states/actions · **Slice catalog** = scope/sizing/deps. Conflict → flag in the tracker, never silently pick.
2. **`docs/01-product-spec/_data-model.md`** = schema verbatim (tables, fields, enum literals).
3. **`docs/04-design-system/STYLE-KIT.md`** = the only source of tokens/colors/spacing/components. No raw hex/px where a token exists. Missing token → **stop-and-report**, never mint.
4. **Capability register** = the only source of surfaces. No capability → no screen.
5. Ambiguity/missing/founder-or-legal-owned copy → **STOP and report**. No guessing, no filling gaps.

## Non-negotiable architecture rules

- **Never write a legacy `forum*` table** (00-TRANSITION: RESET + strangler; legacy tables are read-only transitional, dropped in `P7-CLEANUP`).
- **`apps/admin` owns `/admin/*`** on port 3001 (forum redirects `/admin` there). `apps/{seller,marketplace}` stay parked placeholders.
- `convex/schema.ts`, `convex/crons.ts`, shared registries: **one integration pass per phase** — no parallel edits.
- Screens must match their §11 component specs; built components already matching are the reference standard.
- **Extend, don't rebuild:** `/feed`, `packages/auth-ui` modal, `/discussions/[slug]` are verified reference implementations.

## Definition of done (a slice is done only when ALL hold)

1. Every quoted acceptance criterion in the catalog entry is met (cite them in the PR/commit).
2. `pnpm typecheck` · `pnpm lint` (0 errors) · `pnpm test:run` (279+ passing, nothing skipped) — all green.
3. `node scripts/cap-coverage.mjs` still reports **572/572**.
4. Backend changes pushed: `npx convex dev --once` (deployment `watchful-chameleon-570`); seeds run if the slice ships one (`npx convex run <module>:<fn>`).
5. [[Progress Tracker]] row flipped to ✅ with date + commit hash; `CHANGELOG.md` [Unreleased] gets a line.
6. Any contract-vs-catalog conflict or new ambiguity → recorded as a ⚠ note on the slice row (and in `docs/06-open-items/` if it's a real decision).

## Verification environment

- Dev DB: Convex deployment `watchful-chameleon-570` (already authenticated on the founder Mac; `npx convex login` elsewhere).
- Run: `pnpm dev` → http://localhost:3000 (`/` → `/feed`). `pnpm dev:admin` → http://localhost:3001 (`/` → `/admin`).
- Seeded already: forum demo content, categories, config registry, 4 legal docs (v1 published), platform bootstrap.
- Note for CI later: `pnpm build` currently needs `NEXT_PUBLIC_CONVEX_URL` at build time (admin pages prerender without the `isConvexConfigured()` guard) — fix or provide env before enabling CI.

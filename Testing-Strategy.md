# Testing Strategy — CE-MVP

> Created 2026-09-13 from the test-type/tool audit. Live status of every layer is tracked in the table below — update the **Status** column as tooling lands, not in commit messages.
> Baseline at creation: only Vitest (forum app, 63 files / ~900 tests), typecheck, lint, cap-coverage, and `next build` in CI. Zero tests in `convex/`, no E2E, no a11y/perf/security tooling.

## Test matrix (stack: pnpm monorepo · Next.js 16 forum app · React 19 · Convex backend · Vercel · GitHub Actions)

| # | Test type | Covers in this stack | Widely-used tool (lead pick) | Status |
|---|---|---|---|---|
| 1 | Static / type-level | Type errors monorepo-wide, lint | `tsc --noEmit`, ESLint 9 + `eslint-config-next` | ✅ In CI |
| 2 | Unit — frontend | Pure logic: formatters, guards, `isConvexConfigured()`, zustand stores | **Vitest** | ✅ In CI |
| 3 | Component | React 19 components: feed cards, auth modal, admin panels | **Vitest + React Testing Library + jest-dom + user-event** | ✅ In CI |
| 4 | Unit — Convex backend | Pure helpers in `convex/lib`, validators, ranking/eligibility math | **Vitest run from repo root targeting `convex/`** | ✅ Landed 2026-09-13 — 54 tests over handle/hash/classifier/glm/urlGuards in `tests/convex/`, `pnpm test:convex` |
| 5 | Integration — backend | Convex mutations/queries vs a **dedicated testing deployment**, auth context, rate-limiter behavior | **convex-test** (in-memory; same index semantics as the real backend) + local backend (`convex dev --dev-deployment local`) for push verification | ✅ Landed 2026-09-13 (`e16eae8`) — 7 tests over waitlist.join (incl. real rate-limiter component) + categories.listActive; never test against dev `watchful-chameleon-570` |
| 6 | End-to-end (browser) | Sign-up, `/new-post` TipTap flow, submit → H-SAFE hold → qualify, admin queue actions | **Playwright** (Cypress = alternative; Playwright wins: multi-tab for auth popup, 3 engines, CI parallelism) | ✅ Landed 2026-09-13 (`10fece9`) — config + 3 smoke journeys green, `pnpm test:e2e` |
| 7 | Accessibility | Radix UI keyboard traps, modal focus, contrast vs STYLE-KIT tokens | **axe-core** — `vitest-axe` (components) + `@axe-core/playwright` (E2E) | 🟡 First component rules live 2026-09-13 (ModeToggle axe suite); Radix components next |
| 8 | Visual regression | STYLE-KIT §11.1–§11.26 component specs staying pixel-true | **Storybook + Chromatic**; lighter: Playwright screenshot assertions | ⚪ Deferred (post-MVP) |
| 9 | Performance / load | Feed RSC+ISR timings, lazy TipTap chunk, rate-limiter under burst | **Lighthouse CI** (Vercel previews), `@next/bundle-analyzer`, **k6** for bursts | ⚪ Deferred |
| 10 | Security / supply chain | Dependency CVEs, secret leaks | **Dependabot** + `pnpm audit` in CI (CodeQL optional; Snyk = paid alt); `gitleaks` for secrets | ✅ CI gate live 2026-09-13: `pnpm audit --prod --audit-level high` (prod tree clean after next@16.3.3 + @auth/core@0.41.3 + @convex-dev/auth@0.0.95); dev-only advisories tracked via Dependabot |
| 11 | Smoke / post-deploy | Prod `/feed` renders after Vercel + Convex pushes | Tiny **Playwright smoke suite** post-deploy + uptime monitor (Better Stack / UptimeRobot); PostHog RUM once key lands | 🔴 Gap |

## Priority order (ratified 2026-09-13)

1. **Playwright E2E** — highest value: the P4 exit-gate E2E is specced and waiting; one tool also covers smoke (#11) and can carry axe (#7).
2. **Vitest extended to `convex/lib` pure logic** — zero new tooling, puts ranking/eligibility/rate-limit math under test.
3. **Convex integration tests against a dedicated testing deployment** — before qualify/editorial pipeline goes live.
4. **Dependabot + `pnpm audit` in CI** — ~15 lines of YAML.
5. Storybook/Chromatic, k6, Lighthouse CI — post-launch unless a live complaint demands them.

## Standing fence (do not silently assume)

Any E2E or integration suite exercising the **editorial/qualify pipeline end-to-end cannot pass until the founder-owned GLM + moderation-classifier keys land** (deferred 2026-09-06, see Founder-Review-Queue). Write those tests now and quarantine them behind an env flag (e.g. `E2E_PIPELINE_ENABLED`) so they activate the day the keys arrive.

## Commands (repo root)

| Command | Runs |
|---|---|
| `pnpm typecheck` / `pnpm lint` | tsc / ESLint (forum) |
| `pnpm test:run` | Vitest unit + component suite |
| `pnpm test:e2e` | Playwright E2E (starts `pnpm dev` itself via webServer) |
| `node scripts/cap-coverage.mjs` | Capability gate — expect 572/572 |
| `pnpm build` | Production build (Turbopack) |

# Development Roadmap

The build is organized as **132 slices across 7 phases**, defined in [`docs/03-slices/`](https://github.com/contactcreateconomy/CE-MVP/tree/001-phase4/docs/03-slices). Waves (in contracts) are *spec* order; **phases are build order** (audit Part D). Every slice is ≤2 days, cites CAP-IDs, its contract, dependencies, files, and verbatim acceptance criteria.

## Phase overview

| Phase | Track | Slices | Status |
|---|---|---|---|
| P1 | Schema + platform spine | 11 | ✅ complete |
| P2 | Identity + entry | 8 | ✅ complete |
| P3 | Admin shell + shared components | 11 | ✅ complete |
| P4 | Content core (post system, tools, qualification, ingestion, editorial) | 15 | ✅ **code complete** (`P4-01`…`15`, 2026-09-05) — exit-gate E2E pending (G3+G4) |
| P5 | People (discussions, profiles, personas) | 12 | ⬜ |
| P6 | Distribution + money (feed, search, resources, storefront) | 18 | ⬜ |
| P7A | AdminCore (admin home, support, wiki, readiness) | 11 | ⬜ |
| P7E | Economy & Trust (signals, ladder, moderation) | 18 | ⬜ |
| P7G | Growth (SEO, empty-states, retention) | 6 | ⬜ |
| P7O | Ops (analytics, reliability, UTM/SEO, cleanup) | 10 | ⬜ |
| P7T | Trust (notifications, appeals, legal intake, CMP) | 13 | ⬜ |

*(Header counts sum to 133 because P1-01 is split into 01a/01b — the canonical total is **132 slices*.)*

## Build order & parallelism

- **Phases are sequential (P4 → P5 → P6 → P7); slices within a phase follow their dependency graphs** (each phase page lists the order and what can go parallel).
- Phase 7 tracks (A/E/G/O/T) are **sub-batches with cross-track dependencies** — follow each page's dep notes; several E↔T slices pair up (e.g. P7E-16 appeals ↔ P7T-04 submit).
- **Shared-file serialization:** `convex/schema.ts`, `convex/crons.ts`, and shared registries merge through one integration pass per phase — never parallel-edit them.

## Gates (do these before/between the work)

| # | Gate | Blocks | Status |
|---|---|---|---|
| G1 | Founder bootstrap: create `roleAssignments` admin row + verify ([docs/FOUNDER-BOOTSTRAP.md](https://github.com/contactcreateconomy/CE-MVP/blob/001-phase4/docs/FOUNDER-BOOTSTRAP.md)) | auth cutover, testing any `/admin` surface incl. editorial console | 🔶 **row granted + verified via CLI (2026-09-05, CAP-007 grantFounder)** — founder browser sign-in check remains |
| G2 | `pnpm add @convex-dev/rate-limiter` + wire into mutation ctx ([DEV-HANDOFF #3](https://github.com/contactcreateconomy/CE-MVP/blob/001-phase4/docs/DEV-HANDOFF.md)) | rate-limit enforcement (CAP-020 keys exist but don't bind) | ✅ **closed 2026-09-05** — v0.3.2 installed + wired in P4 Step 0; CAP-015 email gate enforced live |
| G3 | `MODERATION_CLASSIFIER_API_KEY` (H-SAFE classifier) | **entire content pipeline** once forge is live (fail-closed hold) | ⏸ **founder deferred 2026-09-06** — build continues; P4 E2E runs when keys land |
| G4 | `GLM_API_KEY` (+ optional `GLM_API_BASE`/`GLM_MODEL`) | claims.extract + soft scores + forge drafting (all fail closed) | ⏸ **founder deferred 2026-09-06** — build continues; P4 E2E runs when keys land |
| G5 | **A10 evidence/diff panel founder sign-off** (wave-4-editorial NEEDS HUMAN REVIEW; interaction defined by DECISIONS-LOCKED #10 two-pane) | final polish of editorial console UI (P4-09 built core; P4-10 decision surfaces) | ✅ **closed 2026-09-05** — founder approved proceeding with A10 **v1** at P4-10 |
| G6 | Twilio Verify (package + `TWILIO_*` env) | P5-02 comment eligibility (CAP-141 mobile verify) | ⬜ at P5 start |
| G7 | PostHog (`posthog-js` + keys) | P7T-13 CMP consent gate | ⬜ at P7 |
| G8 | Email provider (Resend/SendGrid + `EMAIL_FROM`) | magic-link in production only (dev logs token) | ⬜ pre-launch |

**Pre-launch only (never block build):** lawyer review of the 4 legal docs; ranking calibration review (Readiness Category 8) — both gate `signup.mode=open` only.

**Open product decisions (non-blocking, don't assume):** E1, F-34, F-36, F-38 + FUTURE-* rows in `docs/06-open-items/OPEN-DECISIONS.md`.

## Phase exit gates (quoted in each phase page)

- **P4:** "a sourced article passes the deterministic gate, operator approves claim-by-claim, publishes with affiliate injection capped"
- **P5:** "persona comment passes review queue; comment gate enforces verify+consent"
- **P6:** "BUY click passes `validationState=approved_locked` at-route on both branches"
- **P7A/G:** per-track gates on their pages (readiness `overall===ready` gating `signup.mode=open`; indexability only via `assertIndexable`)

## What's next, concretely

1. **Phase 5 build underway** (P5-01 → P5-05 early → P5-02 … per the Phase-5 page). G6 Twilio before P5-02's mobile-verify write path — flag when reached.
2. When **G3 + G4** keys land (founder-deferred 2026-09-06): run the **P4 exit-gate E2E** (full pipeline: source → … → publish → `/discussions/[slug]` renders all 8 types, noindex), then the P5 exit-gate E2E.
3. Founder browser sign-in check on `/admin` (P2-AUTH-CUTOVER condition 2). Persona fences deferred from P4 land at P5-08/09 (CAP-048 regen, CAP-047/051 fan-out).

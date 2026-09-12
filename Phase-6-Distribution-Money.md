# Phase 6 — Distribution & Money (in progress)

Feed system, search, resource store, seller storefront + affiliate. Catalog: `docs/03-slices/SLICE-CATALOG-PHASE6.md`.

**Exit gate (quoted):** *"BUY click passes `validationState=approved_locked` at-route on both branches; interim tier renders distinct (A13)."* Tests: in-app `/go` without prior CAP-247 rejects non-approved_locked; off-platform `/go` rejects and never auto-redirects; dead-link ≠ gate-fail ≠ proceed; CAP-525 two-field write never reads as `network_verified`.

## Slice status

| Slice | Title | Depends on | Status |
|---|---|---|---|
| P6-01 | M9 distribution schema | P4-01, P5-01 | ✅ 2026-09-06 `fbae2af` |
| P6-02 | M9 system writers: crons + projections + hero | P6-01, P1-04, P5-04, P4-08 | ✅ 2026-09-06 `7ba31b0` |
| P6-03 | /feed + / (authed): four sorts, session controls | P6-01/02, P2-06, P5-03, P4-13 (consume `posts.listByType`) | ✅ 2026-09-06 `535cabb` |
| P6-04 | /admin/curation: hero/featured/emergency-pull | P6-01, P3-01/03/04/06, P1-06 | ✅ 2026-09-06 `185782d` |
| P6-05 | /search keyword | P4-01/04, P1-01a, P1-07 | ✅ 2026-09-06 `185782d` |
| P6-06 | M10 resource-store schema | P1-01a, P1-03, P4-01 | ✅ 2026-09-06 `22f4f92` |
| P6-07 | /resources library + acquire/quota + ledger call-site | P6-06, P5-05, P2-03, P1-05 | ✅ 2026-09-06 `391b8e2` |
| P6-08 | /resources/[slug]/view sandboxed PDF (INV-6) | P6-06/07, P1-05 | ✅ 2026-09-06 `33df595` |
| P6-09 | /contribute (dormant + gated full spec) | P6-06, P3-06, P1-05 | ✅ 2026-09-06 `33df595` |
| P6-10 | /admin/resources review pipeline + forge | P6-06/09, P3-01/04/05, P4-07/09, P1-06 | ✅ 2026-09-06 `949af31` |
| P6-11 | /admin/resources publish/lifecycle/takedown/kill-gate | P6-10, P3-01, P1-03 | ✅ 2026-09-06 `949af31` |
| P6-12 | M11 storefront schema + auto-create + seeders | P1-01a, P2-02, P4-04, P5-01 | ✅ 2026-09-06 `a9d6900` |
| P6-13 | /sell/apply eligibility + application | P6-12, P5-05/06, P1-06 | ✅ 2026-09-06 `8a6fc1b` |
| P6-14 | /admin/store validation (request → inspect → lock) | P6-12/13, P3-01/04/05, P1-10, P1-06 | ✅ 2026-09-06 `70af875` |
| P6-15 | /admin/store enforcement (pause/strike/breaker/pull/revoke) | P6-14, P3-01, P1-03 | ✅ 2026-09-06 `94602b4` |
| P6-16 | /sell dashboard: products/analytics/evidence (A13 fenced) | P6-12/13/14, P3-04 | ✅ 2026-09-06 `94602b4` — **backend only; the dashboard UI was missing and BUILT 2026-09-12 `94ec599`** (docs-vs-code audit) |
| P6-17 | /go/[linkId] BUY interstitial — **the money-path slice** | P6-12, P6-14, P1-07, P1-06 | ✅ 2026-09-06 `94602b4` |
| P6-18 | Public storefront + product detail + shadow-post discussion | P6-12/14/16/17, P5-02, P5-07, P3-05 | ✅ 2026-09-06 `c7b38d1` |

## Order & parallelization

- **P6-01 → P6-02 → P6-03** (feed core) · **P6-06 → 07 → 08** and **P6-12 → 13 → 14 → {15, 16, 17} → 18** are two independent chains that can interleave · P6-04, P6-05, P6-09→10→11 slot in anywhere after their deps.

## Notes

- **P6-17 is the money path:** gate at the route on BOTH branches; `storefrontLinks` has **no `status` field** (`validationState`); CAP-572 SubID dictionary must be non-empty or BUY fail-closes.
- P6-03 **consumes** `posts.listByType` (CAP-091) from P4-13 — never re-implement in feed.
- Founder/legal-owned copy (e.g. `/go` interstitial strings) → stop-and-report, don't draft.
- A13 verified/unverified badge stays fenced per DESIGN-SYSTEM-OPEN-ITEMS.

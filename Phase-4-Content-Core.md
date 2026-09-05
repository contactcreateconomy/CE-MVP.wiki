# Phase 4 — Content Core (code complete — exit-gate E2E pending)

Post system, tool registry, qualification rulebook, ingestion/claims pipeline, forge + editorial console. Catalog: `docs/03-slices/SLICE-CATALOG-PHASE4.md`.

**Status: ALL 15 SLICES CODE-COMPLETE (2026-09-05).** Remaining: the exit-gate E2E run — needs **G3 `GLM_API_KEY`** + **G4 `MODERATION_CLASSIFIER_API_KEY`** (G1 executed 2026-09-05; founder browser sign-in check still pending).

**Exit gate (quoted):** *"a sourced article passes the deterministic gate, operator approves claim-by-claim, publishes with affiliate injection capped."* Concretely: source poll → extract → cluster → forge → qualify (live) → claim-by-claim confirm → approve (fail-closed) → inventory-verified inject → schedule → publish with CAP-046 re-run + CAP-057 cap ≤2/post + ≤1/tool. Addendum: `/p/[slug]` (build as **`/discussions/[slug]`**) renders all 8 types via CAP-090 with Wave-2 noindex; mechanic writes exist for debate/list/help/showcase.

## Slice status

| Slice | Title | Depends on | Status |
|---|---|---|---|
| P4-01 | M4 post spine schema (posts + 8 extensions + postTypeConfig + postRevisions + postTags) | — | ✅ 2026-09-05 |
| P4-02 | posts.create / update + R-URL + draft save (+ My Drafts) | P4-01 | ✅ |
| P4-03 | Tags: taxonomy exposure + member tag set/edit | P4-01 | ✅ |
| P4-04 | Tools: registry backend + /tools + /tools/[slug] | P4-01 | ✅ |
| P4-05 | Tool ratings: submit/update/withdraw + R-AGG + auto-flag | P4-04 | ✅ |
| P4-06 | M3 rulebook schema + CAP-536 seed + /admin/rulebook | P4-01 | ✅ |
| P4-07 | M3 qualify orchestrator + live/replay split | P4-06 | ✅ |
| P4-08 | Ingestion: sources console + pollers + claims.extract + cluster.build | P4-07 | ✅ *(push-fixed 2026-09-05: runtime split pollers/pollersData)* |
| P4-09 | Forge: forge.draft + citations + editorial workspace core | P4-08 | ✅ |
| **P4-10** | **Editorial decisions: approve / reject / schedule + regen** | P4-09, P3-06, P1-06 | ✅ 2026-09-05 `a305279` |
| P4-11 | Publish: candidate.publish + re-run checks + persona density + social | P4-10, P4-02, P4-04 | ✅ 2026-09-05 `201a8e7` |
| P4-12 | Affiliate-inventory console + inject/remove | P3-01/04, P1-06 (**not** P4-11 — but must land before inject resolves links) | ✅ 2026-09-05 `385550d` |
| P4-13 | Post-detail base render + type index + SEO SSR | P4-01/02/03/04 | ✅ 2026-09-05 `f51228b` |
| P4-14 | Post-detail mechanics: debate + list | P4-13, P2-03, P1-09 | ✅ 2026-09-05 `ee084a4` |
| P4-15 | Post-detail mechanics: Help accept/reopen + Showcase URL | P4-13 | ✅ 2026-09-05 `ee084a4` |

## Order & parallelization

1. P4-10 → 2. P4-11 (sequential pair) · 3. P4-12 (independent — can go any time after P3; **inventory before inject resolves**) · 4. P4-13 → then 5. P4-14 ∥ P4-15.

## Slice notes (the traps)

- **P4-10:** CAP-054 writes **no** auditLog (register-verbatim, flagged OQ2) — don't silently add. CAP-042 GLM ≤3 attempts/candidate with exhausted state. Persona approve/reject/schedule is **Phase 5** (E4) — not here. ⚠ Gate G5: A10 panel founder sign-off before finalizing decision surfaces.
- **P4-11:** CAP-057 affiliate cap (≤2/post, ≤1/tool) is enforced **inside the publish transaction** — the enforcement point, not a reference. Publish-gate failure outcome is register-unnamed (OQ5): candidate stays `scheduled` + alert on queue — flagged, don't invent. CAP-047/051 (persona comments + SEO) fan out **at publish**.
- **P4-12:** injection-time active-status verification (relationship AND link active, E1/E2 stamps); CTA is structured with `rel="sponsored nofollow noopener"`, never prose; soft-deactivate cascades downward; cross-slice test: inject 3 → publish must reject.
- **P4-13:** **route trap** — build `/discussions/[slug]`, not `/p/[slug]`. Compare = live-compute from tools aggregates, **no numeric scores stored** in postCompares. noindex in Wave 2 (CAP-107); indexable flip only pairs with P7G-01/P7T-11 (FATAL-M17-01). Anonymous live mechanics = stop-and-report (OQ#3).
- **P4-14:** persona/editorial debate votes excluded from tallies; `static_creator` → author-only edits; vote-toggle suppression in static_creator unstated (OQ#7) — don't invent.
- **P4-15:** showcase URL submit — **NO preview fetch** (SSRF discipline differs from P1-10); fail-closed if `showcase.allowedDomains` missing. P7E-13 must stop fixturing these writers once landed.

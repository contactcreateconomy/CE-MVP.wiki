# Phase 5 — People (code complete — exit-gate E2E pending)

Discussion engine (MIN+MAX), profiles/settings, AI personas. Catalog: `docs/03-slices/SLICE-CATALOG-PHASE5.md`. **Work branch: `002-phase5`.**

**Status: ALL 12 SLICES CODE-COMPLETE (2026-09-06).** Remaining: the exit-gate E2E — needs **G3 `GLM_API_KEY`** (persona generation chain is fail-closed without it) + **G6 Twilio env** (member-comment verify half). Both founder-deferred.

**Exit gate (quoted):** *"persona comment passes review queue; comment gate enforces verify+consent."* Concretely: persona draft survives hard-kill → operator approves → comment publishes AI-badged, rank-excluded; member comment passes email+mobile-verify + consent with no profile gate; genome edit invalidates the compiled prompt same-transaction. **All three clauses are built and unit-verified** — the live run waits on the keys.

## Slice status

| Slice | Title | Depends on | Status |
|---|---|---|---|
| P5-01 | M6 discussion spine schema (comments, reactions/saves/signals, scores, read states) | P4-01, P4-13, P1-03 | ✅ 2026-09-06 `75f43a0` |
| P5-02 | comments.create + eligibility gates + moderation pass | P5-01, P4-13, P4-15, P2-03, P1-03, P4-02 | ✅ 2026-09-06 `1f1d90b` |
| P5-03 | Comment reads + reactions + saves + signals + read-state | P5-01, P5-02, P4-13, P2-03, P5-05 | ✅ 2026-09-06 `e2e841f` |
| P5-04 | M6 rank recompute + decay + inference tick | P5-01, P1-04 | ✅ 2026-09-06 `d33c4b5` |
| P5-05 | M7 profile schema + /setup + interests + activityLedger | P1-01a/b, P5-02, P1-08 | ✅ 2026-09-06 `a6e2ee3` |
| P5-06 | /settings/profile writes + erasure + badges | P5-05, P5-04, P1-06 | ✅ 2026-09-06 `ab49e67` |
| P5-07 | /users/[handle] base tabs + handle reserve | P5-05, P4-05, P2-01/02 | ✅ 2026-09-06 `af0fefb` |
| P5-08 | M8 persona spine schema + generation/evaluation chain | P4-01, P5-01, P1-04, P1-05 | ✅ 2026-09-06 `bad9b5c` |
| P5-09 | Persona public surfaces: /personas + profile | P5-08, P2-03, P5-02 | ✅ 2026-09-06 `fb3deab` |
| P5-10 | Persona lifecycle console + crons | P5-08, P5-09, P3-01/04/05, P1-06 | ✅ 2026-09-06 `c1b947d` |
| P5-11 | Persona comment review queue | P5-08, P5-02, P5-05, P3-05, P3-06 | ✅ 2026-09-06 `05e8426` |
| P5-12 | Genome config back-door + rollback + INVALIDATION | P5-08, P3-01, P1-06 | ✅ 2026-09-06 `6868ed0` |

## Order & parallelization

- **P5-01 first** (everything needs it). Then **P5-05 early** (P5-03/P5-06/P5-07 depend on it) and **P5-08 early** (persona chain P5-09/10/11/12).
- P5-02 → P5-03 sequential. P5-04 independent after P5-01. P5-12 can parallel the persona UI slices.
- **Route:** `/u/[handle]` builds as `/users/[handle]` (live name is canonical).

## Notes

- **Gate G6:** P5-02 comment eligibility needs Twilio Verify (CAP-141 mobile) — install + env before starting P5.
- P5-02 also clears the P4-15 Help acceptedCommentId writer (CAP-122 same-tx).
- Persona comments always AI-badged, rank-excluded; P5-11 publishes via M6 rules (CAP-173).
- P5-12 genome edits invalidate compiled prompts in the same transaction (exit-gate clause).

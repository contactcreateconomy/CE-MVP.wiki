# Progress Tracker

**The single source of truth for what's done.** Update after every slice (rules in [[Working Agreements]] §Definition-of-done). Status: ✅ done (date) · 🔧 in progress (who/session) · 🔜 next up (≤3) · ⬜ todo · ⛔ blocked (say why).

## Snapshot

| | |
|---|---|
| **Done** | P1 (11/11) · P2 (8/8) · P3 (11/11) · P4 code complete (P4-01…15) · **P5: 01/02/04/05 done (4/12)** |
| **Remaining** | P4: E2E only (keys deferred) · P5: 8 · P6: 18 · P7: 58 → **84 slices** |
| **Backend** | live on `watchful-chameleon-570` since 2026-09-05 (see repo CHANGELOG) |
| **Branch** | `002-phase5` (P5 work; `001-phase4` holds P4; PR target: `001-default`) |
| **Last commit** | `ab49e67` — P5-06 settings/erasure/badges (2026-09-06) |

## Next up queue (pick top-most whose deps are ✅)

1. 🔜 **P5-07 /users/[handle] base tabs + handle reserve** (deps ✅ — CAP-526/527/528/550).
2. 🔜 **P5-08 M8 persona spine schema + generation/evaluation chain** (the persona track: 08→09→10/11/12).
3. ⏸ **P4 exit-gate E2E** — founder deferred G3 `GLM_API_KEY` + G4 `MODERATION_CLASSIFIER_API_KEY` (2026-09-06); runs when keys land. **G6 Twilio env** activates CAP-551 mobile verify — code live, fail-closed until set.

## Log (newest first)

| Date | Slice / event | Commit | Notes |
|---|---|---|---|
| 2026-09-06 | ✅ **P5-06 settings/profile + erasure + badges** — the nine-mutation M7 write surface: setAttribute (consent-gated per field, OQ2 mapping flagged), socials add/verify-stub(CAP-147 Phase-3)/revoke (soft-delete), consentWithdraw → CAP-151 cascade same-tx, detachAttribute (non-value-bearing audit prev), CAP-150 per-field badges (Recognition-only), CAP-157 reaccept, CAP-552 privacy toggles (users fields, not consent records). /settings/profile screen live (confirm-gated erase + cascade disclosure + reacceptance overlay). | `ab49e67` | +16 tests (399) |
| 2026-09-06 | ✅ **P5-03 comment reads + reactions + thread UI** — six sorts w/ cursor-freeze (top=engagement blend + qa accepted-pin — flagged interpretations), persona INV-6 exclusion, fail-closed display, CAP-124 getThread (overlay + MAX-empty), valuable/negative (never-lowers-Best, PRIVATE reasons, routing), saves, signals, read-state (+progress first-read), CAP-570 upvote_given/save_added, **CanonicalThread live on /discussions/[slug]** (P4-13 placeholder retired). **B1 RESOLVED (founder, per recommendation): member posts auto-publish on classifier pass** — struck in Founder-Review-Queue. | `e2e841f` | +19 tests (383) |
| 2026-09-06 | ✅ **P5-04 rank/decay/inference crons** — CAP-129 clear-first leased batches (overlap-idempotent), Bayesian bestScore (one numerator, trust-weighted, category-prior v1 = global — flagged), CAP-130 liveScore-only decay tick, CAP-145 inference batch (≥3 events/≥2 day-proxy sessions — flagged, prohibited-list fail-closed, manifest provenance, supersede-not-mutate). DECISIONS-LOCKED #11: rank.* config rows tagged calibration_pending.v1. Crons live (1m recompute — 3s unattainable on Convex, flagged; 5m decay; daily inference) + jobCatalog rows. | `d33c4b5` | +10 tests (364) |
| 2026-09-06 | ✅ **P5-02 comments + eligibility + composer gates** — CAP-141 comment path (email+mobile+standing, NO profile gate), CAP-140 post path (draft-preserve + missing decisions + append-only events), comments.create/edit/softDelete (INV-1/INV-2, CAP-321 auto-gate fail-closed on G4-deferred classifier, postHelps same-tx clear, CAP-570 Journal appends, rawEvents seeded), composer gates CAP-152 (10/h flagged default) /153/154 + moderationCases, **CAP-551 Twilio Verify live but fail-closed on G6 env**. Fences: F-34 redirect at composer cutover; near-dup/nonsense mechanics unnamed; user posts stay `ready` (surfacing = P6 feed). | `1f1d90b` | +15 tests (354) |
| 2026-09-06 | ✅ **P5-05 M7 profile + /setup + activityLedger** — 10 tables (profiles/attrs/interests/inferences/social/consent/taxonomy/completion/eligibility/activityLedger); CAP-570 `activity.append` same-mutation helper (fail-closed on untagged meta — public-Journey PII guard); `profile.upsertBasic` six-item set, `interests.select/remove`, `profile.consentRecord` (ON/OFF/ON/ON defaults); /setup screen; interestTaxonomy registry-derived seeder (8 post-types + 5 topics, live-seeded). CAP-551 OTP fenced on G6 Twilio. Fences: OQ1 auto-fill best-effort, OQ3 rules-version pinned constants, OQ7 no re-lock on last-interest removal, trustHistory→Phase 7. | `a6e2ee3` | +15 tests (339) |
| 2026-09-06 | ✅ **P5-01 M6 discussion spine schema** — 9 tables (comments w/ INV-1 depth + tombstone, commentReactions DEC-M6-REACTIONS + private reason, commentSaves, commentContextSignals, commentScores + indexed dirty-flag queue, threadStats INV-6, threadReadStates, userReadingProgress, threadPluginConfig) + sort-mode indexes; postHelps.acceptedCommentId tightened to comments FK (CAP-122 representable). commentRankSnapshots + MAX tables deferred-with-flag (Phase-7 owners). Branch moved to `002-phase5`. | `75f43a0` | +9 tests (324) |
| 2026-09-05 | **Branch renamed `001-default` → `001-phase4` + AGENTS.md post-P4 status refresh** — status snapshot now records: Phases 1–4 code-complete, 315 tests, live dev deployment active, G1 executed; blocked list narrowed to GLM + classifier keys; Turbopack-restart and `convex run` colon-form gotchas documented. | `05e448b` | PR target stays `001-default` |
| 2026-09-05 | **`/admin` crash fixed for signed-out visitors** — two layers: `getWidgetCatalog` now degrades to `[]` for anonymous/non-staff (Convex `useQuery` rethrows — `?? []` can't catch), and the admin layout gates on `useConvexAuth` (loading spinner → sign-in prompt → empty-catalog state) with hooks kept in rules-of-hooks order. Root cause also included a stale Turbopack dev-server graph (restart fixed). | `6ca5590` | verified live: /admin → 200, 315/315 tests, lint 0 |
| 2026-09-05 | **G1 founder bootstrap executed** — CAP-007 grantFounder built + run (administrator/global/active for the founder; idempotent + email-guard verified live); assertAdminPermission confirmed roleAssignments-only; SETUP.md rollback documented. Founder browser sign-in check remains (P2-AUTH-CUTOVER condition 2). | `c8e052f` | — |
| 2026-09-05 | ✅ **P4-14 + P4-15 post-detail mechanics** — debate cast/change (atomic), list add/vote/remove, help accept/reopen, showcase URL admission (CAP-100 full check + fail-closed allowlist). **PHASE 4 CODE COMPLETE** — only the exit-gate E2E remains (G1 + GLM/classifier keys). | `ee084a4` | +8 tests (315) |
| 2026-09-05 | ✅ **P4-13 post-detail render** — getDetail/listByType/softDelete, CAP-092 live compare, CAP-049 structured CTAs, strangler route (postSeoMeta-first on /discussions/[slug]), Wave-2 noindex, publish writes postSeoMeta (CAP-051 base). | `f51228b` | +6 tests (307) |
| 2026-09-05 | ✅ **P4-12 affiliate inventory** — 3-entity schema + administrator console (parent-gated CRUD, CAP-545 soft cascade) + CAP-049/050 inject/remove on the editorial surface with injection-time active verification + CAP-057 boundary. Widget catalog: 4 consoles. | `385550d` | +7 tests (301) |
| 2026-09-05 | ✅ **P4-11 publish** — transactional candidate.publish (posts+postNews+revisions+embeddings+links), CAP-046 URL+staleness re-run, CAP-057 cap at the binding point, OQ5 failure outcome (stays scheduled + queue alert), scheduler arming + 5m sweeper cron, social derivatives (export-only). | `201a8e7` | +9 tests (294) |
| 2026-09-05 | ✅ **P4-10 editorial decisions** — approve (fail-closed CAP-040/041/542), reject (CAP-044 retained reason), schedule (CAP-054 fire-time, register-faithful no-audit), regen (CAP-042 ≤3 attempts + exhausted). Decision bar live on /admin/editorial. persona.regenComment fenced to P5. | `a305279` | +6 tests (285) |
| 2026-09-05 | **P4 Step 0 foundation** (validation + fixes): postTypeConfig seeded (R-TYP blocker cleared, 8 active types live), editorial queries role-gated, posts.ts URL/extension defects fixed, rate-limiter component installed + CAP-015 email gate enforced live (**G2 CLOSED**), rulebook seeded. P4-10 unblocked; G1 still needed for UI verification. | `pending` | see CHANGELOG |
| 2026-09-05 | **P1–P3 audit**: live-verified exit gates (fail-closed admission, sealed/unregistered key rejection, seed idempotency, E5 gate); fixed 2 runtime-breaking bugs (eventCatalog never seeded → waitlist.join/finalizeBootstrap would fail; rawEvents missing required isAiPersona) + 1 logic bug (casUpdate bypassed the signup.mode E5 readiness gate); widget catalog seeded (DEV-HANDOFF #5). P3 identity-gated checks still need G1. | `pending` | see CHANGELOG |
| 2026-09-05 | Repo bootstrapped: git clean (127MB→1.5MB), docs+LICENSE+CI(→removed per founder), Convex dev deployment connected, 6 push-blocker bugs fixed, lint 0 errors, 279/279 tests | `4ed7401`, `a789af2` | CHANGELOG has full detail |
| 2026-09-05 | ✅ P1–P3 + P4-01…09 (pre-existing from PRD engagement; verified: typecheck/lint/tests) | pre-repo | per PROJECT-STATUS.md |

## Per-phase slice status

Maintained on the phase pages — see sidebar. This page keeps only the summary, the next-up queue, and the log.

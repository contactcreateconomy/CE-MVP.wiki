# Founder Review Queue

**Everything that needs founder action, decision, or final-validation review — consolidated across all phases.** Created 2026-09-06. Items are grouped by when they matter. Nothing here silently blocks the build; each is flagged in the owning commit + CHANGELOG too.

---

## A. Founder actions that unblock validation (do in one sitting, ~30 min)

| # | Item | What it unblocks | Status |
|---|---|---|---|
| A1 | **G6 Twilio env**: `TWILIO_ACCOUNT_SID` + `TWILIO_AUTH_TOKEN` + `TWILIO_VERIFY_SERVICE_SID` (`npx convex env set …`) | Mobile verify (CAP-551) → **every member write path becomes testable live** (comments, reactions, posting). Code is live + fail-closed until set. | ⏸ deferred with G3/G4 |
| A2 | **G4 classifier**: `MODERATION_CLASSIFIER_API_KEY` (+ endpoint) | Auto-pass of clean member content (today every comment/post lands `pending` — held, by design). P4 + P5 exit-gate E2Es. | ⏸ deferred 2026-09-06 |
| A3 | **G3 GLM**: `GLM_API_KEY` (+ optional base/model) | claims.extract, forge drafting, qualify soft scores. P4 pipeline E2E. | ⏸ deferred 2026-09-06 |
| A4 | **G1 browser check**: sign in → open `http://localhost:3001/admin` → confirm it loads | Closes P2-AUTH-CUTOVER condition 2 (the last open condition). Console extracted to `apps/admin` 2026-09-15; forum `/admin` redirects to :3001. | 2 minutes, pending since 2026-09-05 |

After A1–A3 land: run the **P4 exit-gate E2E** (source → … → publish → renders all 8 types) and the **P5 exit-gate E2E** (persona comment through queue; member comment through verify+consent gates).

---

## B. Product decisions awaiting founder call

| # | Decision | Recommendation on file | Impact |
|---|---|---|---|
| B1 | **Member-post publish flow** ~~: canonical member posts land `lifecycleStatus=ready`…~~ | **RESOLVED 2026-09-06 (founder, per recommendation): auto-publish at create when the classifier passes** (published + passed + publishedAt same-tx; hold stays ready + case). Shipped in `e2e841f`. | ✅ closed |
| B2 | **/new-post composer cutover**: still writes legacy tables (strangler). Canonical gates (CAP-140/152/153/154) + F-34's →/setup redirect have no UI until cutover. | Cut over during P5-03 or P6 feed work. | Legacy tables are disposable demo data; the real composer must move eventually. |
| B3 | **A8 tiered-ladder visual sign-off** (design open item) | — | Blocks the ladder surface polish (Phase 7). |
| B4 | **A2 admin charts have no spec** | Founder must specify before admin analytics is built (Phase 7) | Flag-before-building rule. |
| B6 | **Private-profile rendering for non-self viewers (security scan item 18)**: `docs/02-contracts/wave-5/CONTRACT-5-u-handle-FINAL.md` (l.25,62) leaves it **unspecified**; search exclusion is a recorded open question. A server-side redaction (identity/bio/badges → opaque projection for non-self viewers of `profileVisibility: private`) already shipped in `11de97e` (stricter than the contract requires). | **KEEP the redaction** (privacy-safe default) unless the founder wants the contract's unspecified behavior back; do NOT invent further behavior. Round-2 scan queue: `docs/06-open-items/SECURITY-FIX-QUEUE-R2.md`. | Spec gap → product decision; no code action pending. |
| B5 | Open product decisions in `docs/06-open-items/OPEN-DECISIONS.md` (E1 BetaBanner, F-34 routing, F-36 waitlist surfaces, F-38 intervention inbox) + FUTURE-* rows | Non-blocking; discuss at final validation | Already tracked in the PRD. |

---

## C. Flagged defaults & deviations — review at final validation

*Each is deliberate, documented in code + CHANGELOG, and reversible via config or a small change.*

**Calibration-class (config-keyed, tagged `calibration_pending.v1` — Readiness Category 8 owns the real pass):**
1. Rank constants: `rank.best.priorWeight` (5), `rank.best.priorMean` (0.3), `rank.best.minCategorySamples` (10), `rank.live.halfLifeHours` (6).
2. `member.posts.perHour` = 10/h (CAP-152's N is register-unnamed).
3. Category-scoped Best prior: v1 uses the global prior for every category (per-category peer scans are the calibration pass).
4. Rank recompute cadence: register says ~3s; Convex crons floor is 1/min — runs every minute.

**Interpretation-class (contract OQs resolved best-effort, flagged):**
5. Inference "≥2 sessions" = distinct calendar days (rawEvents carry no authed session id; rule version baked into every row).
6. Comment-body 10,000-char bound = server input ceiling, not a product rule (body-length product rules are unspecified, contract OQ8).
7. Classifier-unavailable → `pending` hold; classifier-unsafe → `held` + case (M13 owns disposition; no auto-terminal reject from a flaky classifier).
8. Display-name auto-fill = member record → email local-part (OQ1).
9. Rules/age versions pinned `rules.v1`/`coppa.v1` constants (OQ3) — move to config tied to legal-doc versions when lawyer review finalizes.
10. Removing the last direct interest does NOT re-lock posting (OQ7 unstated → no invented re-lock).
11. `commentContextSignals.status` literals unnamed in bible → v.string() until CAP-137 (Phase 7).
12. Commenting on archived (tombstoned) posts is blocked (register-silent; replies preserved, not extendable).
13. interestTaxonomy tile set = registry-derived (8 post-types + 5 topics); founder curates later via CAP-389 admin-disable.
13a. **(P5)** Persona-engine flagged defaults — `persona.cadence.weeklyBudget` 10, activation trial 7d + ≤3 comments, revival threshold 25 + 5 votes/day rate, drift signal = rejection-rate proxy (style-embedding distance needs the embedding provider), template-scope genome invalidation is conservative-wide (no template→instance lineage field in the bible), persona memory embeddings content-only until the embedding provider lands, soft scores ride the single GLM seam (per-dimension decomposition deferred), `top` comment sort = engagement blend, `/personas/[id]` noindex posture (contract OQ). All registry-keyed or one-line reversible; review at final validation.

13b. **(P6)** Phase-6 flagged defaults — money/discovery constants all config-keyed: self-report sales weight **17** (CAP-525, strictly in open band (10,25)); circuit-breaker **N=3 / M=72h** (`store.circuitbreaker.*`); resource quota **5/day + 20/week** (CAP-215, user-local IANA timezone keys per DEC-S19); seller eligibility tier floor **t1**; member-post auto-publish-on-classifier-pass (B1 resolution, 2026-09-06). Interpretation-class: hero render 4–6 with ≥2/24h rotation cadence caps (cycle undefined — curation OQ2 → 24h window); `vibingFeatured.status` known literals + `pulled` only; card summaries frozen ≥15min; /search result cap 20 + queryLength-only logging; CAP-244 composer token format `[[product:<id>]]` is FE-invented (register names no format); product-detail URL segment = product id (no slug field in bible); Amazon interim-tier copy is generic keyed wording (sell OQ4 owns final); conflictDetect v1 = state-machine only (detection heuristics ride M12's Phase-7 graph; same-device ≠ confirmed); conflicted-review label surfaces via toolRatings→reviewConflicts (table has no tool key). All reversible; review at final validation.

13c. **(P7E)** 7-ECON flagged defaults — all config-keyed where numeric: award confidence = saturating volume/(volume+K), K=10 (betaBinomialLowerBound stand-in per CAP-280 — flagged); per-(actor,target) award cap 3/7d (CAP-274 number unnamed); attribution split 85/15 (quoted V1 positional); award-sight confidence/dedupe anchored per-outcome-event; s1 aging "8oh"=8h (contract OQ7 typo); strike-class durations 90/180/365d by class (OQ8 unnamed); appeal SLA 7 business days ≈ 7 calendar (v1); CAP-299 kept as `ensureDistribution` (name register-unnamed, economy OQ5); CAP-429 Founder-vs-Admin distinction rides the first-administrator identity (no founder marker in the bible — stop-and-report if a real flag is demanded); Founding Season thresholds + level identityText/milestoneCopyRef EMPTY until calibration/copy (Readiness Category 8 + founder copy); MAX model vendor unnamed → empty-success runs (no fabricated analysis); brigade detection v1 = reports correlation only (engagementEdges graph = FUTURE-M12-01); A8 ladder = composed v1 (pills/progress/silhouettes — visual sign-off still open per DESIGN-SYSTEM-OPEN-ITEMS A8).

13d. **(P7T)** 7-TRUST flagged defaults/fences — F-14 CLOSED (landing CTA delegates to CAP-014; `/signin` waitlist submit stays the same class, unpatched by fence). Fences held: anonymous CMP grant (CAP-387 stitch), vendor-delete API call (outbox only — P7O-08 wires), India-holiday countdown (stored instants rendered), CAP-217 IP-half of the rate limit (edge layer), identity-proof upload (facial completeness is the gate). Interpretation-class: notification page-size 30 (implementation-local, OQ6); appeal/legal business-day ≈ calendar-day approximation (BD=24h); mute-toggle absent (setter has no CAP — social/legal kind sets encoded for the future flag); DMCA target typed as post ids on the intake form; trust-page + RI copy pending founder publication through the contentVersions system (DECISIONS-LOCKED #9 — publish when copy lands). Review at final validation.

13e. **(P7A)** 7-ADMINCORE flagged defaults — counters stale threshold 5m (2 missed ~60s refreshes; the M18 ~60s target rides the 1-min cron floor); counter set = compose-display keys only (no platform enum); S0 escalation ladder 15m/30m (R-S0-COVER names +15m steps; the Founder rung at 30m is the second step); queue-load banners daily-bucketed; readiness Category 8 (`ranking.calibration.reviewed`) seeds FALSE — honest blocked until the founder reviews the calibration_pending set (Readiness Category 8 owns the real pass); content-safety category fails closed on the G4 classifier key (founder-deferred); wiki P0 articles pending source-control authoring (deploySync runs when articles land); support summary allowlist is the fenced OQ#2 set. Review at final validation.

13f. **(P7G)** 7-GROWTH flagged defaults — assertIndexable word floors (posts 50 / tool-hub 150 of the quoted 150–300 band / storefront cards 100); affiliate-survivability fraction 0.5; persona-heavy 0.5; drip release hour 9 UTC (M14 default); SSR shell stays fail-closed noindex (the per-post robots flip rides P7O-07's /admin/seo view pairing — flagged, never silently flipped); ogKeys stable-set shape; sinceLastVisit drip-card only when batches exist. All config-keyed or one-line reversible. Review at final validation.

13g. **(P7O)** 7-OPS flagged defaults — probe thresholds ×1.5/×3 at the quoted 5m interval; reconcile no-op pre-PostHog-mirror (Convex authoritative; absence ≠ failure); Founder derivation = CAP-007 first administrator (CAP-452 — no founder marker field exists; same flagged rule as CAP-429); analytics erasure detach bounded at 50 events/request (the sweep continues on confirm); clientEmit consent check reads the latest CMP record; GSC pull unconfigured no-op (vendor integration flagged). **P7-CLEANUP gated on B2** — the final slice forces the composer cutover; sequence B2 → CLEANUP in the final pass. Review at final validation.

13h. **(dest QA — not a numbered PRD slice)** Visual fixtures live in dest-gated `convex/dev/demoSeed.ts` (`DEMO_SEED_ENABLED`, refuses production `energetic-kangaroo-55`). Display-only `@demo.createconomy.invalid` authors — not log-in-able. Seeded 2026-09-17 on watchful-chameleon-570; flag unset after. Never run on production.

**Deferred-to-owner-class (Phase 7 picks these up — never silently dropped):**
14. MAX intelligence tables (threadIntelligenceRuns/Themes/Positions/Questions) — CAP-132/133.
15. `commentRankSnapshots` (calibration audit) + `trustHistory` (M12 reputation).
16. Near-dup/nonsense/mention-limit abuse mechanics (CAP-153 class named, mechanics unnamed — build when moderation data justifies).
17. ~~Persona fences deferred from P4: CAP-048 regen, CAP-047/051 publish fan-out — land in P5-08…12~~ **RESOLVED 2026-09-06: the full persona track shipped (P5-08…12) — regen (CAP-172 analog of CAP-048), publish fan-out via CAP-173 with INV-6/INV-9, and the CAP-051-class comment fan-out on the M6 rules.**

---

## E. P7-CLEANUP execution plan + decisions needed (added 2026-09-10 — the final build slice) — ✅ EXECUTED 2026-09-10 (`6d1c832`)

**State:** ~~B2 (composer cutover) is DONE (`b903739`) — the cleanup's dependency line is satisfied.~~ **EXECUTED — the founder approved all three E1 recommendations ("please proceed with cleanup and complete the MVP"); P7-CLEANUP shipped as `6d1c832`. PHASE 7 IS 58/58 AND THE PLATFORM MVP IS CODE COMPLETE.** The 00-TRANSITION RESET is closed: 23 legacy `forum*` tables + `memberships` dropped (schema + live deployment), `convex/forum/` deleted, `users` tightened to bible-required (backfill-then-strict two-phase push; 3 live users patched), `roleAssignments` required-set enforced, zero legacy references (word-boundary grep, tested). Suite 865/865 · coverage 572/572.

### E1. Founder decisions — ✅ all three executed per recommendation (2026-09-10)
1. ~~/campaigns retire or port~~ → **RETIRED** (route deleted).
2. ~~Legacy /settings scope~~ → **legacy page retired; `/profile` + `/settings` now `redirect("/settings/profile")`**.
3. ~~Media upload canonicalization~~ → **ported** (`convex/media.ts`: `generateUploadUrl` with CAP-013 rate + writeAudit; `getStorageUrl`).

### E2-notes. Two technical notes from the cleanup execution (flagged, not blocking)
- **`users.tokenIdentifier` stays schema-optional (documented deviation):** `@convex-dev/auth` assigns the auth subject only AFTER the users row is created, so it cannot be present at insert; sessions resolve via the library `getAuthUserId`, not this field. All other bible-required fields ARE schema-required (catalog criterion b).
- **Future OAuth wiring requires profile-callback extension:** GitHub/Google/Facebook are unwired today; when the founder adds client IDs, each provider's `profile` callback must return the full canonical field set (the Password provider already does — see `convex/auth.ts`). The dev Email magic-link provider has no UI surface; its new-user path would fail strict validation if ever surfaced.

### E1-ARCHIVE. Original decision table (kept for the record)

| # | Decision | Context | Recommendation |
|---|---|---|---|
| 1 | **`/campaigns` page: retire or port?** | The page renders legacy demo data (`forum.queries.listCampaigns`). **No canonical screen exists in the 54-screen inventory** — no CAP owns it. | **Retire** (delete the route). If campaigns matter later they arrive as an M17 UTM surface with a register row, not a legacy revival. |
| 2 | **Legacy `/settings` (account settings) scope** | `settings-page-client` reads/writes legacy `forum.queries.getViewerSettings`. The CANONICAL settings surface is `/settings/profile` (P5-06, shipped). The legacy page carries account-level bits (display name, notification prefs?) with no canonical CAPs named. | **Retire the legacy page; deep-link `/settings` → `/settings/profile`.** Any account-level fields the founder wants become a register row + slice (no silent port). |
| 3 | **Media upload canonicalization** | `generateUploadUrl` exists ONLY in the legacy module; two live consumers (composer cover image, affiliate-inventory logo) use it. CAP-013's rate limit exists; the mutation itself was never ported. | **Port it** (mechanical, ~30 lines: `ctx.storage.generateUploadUrl` + CAP-013 rate wrap + CAP-012 audit). NOT optional — two shipped screens depend on it. |

### E2-ARCHIVE. The mechanical port list (no decisions — ✅ all executed with the cleanup)

Every remaining legacy consumer + its canonical replacement (all exist):
- `/feed` fallback + `feed-client` → canonical `api.feed.list` (P6-03) — fallback branch deleted.
- `/discussions/[slug]` fallback (`discussion-page-loader/-client`) → canonical `posts.getDetail` only (P4-13).
- `thread-composer` → canonical `comments.create` (P5-02).
- Profile surfaces (`profile-page-client`, `users/[handle]`) → canonical `profile.page.getProfilePage` (P5-07).
- `/leaderboard` → canonical `leaderboardProjections` (P6-03's Podium data; P7E-07 writes it).
- Shell chrome (`top-post-hero-section`, `whats-vibing-widget`, `right-sidebar`) → canonical `feed.getChrome` (P6-03: hero/vibing/featured).
- `shared-data-context` → a small canonical `categories.list` query (reads configKeyRegistry/`categories.content` — CAP-022's own data) + `notifications.reads.list` unreadCount.
- `forum-profile-ensurer` → retire (canonical `setup.upsertBasic` bootstrap owns member creation).
- `use-cover-image-url` / `use-cursor-pagination` hooks → inline or swap to canonical helpers.

Then: drop the 11 `forum*` tables from `schema.ts`, delete `convex/forum/` (incl. its tests + the `seed-forum` script), tighten `users`/`roleAssignments` validators to bible-required (the P1-01a deviation-1 coexistence window closes — B2 was the last legacy writer of member content), and the zero-reference grep per the catalog's acceptance.

### E3. Standing founder confirmations (consolidated — **these are now the ONLY remaining work**; the build-out is finished)

1. **Keys (block the P4 + P5 exit-gate E2Es):** G3 `GLM_API_KEY` · G4 `MODERATION_CLASSIFIER_API_KEY` · G6 Twilio env (`TWILIO_ACCOUNT_SID`/`AUTH_TOKEN`/`VERIFY_SERVICE_SID`). One sitting sets all three. Founder deferred 2026-09-06 ("will do later").
2. **wave-4-editorial screen (A10 evidence/diff panel)** — SCREEN-SCORES flags it NEEDS HUMAN REVIEW; do not build without founder input. Its CAPs are otherwise covered.
3. **Trust-page + RI + wiki copy** — the seven legal-family routes render `unavailable_pending_legal` until founder publishes copy through the contentVersions system (DECISIONS-LOCKED #9; `legal.contentPublish`). Wiki P0 runbook articles also await source-control authoring (`wiki.deploySync` is live).
4. **Readiness Category 8 (ranking calibration reviewed)** — `ranking.calibration.reviewed` seeds FALSE; signup.mode=open stays blocked until the founder reviews the `calibration_pending.v1` constants (§13c–13f lists every one).
5. **F-22 (manual_review redrive semantics)** — OPEN by design; the fail-closed fence + DECISIONS-LOCKED #5 dispositions are the sanctioned interim. A founder call could permanently allow/reject RC-4 redrive.
6. **E1 BetaBanner** — still ungoverned (no CAP); the CMP overlay deliberately did not steal its mount.
7. **Design sign-offs:** A8 ladder visual · A2 charts (no spec) · A13 verified badge (no token — data distinctness shipped).
8. **B2 side-effect to confirm:** the composer's Link button was RETIRED (canonical bodies enforce R-URL; showcase → projectUrl field; commerce → /go). If inline links in bodies are ever wanted, that's a founder decision against R-URL, not a bug.
9. **Pre-launch-only gates (gate `signup.mode=open` only):** lawyer review of the four legal docs · Readiness Category 8.


---

## D. Pre-launch-only gates (never block build)

1. Lawyer review of the 4 legal docs (seeded; verify content) — gates `signup.mode=open` only.
2. Ranking calibration review (Readiness Category 8) — gates `signup.mode=open` only.
3. G7 PostHog (P7T-13 CMP), G8 email provider (magic-link in prod), prod push — all tracked in the Roadmap gates table.

---

## F. Docs-vs-code audit (2026-09-12) — findings + resolutions (commits `370b194`…`bbe19a3`)

*The founder-requested full verification: every doc read, the build checked against them. Most claims held; the exceptions below were remediated same-session. Nothing here blocks the final validation pass — §A/§E3 remain the actual work.*

**Resolved by the audit (no founder action needed):**
- **Live authz bug** — `roleAssignments.role` camelCase vs the catalog's snake_case permission keys made `/admin/support` unreachable by ANY role. Roles moved to bible snake_case (`store_operator`/`support_operator`), pushed live, exact-match gates, founder row verified intact (1 active administrator).
- **`/sell` Rocketeer Dashboard** — CHANGELOG/wiki claimed it (`94602b4`); the screen never existed (backend only). Built per SLICE-P6-16/CONTRACT-6-sell incl. the CAP-525 two-field self-report and A13-fenced copy keys.
- **Rating form on `/tools/[slug]`** (KNOWN-UI-GAPS #2) — built with the W2-E6 N/A scope + cursor pagination; both KNOWN-UI-GAPS rows struck.
- **CAP-244** — R-COMPOSER gates now enforced server-side in `posts.createPost` (own approved ≤5 · active store · ≤50% 30d density).
- **Rocketeer badge lifecycle** — minted provisional at approve, finalized at activation, revoked at CAP-266 (previously never written despite register rows).
- **Bible conformance** — store statuses/contributionIntent → unions; `submitted`/`under_review`/`paused` mappings; `evidence_gap`; postReviews verdict fields; `contentVersions` backfilled; 9 table dispositions; `pulsar`→`nebula`; role line de-camelCased. All in BIBLE-FIXES.
- **cap-coverage gate now enforces** (exits non-zero) — the CI "572/572 gate" was informational-only.
- **12 stale docs de-staled** (PROJECT-STATUS superseded banner; DEV-HANDOFF Immediate 1–5 struck; AGENTS/README/SETUP/00-ROUTES/SCREEN-SCORES/etc.).

**Flagged defaults from the audit (review at final validation — none blocking):**
1. **CAP-244 register annotation** — the row's `postAffiliateLinks` write-target belongs to the operator/editorial placement system (M11 scope note: that join is id-typed to `affiliateLinks`, and storefront products have no such row). The member path writes the validated product refs on the post. If the founder wants storefront products in `postAffiliateLinks`, that's a schema decision for the operator-placement pass.
2. **CAP-266 emergency pull writes `status=paused`** — the bible's product enum has no "pulled" literal; the audit chose `paused` (mirrors CAP-264 operator store-pause; audit reasonCode preserves the emergency distinction). Confirm or mint a literal.
3. **Style fences** — glow-effect's sky palette (sanctioned hues, no tokens for 3 stops) + 3 deliberate optical px offsets catalogued in DESIGN-SYSTEM-OPEN-ITEMS; snap only if the kit grows tokens.
4. **postReviews verdict-form fields** (`verdictSummary`/`pros`/`cons`) are schema-optional with composer passthrough — the review FORM doesn't collect them yet (form spec unconfirmed vs CONTRACT-2; not invented).

---

## G. Code-review remediation (2026-09-13) — flagged items (commits `3840d8d` PASS-1 + `8379d0a` PASS-2)

*A full-repo code review (11 finder angles + adversarial verification per finding) confirmed and fixed 10 critical defects (PASS-1: CI-red prerender, dead feed links, /search 500s, BUY clicks unrecorded, CAP-244 edit bypass, qualify self-similarity deadlock, held-rating aggregate skew, destructive requestEdit, getViewUrl paywall bypass, unauthenticated markConverted) and the full 20-item confirmed backlog (PASS-2: feed underfill/dup-pages/category, notification deep-links + pagination, season-1 hardcodes ×9, appeals vocabulary, report dedupe, signal damp wiring, waitlist join route, composer affordances, toolId typing, listOwnProducts, analytics k-gates, driftCheck, recentSubmissionCount, requireUser consolidation, formatter + handle dedupe, /signin no-env guard). Suite **949/949** (+47), typecheck/lint clean, coverage 572/572, no-env CI build passes the full route table. **Pushed live 2026-09-13** (`convex dev --once`; verified via the rewritten `notifications/reads:list` shape). The items below need a founder/spec call or a final-validation eyeball — none blocking, all in the commits + CHANGELOG.*

**Product-decision-class (needs a spec call before wiring):**
1. **Appeals structural gap** — `admin/sanctions.ts` (warn/strike/restrict/suspend/terminate) writes auditLog/trustHistory/strikes/capabilityRestrictions but **no `moderationActions` row**, and `appeal.submit` takes a moderationActions id — so sanctioned members currently have no appealable row and `TERMINATE_ACTIONS`' 30-day window is unreachable. Related: moderator-applied content actions carry the moderator as actor, and there is no by-sanctioned-user index. PASS-2 fixed the reachable part (the member appeal list now matches the real `auto_gate_*` writer family); wiring sanctions into moderationActions (+ possible schema index) is the open product call.
2. **Waitlist IP rate-limit unreachable** — Convex mutations never see the client IP, so signin/waitlist State 7 / rate-limited-ip (CAP-016 class) can't fire from a mutation. The pages map the state for whenever an http/edge entry point lands (same class as CAP-217 in §13d).

**Flagged-defaults-class (`calibration_pending.v1` convention — review at final validation):**
3. `SUSPECTED_EVENT_DAMP = 0.4` — event-level suspected-automation dampening (register says "fractional weight", names no number; actor-level factors read the stored flag row — not invented). No detector writes suspicion yet (CAP-286 future work); the award path is wired for when they land.
4. `WISHLIST_SUPPRESSION_K = 10` — M11 R-ANALYTICS requires wishlist suppression stronger than the k≥5 cell gate; 10 = 2× the cell k (register-unnamed). All three /sell buckets now k-gate their own sample (`ANALYTICS_CELL_K = 5`).
5. **driftCheck cadence tradeoff** — hourly pass is audit-fed incremental (blind to drift caused by semantics-changing deploys with zero new rating activity), backstopped by a full pass every 24h + `args.full` operator force (24 full scans/day → 1).
6. **Composer cover preview** — CONTRACT-2-compose OQ5 leaves composer media ungoverned; the minimal honest read-back shipped (storageId → preview + remove affordance). Replace if a preview state is ever specified.
7. **R-URL parity mirror** — the real body gate lives in `posts.ts`; the composer consumes a mirrored predicate exported from `lib/urlGuards.ts`, kept honest by a 17-case parity test. Fold into one implementation if posts.ts ever gets an ownership-friendly seam.
8. **Analytics small-sample honesty** — store windows with <5 views (or <5 verified conversions) now render "—" where they previously leaked the small count; that leak was the finding being fixed.

---

---

## H. 2026-09-18 screen audit — flagged, not fixed this pass (architecture-level or needs a founder/spec call)

*A full 54-screen audit against `docs/02-contracts` + STYLE-KIT (see Progress-Tracker 2026-09-18 log row + CHANGELOG for the full fix list). The RBAC/correctness fixes were made directly; the items below need a founder call, a larger rebuild, or founder-owned content, so they were flagged instead of silently built.*

| # | Item | Why flagged | Impact |
|---|---|---|---|
| H1 | **Landing (`/landing`) is not reachable from `/`** — anonymous `/` unconditionally redirects to `/feed`; `/landing` exists but its layout is also a single centered column, not the full §12.3 multi-section template; UTM first-touch capture is `localStorage`-only, not wired to a `utm.capture` mutation | Routing + layout + CMP-for-anonymous is a multi-file rebuild, not a quick fix; also touches whether anonymous visitors get a marketing page at all before signup | Anonymous visitors currently see the feed directly, never a landing page — confirm this is the intended MVP posture before building §12.3 out |
| H2 | **CMP has no anonymous-visitor grant path (CAP-387)** | `CmpOverlay` returns `null` pre-authentication; this is a pre-existing, already-tracked deferred item (not a new regression from this pass) | Anonymous visitors currently get no consent banner at all — a legal-compliance question, not just a UI gap |
| H3 | **`/admin/config` has no dedicated STOP/kill-switch/signup-mode panel** | The now-correctly-`administrator`-gated mutations (`kill.flip`, `stop.activate/resume`, `signup.mode.set`) are only reachable via the generic namespace table editor — usable but not a real ops control panel | Low risk (RBAC is now correct), but an accidental typo in the generic editor could misfire a platform-wide STOP with no confirm-modal specific to that action |
| H4 | **`/admin/roles` assign/revoke/ops-upsert/ack have no UI** | CAP-413 (Founder-only assign) and CAP-564 (administrator revoke) mutations exist and are correctly gated, but nothing in the console calls them yet — role changes currently require a CLI/dashboard call | Founder currently cannot assign/revoke staff roles from the UI at all |
| H5 | **`/admin/moderation` gaps**: CAP-335 batch verb names don't match the contract's 5 allowlisted literals; no per-case-type domain actions (showcase/rating/comment) surfaced; sanctions/terminate/appeals resolution not wired to this console | Each is a scoped follow-up slice, not a bug in what's built | Moderators currently work around these via other consoles/CLI for the affected case types |
| H6 | **`/admin/analytics`**: the Founder-only "Record weekly decision" button (CAP-452) is server-gated correctly but the UI shows it to every administrator; metric cards render raw JSON instead of the contract's `n% (x/y)` format | UI polish, not a security gap (the mutation itself rejects non-Founder callers) | Low priority |
| H7 | **`/admin/reliability`**: loading/empty states conflated; redrive has no confirm-modal or runbook-completion gate | UI/UX gap | Redrive is a real action against dead-letter jobs — a confirm step is worth adding before heavy admin use |
| H8 | **`/admin/home` STOP entity mismatch**: platform-wide STOP writes to `jobRuns` instead of the contract's `operationalIncidents` table | Would need a schema/data-model decision to reconcile — flagged rather than silently re-plumbed | An active STOP may not surface correctly in the Home strip/counters |
| H9 | **`/admin/shell`**: no live alert-count badge / operational-mode indicator (hardcoded "normal"); CAP-392 per-route widget gating isn't enforced server-side (a direct URL to a hidden-from-nav page still renders) | Both are real gaps but touch the shell's core auth/routing wiring | CAP-392 in particular means nav-hiding a widget is cosmetic only, not an access control — confirm whether any hidden widgets are meant to be truly inaccessible |
| H10 | **`/users/[handle]` Metrics tab**: CAP-299 Create-Distribution modal, `distributionLevelAssignments`-derived ladder status (holdover/demoted/dormant), and a stale Overview "Awards shelf arrives with Wave-7" placeholder (Metrics now has the real shelf) | Scoped feature slice, not a defect | Members can't self-serve create a distribution from the profile UI yet |
| H11 | **6 trust pages + `/repeat-infringer`**: render under the full app shell rather than a wordmark-only 720px reading-column layout; no founder-owned copy seeded yet (correctly render the honest `unavailable_pending_legal` state, which is by-design MVP behavior, not a bug); `/repeat-infringer` also has no aggregate-statistics UI (E3 CLOSED state) | Layout is a design-system decision; content is explicitly founder/legal-owned per AGENTS.md §4 rule 4 | Cosmetic + content, not blocking |

*When an item is resolved, strike it here and note the resolution; this page is the checklist for the final validation pass.*

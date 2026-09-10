# Phase 7 — Economy & Trust — 7-ECON 18/18 + 7-TRUST 13/13 COMPLETE (2026-09-10)

Signals economy (ledger, legitimacy, Might/ladder), then the full moderation stack. Catalog: `docs/03-slices/SLICE-CATALOG-PHASE7-ECON.md`.

| Slice | Title | Depends on | Status |
|---|---|---|---|
| P7E-01 | M12 economy schema (ledger/ladder enrichment) | P6-12, P1-01a, P1-07 | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-02 | F-11 backfill + CAP-299 defensive create | P7E-01, P6-12, P2-02 | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-03 | Signal award path (outcome → provisional ledger) | P7E-01, P1-07, P6-17, P7E-05 (else fail-closed) | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-04 | Signal settle / reversal / clawback / attribution | P7E-03 | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-05 | legitimacy.recompute + snapshot-on-cast | P7E-01, P1-07 | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-06 | signalSummary cron (public Signals binding) | P7E-01, P7E-03/04 | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-07 | Recognition rollup + badge.mint + Podium writer + firewall tests | P7E-01, P6-01/03, P5-06 | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-08 | Reach / Might / monthly Level commit | P7E-01, P7E-05/06, P5-05 | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-09 | /users/[handle] Metrics tab + ladder + opt-out | P5-07, P7E-02/06/07/08, P5-06 | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-10 | M13 remaining schema + policyReasonCodes + copy (P3-07 additive section) | P1-03, P2-03, P1-06, P3-07 | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-11 | autoGate + URL-obfuscation hold (wire into existing submits) | P7E-10, P4-02, P5-02, P1-06 | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-12 | Report submit (comment) + rate limit | P7E-10, P5-03, P2-03 | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-13 | Domain moderator mutations (first real CAP-101/103/114) + comment moderate | P7E-10, P4-05, **P4-15 real writers**, P4-01, P5-01, P3-01 | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-14 | /admin/moderation queue console (A12) | P3-01/04/05, P7E-10–13 | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-15 | Sanctions ladder + brigade restrict + terminate | P7E-14, P2-03, (P7E-05 optional) | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-16 | Appeal resolve + SLA tick (submit stays fenced → P7T-04) | P7E-14, P7E-15 | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-17 | MAX refresh + context-signal review + operator actions | P5-01/03, P7E-14, P3-01 | ✅ 2026-09-10 `7d88c57`/`e072399` |
| P7E-18 | M12 season/promote/demote + store-metrics skeleton | P7E-08/01/07, P6-12 | ✅ 2026-09-10 `7d88c57`/`e072399` |


## 7-TRUST — notifications, appeal, legal, trust pages, landing, CMP

Catalog: `docs/03-slices/SLICE-CATALOG-PHASE7-TRUST.md`.

| Slice | Title | Depends on | Status |
|---|---|---|---|
| P7T-01 | /notifications list + mark-read (CAP-568/386) | P1-02, P2-06, P2-03 | ✅ 2026-09-10 `8e50ddc` |
| P7T-02 | Quota notification writers (CAP-378/379) | P7T-01, P6-07, P1-07 | ✅ 2026-09-10 `8e50ddc` |
| P7T-03 | Dedupe/batch + brigade hook (CAP-382/383) | P7T-01, P5-02/03 | ✅ 2026-09-10 `8e50ddc` |
| P7T-04 | /appeal/[actionId] submit (CAP-340) | P7E-15/16, P2-06 | ✅ 2026-09-10 `8e50ddc` |
| P7T-05 | /legal/intake shell + DMCA (CAP-217/343) | P1-03, P2-06, P7E-10 | ✅ 2026-09-10 `8e50ddc` |
| P7T-06 | Counter/grievance/erasure (CAP-344/348/350/361) | P7T-05 | ✅ 2026-09-10 `8e50ddc` |
| P7T-07 | Operator takedown (CAP-058/059/060) | P7T-05, P4-08 | ✅ 2026-09-10 `8e50ddc` |
| P7T-08 | /repeat-infringer public page (CAP-339) | P2-06/07 | ✅ 2026-09-10 `8e50ddc` |
| P7T-09 | ri.evaluate cron (CAP-338) | P7E-10/15 | ✅ 2026-09-10 `8e50ddc` |
| P7T-10 | Six trust destination routes (CAP-562/563) | P2-06/07, P6-13 | ✅ 2026-09-10 `8e50ddc` |
| P7T-11 | Provenance + AI-disclosure footers (CAP-468/469) | P7T-10, P4/P5/P6 hosts | ✅ 2026-09-10 `8e50ddc` |
| P7T-12 | Landing waitlist CTA → CAP-014 (F-14 close) | P2-05/08 | ✅ 2026-09-10 `8e50ddc` |
| P7T-13 | CMP consent machinery (CAP-504–506) | P2-06, P1-07 | ✅ 2026-09-10 `8e50ddc` |

**Notes:** ECON splits naturally into **01–09 (economy)** then **10–18 (moderation)**; P7E-13 stops the P4-15 fixturing. Ranking constants carry `calibration_pending` (DECISIONS-LOCKED #11) — review is pre-launch, not build. P7E-16's CAP-340 submit is built in P7T-04 — keep fixtures honest meanwhile.

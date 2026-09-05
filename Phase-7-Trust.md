# Phase 7 — Trust (P7T)

Notifications, appeals, legal intake family, provenance/AI-disclosure, CMP consent. Catalog: `docs/03-slices/SLICE-CATALOG-PHASE7-TRUST.md`.

| Slice | Title | Depends on | Status |
|---|---|---|---|
| P7T-01 | /notifications list + mark-read | P1-02, P2-06, P2-03 | ⬜ |
| P7T-02 | Quota notification writers | P7T-01, P6-07, P1-07 | ⬜ |
| P7T-03 | Notification dedupe/batch + brigade hook | P7T-01, P5-02/03, (P7E-15 optional) | ⬜ |
| P7T-04 | /appeal/[actionId] submit (CAP-340) | P7E-15, P7E-10/16, P2-06, P1-06 | ⬜ |
| P7T-05 | /legal/intake shell + DMCA intake (anon + authed) | P1-03, P2-06, P1-06, P7E-10 | ⬜ |
| P7T-06 | Counter-notice, Grievance India, erasure submit | P7T-05, P1-03, P2-03, P7E-10 | ⬜ |
| P7T-07 | Operator source takedown | P7T-05, P4-08, P3-01, P1-06 | ⬜ |
| P7T-08 | /repeat-infringer public policy page | P2-06, P2-07 (reuse legal layout — don't duplicate) | ⬜ |
| P7T-09 | Repeat-Infringer evaluate cron | P7E-10/15, P1-04, P1-06 | ⬜ |
| P7T-10 | Trust & policy destination routes (six) | P2-06/07, P6-13 (consume) | ⬜ |
| P7T-11 | Provenance + AI-disclosure footers (CAP-468/469) — pairs with P7G-01 | P7T-10, P4-04/05, P5-09, P6-07 | ⬜ |
| P7T-12 | Landing waitlist CTA delegates to CAP-014 (F-14 close) | P2-08, P2-05, P2-01 | ⬜ |
| P7T-13 | CMP overlay: consent.record / withdraw | P2-06, P1-07 | ⬜ |

**Notes:** P7T-04↔P7E-16 and P7T-11↔P7G-01 are **paired slices** — coordinate landing order. P7T-13 needs PostHog (gate G7) and gates P7A-10's consent category + P7O-09. Legal-page copy is founder/legal-owned — stop-and-report, never draft it. `/repeat-infringer` currently renders `unavailable_pending_legal` by design until v1 content seed (already seeded 2026-09-05 — verify at build time).

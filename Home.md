# Createconomy MVP — Build Wiki

This wiki is the **step-by-step execution tracker** for building Createconomy from the PRD in the repo ([`docs/`](https://github.com/contactcreateconomy/CE-MVP/tree/001-phase4/docs)). The PRD is the source of truth — this wiki organizes it into a followable order and tracks progress so any session (human or agent) can pick up exactly where the last one stopped, with zero context mismatch.

## Start here

| Page | What it is |
|---|---|
| [[Development Roadmap]] | The master plan: phases, order, gates, what's next |
| [[Working Agreements]] | The protocol every dev session follows (read once, follow always) |
| [[Progress Tracker]] | Live per-slice status — **updated after every slice** |
| [[Founder Review Queue]] | Everything needing founder action/decision/final-validation review — the checklist for the final pass |

## Current status (2026-09-05)

- **Done:** Phases 1–3 complete · **Phase 4 code-complete** (`P4-01`…`P4-15`) — post system + all 8 typed-post mechanics, tool registry, qualification rulebook, ingestion/claims pipeline, forge, editorial decisions → publish with affiliate injection, affiliate inventory console. 315/315 tests, lint clean, coverage 572/572.
- **Backend live:** Convex dev deployment `watchful-chameleon-570` (schema + seeds pushed; G1 founder bootstrap executed — administrator row live; G2 rate-limiter wired; `/admin` verified reachable).
- **Next up:** P4 exit-gate E2E (blocked on **G3 `GLM_API_KEY`** + **G4 `MODERATION_CLASSIFIER_API_KEY`**), founder browser sign-in check, then **Phase 5 — People**. See [[Progress Tracker]].
- **Work branch:** `001-phase4` (PR target `001-default`).

## Key links

- Repo: https://github.com/contactcreateconomy/CE-MVP · work branch `001-phase4`
- Convex dashboard: https://dashboard.convex.dev/d/watchful-chameleon-570
- In-repo entry points: [`AGENTS.md`](https://github.com/contactcreateconomy/CE-MVP/blob/001-phase4/AGENTS.md) · [`docs/AGENT-START-HERE.md`](https://github.com/contactcreateconomy/CE-MVP/blob/001-phase4/docs/AGENT-START-HERE.md) · [`CHANGELOG.md`](https://github.com/contactcreateconomy/CE-MVP/blob/001-phase4/CHANGELOG.md)

# Createconomy MVP — Build Wiki

This wiki is the **step-by-step execution tracker** for building Createconomy from the PRD in the repo ([`docs/`](https://github.com/contactcreateconomy/CE-MVP/tree/001-default/docs)). The PRD is the source of truth — this wiki organizes it into a followable order and tracks progress so any session (human or agent) can pick up exactly where the last one stopped, with zero context mismatch.

## Start here

| Page | What it is |
|---|---|
| [[Development Roadmap]] | The master plan: phases, order, gates, what's next |
| [[Working Agreements]] | The protocol every dev session follows (read once, follow always) |
| [[Progress Tracker]] | Live per-slice status — **updated after every slice** |

## Current status (2026-09-05)

- **Done:** Phases 1–3 complete, Phase 4 partial (`P4-01`…`P4-09`) — schema, platform spine, identity/entry, admin shell, post system, tool registry, qualification pipeline, ingestion, forge + editorial workspace core.
- **Backend live:** Convex dev deployment `watchful-chameleon-570` (functions + schema pushed, legal docs + platform bootstrap seeded, first-ever deploy 2026-09-05).
- **Next up:** finish Phase 4 (`P4-10`…`P4-15`), then Phase 5 → 6 → 7. See [[Progress Tracker]].
- **Blocking-ish gates before deep P4 work:** founder admin bootstrap, rate-limiter install, `GLM_API_KEY` + `MODERATION_CLASSIFIER_API_KEY` for full pipeline E2E — see [[Development Roadmap]] §Gates.

## Key links

- Repo: https://github.com/contactcreateconomy/CE-MVP · default branch `001-default`
- Convex dashboard: https://dashboard.convex.dev/d/watchful-chameleon-570
- In-repo entry points: [`AGENTS.md`](https://github.com/contactcreateconomy/CE-MVP/blob/001-default/AGENTS.md) · [`docs/AGENT-START-HERE.md`](https://github.com/contactcreateconomy/CE-MVP/blob/001-default/docs/AGENT-START-HERE.md) · [`CHANGELOG.md`](https://github.com/contactcreateconomy/CE-MVP/blob/001-default/CHANGELOG.md)

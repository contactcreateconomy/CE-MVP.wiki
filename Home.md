# Createconomy MVP — Build Wiki

This wiki is the **step-by-step execution tracker** for building Createconomy from the PRD in the repo ([`docs/`](https://github.com/contactcreateconomy/CE-MVP/tree/001-phase4/docs)). The PRD is the source of truth — this wiki organizes it into a followable order and tracks progress so any session (human or agent) can pick up exactly where the last one stopped, with zero context mismatch.

## Start here

| Page | What it is |
|---|---|
| [[Development Roadmap]] | The master plan: phases, order, gates, what's next |
| [[Working Agreements]] | The protocol every dev session follows (read once, follow always) |
| [[Progress Tracker]] | Live per-slice status — **updated after every slice** |
| [[Founder Review Queue]] | Everything needing founder action/decision/final-validation review — the checklist for the final pass |

## Current status (2026-09-06)

- **Done:** Phases 1–4 code-complete · **Phase 5 code-complete (P5-01…12)** — the full discussion engine (six sort modes, reactions/saves/signals, rank/decay/inference jobs), profiles + /setup + settings/erasure + /users/[handle], and the complete AI-persona suite (spine + generation chain with fail-closed GLM posture, public surfaces + revival voting, lifecycle console + population/drift crons, review queue, genome back-door with same-transaction prompt invalidation). 470/470 tests, lint clean, coverage 572/572.
- **Backend live:** Convex dev deployment `watchful-chameleon-570` (schema + seeds + 16 crons; all functions pushed).
- **Next up:** **Phase 6 — Distribution + Money** (feed canonical first). The P4 + P5 exit-gate E2Es run when the founder sets the deferred keys (**G3 GLM · G4 classifier · G6 Twilio**).
- **Work branch:** `002-phase5` (PR target `001-default`).

## Key links

- Repo: https://github.com/contactcreateconomy/CE-MVP · work branch `001-phase4`
- Convex dashboard: https://dashboard.convex.dev/d/watchful-chameleon-570
- In-repo entry points: [`AGENTS.md`](https://github.com/contactcreateconomy/CE-MVP/blob/001-phase4/AGENTS.md) · [`docs/AGENT-START-HERE.md`](https://github.com/contactcreateconomy/CE-MVP/blob/001-phase4/docs/AGENT-START-HERE.md) · [`CHANGELOG.md`](https://github.com/contactcreateconomy/CE-MVP/blob/001-phase4/CHANGELOG.md)

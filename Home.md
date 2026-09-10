# Createconomy MVP — Build Wiki

This wiki is the **step-by-step execution tracker** for building Createconomy from the PRD in the repo ([`docs/`](https://github.com/contactcreateconomy/CE-MVP/tree/001-phase4/docs)). The PRD is the source of truth — this wiki organizes it into a followable order and tracks progress so any session (human or agent) can pick up exactly where the last one stopped, with zero context mismatch.

## Start here

| Page | What it is |
|---|---|
| [[Development Roadmap]] | The master plan: phases, order, gates, what's next |
| [[Working Agreements]] | The protocol every dev session follows (read once, follow always) |
| [[Progress Tracker]] | Live per-slice status — **updated after every slice** |
| [[Founder Review Queue]] | Everything needing founder action/decision/final-validation review — the checklist for the final pass |

## Current status (2026-09-10) — PLATFORM MVP CODE COMPLETE

- **Done: ALL SEVEN PHASES, 83/83 slices.** Phase 7 (58 slices) finished with the M12 economy engine, M13 moderation stack, trust/legal/CMP, admin core, SEO/indexability + M14 retention, and the OPS consoles — closed by **P7-CLEANUP (`6d1c832`)**: every legacy `forum*` table dropped (schema + live), `users` tightened to bible-required, canonical authority only. **865/865 tests, typecheck/lint clean, coverage 572/572, live on `watchful-chameleon-570`.**
- **Remaining is founder-owned only** (the consolidated checklist is [[Founder Review Queue]]): G3 GLM + G4 classifier keys (P4 exit-gate E2E) · G6 Twilio (P5 exit-gate E2E) · legal copy publish · Readiness Category-8 calibration · design sign-offs · pre-launch gates (lawyer review, signup.mode=open).
- **Work branch:** `004-phase7` (PR target `001-default`).

## Key links

- Repo: https://github.com/contactcreateconomy/CE-MVP · work branch `001-phase4`
- Convex dashboard: https://dashboard.convex.dev/d/watchful-chameleon-570
- In-repo entry points: [`AGENTS.md`](https://github.com/contactcreateconomy/CE-MVP/blob/001-phase4/AGENTS.md) · [`docs/AGENT-START-HERE.md`](https://github.com/contactcreateconomy/CE-MVP/blob/001-phase4/docs/AGENT-START-HERE.md) · [`CHANGELOG.md`](https://github.com/contactcreateconomy/CE-MVP/blob/001-phase4/CHANGELOG.md)

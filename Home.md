# Createconomy MVP — Build Wiki

This wiki is the **step-by-step execution tracker** for building Createconomy from the PRD in the repo ([`docs/`](https://github.com/contactcreateconomy/CE-MVP/tree/001-phase4/docs)). The PRD is the source of truth — this wiki organizes it into a followable order and tracks progress so any session (human or agent) can pick up exactly where the last one stopped, with zero context mismatch.

## Start here

| Page | What it is |
|---|---|
| [[Development Roadmap]] | The master plan: phases, order, gates, what's next |
| [[Working Agreements]] | The protocol every dev session follows (read once, follow always) |
| [[Progress Tracker]] | Live per-slice status — **updated after every slice** |
| [[Founder Review Queue]] | Everything needing founder action/decision/final-validation review — the checklist for the final pass |

## Current status (2026-09-12) — PLATFORM MVP CODE COMPLETE · AUDIT RECONCILED

- **Done: ALL SEVEN PHASES, 83/83 slices.** Phase 7 (58 slices) finished with the M12 economy engine, M13 moderation stack, trust/legal/CMP, admin core, SEO/indexability + M14 retention, and the OPS consoles — closed by **P7-CLEANUP (`6d1c832`)**: every legacy `forum*` table dropped (schema + live), `users` tightened to bible-required, canonical authority only. **A 2026-09-12 docs-vs-code audit** then verified every doc against the build and remediated the drift: the `/sell` dashboard UI and `/tools/[slug]` rating form were built (both had been claimed but never shipped), CAP-244's composer gates were wired, and a live authz bug was fixed (role-casing made `/admin/support` unreachable). **902/902 tests, typecheck/lint clean, coverage 572/572 (CI-enforcing), live on `watchful-chameleon-570`.**
- **Remaining is founder-owned only** (the consolidated checklist is [[Founder Review Queue]] — see §F for the audit's flagged items): G3 GLM + G4 classifier keys (P4 exit-gate E2E) · G6 Twilio (P5 exit-gate E2E) · legal copy publish · Readiness Category-8 calibration · design sign-offs · pre-launch gates (lawyer review, signup.mode=open).
- **Work branch:** `005-devops-automation` (PR target `001-default`).
- **2026-09-15 topology:** staff `/admin/*` now lives in `apps/admin` on port 3001 (`pnpm dev:admin`). Forum `/admin` redirects there. See 00-TOPOLOGY amendment.

## Key links

- Repo: https://github.com/contactcreateconomy/CE-MVP · work branch `005-devops-automation`
- Convex dashboard: https://dashboard.convex.dev/d/watchful-chameleon-570
- In-repo entry points: [`AGENTS.md`](https://github.com/contactcreateconomy/CE-MVP/blob/005-devops-automation/AGENTS.md) · [`docs/AGENT-START-HERE.md`](https://github.com/contactcreateconomy/CE-MVP/blob/005-devops-automation/docs/AGENT-START-HERE.md) · [`CHANGELOG.md`](https://github.com/contactcreateconomy/CE-MVP/blob/005-devops-automation/CHANGELOG.md)

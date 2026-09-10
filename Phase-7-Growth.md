# Phase 7 — Growth (P7G) — CODE COMPLETE 6/6 (2026-09-10)

SEO indexability, honest empty-states, retention drip, newsletter consent. Catalog: `docs/03-slices/SLICE-CATALOG-PHASE7-GROWTH.md`.

**Exit gate (abridged):** `assertIndexable` is the ONLY index flip; tool JSON-LD never emits AggregateRating for n<3 humans or persona/staff/editorial; sitemap only indexable URLs; `drip.release` hourly with launch floor 40; newsletter overlay is global.

| Slice | Title | Depends on | Status |
|---|---|---|---|
| P7G-01 | assertIndexable + 404/410 + density/thin/affiliate gates (FATAL-M17-01 pairing) | P4-13, P4-04, P6-06, **P7T-11**, P1-05 | ✅ 2026-09-10 `b810d39` |
| P7G-02 | JSON-LD / FAQ / sitemap / slug 301 / post-edit similarity | P7G-01, P4-04/15, P4-07 (consume) | ✅ 2026-09-10 `b810d39` |
| P7G-03 | Link-rel / OG / noindex family | P7G-01, P4-13, P6-12 | ✅ 2026-09-10 `b810d39` |
| P7G-04 | Honest empty-states + visit/since | P1-01b, P1-07, P6-03, P5-03, P7T-01 | ✅ 2026-09-10 `b810d39` |
| P7G-05 | drip.release cron — PRIMARY retention | P1-04/05, P6-06, P7A-06 (consume) | ✅ 2026-09-10 `b810d39` |
| P7G-06 | Newsletter-consent overlay + admin retention knobs | P6-07, P3-07, P1-06 | ✅ 2026-09-10 `b810d39` |

**Notes:** P7G-01 requires P7T-11 destinations to exist (indexability pairing is FATAL — never flip noindex before the 468/469 footer pages render). P7G-05's config keys are named in M14 l.64 — transcribe to the registry seed, don't invent.

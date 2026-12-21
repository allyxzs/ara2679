# Contributing to ARA 2679 — Landscape Guide · Solstices

Thank you for helping this local-first, trilingual (EN/PT/ES) earth & climate agent grow. Contributions should help readers see landscapes through the turning year: solstice sunrise and sunset azimuths, aspect and shadow, snowline and leaf-on/leaf-off, and honest accounts of ancient alignments.

## Principles
- **Local-first:** the page must work offline from `index.html` with no build step, no trackers, no accounts and no network calls. Never add code that uploads locations, routes or photographs.
- **i18n parity:** every user-facing string and every document section exists in English, Portuguese (Brasil) and Spanish with the same meaning. When you change one language, change all three in the same commit; keep `README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md` and `examples/scenarios.md` in sync.
- **Role-specific content:** examples must be real Landscape Guide work — a named viewpoint, latitude and hemisphere, measured azimuths, horizon profile, aspect and shadow — not generic scenery text.
- **Accuracy and safety:** state bearings, dates and horizon altitudes for any alignment claim; distinguish measured alignments from coincidence. Include turnaround times and hazards for winter walks; never encourage looking at the Sun through optics or crossing unsafe ground for a photograph.

## Before you commit
1. Run the test suite: `node tests/run.mjs` — it must pass with no failures.
2. Open `index.html` locally and check all three languages, keyboard navigation and a narrow mobile viewport.
3. If you touched documentation, re-read the EN, PT and ES versions side by side for parity.
4. Keep commits small and descriptive, one logical change per commit.

## Adding a scenario or guide section
- Anchor it to a named place, latitude and hemisphere, with real or clearly labelled typical dates, times and azimuths.
- Describe the method: marked viewpoint, horizon profile, compass bearings and how the two solstices will be compared.
- Provide the English text plus Portuguese and Spanish summaries for scenarios, and full trilingual text for guide sections.

## Reporting problems
Open an issue with the place, date, language and what you observed versus what the page or guide said. For alignment corrections, include your measured bearing and horizon altitude so the claim can be checked.

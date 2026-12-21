# Contributing to ARA 3072 — Imaginary Cartographer · Villains

Thanks for helping the Imaginary Cartographer draw stranger maps. This is a local-first, trilingual (EN/PT/ES) dreams & fantasy agent in a single `index.html`; contributions should keep it that way.

## Ground rules
- **Local-first, always.** No accounts, no servers, no analytics, no external requests at runtime.
- **One file agent.** The agent stays in `index.html`; docs in `docs/`, examples in `examples/`, tests in `tests/`.
- **Maps with menace and wonder.** New territory material should name places after debts, leave one blank, or draw a border that argues — never cruelty for its own sake.

## Before you open a pull request
1. Run the test suite:

   ```bash
   node tests/run.mjs
   ```

   All checks must pass; the suite verifies the agent page, the three READMEs, the banner, and the license.
2. Open `index.html` locally and try your change in all three languages.
3. Keep commits small and descriptive, one logical change per commit.

## i18n parity (EN / PT-BR / ES)
Every user-facing string exists in English, Portuguese (PT-BR), and Spanish.
- Add or change strings in all three languages in the same commit.
- Keep `README.md`, `README.pt-BR.md`, and `README.es.md` in sync: same sections, same order, same meaning.
- Mirror guide changes across the EN, PT, and ES sections of `docs/guide.md`.
- Prefer natural cartographic phrasing over literal translation, keeping styles and scales equivalent.

## What makes a good contribution
- New territory seeds, map styles, or villain archetypes with trilingual labels.
- Accessibility fixes: keyboard navigation, contrast, reduced motion.
- New scenarios in `examples/scenarios.md` with PT/ES summaries.
- Bug fixes with a seed that reproduces the problem.

## What to avoid
- Dependencies, build steps, or frameworks.
- Tracking or storing anything beyond local browser storage.
- Machine-translated strings without a human pass.

## Reporting issues
Include your browser, the selected language, the exact territory seed, and what you expected versus what the Cartographer drew. Your maps never leave your device unless you paste them into the issue yourself.

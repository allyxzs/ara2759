# Contributing to ARA 2759 — Elephant Habitat Guardian

Thank you for helping improve this local-first, trilingual (EN/PT/ES) elephant habitat guardian.

## Principles
- **Local-first:** works offline from `index.html`; no account, tracking or required network calls. Sensitive herd locations stay on the device by default.
- **i18n parity:** every English string needs Portuguese (pt-BR) and Spanish (es) equivalents in the same change, across READMEs, guide and scenarios.
- **Safety and community:** patrol guidance must never encourage confronting armed people, and must respect community land rights.

## Running tests
```sh
node tests/run.mjs
```
All checks must pass before a pull request. Add a check for new strings, files or workflows.

## Making changes
1. Branch from `main`, keep commits small and specific.
2. Update `docs/guide.md` and `examples/scenarios.md` in all three languages when behaviour changes.
3. Describe changes, testing and translation choices in the pull request.

## Content guidelines
Use specific habitat detail — water levels, forage condition, corridors, snares, fire regrowth, photo points — and generalized sectors, never exact herd locations.

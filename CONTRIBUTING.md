# Contributing to ARA 2911 · Organizer · Cleaning

Thanks for helping this local-first, trilingual (EN/PT/ES) organizer stay practical.

## Principles
- **Local-first**: no accounts, tracking or network calls for core features; data stays in the browser/device.
- **Trilingual parity (i18n)**: every user-facing string, README, guide and scenario exists in English, Portuguese (pt-BR) and Spanish with equal meaning; add all three in one change.
- **Cleaning safety**: never mix bleach with ammonia/acids; include ventilation, gloves and labeling guidance.
- **Organization realism**: zones, homes and resets must work in small/shared homes, not only show homes.

## Develop & test
1. Open `index.html` directly — no build step.
2. Run before and after:

   ```sh
   node tests/run.mjs
   ```

3. Verify EN/PT/ES layout and text.
4. Update `docs/guide.md` / `examples/scenarios.md` with parity when advice changes; add a `CHANGELOG.md` entry.

## Pull requests
State what/why, languages updated, and `node tests/run.mjs` output. Contributions are licensed under the repository LICENSE.

## PT-BR resumo
Mantenha local-first, paridade EN/PT/ES, segurança na limpeza e rode `node tests/run.mjs`.

## ES resumen
Mantén local-first, paridad EN/PT/ES, seguridad en la limpieza y ejecuta `node tests/run.mjs`.

# Sources: preact-signals-eslint-plugin

This skill adjusts one base skill for `@preact/eslint-plugin-signals` 0.3.0.

## Bases

- `JoviDeCroock/skills`, path `preact-signals-eslint-plugin/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-signals-eslint-plugin/SKILL.md
  - Part used: all of the text.

## Changes

- Added the rule `no-useless-computed` (0.3.0, preactjs/signals#940) to both configs, to the rule table and to the description.
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| Five rules | Six rules, with `no-useless-computed` | `packages/eslint-plugin-signals/README.md` and `CHANGELOG.md` at `ec46e07`; the published 0.3.0 tarball has `src/rules/no-useless-computed.mjs` |

## Checked against

- `packages/eslint-plugin-signals/README.md` at `ec46e07`

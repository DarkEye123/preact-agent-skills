# Sources: preact-signals-debugging

This skill joins two bases about signals debugging into one skill.

## Bases

- `JoviDeCroock/skills`, path `preact-signals-debugging/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-signals-debugging/SKILL.md
  - Part used: the main text: the triage, the symptom map, the reproduction standard and the debug aids.
- `preactjs/signals`, path `skills/signals-debugging/SKILL.md`
  - Commit: `ec46e0727bda0a4c72487563f8a27980503c4d17` (the `main` branch on 2026-12-09).
  - License as published: MIT (`LICENSE` of the repository, "Copyright (c) 2022-present Preact Team").
  - Link: https://github.com/preactjs/signals/blob/ec46e0727bda0a4c72487563f8a27980503c4d17/skills/signals-debugging/SKILL.md
  - Part used: the whole text, copied to `references/signals-debug-events.md`. The last change to this file is `0a0896aa949143cecbec37c4060e97cb2ddec08e` (2026-03-16). The license text is in `LICENSE-preactjs-signals`.

## Changes

- One description covers both bases, so that an agent loads one skill for a signals bug. The base `signals-debugging` was a separate skill in this repository before.
- Added to the triage: the `@preact/signals` 2.11.4 minimum for Preact 11.1.0 or later. It stays inline, because it is the first triage step. `preact-11-upgrade` owns the version rules.
- SSR split (2026-12-10): the sentence of triage step 8 ("server renders do not track rerender subscriptions") moved to `ssr/preact-ssr-hydration` (`references/compat-and-signals.md`, opt-in). Step 8 now points there. The description and the first paragraph no longer name SSR.
- Description: removed "duplicate Preact copies". They are in `preact-hooks-debugging`.
- Changed the "Next Skill" links from `preact-signals-no-build` to `preact-no-build`.
- Added to "Debug Aids": a pointer to `references/signals-debug-events.md`, and signal names with `@preact/signals-preact-transform`.
- Added links: the devtools UI package and the v11 "Debugging Signals" section.
- `references/signals-debug-events.md`: removed the frontmatter (`name`, `description`). The body is byte-identical to the base.
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| Devtools link only to `devtools-adapter` | Also `devtools-ui`, which the v11 docs name | https://preactjs.com/guide/v11/debugging.md "Debugging Signals" |

## Checked against

- https://preactjs.com/guide/v11/debugging.md
- https://preactjs.com/guide/v11/signals.md "Debugging"
- `packages/*/package.json` at `ec46e07` (package names)
- `packages/react-transform/README.md` (`DEBUG=signals:react-transform:*`)
- `packages/preact-transform/README.md`

# Sources: preact-signals-core

This skill adjusts one base skill. Only the description changed.

## Bases

- `JoviDeCroock/skills`, path `preact-signals-core/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-signals-core/SKILL.md
  - Part used: all of the text.

## Changes

- Description: removed `createModel` and added a pointer to `preact-signals-models`, so that one skill loads for a model task.
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

None found. The text was checked against the sources in the "Checked against" section.

## Checked against

- https://preactjs.com/guide/v11/signals.md: `.peek()` and `untracked()`, `batch()`, `effect()` cleanup and dispose, `action()`
- `packages/core/README.md` at `ec46e07`
- `@preact/signals-core@1.14.5` type declarations (`action`, `createModel` are exported)

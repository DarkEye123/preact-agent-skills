# Sources: preact-signals-testing

This skill adjusts one base skill for Preact 11.3.0.

## Bases

- `JoviDeCroock/skills`, path `preact-signals-testing/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-signals-testing/SKILL.md
  - Part used: all of the text.

## Changes

- Added a common mistake: an assertion right after an unmount, before the effect cleanups ran.
- Added the link to the v11 Preact Testing Library page.
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

None found. The text was checked against the sources in the "Checked against" section.

## Checked against

- https://preactjs.com/guide/v11/upgrade-guide.md "`useEffect` cleanup timing"
- https://preactjs.com/guide/v11/preact-testing-library.md
- release 11.3.0 (#5416)

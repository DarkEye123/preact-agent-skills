# Sources: preact-forms-events

This skill adjusts one base skill. Only the doc links and the description changed.

## Bases

- `JoviDeCroock/skills`, path `preact-forms-events/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-forms-events/SKILL.md
  - Part used: all of the text.

## Changes

- Changed the doc anchors to the v11 `.md` pages.
- Description: removed "hydration of form state". Hydration is in `ssr/preact-ssr-hydration`.
- SSR split (2026-12-10): the section "Hydration" moved to `ssr/preact-ssr-hydration` ("Fix Patterns", opt-in). A pointer line took its place.
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| Links to `https://preactjs.com/guide/v10/...` | Links to the `guide/v11/*.md` pages | [llms.txt](https://preactjs.com/llms.txt) |

## Checked against

- https://preactjs.com/guide/v11/forms.md: uncontrolled inputs first, `onInput` for text, `onClick` for checkbox and radio, the ref fix for rejected input
- https://preactjs.com/guide/v11/differences-to-react.md "Use `onInput` instead of `onChange`"

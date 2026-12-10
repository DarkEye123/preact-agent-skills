# Sources: preact-signals-react-integration

This skill keeps one base skill. The only change is the SSR split (see "Changes"). Its scope is React, not Preact: the review table in the root `README.md` marks it "to confirm".

## Bases

- `JoviDeCroock/skills`, path `preact-signals-react-integration/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-signals-react-integration/SKILL.md
  - Part used: all of the text.

## Changes

- SSR split (2026-12-10): the bullet "React SSR APIs do not track signals in server environments" moved to `ssr/preact-ssr-hydration` (`references/compat-and-signals.md`, opt-in). The section "SSR And Render Props" is now "Render Props", and the description no longer names SSR. One pointer line was added.
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

None found. The text was checked against the sources in the "Checked against" section.

## Checked against

- `packages/react/README.md` and `packages/react-transform/README.md` at `ec46e07`. Preact 11 does not change this skill.

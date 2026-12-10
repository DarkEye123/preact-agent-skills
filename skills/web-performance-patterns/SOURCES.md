# Sources: web-performance-patterns

This skill keeps one base skill. The only change is the SSR split (see "Changes"). It is not about Preact: the review table in the root `README.md` marks it "to confirm".

## Bases

- `JoviDeCroock/skills`, path `web-performance-patterns`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: the `SKILL.md` frontmatter says `license: MIT`, but the repository has no `LICENSE` file, and GitHub shows no license. There is no license text to copy.
  - Link: https://github.com/JoviDeCroock/skills/tree/f4aecad977ce6d82fb88020172dc2961422472ba/web-performance-patterns
  - Part used: all of the text and the `references/` folder.

## Changes

- SSR split (2026-12-10): moved to `ssr/preact-ssr-hydration` (`references/server-render-speed.md`, opt-in): the bullet "Skip work that cannot affect output" (non-reactive hooks during SSR) and the first part of the bullet about `Promise`s in SSR and template hot paths. The tip about long promise chains stays. The example "(e.g. skip non-reactive hooks during SSR)" of the priority ladder was removed. One pointer line was added. Not moved: the word "prerendered" (an APNG) in `references/rendering.md`.
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

None found. The text was checked against the sources in the "Checked against" section.

## Checked against

- The skill does not depend on the Preact version.

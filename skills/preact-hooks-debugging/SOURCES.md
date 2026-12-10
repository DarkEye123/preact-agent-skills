# Sources: preact-hooks-debugging

This skill adjusts one base skill for Preact 11.3.0.

## Bases

- `JoviDeCroock/skills`, path `preact-hooks-debugging/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-hooks-debugging/SKILL.md
  - Part used: all of the text.

## Changes

- Description: removed "mixed CJS/ESM imports" and "no-build import maps" (they are in `preact-no-build`); added "in any setup" and "effect cleanup timing".
- Added: Preact 11 core ships only ES modules, so a mixed CommonJS and ESM install is no longer a cause of two copies.
- Changed the regular expression of the duplicate-copy diagnostic. The old one matched no Preact 11 URL. The new one matched the `unpkg`, `esm.sh` and Vite dependency URLs in a local test.
- Changed the `useId` item: Preact on both sides; an SSR renderer older than 6.8.2 does not recognize Preact 11 VNodes (pointer to `preact-11-upgrade`); the 11.3.0 fixes.
- SSR split (2026-12-10): the SSR text moved to `ssr/preact-ssr-hydration` (opt-in): the `useId` rule for the server and the client (with the renderer version), and the sentence that the server output must contain the DOM for the first hydration pass. The 11.3.0 `useId` counter rule stays. The section "SSR and Effects" is now "Effects and `useId`", and the description no longer names "useId SSR mismatches". One pointer line was added.
- The cleanup timing rule stays here in full, because this skill diagnoses that symptom. `preact-11-upgrade` owns the rule.
- Added: `useEffect` cleanup timing on unmount (11.0.0 and #5416 in 11.3.0), and `Object.is` for hook arguments.
- Changed the link to the no-build skill (`preact-no-build`).
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| Links to `https://preactjs.com/guide/v10/...` | Links to the `guide/v11/*.md` pages | [llms.txt](https://preactjs.com/llms.txt) |
| `/preact(\.module)?(\?\|$\|\/hooks)/` (matches `preact.module.js`) | `/\/preact@\|\/preact\/\|\/preact(_hooks)?\.m?js/` | https://preactjs.com/guide/v11/upgrade-guide.md "Preact is distributed as ESM"; `dist/` of `preact@11.3.0` |
| "mixed CJS/ESM imports" as a cause of two copies | Removed; ESM only, `require(esm)` loads the same module | https://preactjs.com/guide/v11/upgrade-guide.md "Preact is distributed as ESM" |
| Effects described without the unmount timing | Cleanups after the paint; before the next queued rerender since 11.3.0 | https://preactjs.com/guide/v11/upgrade-guide.md "`useEffect` cleanup timing"; release 11.3.0 (#5416) |

## Checked against

- https://preactjs.com/guide/v11/hooks.md
- https://preactjs.com/guide/v11/upgrade-guide.md
- release notes 11.1.0 and 11.3.0
- `hooks/src/index.js` at tag `11.3.0` (`options.requestAnimationFrame`, `options._flushEffects`)

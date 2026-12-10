# Sources: preact-debug-warnings

This skill adjusts one base skill for Preact 11.3.0.

## Bases

- `JoviDeCroock/skills`, path `preact-debug-warnings/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-debug-warnings/SKILL.md
  - Part used: all of the text.

## Changes

- The enable example uses `import.meta.env.DEV` with a top-level `await`, as the v11 Debugging page does. Added that other bundlers use flags such as `process.env.NODE_ENV`.
- Added: the 11.3.0 nesting warnings (#5358, #5426) and the 11.2.0 rule for `on*` props that are not functions (#5345).
- Added: the component stack of errors that no boundary handles (11.0.1, #5297), `captureOwnerStack()` and `setupComponentStack()`.
- Description: removed "hydration mismatch diagnostics".
- SSR split (2026-12-10): the "Hydration mismatch" item (with the link to the hydration skill) moved to `ssr/preact-ssr-hydration` (opt-in). Its sentence "Compare the SSR string against what the browser parser actually produced" is already in the intro of that skill. The description no longer points to the hydration skill. One pointer line was added. The words `hydrate()` in "Undefined render parent" stay: they name an API.
- Changed `useRef()` to `useRef(null)` in the "Invalid event / ref" item.
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| Links to `https://preactjs.com/guide/v10/...` | Links to the `guide/v11/*.md` pages | [llms.txt](https://preactjs.com/llms.txt) |
| `createRef()` / `useRef()` | `createRef()` / `useRef(null)` | https://preactjs.com/guide/v11/upgrade-guide.md "`useRef` requires an initial value" |
| `if (process.env.NODE_ENV !== 'production') { await import('preact/debug') }` as the only example | `if (import.meta.env.DEV) { await import('preact/debug') }`; `process.env.NODE_ENV` for other bundlers | https://preactjs.com/guide/v11/debugging.md "Strip devtools from production" |

## Checked against

- https://preactjs.com/guide/v11/debugging.md
- https://preactjs.com/guide/v11/api-reference.md "captureOwnerStack"
- https://preactjs.com/guide/v11/upgrade-guide.md "React compatibility"
- release notes 11.0.1, 11.2.0 and 11.3.0
- `debug/src/index.d.ts` at tag `11.3.0`

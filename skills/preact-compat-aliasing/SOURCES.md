# Sources: preact-compat-aliasing

This skill adjusts one base skill for Preact 11.3.0.

## Bases

- `JoviDeCroock/skills`, path `preact-compat-aliasing/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-compat-aliasing/SKILL.md
  - Part used: all of the text.

## Changes

- Moved `react-dom/test-utils` above `react-dom` in the checklist, the Vite example and the webpack example, as the v11 Getting Started page does.
- Added: the Jest mapper for `react/compiler-runtime` (Preact 11.1.0, #5323).
- Added: the section "What Moves to `preact/compat` in Preact 11" (`px` suffix, `defaultProps`; `createPortal` and refs are in core).
- Added: the section "The React API Surface of `preact/compat`" (added APIs, removed `SuspenseList`, the stubs).
- Changed the doc anchors to the v11 pages. The v11 docs have no "Switching to Preact" page; the anchor is now "Aliasing React to Preact" of Getting Started.
- Added to the Jest example: `testEnvironment`, `transform` with `babel-jest` for `.mjs` files, and `transformIgnorePatterns` for Preact. Added a paragraph and a link to "Setting up Jest".
- Added to the Node SSR item: `@preact/compat` loads `preact/compat` with `require()`, so Node must support `require()` of an ES module. Added the result of a local test.
- The TypeScript item points to `preact-typescript-jsx`, which owns the `tsconfig.json` example.
- Description: "duplicate React/Preact copies" is now "React loaded next to Preact". Duplicate Preact copies are in `preact-hooks-debugging`.
- SSR split (2026-12-10): moved to `ssr/preact-ssr-hydration` (opt-in), file `references/compat-and-signals.md`: the "Node SSR" item of the alias checklist (with the local test result above), the `hydrateRoot()` part of the `preact/compat/client` item, and the pitfall that the SSR and browser bundles must agree on aliases (now in the "Hydration Contract"). The description no longer names "Node SSR aliases". One pointer line was added.
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| Links to `https://preactjs.com/guide/v10/...` | Links to the `guide/v11/*.md` pages | [llms.txt](https://preactjs.com/llms.txt) |
| `react-dom` alias above `react-dom/test-utils` | `react-dom/test-utils` first ("Must be below test-utils") | https://preactjs.com/guide/v11/getting-started.md "Aliasing in Webpack" |
| No note that `px` and `defaultProps` left core | Both are compat-only; core uses default parameters and explicit units | https://preactjs.com/guide/v11/upgrade-guide.md "Move automatic `px` suffixing ...", "Move `defaultProps` support ..."; https://preactjs.com/guide/v11/differences-to-react.md |
| Jest config with only `moduleNameMapper` | `moduleNameMapper` plus `transform` (`babel-jest`, `.mjs`) and `transformIgnorePatterns` | https://preactjs.com/guide/v11/preact-testing-library.md "Setting up Jest". Local test with Jest 30: without the transform, Jest fails with "Must use import to load ES Module: .../preact/compat/dist/compat.mjs"; with it, the test passes. |
| `forwardRef` as the way to pass refs (implied by the React surface) | `ref` is a prop; no `forwardRef` | https://preactjs.com/guide/v11/upgrade-guide.md "Refs are forwarded by default" |

## Checked against

- https://preactjs.com/guide/v11/getting-started.md
- https://preactjs.com/guide/v11/hooks.md "Compat-specific hooks"
- https://preactjs.com/guide/v11/upgrade-guide.md
- `preact@11.3.0` `package.json` `exports` (`./compat/compiler-runtime`, `./compat/client`)
- `compat/src/hooks.js` and `compat/src/index.js` at tag `11.3.0`

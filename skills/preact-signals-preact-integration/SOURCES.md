# Sources: preact-signals-preact-integration

This skill adjusts one base skill for Preact 11.3.0 and `@preact/signals` 2.11.4.

## Bases

- `JoviDeCroock/skills`, path `preact-signals-preact-integration/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-signals-preact-integration/SKILL.md
  - Part used: all of the text.

## Changes

- Added: `@preact/signals` 2.11.4 or later with Preact 11.1.0 or later.
- Added: the Preact 11 cleanup timing of `useSignalEffect`.
- Fixed the `Show And For` example: `useSignal()` was called outside a component. It is now `signal()` at module level.
- Added: how `For` caches and keys its children, and the `getKey` prop. `getKey` is in the 2.11.4 types and source, but not in the README or the Preact docs.
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| `useSignal()` calls at module level | `signal()` at module level | https://preactjs.com/guide/v11/signals.md "useSignal(initialValue)": the hook is for signals in a component |
| `For` without `getKey` | `For` with `getKey` when items move or are removed | `packages/preact/utils/src/index.tsx` at `ec46e07`; `@preact/signals@2.11.4` `utils/dist/index.d.ts` |

## Checked against

- https://preactjs.com/guide/v11/signals.md
- `packages/preact/README.md` and `packages/preact/utils/README.md` of `preactjs/signals` at `ec46e07`
- `@preact/signals@2.11.4` type declarations
- https://preactjs.com/guide/v11/upgrade-guide.md "`useEffect` cleanup timing"

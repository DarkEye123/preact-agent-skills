# Sources: preact-typescript-jsx

This skill adjusts one base skill for Preact 11.3.0.

## Bases

- `JoviDeCroock/skills`, path `preact-typescript-jsx/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-typescript-jsx/SKILL.md
  - Part used: all of the text.

## Changes

- Added: Preact 11 supports TypeScript 5.1 or later.
- Changed the "DOM props" item: import the attribute types from `preact`; use an intersection type for ARIA-union types.
- Changed the "Refs" item: refs are props, `useRef` needs an initial value, `RefObject<T>` and `createRef<T>()` types.
- Changed the custom element example to `declare global { namespace preact.JSX { ... } }` with `preact.HTMLAttributes`, as the v11 TypeScript page shows. `export {}` is now at the end.
- Added: the `Partial...` interfaces for `<a>`, `<area>`, `<img>`, `<input>` and `<select>`.
- Added: a typed `Field` example with a `ref` prop. It passed `tsc` against `preact@11.3.0`.
- Description: added "DOM attribute" types.
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| Links to `https://preactjs.com/guide/v10/...` | Links to the `guide/v11/*.md` pages | [llms.txt](https://preactjs.com/llms.txt) |
| `HTMLAttributes<HTMLElement>` inside `declare module 'preact' { namespace JSX { ... } }` | `preact.HTMLAttributes` in `declare global { namespace preact.JSX { ... } }` | https://preactjs.com/guide/v11/typescript.md "Extending `IntrinsicElements` for custom elements"; https://preactjs.com/guide/v11/upgrade-guide.md "Reduction in `JSX` namespace" |
| "extend `HTMLInputAttributes` ... or per-element JSX interfaces" | `InputHTMLAttributes` from `preact`, joined with `&` | https://preactjs.com/guide/v11/typescript.md "Inheriting HTML properties"; release 11.0.2 (#5311, #5312) |
| `useRef<T>(null)` and `createRef<T>()` with no note on refs as props | `ref` as a prop with `Ref<T>`; `useRef` with an initial value | https://preactjs.com/guide/v11/upgrade-guide.md "Refs are forwarded by default", "`useRef` requires an initial value"; release 11.0.2 (#5326) |

## Checked against

- https://preactjs.com/guide/v11/typescript.md
- https://preactjs.com/guide/v11/upgrade-guide.md
- Context7 `/preactjs/preact` (version 11.3.0)
- `tsc` 5.9.3 against `preact@11.3.0`

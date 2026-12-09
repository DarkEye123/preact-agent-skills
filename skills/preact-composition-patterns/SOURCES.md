# Sources: preact-composition-patterns

This skill adjusts one base skill from React 19 to Preact 11.3.0. The base has no `LICENSE` file, so there is no license text to copy. The frontmatter keeps `license: MIT` as the base declares it.

## Bases

- `vercel-labs/agent-skills`, path `skills/composition-patterns`
  - Commit: `5a37a6329fbad3666c3207392a6a7c0110e92efb` (the `main` branch on 2026-11-20).
  - License as published: MIT, as the `README.md` of the repository ("## License", "MIT"), its `packages/*/package.json` files and the `SKILL.md` frontmatter (`license: MIT`) say. The repository has no `LICENSE` file and no copyright notice, so there is no license text to copy. GitHub shows no license.
  - Link: https://github.com/vercel-labs/agent-skills/tree/5a37a6329fbad3666c3207392a6a7c0110e92efb/skills/composition-patterns
  - Part used: `SKILL.md` and these rule files: `architecture-avoid-boolean-props`, `architecture-compound-components`, `patterns-children-over-render-props`, `patterns-explicit-variants`, `state-context-interface`, `state-decouple-implementation`, `state-lift-state`, `react19-no-forwardref`. The last change to the folder is `a5343bd` (2026-01-28).

## Changes

- `SKILL.md`: new description with "Use when" triggers and the limits to the other skills; title "Preact Composition Patterns"; a note that the examples use only Preact core; category 4 is "Preact 11 APIs". `metadata.author` says "vercel (adjusted for Preact 11)".
- Not copied: `AGENTS.md` (the compiled full guide), `README.md`, `metadata.json` and `rules/_sections.md` / `rules/_template.md` of the base. `SKILL.md` has the index.
- Copied without changes: `architecture-avoid-boolean-props.md` and `patterns-explicit-variants.md`. They use no React API.
- `architecture-compound-components.md`, `state-context-interface.md`, `state-decouple-implementation.md` and `state-lift-state.md` got these changes:
  - React Native elements (`TextInput`, `Button`, `onChangeText`, `onPress`) are now DOM elements (`textarea`, `button`, `onInput`, `onClick`).
  - `React.ReactNode` is now `ComponentChildren`.
  - `React.RefObject<TextInput>` is now `RefObject<HTMLTextAreaElement | null>`, and `useRef(null)` is now `useRef<HTMLTextAreaElement>(null)`.
  - The examples import from `preact` and `preact/hooks`.
  - `use(Context)` is now a `useComposer()` hook that calls `useContext()`.
  - `<Context value>` is now `<Context.Provider value>`.
  - `architecture-compound-components.md`, `state-context-interface.md` and `state-lift-state.md` have a "Preact notes" part.
- `state-context-interface.md`: added a note that a provider rerenders its consumers when the `value` object changes.
- `state-decouple-implementation.md` got these changes:
  - The base example called `sync.updateInput`, but no `sync` variable exists. It now calls `updateInput`.
  - "useState, Zustand, or a server sync" is now "useState, signals, a store, or a server sync".
  - The untyped providers got types.
- `state-lift-state.md`: the `useEffect` example got a prop type and `return null`; the ref example got a type.
- `patterns-children-over-render-props.md`: `React.ReactNode` to `ComponentChildren`, `className` to `class`; the usage examples are in a component.
- `react19-no-forwardref.md` replaced by `preact11-refs-and-context.md` (own text with the same structure).
- The examples of the adjusted rules passed `tsc` against `preact@11.3.0` (with stub declarations for the names that the rules do not define).

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| `forwardRef` from React 19 discussion; `use(Context)` as the replacement of `useContext()` | `ref` as a prop; `useContext()` from `preact/hooks`; `use()` only with `preact/compat` | https://preactjs.com/guide/v11/upgrade-guide.md "Refs are forwarded by default", "React compatibility"; https://preactjs.com/guide/v11/hooks.md "Compat-specific hooks" |
| `<ComposerContext value={...}>` (React 19 context as provider) | `<ComposerContext.Provider value={...}>` | https://preactjs.com/guide/v11/context.md "Setting up a Provider". Note: `src/create-context.js` sets `Context.Provider = Context`, so both forms render; the docs show `.Provider`. |
| `React.ReactNode` | `ComponentChildren` from `preact` | https://preactjs.com/guide/v11/typescript.md "Typing children" |
| `const inputRef = useRef(null)` (untyped) | `useRef<HTMLTextAreaElement>(null)`, `RefObject<T \| null>` | https://preactjs.com/guide/v11/upgrade-guide.md "`useRef` requires an initial value"; https://preactjs.com/guide/v11/refs.md |
| `className` | `class` | https://preactjs.com/guide/v11/differences-to-react.md "Raw HTML attribute/property names" |
| `onChangeText` (React Native) | `onInput` with `event.currentTarget.value` | https://preactjs.com/guide/v11/forms.md; https://preactjs.com/guide/v11/differences-to-react.md "Use `onInput` instead of `onChange`" |

## Checked against

- https://preactjs.com/guide/v11/context.md
- https://preactjs.com/guide/v11/refs.md
- https://preactjs.com/guide/v11/typescript.md
- https://preactjs.com/guide/v11/hooks.md
- https://preactjs.com/guide/v11/upgrade-guide.md
- `src/create-context.js` at tag `11.3.0`
- `tsc` 5.9.3 against `preact@11.3.0`

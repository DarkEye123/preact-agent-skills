# Sources: preact-signals-preact-integration

This skill adjusts one base skill for Preact 11.3.0 and `@preact/signals` 2.11.4.

## Bases

- `JoviDeCroock/skills`, path `preact-signals-preact-integration/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-signals-preact-integration/SKILL.md
  - Part used: all of the text.

## Changes

- Added: the `@preact/signals` 2.11.4 minimum, with a pointer to `preact-11-upgrade`, which owns the version rules.
- Added: `useSignalEffect` follows the Preact 11 `useEffect` cleanup timing, with a pointer to `preact-11-upgrade`.
- Added the imports and the `Item` type to the `For` example (`For` comes from `@preact/signals/utils`). The item component is now `ItemRow`, so that it does not have the name of the type.
- Rewrote "useLiveSignal". The base said that the hook is for a signal reference that can change, with `useLiveSignal(selected)` for `selected: Signal<string>`. The hook wraps a plain value. With a signal it gives `Signal<Signal<T>>`, and the base example failed `tsc` (TS2345). The new example passes a prop value to a model.
- Added the section "useSignalRef" with a type-checked example.
- Fixed the utilities link. `packages/preact/utils/README.md` does not exist; the utilities are in `packages/preact/README.md` ("Utility Components and Hooks").
- Fixed the `Show And For` example: `useSignal()` was called outside a component. It is now `signal()` at module level.
- Added: how `For` caches and keys its children, and the `getKey` prop. `getKey` is in the 2.11.4 types and source, but not in the README or the Preact docs.
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| `useLiveSignal(selected)` with `selected: Signal<string>`, "guards against stale signal references" | `useLiveSignal(id)` with a plain prop value, and a note that a signal argument gives a nested signal | `useLiveSignal<T>(value: T): Signal<T>` in `packages/preact/utils/src/index.tsx` at `ec46e07` and in the 2.11.4 types; `CHANGELOG.md` 2.5.1 (#800, "Allow useLiveSignal to accept plain values"). The v11 docs (`signals.md`, "useLiveSignal(signal)") and the README show a signal argument and say that the local signal stays synchronized. The source does not unwrap it. |
| `useSignal()` calls at module level | `signal()` at module level | https://preactjs.com/guide/v11/signals.md "useSignal(initialValue)": the hook is for signals in a component |
| `For` without `getKey` | `For` with `getKey` when items move or are removed | `packages/preact/utils/src/index.tsx` at `ec46e07`; `@preact/signals@2.11.4` `utils/dist/index.d.ts` |

## Checked against

- https://preactjs.com/guide/v11/signals.md
- `packages/preact/README.md` and `packages/preact/utils/README.md` of `preactjs/signals` at `ec46e07`
- `@preact/signals@2.11.4` type declarations
- https://preactjs.com/guide/v11/upgrade-guide.md "`useEffect` cleanup timing"

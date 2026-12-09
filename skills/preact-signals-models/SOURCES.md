# Sources: preact-signals-models

This skill adjusts one base skill for `@preact/signals` 2.11.4.

## Bases

- `JoviDeCroock/skills`, path `preact-signals-models-utils/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-signals-models-utils/SKILL.md
  - Part used: all of the text, except the "Utility Components" section.

## Changes

- New name: `preact-signals-models`. The description covers models only. `Show`, `For`, `useLiveSignal` and `useSignalRef` are in `preact-signals-preact-integration`. That skill had `Show`, `For` and `useLiveSignal`. Its `useSignalRef` section was added in this repository.
- Changed the `useLiveSignal` sentence: wrap a plain input value (`useLiveSignal(props.value)`) and pass that signal to the model. The base passed a signal to the hook.
- Added the `@preact/signals-core` 1.14.4 caveat (#945): an `effect()` created inside `untracked()` or an `action()` callback (also a model method) does not belong to the model.
- Fixed the utilities links. `packages/preact/utils/README.md` and `packages/react/utils/README.md` do not exist. Added the changelog link.
- Removed the section "Utility Components" and the `For` item of "Common Mistakes". Added a pointer to `preact-signals-preact-integration`.
- Fixed a bug in the examples: `onClick={model.increment}` with `increment() { this.count.value++ }`. The action wrapper does not bind `this`, so `this` was not the model. The example now uses the closure variable and `onClick={() => model.increment()}`, as the signals docs do.
- Added the `useModel` import.
- Added the section "Read-Only Signals in the Model Interface" and the `ESNext.Disposable` note, from the signals docs.
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| `onClick={model.increment}` with `this.count` in the model | `onClick={() => model.increment()}`; closure variables | https://preactjs.com/guide/v11/signals.md "useModel(modelOrFactory)"; `action()` in `packages/core/src/index.ts` (`fn.apply(this, args)`, no bind) |
| Model interface without types | `createModel<Counter>` with `ReadonlySignal` fields | https://preactjs.com/guide/v11/signals.md "Explicit ReadonlySignal Pattern" |

## Checked against

- https://preactjs.com/guide/v11/signals.md "Models" and "API"
- `packages/core/README.md` at `ec46e07`
- `@preact/signals@2.11.4` type declarations
- Not added: `asyncComputed` and `useAsyncComputed`. They are on `main` at `ec46e07`, but not in the published `@preact/signals` 2.11.4 or `@preact/signals-core` 1.14.5.

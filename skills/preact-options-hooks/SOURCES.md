# Sources: preact-options-hooks

This skill adjusts one base skill for Preact 11.3.0.

## Bases

- `JoviDeCroock/skills`, path `preact-options-hooks/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-options-hooks/SKILL.md
  - Part used: all of the text.

## Changes

- New description in the "Use when" form, so that an agent can match it.
- Added `options.requestAnimationFrame` and `options.useDebugValue` to the table of less common hooks, as the v11 Option Hooks page lists them.
- VNode table: `__b` is the depth; the flags are `__u`.
- Component table: `__d` (dirty) and `__f` (force) replaced by the bit field `__g`.
- Added a list of Preact 11 changes to internals: removed fields, `Component.base` removed, the VNode marker `Symbol.for('pv')` (11.1.0), the internal option hook `__k` (11.3.0).
- Changed the note that the mangled names are stable across Preact 10.x: they can change in a major version.
- Removed "/ no `alternate`" from "Detecting mount vs update". `alternate` is a React fiber field.
- The `preact/hooks` link points to tag `11.3.0` in place of the `v10.x` branch. Added doc anchors.

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| `__b` = flags | `__b` = depth, `__u` = flags | `mangle.json` at tag `11.3.0` (`$_depth`, `$_flags`); also wrong in 10.29.8 |
| `__d` dirty, `__f` force | `__g` bit field (`COMPONENT_DIRTY = 1 << 3`, `COMPONENT_FORCE = 1 << 2`) | `mangle.json` (`$_bits`), `src/constants.js` at tag `11.3.0` |
| "stable across Preact 10.x" | can change in a major version | https://preactjs.com/guide/v11/options.md "Versioning and Support" |
| Link to `preact/tree/v10.x/hooks/src/index.js` | Link to tag `11.3.0` | the tag exists in `preactjs/preact` |

## Checked against

- https://preactjs.com/guide/v11/options.md
- `mangle.json`, `src/constants.js`, `src/create-element.js`, `src/component.js`, `hooks/src/index.js` at tag `11.3.0` (`961992e`)
- https://preactjs.com/guide/v11/upgrade-guide.md "Remove `Component.base` property"

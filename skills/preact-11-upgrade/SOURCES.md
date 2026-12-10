# Sources: preact-11-upgrade

This skill is own text of this repository. It has no upstream base skill.

## Bases

- Own skill `skills/preact-11/SKILL.md` at commit `eb6240c` of this repository. License: none
  yet (own text).
- The facts come from these sources. Each rule in `SKILL.md` names its source:
  - the Preact v11 docs: https://preactjs.com/guide/v11/upgrade-guide.md, `typescript.md`,
    `differences-to-react.md`, `hooks.md`, `web-components.md`, `debugging.md`, `options.md`,
    `no-build-workflows.md` (index: https://preactjs.com/llms.txt);
  - the release notes of Preact 11.0.0 to 11.3.0 (https://github.com/preactjs/preact/releases);
  - the `preactjs/preact` source at tag `11.3.0` (`961992e`): `compat/src/hooks.js`,
    `mangle.json`.

## Changes

- New name: `preact-11-upgrade` (was `preact-11`).
- New description: the skill is for an upgrade from Preact 10 and for the question "which
  release changed this". The topic skills have the same rules for daily work. Thus an agent that
  writes Preact 11 code loads a topic skill, not this one.
- Added a paragraph that names the topic skills.
- The title is "Preact 11 Upgrade".
- The `useId` rule in "Effects and hooks" names its real source. The base said that `useId`
  needs `preact-render-to-string` 6.8.2 for SSR, with `hooks.md` as the source. The 6.8.2
  minimum comes from `upgrade-guide.md`, "Ecosystem compatibility", and applies to all SSR with
  Preact 11.1.0 or later. `hooks.md`, "useId", links to that section.
- This skill owns the `@preact/signals` version rule and the `useEffect` cleanup timing rule. The
  topic skills point to it, or keep a short copy when they need the rule to be correct (see their
  `SOURCES.md`).
- SSR split (2026-12-10): the SSR text moved to `ssr/preact-ssr-hydration` (opt-in), and this
  skill keeps one pointer line:
  - the `preact-render-to-string` 6.8.2 minimum, with the note on the npm peer range
    (`>=6.7.0`), and the `preact-render-to-string` item of the description;
  - the sentence that `preact-render-to-string` still adds `px` to numbers (the `px` row of
    "Core or preact/compat" stays);
  - the `useId` sentence about a matching server render (the 11.3.0 counter rules stay);
  - the custom element item that `preact-render-to-string` does not serialize object properties;
  - the name `preact-ssr-hydration` in the paragraph about the topic skills.

## Obsolete Patterns Replaced

None. The rules were checked again on 2026-12-09 against the v11 docs (upgrade guide: refs,
React compatibility, custom event names, `useEffect` cleanup timing, ESM, ecosystem versions;
`web-components.md`: properties and attributes).

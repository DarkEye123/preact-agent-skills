# Sources: preact-render-performance

This skill takes a subset of one base skill and adjusts it from React and Next.js to Preact 11.3.0. The base has no `LICENSE` file, so there is no license text to copy. The frontmatter keeps `license: MIT` as the base declares it.

## Bases

- `vercel-labs/agent-skills`, path `skills/react-best-practices`
  - Commit: `5a37a6329fbad3666c3207392a6a7c0110e92efb` (the `main` branch on 2026-11-20).
  - License as published: MIT, as the `README.md` of the repository ("## License", "MIT"), its `packages/*/package.json` files and the `SKILL.md` frontmatter (`license: MIT`) say. The repository has no `LICENSE` file and no copyright notice, so there is no license text to copy. GitHub shows no license.
  - Link: https://github.com/vercel-labs/agent-skills/tree/5a37a6329fbad3666c3207392a6a7c0110e92efb/skills/react-best-practices
  - Part used: 28 of the 70 rule files in `rules/` (the list is in `SKILL.md`). The last change to the folder is `dc8367e` (2026-04-14). The rule `rendering-hydration-no-flicker` went to `ssr/preact-ssr-hydration`.

## Changes

- `SKILL.md`: own text. The base `SKILL.md`, `AGENTS.md`, `README.md`, `metadata.json`, `rules/_sections.md` and `rules/_template.md` are not copied. The file names of the rules are the same as in the base.
- All rules: `className=` changed to `class=`. The "React Compiler" notes are removed: the Preact docs do not describe the React Compiler.
- Copied without other changes: `rerender-dependencies`, `rerender-derived-state`, `rerender-lazy-state-init`, `rerender-simple-expression-in-memo`, `rerender-split-combined-hooks`, `rendering-content-visibility`, `rendering-animate-svg-wrapper`, `rendering-svg-precision`.
- Imports from `preact/hooks`, `preact/compat` or `preact-iso` added where a rule uses an API that does not come from `preact/hooks` or where the rule is about the hook.
- `rerender-defer-reads`: `useSearchParams` (Next.js) replaced by `useLocation()` of `preact-iso`.
- `rerender-memo`, `rerender-memo-with-default-value`: added that `memo` comes from `preact/compat`.
- `rerender-no-inline-components`: "React" changed to "Preact" in the explanation; `Props` types added.
- `rerender-use-ref-transient-values`: number `style` values changed to strings with `px`; added a note.
- `rerender-derived-state-no-effect`, `rerender-move-effect-to-event`, `advanced-init-once`: the `react.dev` references are kept and marked as React docs.
- `rendering-hoist-jsx`: added how Preact skips a component when it gets the same VNode object again.
- `rendering-conditional-render`: added which values Preact renders as text.
- `client-passive-event-listeners`: added that Preact JSX handlers cannot be passive.
- `advanced-init-once`: removed "runs twice in dev"; added that Preact `StrictMode` is an alias of `Fragment`.
- `advanced-event-handler-refs`, `advanced-use-latest`, `advanced-effect-event-deps`: `useEffectEvent` from `preact/compat`; added parameter types; added the identity note.
- `bundle-barrel-imports`: rewritten. Removed the Next.js `optimizePackageImports` part and the Next.js measurements; the example uses `lodash-es`.
- `bundle-dynamic-imports`: rewritten with `lazy` and `Suspense` from `preact/compat`, and `lazy` with `Route` from `preact-iso`.
- `bundle-defer-third-party`: rewritten. The Next.js layout and `@vercel/analytics` example is now a dynamic `import()` after `render()`.
- `bundle-conditional`, `bundle-preload`: `React.Dispatch<React.SetStateAction<T>>` changed to `Dispatch<StateUpdater<T>>`; removed the sentence about SSR bundles (a Next.js build claim); added a `preact-iso` `preload()` example.
- Not taken from the base: 41 rule files. The reasons are in `SKILL.md` "Not Included".
  - `async-*`: 6 files.
  - `server-*`: 10 files.
  - `js-*`: 14 files.
  - `client-*`: `client-swr-dedup`, `client-event-listeners`, `client-localstorage-schema`.
  - `bundle-*`: `bundle-analyzable-paths`.
  - `rendering-*`: `rendering-activity`, `rendering-resource-hints`, `rendering-script-defer-async`, `rendering-usetransition-loading`, `rendering-hydration-suppress-warning`.
  - `rerender-*`: `rerender-transitions`, `rerender-use-deferred-value`.
  - Count: 28 taken, 1 moved to `ssr/preact-ssr-hydration`, 41 not taken; 70 in all.
- SSR split (2026-12-10): moved to `ssr/preact-ssr-hydration` (opt-in): the sentence "Use the same pattern after `hydrate()`" of `bundle-defer-third-party` (now in its "Fix Patterns", with a link to the rule), the words `suppressHydrationWarning` in "Not Included" (now in its "Hydration Contract"), and the SSR clause of the description. In `bundle-defer-third-party`, "after the first render or hydration" is now "after the first render", and `impactDescription` is "loads after the first render". In `bundle-dynamic-imports`, the pointer sentence for browser-only content now says "For SSR, see `ssr/preact-ssr-hydration` (opt-in)". The words "`ssr: false`" stay: they name the Next.js option that the rule replaces.
- The TSX examples passed `tsc` against `preact@11.3.0`, `preact-iso@2.12.2` and `lodash-es` (with stub declarations for the names that the rules do not define). The two examples of `rerender-memo-with-default-value` have a `// ...` body. They got a `return null` line, so that they type-check.
- `rerender-lazy-state-init`: removed the `react` tag from the frontmatter.

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| `next/dynamic` with `ssr: false` | `lazy` from `preact/compat` with `Suspense`, or `lazy` from `preact-iso` | https://preactjs.com/guide/v11/api-reference.md "lazy", "Suspense"; https://preactjs.com/guide/v11/preact-iso.md "lazy()" |
| `void import(...)` preload only | Also `lazy().preload()` of `preact-iso` | https://preactjs.com/guide/v11/preact-iso.md "lazy()" |
| `useSearchParams()` (Next.js) | `useLocation().query` of `preact-iso`, or `window.location.search` | https://preactjs.com/guide/v11/preact-iso.md "useLocation()" |
| `memo` from React | `memo` from `preact/compat` | https://preactjs.com/guide/v11/api-reference.md "memo" |
| `useEffectEvent` from `react`, "creates a stable function reference" | `useEffectEvent` from `preact/compat`; not in dependency arrays; the identity note | https://preactjs.com/guide/v11/hooks.md "useEffectEvent"; `compat/src/hooks.js` at tag `11.3.0` |
| `style={{ width: 8, left: lastX }}` | `style={{ width: '8px', left: `${lastX}px` }}` | https://preactjs.com/guide/v11/upgrade-guide.md "Move automatic `px` suffixing for style properties into `preact/compat`" |
| "runs twice in dev" (React `StrictMode`) | Removed | https://preactjs.com/guide/v11/api-reference.md "StrictMode" |
| `React.Dispatch<React.SetStateAction<boolean>>` | `Dispatch<StateUpdater<boolean>>` from `preact/hooks` | `preact@11.3.0` `hooks/src/index.d.ts` |
| `useTransition`, `useDeferredValue` as performance tools | Not included; stubs in Preact | https://preactjs.com/guide/v11/hooks.md "useDeferredValue", "useTransition" |

## Checked against

- https://preactjs.com/guide/v11/hooks.md
- https://preactjs.com/guide/v11/api-reference.md
- https://preactjs.com/guide/v11/preact-iso.md
- https://preactjs.com/guide/v11/upgrade-guide.md
- `src/diff/index.js`, `src/diff/children.js`, `src/diff/props.js`, `compat/src/hooks.js`, `compat/src/suspense.js` at tag `11.3.0`
- `tsc` 5.9.3

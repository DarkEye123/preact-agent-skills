# Audit against Preact 11.3.0

This audit compares each upstream skill in `skills/` with Preact 11.3.0. Each section quotes the
skill line exactly. Then it gives the correct rule and its source. The audit does not change the
upstream files. The own skill `preact-11` states the correct rules.

- Audit date: 2026-12-09.
- Upstream commits: `JoviDeCroock/skills` at `f4aecad`, `preactjs/signals` at `ec46e07`.
- Versions on npm on the audit date: `preact` 11.3.0, `@preact/signals` 2.11.4,
  `@preact/signals-core` 1.14.5, `preact-render-to-string` 6.8.3.

Why drift is likely: the last commit of `JoviDeCroock/skills` is from 2026-09-15. Preact 11.0.0
shipped on 2026-09-30, 11.2.0 on 2026-11-06 and 11.3.0 on 2026-12-05.

## Contents

- [Method and sources](#method-and-sources)
- [Leads from the external report](#leads-from-the-external-report) — verified or wrong
- [Drift for all JoviDeCroock skills](#drift-for-all-jovidecroock-skills) — the v10 doc links
- [preact-typescript-jsx](#preact-typescript-jsx)
- [preact-compat-aliasing](#preact-compat-aliasing)
- [preact-no-build-vite-setup](#preact-no-build-vite-setup)
- [preact-hooks-debugging](#preact-hooks-debugging)
- [preact-debug-warnings](#preact-debug-warnings)
- [preact-options-hooks](#preact-options-hooks)
- [preact-forms-events](#preact-forms-events)
- [preact-ssr-prerendering](#preact-ssr-prerendering)
- [preact-hydration-mismatches](#preact-hydration-mismatches)
- [preact-signals-core](#preact-signals-core)
- [preact-signals-preact-integration](#preact-signals-preact-integration)
- [preact-signals-models-utils](#preact-signals-models-utils)
- [preact-signals-testing](#preact-signals-testing)
- [preact-signals-eslint-plugin](#preact-signals-eslint-plugin)
- [preact-signals-debugging](#preact-signals-debugging)
- [preact-signals-react-integration](#preact-signals-react-integration)
- [preact-signals-no-build](#preact-signals-no-build)
- [web-performance-patterns](#web-performance-patterns)
- [signals-debugging](#signals-debugging)

## Method and sources

The audit used these sources. The short names in brackets are used in the sections below.

- [UG] https://preactjs.com/guide/v11/upgrade-guide.md
- [TS] https://preactjs.com/guide/v11/typescript.md
- [DR] https://preactjs.com/guide/v11/differences-to-react.md
- [GS] https://preactjs.com/guide/v11/getting-started.md
- [NB] https://preactjs.com/guide/v11/no-build-workflows.md
- [DBG] https://preactjs.com/guide/v11/debugging.md
- [OPT] https://preactjs.com/guide/v11/options.md
- [HOOKS] https://preactjs.com/guide/v11/hooks.md
- [REL] the release notes of 11.0.0 to 11.3.0 on https://github.com/preactjs/preact/releases
- [PKG] a fresh `npm i preact@11.3.0 @preact/signals@2.11.4` in a temporary folder
- [SRC] the `preactjs/preact` source at tag `11.3.0` (`961992e`), for example `mangle.json`,
  `src/constants.js`, `src/internal.d.ts` and `hooks/src/index.js`
- [TSC] a local type check with TypeScript 5.9.3 against `preact@11.3.0`. The same files were also
  checked against `preact@10.29.8` to confirm that the error is new in Preact 11.

## Leads from the external report

| Lead | Result | Evidence |
| --- | --- | --- |
| Preact 11 needs TypeScript 5.1 or later. | **[verified]** | [UG] "Supported TypeScript Versions": "TS v5.1 will be the new minimum supported version for the 11.x release line." Note: a small JSX test also passed with TypeScript 5.0.4. 5.1 is the documented minimum, not a break that the test showed. |
| 11.2.0 changed the element attribute types, the `<input>` and `<select>` unions, and the `createRef` type. | **[wrong]** (wrong release) | These changes shipped in **11.0.2**, not 11.2.0. [REL] 11.0.2, "Types": #5311 (discriminated unions for dynamic `input` and `select` props), #5312 (accessible element attribute types are the default), #5326 (`createRef` nullability, no default `any`). The 11.2.0 notes have no "Types" section. |
| 11.1.0 and later need `@preact/signals` 2.11.4 or later. | **[verified]** | [REL] 11.1.0, "Compatibility": "The new VNode marker requires `@preact/signals` 2.11.4 or later and `preact-render-to-string` 6.8.2 or later". [UG] "Ecosystem compatibility" says the same. |
| Preact 11 is ESM only. | **[verified]** | [UG] "Preact is distributed as ESM": the `.module.js`, CommonJS and UMD bundles are removed. [PKG] `dist/` has only `preact.mjs`. Exceptions: some `preact/compat` entries, for example `preact/compat/server`, keep CommonJS wrappers. |
| 11.3.0 added `preact/debug` nesting warnings. | **[verified]** | [REL] 11.3.0, "Features": "Warn on deeply nested illegal HTML structures in `preact/debug`" (#5358, #5426). |
| 11.3.0 changed when the cleanups of an unmounted component run (#5416). | **[verified]** | [REL] 11.3.0: "Run cleanups of unmounted components before a queued rerender (#5416)". [SRC] `hooks/src/index.js` sets `options._flushEffects`, and `src/component.js` calls it before each queued rerender. The cleanups still run after the paint ([UG] "`useEffect` cleanup timing", 11.0.0), but now no later than the next queued rerender. |

Other finding: [PKG] `preact@11.3.0` declares the peer dependency
`"preact-render-to-string": ">=6.7.0"`. [REL] 11.1.0 and [UG] require 6.8.2 or later. Thus npm
does not warn about 6.7.x.

## Drift for all JoviDeCroock skills

Nine skills link to the Preact 10 docs (`https://preactjs.com/guide/v10/...`):
`preact-typescript-jsx`, `preact-compat-aliasing`, `preact-hooks-debugging`,
`preact-no-build-vite-setup`, `preact-debug-warnings`, `preact-ssr-prerendering`,
`preact-forms-events`, `preact-hydration-mismatches` and `preact-signals-no-build`.
`preact-options-hooks` links to the `v10.x` branch of the source.

- Correct rule: use the `guide/v11/` pages. For agents, use the `.md` form, for example
  https://preactjs.com/guide/v11/typescript.md. The index is https://preactjs.com/llms.txt.

The sections below do not repeat this item.

## preact-typescript-jsx

1. Skill:

   > `'my-widget': HTMLAttributes<HTMLElement> & { label?: string };`

   in the `declare module 'preact' { namespace JSX { ... } }` example.

   - Wrong for 11.3.0. [TSC] reports `error TS2552: Cannot find name 'HTMLAttributes'`. The same
     file compiles against 10.29.8.
   - Correct rule: Preact 11 keeps only the types that TypeScript needs in the `JSX` namespace.
     `HTMLAttributes` and the per-element types are in the `preact` namespace. Import
     `HTMLAttributes` from `preact`, or use `declare global { namespace preact.JSX { ... } }` with
     `preact.HTMLAttributes`. Both forms passed [TSC].
   - Source: [UG] "Reduction in `JSX` namespace"; [TS] "Extending `IntrinsicElements` for custom
     elements".

2. Skill:

   > **DOM props**: extend `HTMLInputAttributes`, `HTMLAttributes`, or per-element JSX interfaces.

   - Wrong for 11.3.0:
     - `HTMLInputAttributes` does not exist in 10.29.8 or 11.3.0. The name is
       `InputHTMLAttributes`.
     - In 11, `InputHTMLAttributes` is a type with a discriminated union of ARIA roles. An
       interface cannot extend it. [TSC] reports `error TS2312: An interface can only extend an
       object type or intersection of object types with statically known members.` The same code
       with `JSX.InputHTMLAttributes` compiles against 10.29.8.
     - The per-element types are not "JSX interfaces" in 11. They are in the `preact` namespace.
   - Correct rule: use an intersection type, for example
     `type InputProps = InputHTMLAttributes & { ... }`, with `InputHTMLAttributes` imported from
     `preact`. To augment `<a>`, `<area>`, `<img>`, `<input>` or `<select>`, augment the
     `Partial...HTMLAttributes<T>` interface, for example `PartialAnchorHTMLAttributes<T>`.
   - Source: [TS] "Inheriting HTML properties" and "Extending per-element interfaces for custom
     attributes"; [UG] "Reduction in `JSX` namespace"; [REL] 11.0.2 (#5311, #5312).

3. Skill:

   > **Refs**: `createRef<T>()` and `useRef<T>(null)` need element generics under strict null checks.

   - Missing for 11.3.0:
     - `useRef` needs an initial value. `useRef<number>()` fails with
       `error TS2554: Expected 1 arguments, but got 0.` [TSC]
     - `RefObject<T>` describes a `current` of type `T`. Add `null` to the type argument where
       necessary, for example `RefObject<HTMLElement | null>`.
     - `createRef<T>()` returns `RefObject<T | null>` and has no default `any` type.
   - Source: [UG] "`useRef` requires an initial value"; [REL] 11.0.2 (#5326); [PKG]
     `hooks/src/index.d.ts` and `src/index.d.ts`.

4. Missing: Preact 11 supports TypeScript 5.1 or later. Source: [UG] "Supported TypeScript
   Versions".

5. Missing: refs are props in Preact 11. A function component gets `ref` in its props, so
   `forwardRef` is not necessary. `preact/compat` does not forward refs to class components.
   Source: [UG] "Refs are forwarded by default".

## preact-compat-aliasing

1. Skill:

   > Observed risk areas: Radix/floating-ui event behavior, newer React API surface, type conflicts, and mixed module hook failures.

   - Missing for 11.3.0: the React API surface of `preact/compat` changed.
     - Added: `use()`, `useEffectEvent()`, the `getServerSnapshot` argument of
       `useSyncExternalStore()`, the context argument of `Children.map()` and
       `Children.forEach()`. Source: [UG] "React compatibility".
     - Removed: `SuspenseList`. Source: [UG] "Remove `SuspenseList` from `preact/compat`".
     - Stubs: `useTransition()` returns `[false, startTransition]`, `startTransition(cb)` calls
       `cb()` at once, and `useDeferredValue(val)` returns `val`. There is no concurrent
       rendering. Source: [SRC] `compat/src/hooks.js`.

2. Missing: some React behavior moved from core into `preact/compat` in Preact 11. Code that
   needs it must import from `preact/compat`:
   - the `px` suffix for numeric style values;
   - `defaultProps`.

   Source: [UG] "Move automatic `px` suffixing ..." and "Move `defaultProps` support into
   `preact/compat`"; [DR] "Numeric `style` values aren't suffixed with `px`".

3. Missing: `createPortal` is in core (`import { createPortal } from 'preact'`). It is not a
   reason to add `preact/compat`. Source: [UG] "Portals in core".

4. Missing: with `preact/compat`, refs are not forwarded to class components. Core Preact
   forwards refs to class components and function components. Source: [UG] "Refs are forwarded
   by default".

5. Missing: 11.1.0 adds `preact/compat/compiler-runtime` for apps that React Compiler compiled.
   A prefix alias (`react` to `preact/compat` in Vite or webpack) resolves
   `react/compiler-runtime` to it. An exact-match mapper, such as the Jest example
   `'^react$': 'preact/compat'`, does not. Source: [REL] 11.1.0 (#5323); [PKG] `exports` of
   `preact/package.json`.

## preact-no-build-vite-setup

1. Skill:

   > `"preact": "https://esm.sh/preact@10",`
   > `"preact/": "https://esm.sh/preact@10/",`
   > `"htm/preact": "https://esm.sh/htm@3/preact"`

   - Wrong for 11.3.0:
     - The map pins Preact 10.
     - `https://esm.sh/htm@3/preact` without `?external=preact` imports esm.sh's own
       `/preact?target=es2022`. On 2026-12-09 that resolves to `preact@11.3.0`. With this map, the
       page loads two Preact copies (10.x and 11.3.0). `preact/hooks` then fails with the `render`
       of `htm/preact`.
   - Correct rule: map Preact 11, and add `?external=preact` to `htm/preact`. For example:
     `"preact": "https://esm.sh/preact@11.3.0"` and
     `"htm/preact": "https://esm.sh/htm@3.1.1/preact?external=preact"`.
   - Source: [NB] "Basic Usage" uses `?external=preact`; a `curl` of
     `https://esm.sh/htm@3/preact` on 2026-12-09.

2. Skill:

   > Use an unpinned major so the CDN serves the latest patch:

   - Drift: with Preact 11.1.0 and later, the minor versions of the ecosystem packages matter.
     `@preact/signals` must be 2.11.4 or later and `preact-render-to-string` must be 6.8.2 or
     later. An unpinned `@preact/signals@2` is safe only when the CDN serves 2.11.4 or later.
   - Source: [UG] "Ecosystem compatibility".

3. Missing: Preact 11 ships only ES modules (`.mjs`). UMD files and direct imports such as
   `preact/dist/preact.min.js` are removed. Use ESM imports or an ESM CDN. Source: [UG] "Preact
   is distributed as ESM".

## preact-hooks-debugging

1. Skill:

   > `.filter(n => /preact(\.module)?(\?|$|\/hooks)/.test(n));`

   - Wrong for 11.3.0: the Preact 11 files are `.mjs` files (`dist/preact.mjs`,
     `hooks/dist/hooks.mjs`), and `preact.module.js` is removed. A local test of the regular
     expression matched none of these URLs:
     - `https://unpkg.com/preact@11.3.0/dist/preact.mjs`
     - `https://unpkg.com/preact@11.3.0/hooks/dist/hooks.mjs`
     - `https://esm.sh/preact@11.3.0/es2022/preact.mjs`
     - `http://localhost:5173/node_modules/.vite/deps/preact.js?v=1`

     It also did not match `https://unpkg.com/preact@10.29.8/dist/preact.module.js`.
   - Correct rule: filter the resource names for `preact` and a version or a path, for example
     `/\/preact@|\/preact\/|\/preact(_hooks)?\.m?js/`. Compare the versions and the hosts of the
     results.
   - Source: [PKG] `node_modules/preact/dist/` and `hooks/dist/`; [UG] "Preact is distributed as
     ESM".

2. Skill (description):

   > mixed CJS/ESM imports

   - Drift: Preact 11 core has no CommonJS bundle. `require('preact')` loads the ES module in
     runtimes with `require(esm)`, so it gets the same module instance. A mixed CJS and ESM
     install is no longer a cause of two core copies. The CommonJS wrappers of some
     `preact/compat` entries, for example `preact/compat/server`, still exist.
   - Source: [UG] "Preact is distributed as ESM".

3. Skill:

   > `useId()` requires compatible Preact on both server and client, plus a compatible `preact-render-to-string` version. Upgrade together.

   - Missing for 11.3.0:
     - Preact 11.1.0 and later need `preact-render-to-string` 6.8.2 or later. [UG]
       "Ecosystem compatibility"; [HOOKS] "useId".
     - 11.3.0 fixed two `useId` bugs. The counter now stays across repeated `render()` calls on
       the same container (#5370). Each Suspense boundary has its own counter, so out-of-order
       resolution does not give different ids (#5402, #5423). Source: [REL] 11.3.0.

4. Skill:

   > `useEffect()` runs after paint; `useLayoutEffect()` runs during commit.

   - Missing for 11.3.0: when a component unmounts, its `useEffect` cleanups run after the paint,
     not during the unmount. Since 11.3.0, they run before the next queued rerender at the
     latest. Use `useLayoutEffect` when a cleanup must run before the DOM changes.
   - Source: [UG] "`useEffect` cleanup timing"; [REL] 11.3.0 (#5416).

5. Skill:

   > In tests, wrap updates with `act()` from `@testing-library/preact` (or your test harness's equivalent) so effects flush before assertions.

   - Missing for 11.3.0: tests that assert right after an unmount must flush the effects first.
     The cleanups of `useEffect` do not run during the unmount.
   - Source: [UG] "`useEffect` cleanup timing".

6. Missing: hook arguments use `Object.is` in Preact 11. For example, a second `setState(NaN)`
   does not rerender, and `NaN` is a stable dependency. Source: [UG] "`Object.is` for equality
   checks in hook arguments".

## preact-debug-warnings

1. Skill:

   > **Invalid table or paragraph nesting** — browsers silently wrap or close tags, causing VDOM/DOM divergence.

   - Missing for 11.3.0: `preact/debug` now warns about deeply nested illegal HTML structures. It
     follows the namespaces of the HTML parser for SVG and MathML content.
   - Source: [REL] 11.3.0 (#5358, #5426); [SRC] `debug/src/debug.js`.

2. Skill:

   > `preact/debug` extends warnings with a component stack trace showing the path from the root to the offending VNode.

   - Missing for 11.3.0: `preact/debug` exports `captureOwnerStack()` and
     `setupComponentStack()`. Since 11.0.1, it logs the component stack of errors that no error
     boundary handles.
   - Source: [UG] "React compatibility"; [REL] 11.0.1 (#5297); [PKG] `debug/src/index.d.ts`.

3. Skill:

   > `if (process.env.NODE_ENV !== 'production') {`

   - Not wrong, but the v11 docs use `if (import.meta.env.DEV)` for Vite. They name
     `process.env.NODE_ENV` as the flag of other bundlers.
   - Source: [DBG] "Strip devtools from production".

## preact-options-hooks

1. Skill:

   > | flags | `__b` | `number` | Internal diff flags / start offset |

   - Wrong for 11.3.0: `__b` on a VNode is `_depth`. The flags are `_flags`, mangled to `__u`. The
     bits in the skill are still correct: `1 << 7` is `MODE_SUSPENDED` and `1 << 5` is
     `MODE_HYDRATE`. This item was already wrong in 10.29.8, which has the same two mappings.
   - Source: [SRC] `mangle.json` (`"$_depth": "__b"`, `"$_flags": "__u"`), `src/constants.js`.

2. Skill:

   > | dirty | `__d` | `boolean` | Whether component is queued for re-render |
   > | force | `__f` | `boolean` | Whether `forceUpdate()` was called |

   - Wrong for 11.3.0: Preact 11 removed `_dirty` and `_force`. A component has one bit field,
     `_bits`, mangled to `__g`. `COMPONENT_DIRTY` is `1 << 3` and `COMPONENT_FORCE` is `1 << 2`.
     In 11, `__f` on a component is `_hasScuFromHooks`.
   - Source: [SRC] `mangle.json` (`"$_bits": "__g"`, `"$_hasScuFromHooks": "__f"`, no `$_dirty`,
     no `$_force`), `src/constants.js`, `src/component.js`.

3. Skill:

   > The mangled names (`__b`, `__r`, `__c`, `__h`, `__e`, etc.) are stable across Preact 10.x and are the canonical way to access internals

   - Drift: the docs say that the option hooks and the internal objects that they expose (for
     example VNodes) can change in a major version without an extended announcement. Preact 11
     changed some component internals (item 2). The option hook names in the skill table
     (`__b`, `__r`, `diffed`, `__c`, `unmount`, `__h`) are still correct in 11.3.0.
   - Source: [OPT] "Versioning and Support"; [SRC] `mangle.json`, `src/diff/index.js`.

4. Skill:

   > Preact 10.x mangles internal properties.

   - Missing for 11.3.0:
     - Since 11.1.0, a VNode has the marker `constructor: Symbol.for('pv')`. `isValidElement`
       checks this marker. A tool that creates VNode-like objects must set it.
     - 11.3.0 adds the internal option hook `_flushEffects` (mangled `__k`). `preact/hooks` uses
       it to run the passive cleanups of unmounted components before a queued rerender.
     - `Component.base` is removed. Use `this.__v.__e` for the DOM of a component.
   - Source: [REL] 11.1.0 (#5335), 11.3.0 (#5416); [SRC] `src/constants.js`,
     `src/create-element.js`, `src/internal.d.ts`; [UG] "Remove `Component.base` property".

## preact-forms-events

No drift found in the rules. The `onInput` and `onChange` rules, the controlled-input rule and the
`FormData` example agree with the v11 docs ([DR] "Use `onInput` instead of `onChange`";
https://preactjs.com/guide/v11/forms.md, "Controlled & Uncontrolled Components").

## preact-ssr-prerendering

1. Skill:

   > On Preact v10, avoid async/lazy boundaries that resolve to zero nodes or multiple sibling nodes during resumed hydration — wrap them in one stable element.

   - Missing for 11.3.0: the rule applies only to Preact 10. Hydration 2.0 in Preact 11 accepts 0
     or 2 and more DOM nodes for each async boundary. It also resumes against streamed SSR output
     with stable comment markers.
   - Source: [UG] "Hydration 2.0".

2. Missing: Preact 11.1.0 and later need `preact-render-to-string` 6.8.2 or later. Older versions
   do not recognize Preact 11 VNodes and can give errors or empty output. Source: [UG] "Ecosystem
   compatibility".

3. Missing: `preact-render-to-string` still adds `px` to numeric style values. Preact 11 core does
   not. The server markup and the client render can then differ. Write the units yourself. Source:
   [UG] "Move automatic `px` suffixing ...".

4. Missing: the third argument of `render()` (`replaceNode`) is removed. Use `preact-root-fragment`
   to render into a part of a container. Source: [UG] "Remove `replaceNode` parameter from
   `render()`".

## preact-hydration-mismatches

1. Skill:

   > Use `useId()` only when both server and client run compatible Preact and `preact-render-to-string` versions.

   - Missing for 11.3.0: the compatible version is `preact-render-to-string` 6.8.2 or later. 11.3.0
     also fixed `useId` mismatches when Suspense boundaries resolve out of order (#5402, #5423).
   - Source: [UG] "Ecosystem compatibility"; [REL] 11.3.0.

2. Skill:

   > On Preact v10, avoid lazy/Suspense boundaries that resolve to `null`, an empty Fragment, or multiple sibling DOM nodes during resumed hydration.

   - Missing for 11.3.0: Preact 11 accepts 0 or 2 and more DOM nodes for each async boundary. Keep
     the rule only for Preact 10.
   - Source: [UG] "Hydration 2.0".

3. Missing: a numeric style value is a mismatch source in Preact 11. The server adds `px`, but
   the client core does not. Source: [UG] "Move automatic `px` suffixing ...".

## preact-signals-core

No drift found. The skill is about `@preact/signals-core`, which does not depend on the Preact
version. [PKG] `@preact/signals` 2.11.4 re-exports `signal`, `computed`, `effect`, `batch`,
`untracked`, `action` and `createModel`.

## preact-signals-preact-integration

1. Missing: Preact 11.1.0 and later need `@preact/signals` 2.11.4 or later. Older versions do not
   recognize Preact 11 VNodes. Source: [REL] 11.1.0; [UG] "Ecosystem compatibility".

2. Missing: `useSignalEffect` uses `useEffect`. In Preact 11, its cleanup on unmount runs after the
   paint, not during the unmount. The callback does not run again after the unmount. Source: [UG]
   "`useEffect` cleanup timing"; `packages/preact/src/index.ts` of `preactjs/signals`
   (`useSignalEffect`).

3. Not version drift, but wrong in the example:

   > `const showDetails = useSignal(false);`
   > `const items = useSignal<Item[]>([]);`

   These hook calls are outside a component. Use `signal()` at module level, or call
   `useSignal()` inside `App`.

## preact-signals-models-utils

No drift found in the skill text. The version rule of
[preact-signals-preact-integration](#preact-signals-preact-integration) item 1 also applies here.

## preact-signals-testing

1. Skill:

   > Forgetting to unmount rendered components so effects keep running.

   - Missing for 11.3.0: after an unmount, the `useEffect` cleanups (also of `useSignalEffect`) run
     after the paint. A test that asserts right after the unmount must flush the effects first,
     for example with `act()`.
   - Source: [UG] "`useEffect` cleanup timing"; [REL] 11.3.0 (#5416).

## preact-signals-eslint-plugin

No drift found. The plugin rules do not depend on the Preact version.

## preact-signals-debugging

1. Skill:

   > Confirm package names and versions: `@preact/signals-core`, `@preact/signals`, `@preact/signals-react`, `@preact/signals-react-transform`, `preact`, `react`.

   - Missing for 11.3.0: with Preact 11.1.0 and later, `@preact/signals` older than 2.11.4 does not
     recognize Preact VNodes. The symptoms are errors or empty output. Check this version first.
   - Source: [UG] "Ecosystem compatibility"; [REL] 11.1.0.

## preact-signals-react-integration

No drift found. The skill is about `@preact/signals-react` and React. Preact 11 does not change
it.

## preact-signals-no-build

1. Skill:

   > `"preact": "https://esm.sh/preact@10.23.1",`
   > `"@preact/signals": "https://esm.sh/@preact/signals@2.0.4?external=preact"`

   - Wrong for 11.3.0: with Preact 11.1.0 and later, `@preact/signals` must be 2.11.4 or later.
     Version 2.0.4 does not recognize Preact 11 VNodes. Pin Preact 11 and `@preact/signals`
     2.11.4 together. Keep `?external=preact` on each URL.
   - Source: [UG] "Ecosystem compatibility"; [REL] 11.1.0; [PKG] `@preact/signals@2.11.4`
     declares the peer `preact: ">= 10.25.0 || >=11.0.0-0"`.

## web-performance-patterns

No drift found. The skill and its references do not depend on the Preact version.

## signals-debugging

No drift found. The skill is about `@preact/signals-debug` (1.5.0 on npm) and
`@preact/signals-agent-vite` (0.1.4 on npm). It does not depend on the Preact version. [SRC] of
`preactjs/signals` at `ec46e07` exports `signalsVite()` from `packages/vite-plugin/src/index.ts`.

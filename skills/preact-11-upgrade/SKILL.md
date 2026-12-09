---
name: preact-11-upgrade
description: "Use when you upgrade a project or a library from Preact 10 to Preact 11 (11.0 to 11.3), or when you must know which Preact 11 release changed a behavior: ESM-only packages, the minimum versions of TypeScript, `@preact/signals` and `preact-render-to-string`, behavior that moved to `preact/compat`, refs as props, the reduced `JSX` namespace, `useEffect` cleanup timing, custom event names, custom elements and removed APIs."
---

# Preact 11 Upgrade

Rules for an upgrade to Preact 11.0 to 11.3.0. Each rule names its source.

The topic skills in this repository have the same rules for daily work, for example
`preact-typescript-jsx`, `preact-compat-aliasing`, `preact-hooks-debugging` and
`preact-ssr-hydration`. Use this skill for the upgrade checklist. The doc pages are at
`https://preactjs.com/guide/v11/<page>.md`. The release notes are at
`https://github.com/preactjs/preact/releases`.

## Contents

- [Versions and packages](#versions-and-packages) — ESM only; minimum versions
- [Core or preact/compat](#core-or-preactcompat) — what only `preact/compat` does
- [Refs](#refs) — refs are props; `useRef` needs a value
- [TypeScript types](#typescript-types) — reduced `JSX` namespace; intersections; custom elements
- [Effects and hooks](#effects-and-hooks) — cleanup after the paint; `Object.is`
- [Events](#events) — native events; custom event names
- [Custom elements](#custom-elements) — properties and attributes
- [Removed core APIs](#removed-core-apis)
- [preact/debug](#preactdebug)
- [Internals](#internals) — not a stable API

## Versions and packages

- Preact 11 ships only ES modules (`.mjs`). There is no CommonJS, UMD or `.module.js` bundle.
  - Do not import `preact/dist/preact.js` or `preact/dist/preact.min.js`. Use `import` from
    `preact` or an ESM CDN.
  - `require('preact')` works only in a runtime with `require(esm)`.
  - Some `preact/compat` entries, for example `preact/compat/server`, keep CommonJS wrappers.
  - Source: `upgrade-guide.md`, "Preact is distributed as ESM".
- Use TypeScript 5.1 or later. Source: `upgrade-guide.md`, "Supported TypeScript Versions".
- With Preact 11.1.0 or later, use `@preact/signals` 2.11.4 or later and
  `preact-render-to-string` 6.8.2 or later. Older versions do not recognize Preact 11 VNodes. They
  can give errors or empty output.
  - The `preact@11.3.0` peer range is `preact-render-to-string >=6.7.0`, so npm does not warn
    about 6.7.x. Pin 6.8.2 or later yourself.
  - Source: `upgrade-guide.md`, "Ecosystem compatibility"; release 11.1.0.
- In a no-build page, map `preact` and `preact/` to one exact version. Add `?external=preact` to
  CDN packages that import Preact, for example `https://esm.sh/htm@3.1.1/preact?external=preact`.
  Two Preact copies break hooks and signals. Source: `no-build-workflows.md`.

## Core or preact/compat

Import from `preact` and `preact/hooks` for Preact code. Import from `preact/compat` only for the
React behavior below, or when a React library needs it.

| Behavior | Core (`preact`) | `preact/compat` |
| --- | --- | --- |
| Numeric style values | Applied as written. `height: 500` does nothing. Write `'500px'`. | Adds `px`, as React does. |
| `defaultProps` | Not applied. Use default parameter values. | Applied to class and function components. |
| `onChange` on text inputs | The native `change` event (on commit). Use `onInput` for each keystroke. | Most `onChange` props become `onInput`. |
| `onDoubleClick` | Use `onDblClick`. | Mapped. |
| camelCase SVG attributes | Applied as written. Use `stroke-width`. | Normalized. |
| `createPortal` | Exported from `preact`. | Also exported. |

- Sources: `upgrade-guide.md`, "Move automatic `px` suffixing ...", "Move `defaultProps`
  support ...", "Portals in core"; `differences-to-react.md`.
- `preact-render-to-string` still adds `px` to numbers. Write the units to keep the server and
  client output the same. Source: `upgrade-guide.md`.
- `preact/compat` has `use()`, `useEffectEvent()`, `useSyncExternalStore()` with
  `getServerSnapshot`, and the context argument of `Children.map()` and `Children.forEach()`.
  Source: `upgrade-guide.md`, "React compatibility".
- `preact/compat` has no concurrent rendering. `useTransition()` returns `[false, startTransition]`.
  `startTransition(cb)` calls `cb` at once. `useDeferredValue(value)` returns `value`. Do not
  expect a pending state. Source: `compat/src/hooks.js` at tag `11.3.0`.
- `SuspenseList` is removed. Source: `upgrade-guide.md`.
- Since 11.1.0, `preact/compat/compiler-runtime` supports output of React Compiler. A prefix alias
  (`react` to `preact/compat`) resolves `react/compiler-runtime` to it. An exact-match alias, for
  example the Jest mapper `'^react$'`, does not. Source: release 11.1.0 (#5323).

## Refs

- `ref` is a normal prop. A function component gets it in its props. Do not use `forwardRef`.
- `preact/compat` does not forward refs to class components. Core Preact does.
- Source: `upgrade-guide.md`, "Refs are forwarded by default".

```tsx
import type { Ref } from 'preact';
import { useRef } from 'preact/hooks';

function Field({ ref, label }: { ref?: Ref<HTMLInputElement>; label: string }) {
	return <input ref={ref} aria-label={label} />;
}

function Form() {
	const inputRef = useRef<HTMLInputElement>(null); // RefObject<HTMLInputElement | null>
	return <Field ref={inputRef} label="Name" />;
}
```

- `useRef` needs an initial value. `useRef<number>()` is a type error. Use `useRef<number>(0)` or
  `useRef<number | undefined>(undefined)`.
- `RefObject<T>` has `current: T`. Add `null` when the ref starts empty:
  `RefObject<HTMLElement | null>`.
- `createRef<T>()` returns `RefObject<T | null>`. It has no default `any` type.
- Sources: `upgrade-guide.md`, "`useRef` requires an initial value"; release 11.0.2 (#5326).

## TypeScript types

- The `JSX` namespace has only the types that TypeScript needs, for example `Element` and
  `IntrinsicElements`. Import the attribute types from `preact`: `HTMLAttributes`,
  `ButtonHTMLAttributes`, `InputHTMLAttributes` and the others. `JSX.HTMLAttributes` does not
  exist. Source: `upgrade-guide.md`, "Reduction in `JSX` namespace".
- `InputHTMLAttributes` and some other element types are unions of ARIA roles. An `interface`
  cannot extend them. Use an intersection type. Source: `typescript.md`, "Inheriting HTML
  properties"; release 11.0.2 (#5311, #5312).

```tsx
import type { ButtonHTMLAttributes, InputHTMLAttributes } from 'preact';

type ButtonProps = ButtonHTMLAttributes & { tone?: 'primary' | 'secondary' };
type InputProps = InputHTMLAttributes & { label: string };
```

- Declare a custom element in a module `.d.ts` file. Keep `export {}`:

```ts
// global.d.ts
declare global {
	namespace preact.JSX {
		interface IntrinsicElements {
			'tab-bar': preact.HTMLAttributes<HTMLElement> & {
				selected?: string;
				onTabChange?: (event: CustomEvent<string>) => void;
			};
		}
	}
}

export {};
```

- To add an attribute to `<a>`, `<area>`, `<img>`, `<input>` or `<select>`, augment the
  `Partial...` interface, for example `PartialAnchorHTMLAttributes<T extends EventTarget>`. For
  other elements, augment the normal interface, for example `HeadingHTMLAttributes`. Source:
  `typescript.md`, "Extending per-element interfaces for custom attributes".
- Type event handlers with `TargetedEvent`, `TargetedMouseEvent` and the other `Targeted...` types
  from `preact`, or let an inline handler infer the type. Source: `typescript.md`, "Typing events".

## Effects and hooks

- When a component unmounts, its `useEffect` cleanups run after the paint, as in React. They do
  not run during the unmount.
  - Since 11.3.0, they run before the next queued rerender at the latest (#5416).
  - Use `useLayoutEffect` when a cleanup must run before the DOM changes.
  - In a test, flush the effects (for example with `act()`) before you assert the result of a
    cleanup.
  - Sources: `upgrade-guide.md`, "`useEffect` cleanup timing"; release 11.3.0.
- Hooks compare state values and dependencies with `Object.is`. `NaN` is a stable value, and a
  second `setState(NaN)` does not rerender. Source: `upgrade-guide.md`, "`Object.is` for equality
  checks in hook arguments".
- `useId` gives matching ids only when Preact renders on both the server and the client. For the
  server render, use the `preact-render-to-string` version of [Versions and packages](#versions-and-packages).
  Since 11.3.0, each Suspense boundary has its own `useId` counter, and the counter stays across
  repeated `render()` calls on one container. Sources: `hooks.md`, "useId";
  `upgrade-guide.md`, "Ecosystem compatibility"; release 11.3.0 (#5370, #5402, #5423).

## Events

- Preact uses native DOM events with `addEventListener`. There are no synthetic events. Source:
  `differences-to-react.md`.
- Events do not bubble through portals into the parent component tree. They bubble in the DOM
  where the portal renders. Source: `differences-to-react.md`.
- The event name of an `on*` prop:
  - The first letter after `on` is uppercase: the name is lowercased. `onTabChange` listens for
    `tabchange`.
  - The first letter after `on` is lowercase: the casing stays. `onionChange` listens for
    `ionChange`.
  - A prop cannot express an event name that starts with an uppercase letter, for example
    `TabChange`. Use a ref and `addEventListener()`.
  - Sources: `web-components.md`, "Triggering custom events"; `upgrade-guide.md`, "Event names
    for custom events".
- Since 11.2.0, Preact ignores an `on*` prop whose value is not a function. Source: release
  11.2.0 (#5345).

## Custom elements

- Render a custom element with its tag name, as any DOM element.
- Preact sets a prop as a property when the element has a property or a setter with that name.
  Otherwise, it sets an attribute. Write the exact property name, for example `someProperty`.
  Preact does not change the case or add dashes.
- `preact-render-to-string` does not serialize object properties. The client sets them at
  hydration.
- Sources: `web-components.md`, "Properties and Attributes".

## Removed core APIs

- `render()` has no third argument (`replaceNode`). Use `preact-root-fragment` to render into a
  part of a container.
- `Component.base` is removed.
- `SuspenseList` is removed from `preact/compat`.
- Source: `upgrade-guide.md`, "API Changes".

## preact/debug

- Import `preact/debug` first, before the first render. With Vite, load it with
  `if (import.meta.env.DEV) await import('preact/debug');`. `@preact/preset-vite` does this in
  development. Source: `debugging.md`, "Installation".
- Since 11.3.0, `preact/debug` warns about deeply nested illegal HTML. It follows the parser
  namespaces of SVG and MathML. Source: release 11.3.0 (#5358, #5426).
- `preact/debug` exports `captureOwnerStack()` and `setupComponentStack()`. Source:
  `upgrade-guide.md`, "React compatibility".

## Internals

- Option hooks (`options`) and the internal objects that they expose, for example VNodes, can
  change in a major version without notice. Source: `options.md`, "Versioning and Support".
- Do not read mangled fields such as `__k`, `__e` or `__c` in application code. Preact 11 changed
  some of them. For example, a component has one bit field `__g` in place of the dirty and force
  flags. Source: `mangle.json` at tag `11.3.0`.

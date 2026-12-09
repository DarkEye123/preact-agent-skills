---
name: preact-debug-warnings
description: "Use when enabling preact/debug, interpreting Preact debug warnings, invalid HTML nesting or table parser problems, duplicate keys, invalid refs/events, or component stack traces. Hydration mismatches are in preact-ssr-hydration."
---

# Preact Debug Warnings

`preact/debug` is a development-only addon that attaches validation and diagnostics to Preact's render pipeline. Import it **before** any app code so it can attach before VNodes are created or rendered.

## Enable

```js
// entry file, before rendering your app (Vite)
if (import.meta.env.DEV) {
  await import('preact/debug');
}
```

The top-level `await` loads `preact/debug` before `render()`. Other bundlers have similar flags, for example `process.env.NODE_ENV`.

With `@preact/preset-vite`, debug is wired for development automatically.

## Diagnose Common Warnings

- **Undefined render parent** — verify the DOM root exists before `render()` or `hydrate()`.
- **Undefined component** — check default vs. named imports.
- **JSX literal passed as component** — render the VNode value directly instead of `<Foo />`.
- **Invalid table or paragraph nesting** — browsers silently wrap or close tags, causing VDOM/DOM divergence. Compare the browser-parsed DOM (`root.innerHTML`) against your JSX tree. Since 11.3.0, `preact/debug` also warns about deeply nested illegal HTML, and follows the parser namespaces of SVG and MathML.
- **Invalid event / ref** — event handlers must be functions or `null`; refs must be callback refs or object refs (`createRef()` / `useRef(null)`). Since 11.2.0, Preact ignores an `on*` prop whose value is not a function.
- **Duplicate keys** — keys must be unique among siblings of the same parent.
- **Hydration mismatch** — see the [preact-ssr-hydration](../preact-ssr-hydration/SKILL.md) skill. Compare the SSR string against what the browser parser actually produced.

## Reading Component Stacks

`preact/debug` extends warnings with a component stack trace showing the path from the root to the offending VNode. Use it to locate the component that emitted the bad prop, key, or nesting.

- `preact/debug` logs the component stack of an error that no error boundary handles.
- `captureOwnerStack()` from `preact/debug` returns the component stack that was captured up to
  this point, for example inside a render. `setupComponentStack()` sets up the capture of the
  component trace while rendering, for tools that need it.

Doc anchors: [Debugging Preact Apps](https://preactjs.com/guide/v11/debugging.md), [API Reference, "captureOwnerStack"](https://preactjs.com/guide/v11/api-reference.md).

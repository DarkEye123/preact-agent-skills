---
name: preact-render-performance
description:
  Render and bundle performance rules for Preact 11 components with hooks. Use
  when you write, review or refactor Preact components for fewer rerenders,
  cheaper renders, effect dependencies, memo, lazy loading, preloading or
  bundle size. Not for signals-based state (see preact-signals-preact-integration),
  SSR and hydration (see preact-ssr-hydration) or general web performance (see
  web-performance-patterns).
license: MIT
metadata:
  author: vercel (subset, adjusted for Preact 11)
  version: '1.0.0'
---

# Preact Render Performance

A subset of the Vercel React performance rules, adjusted for Preact 11.3.0. The
rules apply to components that use `preact/hooks`. A rule that needs
`preact/compat` (`memo`, `lazy` with `Suspense`, `useEffectEvent`) says so.

Short snippets leave out the imports of the hooks. They come from `preact/hooks`.

## Contents

- [When to Apply](#when-to-apply)
- [Rules by Category](#rules-by-category) — the index of the rule files
  - [1. Bundle Size](#1-bundle-size)
  - [2. Rerenders](#2-rerenders)
  - [3. Rendering](#3-rendering)
  - [4. Event Handling](#4-event-handling)
  - [5. Advanced](#5-advanced)
- [How to Use](#how-to-use)
- [Not Included](#not-included) — base rules left out, and why

## When to Apply

- A component rerenders more often than its output changes.
- An effect runs again on unrelated changes, or does work that belongs in an event handler.
- A large component or library is in the initial bundle.
- You review hook dependencies, memoization or lazy loading.

## Rules by Category

| Priority | Category       | Prefix       |
| -------- | -------------- | ------------ |
| 1        | Bundle size    | `bundle-`    |
| 2        | Rerenders      | `rerender-`  |
| 3        | Rendering      | `rendering-` |
| 4        | Event handling | `client-`    |
| 5        | Advanced       | `advanced-`  |

### 1. Bundle Size

- `bundle-barrel-imports` - Import directly from source files, not from barrel files
- `bundle-dynamic-imports` - Load heavy components with `lazy()`
- `bundle-defer-third-party` - Load analytics and logging after the first render
- `bundle-conditional` - Load modules only when a feature is active
- `bundle-preload` - Preload on hover or focus, for example with `lazy().preload()` of `preact-iso`

### 2. Rerenders

- `rerender-defer-reads` - Do not subscribe to state that only callbacks read
- `rerender-dependencies` - Use primitive dependencies in effects
- `rerender-derived-state-no-effect` - Derive state during render, not in an effect
- `rerender-derived-state` - Subscribe to derived booleans, not to raw values
- `rerender-functional-setstate` - Use the functional `setState` form for stable callbacks
- `rerender-lazy-state-init` - Pass a function to `useState` for expensive initial values
- `rerender-memo` - Extract expensive work into memoized components (`memo` from `preact/compat`)
- `rerender-memo-with-default-value` - Hoist non-primitive default props of memoized components
- `rerender-move-effect-to-event` - Put interaction logic in event handlers
- `rerender-no-inline-components` - Do not define components inside components
- `rerender-simple-expression-in-memo` - Do not wrap a simple primitive expression in `useMemo`
- `rerender-split-combined-hooks` - Split hooks that have independent dependencies
- `rerender-use-ref-transient-values` - Use refs for values that change often and do not render

### 3. Rendering

- `rendering-hoist-jsx` - Hoist static JSX outside components
- `rendering-conditional-render` - Use a ternary, not `&&`, when the condition can be `0`
- `rendering-content-visibility` - Use `content-visibility: auto` for long lists
- `rendering-animate-svg-wrapper` - Animate a wrapper `div`, not the SVG element
- `rendering-svg-precision` - Reduce SVG coordinate precision

### 4. Event Handling

- `client-passive-event-listeners` - Use passive listeners for touch and wheel events

### 5. Advanced

- `advanced-event-handler-refs` - Store event handlers in refs for stable subscriptions
- `advanced-use-latest` - `useEffectEvent` from `preact/compat` for the latest callback
- `advanced-effect-event-deps` - Do not put an Effect Event in a dependency array
- `advanced-init-once` - Initialize the application once per load, not per mount

## How to Use

Read the rule file for the explanation and the examples:

```
rules/rerender-no-inline-components.md
rules/bundle-dynamic-imports.md
```

## Not Included

These parts of the base skill are not here, because they do not apply to Preact
or another skill has them:

- `useTransition`, `startTransition` and `useDeferredValue`: `preact/compat` has
  them only as stubs, because Preact does not support concurrent rendering. They
  do not defer work.
- `<Activity>`, React DOM resource hints, `next/script`, Next.js server rules and
  `suppressHydrationWarning`: Preact does not have them.
- SWR deduplication, JavaScript micro-optimizations and async waterfalls: they do
  not depend on Preact. `web-performance-patterns` covers general JavaScript work.
- The hydration flicker rule: it is in `preact-ssr-hydration`.

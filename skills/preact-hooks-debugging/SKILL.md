---
name: preact-hooks-debugging
description: "Use when Preact hooks fail with invalid hook calls, __H undefined or null errors, duplicate Preact copies in any setup, useId SSR mismatches, effect scheduling or effect cleanup timing problems."
---

# Preact Hooks Debugging

Most hard hook failures are caused by either invalid hook order or two different Preact module instances loaded into the same app.

## Fast Checks

1. Import hooks from `preact/hooks` or `preact/compat`, not a second bundled copy.
2. Confirm all entry points resolve to the same `preact` package instance. Check bundler aliases, linked packages, test-runner aliases, and CDN import maps.
3. For no-build apps, map both `preact` and `preact/` to the same exact version so `preact/hooks` shares core state. See the [preact-no-build](../preact-no-build/SKILL.md) skill.
4. Hooks must run only during function component render and in the same order on every render (no conditional or looped hook calls).
5. If the error mentions `__H`, inspect module duplication *before* changing hook code — the symptom points at installation, not your component.

Preact 11 core ships only ES modules. `require('preact')` loads the same ES module in a runtime
with `require(esm)`. A mixed CommonJS and ESM install is no longer a cause of two core copies.

## Duplicate-Copy Quick Diagnostic

```js
// paste once in a DevTools console for a running app
const mods = performance.getEntriesByType('resource')
  .map(e => e.name)
  .filter(n => /\/preact@|\/preact\/|\/preact(_hooks)?\.m?js/.test(n));
console.log(mods);
```

Two distinct URLs for `preact` (different versions, or the same version fetched from both `npm` and a CDN) will cause `__H` crashes and context splits.

## SSR and Effects

- `useId()` requires Preact on both server and client. With Preact 11.1.0 or later, an SSR renderer older than `preact-render-to-string` 6.8.2 does not recognize Preact 11 VNodes (see [preact-11-upgrade](../preact-11-upgrade/SKILL.md)). Upgrade together. Since 11.3.0, each Suspense boundary has its own `useId` counter, and the counter stays across repeated `render()` calls on one container.
- `useEffect()` runs after paint; `useLayoutEffect()` runs during commit. Do not rely on either to create DOM that must exist for the first hydration pass — the server output must already contain it.
- When a component unmounts, its `useEffect` cleanups run after the paint, not during the unmount. Since 11.3.0, they run before the next queued rerender at the latest. Use `useLayoutEffect` when a cleanup must run before the DOM changes.
- Hook state values and dependencies are compared with `Object.is`. A second `setState(NaN)` does not rerender, and `NaN` is a stable dependency.
- Effect scheduling is influenced by `options.requestAnimationFrame`; any custom scheduler must preserve async post-render semantics.
- In tests, wrap updates with `act()` from `@testing-library/preact` (or your test harness's equivalent) so effects flush before assertions. Also flush the effects after an unmount before you assert the result of a cleanup.

Doc anchors: [Hooks](https://preactjs.com/guide/v11/hooks.md), [Differences to React](https://preactjs.com/guide/v11/differences-to-react.md), [Upgrading from Preact 10.x](https://preactjs.com/guide/v11/upgrade-guide.md) ("`useEffect` cleanup timing", "`Object.is` for equality checks in hook arguments", "Ecosystem compatibility").

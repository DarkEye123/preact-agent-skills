---
name: preact-compat-aliasing
description: "Use when migrating React code or libraries to Preact, configuring preact/compat, bundler aliases, react/jsx-runtime, react-dom, Jest, Node SSR aliases, or diagnosing React loaded next to Preact and compat behavior differences."
---

# Preact Compat Aliasing

Start by deciding whether the code needs React ecosystem compatibility. Use Preact core for Preact-native apps; use `preact/compat` when React libraries import `react`, `react-dom`, or React JSX runtimes.

## Contents

- [Alias Checklist](#alias-checklist)
- [Config Examples](#config-examples)
- [What Moves to `preact/compat` in Preact 11](#what-moves-to-preactcompat-in-preact-11)
- [The React API Surface of `preact/compat`](#the-react-api-surface-of-preactcompat)
- [Pitfalls](#pitfalls)

## Alias Checklist

- **Vite with `@preact/preset-vite`**: aliases are handled for you — just install the preset.
- **Webpack/Rollup/Parcel**: alias `react` → `preact/compat`, `react-dom/test-utils` → `preact/test-utils`, `react-dom` → `preact/compat`, and `react/jsx-runtime` → `preact/jsx-runtime`. Put `react-dom/test-utils` before `react-dom`.
- **Node SSR**: bundler aliases do not apply. Use package aliases such as `"react": "npm:@preact/compat"` and `"react-dom": "npm:@preact/compat"` in `package.json` when the runtime imports React directly. `@preact/compat` loads `preact/compat` with `require()`, and Preact 11 ships only ES modules, so the Node version must support `require()` of an ES module. A test on Node 24.23.0 with `preact@11.3.0` and `@preact/compat` 18.3.2 loaded it with `require('react')` and with `import`.
- **TypeScript**: add `paths` for `react`, `react/jsx-runtime`, `react-dom`, and `react-dom/*`. The `tsconfig.json` example is in the [preact-typescript-jsx](../preact-typescript-jsx/SKILL.md) skill.
- **Jest / test runners**: mirror the same aliases in `moduleNameMapper` or resolver config. Jest must also transform Preact, because Preact 11 ships only ES modules.

## Config Examples

Vite (only needed outside `@preact/preset-vite`):

```js
// vite.config.js
export default {
  resolve: {
    alias: {
      'react': 'preact/compat',
      'react-dom/test-utils': 'preact/test-utils',
      'react-dom': 'preact/compat',
      'react/jsx-runtime': 'preact/jsx-runtime',
    },
  },
};
```

Webpack:

```js
// webpack.config.js
module.exports = {
  resolve: {
    alias: {
      'react': 'preact/compat',
      'react-dom/test-utils': 'preact/test-utils',
      'react-dom': 'preact/compat', // Must be below test-utils
      'react/jsx-runtime': 'preact/jsx-runtime',
    },
  },
};
```

Jest:

```js
// jest.config.js
module.exports = {
  testEnvironment: 'jsdom',
  transform: {
    '^.+\\.m?[jt]sx?$': 'babel-jest',
  },
  transformIgnorePatterns: ['/node_modules/(?!preact/)'],
  moduleNameMapper: {
    '^react$': 'preact/compat',
    '^react-dom/test-utils$': 'preact/test-utils',
    '^react-dom$': 'preact/compat',
    '^react/jsx-runtime$': 'preact/jsx-runtime',
  },
};
```

Jest cannot load the `.mjs` files of Preact 11 without a transform. The `transform` and
`transformIgnorePatterns` lines tell `babel-jest` to transform `.mjs` files and Preact in
`node_modules`. The Babel config must convert ES modules to CommonJS (`@babel/preset-env` does
this by default). The full Jest setup is in
[Preact Testing Library](https://preactjs.com/guide/v11/preact-testing-library.md) ("Setting up
Jest").

The exact-match Jest mapper does not map `react/compiler-runtime`. Add
`'^react/compiler-runtime$': 'preact/compat/compiler-runtime'` when the code was compiled with
React Compiler (Preact 11.1.0 or later). A prefix alias, as in the Vite and webpack examples,
resolves it.

## What Moves to `preact/compat` in Preact 11

These React behaviors are not in Preact 11 core. Code that needs them must render through
`preact/compat`:

- the `px` suffix for numeric `style` values (`height: 500`). Core sets the value as written.
- `defaultProps`. In core, use default parameter values.

These are in core. They are not a reason to add `preact/compat`:

- `createPortal` (`import { createPortal } from 'preact'`).
- `ref` as a prop of a function component. Do not use `forwardRef` in new code. `preact/compat`
  does not forward refs to class components.

## The React API Surface of `preact/compat`

- Added in Preact 11: `use()`, `useEffectEvent()`, `useSyncExternalStore()` with
  `getServerSnapshot`, and the context argument of `Children.map()` and `Children.forEach()`.
- Removed in Preact 11: `SuspenseList`.
- Stubs, because Preact has no concurrent rendering:
  - `useTransition()` returns `[false, startTransition]`;
  - `startTransition(cb)` calls `cb` at once;
  - `useDeferredValue(value)` returns `value`;
  - `useInsertionEffect` is `useLayoutEffect`.

  Code that waits for a pending state or a deferred render does not get one.

## Pitfalls

- Do not allow two Preact copies in one app. Hook failures and context splits often trace back to duplicate module instances — check bundler dedupe, linked packages, and import maps.
- `preact/compat/client` provides React-style `createRoot()` and `hydrateRoot()` wrappers, but hydration still uses Preact hydration semantics.
- Core Preact events are DOM-native. Compat normalizes common React event names and behavior, but UI libraries can still depend on React scheduler, focus, portal, or synthetic event quirks.
- SSR and browser bundles must agree on aliases and JSX runtime. A mixed core/compat render path is a common hydration-mismatch source.

Observed risk areas: Radix/floating-ui event behavior, newer React API surface, type conflicts, and mixed module hook failures.

Doc anchors: [Getting Started, "Aliasing React to Preact"](https://preactjs.com/guide/v11/getting-started.md), [Differences to React](https://preactjs.com/guide/v11/differences-to-react.md), [Hooks, "Compat-specific hooks"](https://preactjs.com/guide/v11/hooks.md), [Upgrading from Preact 10.x](https://preactjs.com/guide/v11/upgrade-guide.md).

# Compat and Signals on the Server

## Node aliases for `preact/compat`

For Node SSR, bundler aliases do not apply. Use package aliases such as `"react": "npm:@preact/compat"` and `"react-dom": "npm:@preact/compat"` in `package.json` when the runtime imports React directly. `@preact/compat` loads `preact/compat` with `require()`, and Preact 11 ships only ES modules, so the Node version must support `require()` of an ES module. A test on Node 24.23.0 with `preact@11.3.0` and `@preact/compat` 18.3.2 loaded it with `require('react')` and with `import`.

The aliases of the bundler for the browser are in the [preact-compat-aliasing](../../../skills/preact-compat-aliasing/SKILL.md) skill.

## `hydrateRoot()`

`preact/compat/client` provides React-style `createRoot()` and `hydrateRoot()` wrappers, but hydration still uses Preact hydration semantics.

## Signals

- React SSR APIs do not track signals in server environments because SSR renders do not rerender. This is about `@preact/signals-react` (see the [preact-signals-react-integration](../../../skills/preact-signals-react-integration/SKILL.md) skill).
- For SSR, remember server renders do not track rerender subscriptions. The signals bugs are in the [preact-signals-debugging](../../../skills/preact-signals-debugging/SKILL.md) skill.

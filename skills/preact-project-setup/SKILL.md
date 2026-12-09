---
name: preact-project-setup
description: "Use when starting a Preact app or adding Preact to a project with a build step: create-preact, Vite with @preact/preset-vite, choosing between a build and no build, Babel JSX setup, or integrating Preact into an existing bundler pipeline. TypeScript settings are in preact-typescript-jsx."
---

# Preact Setup: Vite and Existing Pipelines

Pick the lightest setup that supports the code the user intends to write.

## Choices

- **New app** — prefer `npm init preact` or the Vite Preact template. You get a dev server, production build, TypeScript/routing options, and correct aliases out of the box.
- **No build tools** — import Preact from an ESM CDN through an import map, and use HTM for JSX-like syntax. See the [preact-no-build](../preact-no-build/SKILL.md) skill.
- **Existing bundler** — add the JSX transform and compat aliases only when needed (see the [preact-compat-aliasing](../preact-compat-aliasing/SKILL.md) skill).

## Vite with `@preact/preset-vite`

`npm init preact` creates this setup. To add Preact to an existing Vite project, install
`@preact/preset-vite` and add the plugin:

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import preact from '@preact/preset-vite';

export default defineConfig({
  plugins: [preact()],
});
```

The preset does these things for you:

- It aliases `react` and `react-dom` to `preact/compat` (option `reactAliasesEnabled`, default
  `true`). You do not need the aliases of [preact-compat-aliasing](../preact-compat-aliasing/SKILL.md).
- It imports `preact/debug` in your entry file during development.
- It adds Prefresh HMR (option `prefreshEnabled`) and can prerender the app on build (option
  `prerender`, used with `preact-iso`).

Preact 11 ships only ES modules (`.mjs`). There is no CommonJS, UMD or `.module.js` bundle. Do not
import `preact/dist/preact.js` or `preact/dist/preact.min.js`.

## JSX Setup

- **Babel automatic JSX**: `@babel/plugin-transform-react-jsx` with `runtime: "automatic"` and `importSource: "preact"`.
- **Babel classic JSX**: `runtime: "classic"`, `pragma: "h"` and `pragmaFrag: "Fragment"`. Import `h` (and `Fragment`, if used) from `preact` in every file that contains JSX.

The TypeScript JSX settings are in the [preact-typescript-jsx](../preact-typescript-jsx/SKILL.md) skill.

```json
{
  "plugins": [
    ["@babel/plugin-transform-react-jsx", { "runtime": "automatic", "importSource": "preact" }]
  ]
}
```

## Ecosystem Versions

Preact 11.1.0 or later needs minimum versions of `@preact/signals` and `preact-render-to-string`.
npm does not warn about all of them. The rules are in the
[preact-11-upgrade](../preact-11-upgrade/SKILL.md) skill ("Versions and packages").

Doc anchors: [Getting Started](https://preactjs.com/guide/v11/getting-started.md) ("Create a Vite-Powered Preact App", "Aliasing in Webpack"), [Debugging](https://preactjs.com/guide/v11/debugging.md), [Upgrading from Preact 10.x](https://preactjs.com/guide/v11/upgrade-guide.md) ("Preact is distributed as ESM", "Ecosystem compatibility").

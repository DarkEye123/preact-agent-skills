---
name: preact-project-setup
description: "Use when starting a Preact app or adding Preact to a project with a build step: create-preact, Vite with @preact/preset-vite, choosing between a build and no build, Babel or TypeScript JSX setup, or integrating Preact into an existing bundler pipeline."
---

# Preact Setup: Vite and Existing Pipelines

Pick the lightest setup that supports the code the user intends to write.

## Choices

- **New app** — prefer `npm init preact` or the Vite Preact template. You get a dev server, production build, TypeScript/routing options, and correct aliases out of the box.
- **No build tools** — import Preact from an ESM CDN through an import map, and use HTM for JSX-like syntax. See the [preact-no-build](../preact-no-build/SKILL.md) skill.
- **Existing bundler** — add the JSX transform and compat aliases only when needed (see the [preact-compat-aliasing](../preact-compat-aliasing/SKILL.md) skill).

Preact 11 ships only ES modules (`.mjs`). There is no CommonJS, UMD or `.module.js` bundle. Do not
import `preact/dist/preact.js` or `preact/dist/preact.min.js`.

## JSX Setup

- **Babel automatic JSX**: `@babel/plugin-transform-react-jsx` with `runtime: "automatic"` and `importSource: "preact"`.
- **Babel classic JSX**: `runtime: "classic"`, `pragma: "h"` and `pragmaFrag: "Fragment"`. Import `h` (and `Fragment`, if used) from `preact` in every file that contains JSX.
- **TypeScript automatic JSX**: `"jsx": "react-jsx"` and `"jsxImportSource": "preact"`.
- **TypeScript classic JSX**: `"jsxFactory": "h"` and `"jsxFragmentFactory": "Fragment"`.

The TypeScript settings are in the [preact-typescript-jsx](../preact-typescript-jsx/SKILL.md) skill.

```json
{
  "plugins": [
    ["@babel/plugin-transform-react-jsx", { "runtime": "automatic", "importSource": "preact" }]
  ]
}
```

## Ecosystem Versions

With Preact 11.1.0 or later, use `@preact/signals` 2.11.4 or later and `preact-render-to-string`
6.8.2 or later. Older versions do not recognize Preact 11 VNodes. The `preact@11.3.0` peer range
allows `preact-render-to-string` 6.7.x, so npm does not warn. Pin the version yourself.

Doc anchors: [Getting Started](https://preactjs.com/guide/v11/getting-started.md), [Upgrading from Preact 10.x](https://preactjs.com/guide/v11/upgrade-guide.md) ("Preact is distributed as ESM", "Ecosystem compatibility").

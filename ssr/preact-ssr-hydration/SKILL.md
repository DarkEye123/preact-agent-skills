---
name: preact-ssr-hydration
description: "Use when implementing or debugging Preact SSR and hydration: preact-render-to-string, renderToStringAsync, streams, preact-iso prerendering, hydrate(), Suspense or lazy with server-rendered markup, and hydration warnings, duplicate nodes, mismatched DOM, lost focus, stale fallback markup, flicker of client-only data, or client-only conditional render bugs."
---

# Preact SSR and Hydration

This skill is opt-in. It is in `ssr/`, not in `skills/`. The general skills in `skills/` are for a
client-only app (SPA). Load this skill only when the app renders HTML on a server or at build time.

SSR output is only safe when the server render, browser parser, and first client render agree.

Treat hydration bugs as a **server DOM vs. first client VNode** contract problem. Compare against the browser-parsed DOM, not only the string emitted by SSR.

## Contents

- [Renderer Choice](#renderer-choice)
- [Minimal Node Example](#minimal-node-example)
- [Preact 11 Versions and Changes](#preact-11-versions-and-changes) — renderer version, Hydration 2.0, `px`, custom element properties
- [Hydration Contract](#hydration-contract)
- [Triage](#triage) — steps for a mismatch
- [Fix Patterns](#fix-patterns)
- [Reference Files](#reference-files)
- [Client-Only Content Without Mismatch](#client-only-content-without-mismatch) — `useIsHydrated`
- [Tests](#tests)

## Renderer Choice

- **`renderToString()`** — synchronous full HTML strings.
- **`renderToStringAsync()`** — lazy components or data promises must resolve before returning the full string.
- **`renderToPipeableStream()`** — Node streams. Import it from `preact-render-to-string/stream-node`.
- **`renderToReadableStream()`** — Web Streams. Import it from `preact-render-to-string/stream`.
- **`preact-iso` `prerender()`** — route-aware static output with link discovery.
- **`@preact/preset-vite`** — it can prerender the app on build (option `prerender`, used with `preact-iso`).

All live in `preact-render-to-string` or `preact-iso`.

## Minimal Node Example

```js
// server.js
import { renderToString } from 'preact-render-to-string';
import { App } from './app.js';

export function handler(req, res) {
  const html = renderToString(<App url={req.url} />);
  res.end(`<!doctype html><div id="app">${html}</div><script type="module" src="/client.js"></script>`);
}
```

```js
// client.js
import { hydrate } from 'preact';
import { App } from './app.js';
hydrate(<App url={location.pathname} />, document.getElementById('app'));
```

## Preact 11 Versions and Changes

- With Preact 11.1.0 or later, use `preact-render-to-string` 6.8.2 or later. Older versions give errors or empty output. npm does not warn about 6.7.x. The version rules are in the [preact-11-upgrade](../../skills/preact-11-upgrade/SKILL.md) skill.
- Hydration 2.0: an async boundary (`lazy`, Suspense) can resolve to 0 DOM nodes or to 2 or more DOM nodes. Preact 10 needed exactly one DOM node. Hydration also resumes against streamed SSR output with stable comment markers.
- `preact-render-to-string` adds `px` to numeric style values. Preact 11 core does not. Write the units yourself, for example `height: '500px'`, so that the server and the client agree.
- `preact-render-to-string` does not serialize object properties of custom elements. The client sets them at hydration. Source: [web-components.md](https://preactjs.com/guide/v11/web-components.md), "Properties and Attributes".

## Hydration Contract

- Hydrate the same route tree and data shape that produced the HTML.
- Import aliases and JSX runtime must be identical between server and browser. A mixed core/compat render path is a common hydration-mismatch source.
- The first client render must produce the same DOM node count, order, and element types as the server output.
- Avoid client-only branching on the first render. Do not render client-only DOM with `typeof window !== 'undefined' ? <Client /> : null` on the first pass. Render the same placeholder on both sides, then swap in an effect (see `useIsHydrated` below).
- Validate HTML nesting. Browser parser corrections (`<p><h1 /></p>`, malformed tables) create DOM Preact never rendered.
- `useEffect()` runs after paint; `useLayoutEffect()` runs during commit. Do not rely on either to create DOM that must exist for the first hydration pass. The server output must already contain it.
- Preact has no `suppressHydrationWarning`.
- Legacy, Preact 10 only: wrap async boundary output in one stable element. Preact 11 does not need it.

## Triage

1. Import `preact/debug` first in the client entry and reproduce in a real browser.
2. Confirm the app uses `hydrate(<App />, root)` for SSR markup. `render()` is allowed to replace or append, which will wipe the server output.
3. Snapshot `root.innerHTML` before and after hydration. Look for duplicated siblings, removed form state, stale Suspense fallbacks, and parser-inserted nodes.
4. Check the versions of `preact` and `preact-render-to-string` (see above).

## Fix Patterns

- Use `useId()` only when both server and client run Preact, with the renderer version above. Since 11.3.0, `useId` stays stable when Suspense boundaries resolve out of order.
- For random, time, locale, media-query, or storage-dependent values, hydrate with the server value first and update in an effect.
- For client-only data that must show without a flash (theme, preferences), set the DOM with a synchronous inline script before hydration. See [references/no-flicker-inline-script.md](references/no-flicker-inline-script.md).
- Test hydrated form controls separately: `defaultValue`, `defaultChecked`, focus, selection, and textarea value are common regression surfaces. SSR form controls are sensitive to initial attributes and live properties. Regression-prone surfaces: `value`, `checked`, `defaultValue`, `defaultChecked`, focus, cursor selection, textarea content, and select options across `hydrate()`. Assert them in integration tests.
- Load third-party libraries after `hydrate()` with a dynamic `import()`. The pattern is in the rule [bundle-defer-third-party](../../skills/preact-render-performance/rules/bundle-defer-third-party.md).

## Reference Files

- [references/compat-and-signals.md](references/compat-and-signals.md) — Node aliases for `preact/compat`, `hydrateRoot()`, signals on the server.
- [references/server-render-speed.md](references/server-render-speed.md) — two speed tips for server rendering and template hot paths.

## Client-Only Content Without Mismatch

Share one helper and render the SSR-safe placeholder until after the first commit:

```jsx
import { useEffect, useState } from 'preact/hooks';

export function useIsHydrated() {
  const [hydrated, setHydrated] = useState(false);
  useEffect(() => setHydrated(true), []);
  return hydrated;
}

function ClientOnlyClock() {
  const hydrated = useIsHydrated();
  if (!hydrated) return <span>--:--</span>;
  return <span>{new Date().toLocaleTimeString()}</span>;
}
```

Both server and client render `--:--` first, so hydration matches. The real value appears on the next commit.

## Tests

Use browser tests for hydration and Suspense. Assert `root.innerHTML` before hydration, after hydration, and after lazy promise resolution. Include invalid-nesting and form-control cases when SSR markup comes from strings, since browser parsers silently rewrite them.

Doc anchors: [Server-Side Rendering](https://preactjs.com/guide/v11/server-side-rendering.md), [Debugging Preact Apps](https://preactjs.com/guide/v11/debugging.md), [Upgrading from Preact 10.x](https://preactjs.com/guide/v11/upgrade-guide.md) ("Hydration 2.0", "Ecosystem compatibility"), [preact-render-to-string](https://github.com/preactjs/preact-render-to-string), [preact-iso](https://preactjs.com/guide/v11/preact-iso.md).

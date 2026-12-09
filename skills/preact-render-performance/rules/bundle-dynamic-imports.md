---
title: Dynamic Imports for Heavy Components
impact: CRITICAL
impactDescription: directly affects TTI and LCP
tags: bundle, dynamic-import, code-splitting, lazy
---

## Dynamic Imports for Heavy Components

Use `lazy()` to load large components that the initial render does not need.

**Incorrect (Monaco bundles with main chunk ~300KB):**

```tsx
import { MonacoEditor } from './monaco-editor'

function CodePanel({ code }: { code: string }) {
  return <MonacoEditor value={code} />
}
```

**Correct (Monaco loads on demand, with `preact/compat`):**

```tsx
import { lazy, Suspense } from 'preact/compat'

const MonacoEditor = lazy(() =>
  import('./monaco-editor').then(m => m.MonacoEditor)
)

function CodePanel({ code }: { code: string }) {
  return (
    <Suspense fallback={<p>Loading editor…</p>}>
      <MonacoEditor value={code} />
    </Suspense>
  )
}
```

**Correct (a route, with `preact-iso`):**

```tsx
import { lazy, LocationProvider, Route, Router } from 'preact-iso'
import { Home } from './routes/home'

const Editor = lazy(() => import('./routes/editor').then(m => m.Editor))

function App() {
  return (
    <LocationProvider>
      <Router>
        <Route path="/" component={Home} />
        <Route path="/editor" component={Editor} />
      </Router>
    </LocationProvider>
  )
}
```

Both `lazy()` functions accept a module with a default export or the component itself. The `Router` of `preact-iso` keeps the current route on screen until the next route has loaded. Outside a `Router`, put the lazy component of `preact/compat` in a `Suspense` boundary.

`next/dynamic` with `ssr: false` has no direct Preact equivalent. For content that must render only in the browser, see the `preact-ssr-hydration` skill.

References: [preact-iso `lazy()`](https://preactjs.com/guide/v11/preact-iso.md), [`lazy` and `Suspense` in `preact/compat`](https://preactjs.com/guide/v11/api-reference.md)

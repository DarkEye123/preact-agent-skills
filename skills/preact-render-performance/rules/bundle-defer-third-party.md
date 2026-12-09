---
title: Defer Non-Critical Third-Party Libraries
impact: MEDIUM
impactDescription: loads after hydration
tags: bundle, third-party, analytics, defer
---

## Defer Non-Critical Third-Party Libraries

Analytics, logging, and error tracking don't block user interaction. Load them after the first render or hydration.

**Incorrect (blocks initial bundle):**

```tsx
import { render } from 'preact'
import { initAnalytics } from './analytics'
import { App } from './app'

initAnalytics()
render(<App />, document.getElementById('app')!)
```

**Correct (loads after the first render):**

```tsx
import { render } from 'preact'
import { App } from './app'

render(<App />, document.getElementById('app')!)

void import('./analytics').then(m => m.initAnalytics())
```

The dynamic `import()` puts the library in a separate chunk. The browser loads it after the application code has run. Use the same pattern after `hydrate()`.

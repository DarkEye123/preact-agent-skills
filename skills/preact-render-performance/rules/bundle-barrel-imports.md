---
title: Avoid Barrel File Imports
impact: CRITICAL
impactDescription: 200-800ms import cost, slow builds
tags: bundle, imports, tree-shaking, barrel-files, performance
---

## Avoid Barrel File Imports

Import directly from source files instead of barrel files to avoid loading thousands of unused modules. **Barrel files** are entry points that re-export multiple modules (e.g., `index.js` that does `export * from './module'`).

Popular icon and component libraries can have **up to 10,000 re-exports** in their entry file. Importing them slows the development server and the cold start of code that does not bundle them.

**Why tree-shaking doesn't help:** When a library is marked as external (not bundled), the bundler can't optimize it. If you bundle it to enable tree-shaking, builds become substantially slower analyzing the entire module graph.

**Incorrect (imports entire library):**

```tsx
import { debounce, throttle } from 'lodash-es'
// Loads every module that the barrel file re-exports
```

**Correct (direct imports):**

```tsx
import debounce from 'lodash-es/debounce'
import throttle from 'lodash-es/throttle'
// Loads only what you use
```

> **TypeScript warning:** Some libraries don't ship `.d.ts` files for their deep import paths. A deep import then resolves to an implicit `any` type, causing errors under `strict` or `noImplicitAny`. Verify the library exports types for its subpaths before using direct imports.

Libraries commonly affected: icon sets, component libraries, `lodash`, `ramda`, `date-fns`, `rxjs`. A React library that you use through `preact/compat` has the same problem.

Reference: [How we optimized package imports in Next.js](https://vercel.com/blog/how-we-optimized-package-imports-in-next-js) (background; the measurements in it are for Next.js)

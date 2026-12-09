---
title: Preact 11 Refs and Context
impact: MEDIUM
impactDescription: cleaner component definitions and context usage
tags: preact11, refs, context, hooks
---

## Preact 11 Refs and Context

In Preact 11, `ref` is a regular prop of a function component. Do not wrap the
component in `forwardRef`. Read context with `useContext()` from `preact/hooks`.

**Incorrect (forwardRef in Preact 11):**

```tsx
import { forwardRef } from 'preact/compat'

const ComposerInput = forwardRef<HTMLTextAreaElement, Props>((props, ref) => {
  return <textarea ref={ref} {...props} />
})
```

**Correct (ref as a regular prop):**

```tsx
import type { Ref, TextareaHTMLAttributes } from 'preact'

type Props = TextareaHTMLAttributes & { ref?: Ref<HTMLTextAreaElement> }

function ComposerInput({ ref, ...props }: Props) {
  return <textarea ref={ref} {...props} />
}
```

**Incorrect (`use()` from `preact/compat` in Preact core code):**

```tsx
import { use } from 'preact/compat'

const value = use(MyContext)
```

**Correct (`useContext()` from `preact/hooks`):**

```tsx
import { useContext } from 'preact/hooks'

const value = useContext(MyContext)
```

`use()` is a compat-specific hook. It can read a context conditionally, and it
can read a promise inside a `Suspense` boundary. Use it only when the code
already depends on `preact/compat`.

**Preact notes:**

- `preact/compat` does not forward refs to class components. Core Preact does.
- `useRef` needs an initial value: `useRef<HTMLTextAreaElement>(null)`.

Sources: https://preactjs.com/guide/v11/upgrade-guide.md ("Refs are forwarded by
default", "React compatibility", "`useRef` requires an initial value"),
https://preactjs.com/guide/v11/hooks.md ("Compat-specific hooks").

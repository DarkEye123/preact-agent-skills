---
title: Defer State Reads to Usage Point
impact: MEDIUM
impactDescription: avoids unnecessary subscriptions
tags: rerender, location, localStorage, optimization
---

## Defer State Reads to Usage Point

Don't subscribe to dynamic state (the location of `preact-iso`, localStorage) if you only read it inside callbacks.

**Incorrect (rerenders on every location change):**

```tsx
import { useLocation } from 'preact-iso'

function ShareButton({ chatId }: { chatId: string }) {
  const { query } = useLocation()

  const handleShare = () => {
    const ref = query.ref
    shareChat(chatId, { ref })
  }

  return <button onClick={handleShare}>Share</button>
}
```

**Correct (reads on demand, no subscription):**

```tsx
function ShareButton({ chatId }: { chatId: string }) {
  const handleShare = () => {
    const params = new URLSearchParams(window.location.search)
    const ref = params.get('ref')
    shareChat(chatId, { ref })
  }

  return <button onClick={handleShare}>Share</button>
}
```

---
title: Do Not Put Effect Events in Dependency Arrays
impact: LOW
impactDescription: avoids unnecessary effect re-runs and lint errors
tags: advanced, hooks, useEffectEvent, dependencies, effects
---

## Do Not Put Effect Events in Dependency Arrays

Effect Event functions do not have a stable identity. In Preact 11.3.0, `useEffectEvent` from `preact/compat` returns a new wrapper function on every render. Do not include the function returned by `useEffectEvent` in a `useEffect` dependency array. Keep the actual reactive values as dependencies and call the Effect Event from inside the effect body or subscriptions created by that effect.

**Incorrect (Effect Event added as a dependency):**

```tsx
import { useEffectEvent } from 'preact/compat'
import { useEffect } from 'preact/hooks'

function ChatRoom({ roomId, onConnected }: {
  roomId: string
  onConnected: () => void
}) {
  const handleConnected = useEffectEvent(onConnected)

  useEffect(() => {
    const connection = createConnection(roomId)
    connection.on('connected', handleConnected)
    connection.connect()

    return () => connection.disconnect()
  }, [roomId, handleConnected])
}
```

Including the Effect Event in dependencies makes the effect re-run every render and triggers the hooks lint rule (`eslint-plugin-react-hooks`).

**Correct (depend on reactive values, not the Effect Event):**

```tsx
import { useEffectEvent } from 'preact/compat'
import { useEffect } from 'preact/hooks'

function ChatRoom({ roomId, onConnected }: {
  roomId: string
  onConnected: () => void
}) {
  const handleConnected = useEffectEvent(onConnected)

  useEffect(() => {
    const connection = createConnection(roomId)
    connection.on('connected', handleConnected)
    connection.connect()

    return () => connection.disconnect()
  }, [roomId])
}
```

The Preact docs say that `useEffectEvent` gives a stable reference. The 11.3.0 source (`compat/src/hooks.js`) creates a new function on each render, and only the callback that it calls is kept in a ref. Follow the rule above for both behaviors.

References: [Preact `useEffectEvent`](https://preactjs.com/guide/v11/hooks.md), [React useEffectEvent: Effect Event in deps](https://react.dev/reference/react/useEffectEvent#effect-event-in-deps)

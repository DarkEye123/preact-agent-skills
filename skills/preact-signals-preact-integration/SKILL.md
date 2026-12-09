---
name: preact-signals-preact-integration
description: Use when working with @preact/signals in Preact components, including useSignal, useComputed, useSignalEffect, direct JSX signal rendering, DOM attribute optimization, Show, For, useLiveSignal, useSignalRef, and rerender behavior.
---

# Preact Signals Preact Integration

## Contents

- [Core Approach](#core-approach)
- [Component State](#component-state)
- [Rendering Choices](#rendering-choices)
- [Show And For](#show-and-for)
- [useLiveSignal](#uselivesignal)
- [useSignalRef](#usesignalref)
- [Common Mistakes](#common-mistakes)
- [References](#references)

## Core Approach

In Preact, reading `signal.value` during component render subscribes the component. Passing a signal object directly as JSX text or a supported DOM attribute can skip component rerenders and update the DOM directly.

Preact 11.1.0 or later needs `@preact/signals` 2.11.4 or later. The version rules are in the [preact-11-upgrade](../preact-11-upgrade/SKILL.md) skill.

## Component State

Create component-local signals with hooks, not `signal()` in render:

```tsx
import { useSignal, useComputed, useSignalEffect } from "@preact/signals";

function Counter() {
  const count = useSignal(0);
  const double = useComputed(() => count.value * 2);

  useSignalEffect(() => {
    console.log(count.value);
  });

  return <button onClick={() => count.value++}>{double}</button>;
}
```

Calling `signal()` in a component body creates a new signal on every render — use `useSignal()` so the signal persists across renders.

`useSignalEffect` runs its callback in a `useEffect`, so its cleanup follows the Preact 11 `useEffect` cleanup timing (see [preact-11-upgrade](../preact-11-upgrade/SKILL.md), "Effects and hooks").

## Rendering Choices

Use `.value` when component rerender semantics are desired:

```tsx
function Counter() {
  return <p>Count: {count.value}</p>;
}
```

Pass the signal directly when direct DOM updates are desired:

```tsx
function Counter() {
  return <p>Count: {count}</p>;
}
```

Preact also supports experimental direct signal DOM attributes:

```tsx
const inputValue = signal("Ada");

function NameField() {
  return <input value={inputValue} onInput={e => (inputValue.value = e.currentTarget.value)} />;
}
```

Do not apply the React adapter limitation to Preact; React does not support signal DOM attributes, but Preact does.

## Show And For

`Show` and `For` come from `@preact/signals/utils`. They optimize around signals. They should not be used to smuggle non-signal parent values into cached children.

```tsx
import { signal, type Signal } from "@preact/signals";
import { For } from "@preact/signals/utils";

type Item = { id: string; createdAt: string };

const showDetails = signal(false);
const items = signal<Item[]>([]);

function App() {
  return (
    <For each={items}>
      {item => <ItemRow item={item} showDetails={showDetails} />}
    </For>
  );
}

function ItemRow({ item, showDetails }: { item: Item; showDetails: Signal<boolean> }) {
  return <li>{item.id}{showDetails.value && ` - ${item.createdAt}`}</li>;
}
```

`For` caches each rendered child by the item value. The key of a cached child is its index when it first rendered. After removals and inserts, two children can get the same key. When the list changes in that way, pass `getKey={(item) => item.id}` to give each child a stable key (in `@preact/signals` 2.11.4, not in the README yet).

If existing `For` children do not react to parent values, pass signals down or lift the child into a component. That behavior is intentional — rerendering on arbitrary non-signal changes would remove much of `For` and `Show`'s value.

## useLiveSignal

`useLiveSignal(value)` wraps a plain value, for example a prop, in a stable signal. On each render it writes the new value into the signal when the value changed. Use it to give a live input to code that runs one time, such as a model factory or an effect:

```tsx
import { computed, createModel, useModel, type ReadonlySignal } from "@preact/signals";
import { useLiveSignal } from "@preact/signals/utils";

const DetailModel = createModel((id: ReadonlySignal<string>) => {
  const title = computed(() => `Item ${id.value}`);
  return { title };
});

function Detail({ id }: { id: string }) {
  const liveId = useLiveSignal(id);
  const model = useModel(() => new DetailModel(liveId));
  return <h2>{model.title}</h2>;
}
```

The hook does not unwrap a signal. With a signal argument, the result is a signal that holds the signal (`Signal<Signal<T>>`), and you read it with `.value.value`. The Preact docs and the `@preact/signals` README show `useLiveSignal(external)` with a signal and say that the local signal "stays synchronized". The source (`useLiveSignal<T>(value: T): Signal<T>`) stores the argument as it is. When a parent already passes a signal, use that signal directly.

## useSignalRef

`useSignalRef(initialValue)` makes a signal with a `.current` property. Use it as a `ref` when a signal effect or a computed must react to the element:

```tsx
import { useSignalEffect } from "@preact/signals";
import { useSignalRef } from "@preact/signals/utils";

function Measure() {
  const ref = useSignalRef<HTMLDivElement | null>(null);

  useSignalEffect(() => {
    if (ref.current) console.log(ref.current.offsetWidth);
  });

  return <div ref={ref}>Measured</div>;
}
```

A `useRef` object does not notify anyone when Preact sets `ref.current`. A `useSignalRef` signal does.

## Common Mistakes

- Using `signal()` inside a component body instead of `useSignal()`.
- Expecting object property mutation to notify subscribers.
- Assuming `For` reruns children for non-signal parent variables.
- Reading `.value` in JSX when direct text-node optimization was intended.
- Passing direct signal DOM attributes in React because it worked in Preact.

## References

- Package docs: `node_modules/@preact/signals/README.md`
- Online: https://github.com/preactjs/signals/blob/main/packages/preact/README.md
- Utilities: https://github.com/preactjs/signals/blob/main/packages/preact/README.md#utility-components-and-hooks
- Preact docs: https://preactjs.com/guide/v11/signals.md ("Additional Hooks")

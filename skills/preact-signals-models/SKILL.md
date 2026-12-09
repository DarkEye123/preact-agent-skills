---
name: preact-signals-models
description: Use when designing or debugging Preact Signals models, including createModel, useModel, action methods, model constructor arguments, ReadonlySignal model interfaces, nested model state, async loading state in a model, and model lifecycle disposal.
---

# Preact Signals Models

## Contents

- [Core Approach](#core-approach)
- [createModel Pattern](#createmodel-pattern)
- [useModel Pattern](#usemodel-pattern)
- [State Shape](#state-shape)
- [Read-Only Signals in the Model Interface](#read-only-signals-in-the-model-interface)
- [Common Mistakes](#common-mistakes)
- [References](#references)

## Core Approach

Use models for cohesive signal state plus actions. A model should contain signals, actions, and nested objects containing only signals and actions. `useModel()` creates one model instance for a component lifetime and disposes it on unmount.

## createModel Pattern

```tsx
import { createModel, signal, computed } from "@preact/signals";

const CountModel = createModel((initialCount: number) => {
  const count = signal(initialCount);
  const double = computed(() => count.value * 2);

  return {
    count,
    double,
    increment() {
      count.value++;
    }
  };
});
```

Model functions are wrapped as actions, so they run batched and untracked. The wrapper does not bind `this`. Use the closure variables, as above, or call the method on the model: `onClick={() => model.increment()}`.

## useModel Pattern

Use the model constructor directly only when it takes no arguments:

```tsx
import { useModel } from "@preact/signals";

function Counter() {
  const model = useModel(CountModelWithoutArgs);
  return <button onClick={() => model.increment()}>{model.count}</button>;
}
```

Wrap constructors with arguments in a factory:

```tsx
function Counter() {
  const model = useModel(() => new CountModel(5));
  return <button onClick={() => model.increment()}>{model.count}</button>;
}
```

`useModel()` ignores factory changes after the initial render. If constructor inputs can change and the model must react to them, wrap the input in a signal with `useLiveSignal(props.value)`, pass that signal to the model, and read it inside the model.

## State Shape

- Store mutable UI state in signals.
- Store derived values in computed signals.
- Put writes in action methods or effects, not computed callbacks.
- Update arrays and objects by assigning new references.
- Keep async loading methods responsible for loading/error signals together with the data they update.

```tsx
const ListModel = createModel(() => {
  const items = signal<Item[]>([]);
  const loading = signal(false);

  return {
    items,
    loading,
    async load() {
      loading.value = true;
      try {
        items.value = await fetchItems();
      } finally {
        loading.value = false;
      }
    },
    add(item: Item) {
      items.value = [...items.value, item];
    }
  };
});
```

## Read-Only Signals in the Model Interface

The signals docs recommend an explicit model interface. Type the signals that only actions may change as `ReadonlySignal`:

```tsx
import { computed, createModel, signal, type ReadonlySignal } from "@preact/signals";

interface Counter {
  count: ReadonlySignal<number>;
  double: ReadonlySignal<number>;
  increment(): void;
}

const CounterModel = createModel<Counter>(() => {
  const count = signal(0);
  const double = computed(() => count.value * 2);
  return {
    count,
    double,
    increment() {
      count.value++;
    }
  };
});
```

To call `model[Symbol.dispose]()` yourself, add `"ESNext.Disposable"` (or `"ESNext"`) to `lib` in `tsconfig.json`. Effects that a model factory creates are disposed with the model. Since `@preact/signals-core` 1.14.4, an `effect()` that you create inside `untracked()` or inside an `action()` callback (also a model method) does not belong to the model. Dispose it with the function that `effect()` returns.

## Common Mistakes

- Passing `useModel(ModelWithArgs)` instead of `useModel(() => new ModelWithArgs(args))`.
- Expecting a changed factory function to recreate the model.
- Returning plain mutable values from a model where callers expect reactivity.
- Creating signals inside a computed returned by the model.

`Show`, `For`, `useLiveSignal` and `useSignalRef` are in the [preact-signals-preact-integration](../preact-signals-preact-integration/SKILL.md) skill.

## References

- Models: https://preactjs.com/guide/v11/signals.md ("Models", "createModel", "useModel")
- Preact utilities: https://github.com/preactjs/signals/blob/main/packages/preact/README.md#utility-components-and-hooks
- Model effect ownership: https://github.com/preactjs/signals/blob/main/packages/core/CHANGELOG.md (1.14.4, #945)

---
name: preact-typescript-jsx
description: "Use when configuring Preact TypeScript, JSX transforms, jsxImportSource, preact/compat TS paths, JSX namespace augmentation, component children types, DOM attribute, event or ref types, or React type conflicts."
---

# Preact TypeScript and JSX

Choose the JSX runtime first, then align TypeScript, Babel, bundler aliases, and test tooling with that choice.

Preact 11 supports TypeScript 5.1 or later.

## Contents

- [Config](#config)
- [`tsconfig.json` — Preact-only](#tsconfigjson--preact-only)
- [`tsconfig.json` — with `preact/compat` for React libraries](#tsconfigjson--with-preactcompat-for-react-libraries)
- [Common Types](#common-types)

## Config

- **Automatic JSX transform**: `"jsx": "react-jsx"` and `"jsxImportSource": "preact"`.
- **Classic transform**: `"jsx": "react"`, `"jsxFactory": "h"`, `"jsxFragmentFactory": "Fragment"`.
- **Babel-owned JSX**: `"jsx": "preserve"` in TS, but still set factory settings for type-checking.
- Rename JSX-bearing TypeScript files to `.tsx`.

## `tsconfig.json` — Preact-only

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "jsx": "react-jsx",
    "jsxImportSource": "preact",
    "strict": true,
    "skipLibCheck": true
  }
}
```

## `tsconfig.json` — with `preact/compat` for React libraries

```json
{
  "compilerOptions": {
    "jsx": "react-jsx",
    "jsxImportSource": "preact",
    "strict": true,
    "skipLibCheck": true,
    "paths": {
      "react": ["./node_modules/preact/compat/"],
      "react/jsx-runtime": ["./node_modules/preact/jsx-runtime"],
      "react-dom": ["./node_modules/preact/compat/"],
      "react-dom/*": ["./node_modules/preact/compat/*"]
    }
  }
}
```

Use `skipLibCheck` when third-party React library declarations exceed compat's surface.

## Common Types

- **Children**: `ComponentChildren`; `FunctionComponent` includes children.
- **DOM props**: import the attribute types from `preact`, for example `HTMLAttributes`,
  `ButtonHTMLAttributes` and `InputHTMLAttributes`. The `JSX` namespace no longer has them.
  - Some of these types are unions of ARIA roles, for example `InputHTMLAttributes`. An
    `interface` cannot extend them. Use an intersection type:
    `type InputProps = InputHTMLAttributes & { label: string }`.
- **Events**: Preact uses DOM events — prefer `TargetedEvent` / `TargetedMouseEvent` from `preact`, or inferred inline handlers.
- **Refs**:
  - `ref` is a regular prop. A function component gets it in its props. Do not use `forwardRef`.
    Type the prop as `ref?: Ref<HTMLInputElement>`.
  - `useRef` needs an initial value: `useRef<HTMLInputElement>(null)`. `useRef<number>()` is a
    type error.
  - `RefObject<T>` has `current: T`. Add `null` when the ref starts empty, for example
    `RefObject<HTMLElement | null>`.
  - `createRef<T>()` returns `RefObject<T | null>`.
- **Custom elements or attributes**: augment `namespace preact.JSX` in a module `.d.ts` file with `export {}` at the end to keep it a module.

```ts
// custom-elements.d.ts
declare global {
  namespace preact.JSX {
    interface IntrinsicElements {
      'my-widget': preact.HTMLAttributes<HTMLElement> & { label?: string };
    }
  }
}

export {};
```

- **Custom attribute on some elements**: augment the element interface in `declare module 'preact'`,
  for example `HeadingHTMLAttributes`. For `<a>`, `<area>`, `<img>`, `<input>` and `<select>`,
  augment the `Partial...` interface with its type parameter, for example
  `PartialAnchorHTMLAttributes<T extends EventTarget>`.

```tsx
import type { InputHTMLAttributes, Ref } from 'preact';
import { useRef } from 'preact/hooks';

type FieldProps = InputHTMLAttributes & { label: string; ref?: Ref<HTMLInputElement> };

function Field({ label, ref, ...rest }: FieldProps) {
  return <input {...rest} ref={ref} aria-label={label} />;
}

function Form() {
  const inputRef = useRef<HTMLInputElement>(null);
  return <Field label="Name" ref={inputRef} onInput={() => inputRef.current?.select()} />;
}
```

Doc anchors: [TypeScript](https://preactjs.com/guide/v11/typescript.md), [Upgrading from Preact 10.x](https://preactjs.com/guide/v11/upgrade-guide.md) ("Types", "Refs are forwarded by default").

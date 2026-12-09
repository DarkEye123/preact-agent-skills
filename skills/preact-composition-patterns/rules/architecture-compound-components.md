---
title: Use Compound Components
impact: HIGH
impactDescription: enables flexible composition without prop drilling
tags: composition, compound-components, architecture
---

## Use Compound Components

Structure complex components as compound components with a shared context. Each
subcomponent accesses shared state via context, not props. Consumers compose the
pieces they need.

**Incorrect (monolithic component with render props):**

```tsx
function Composer({
  renderHeader,
  renderFooter,
  renderActions,
  showAttachments,
  showFormatting,
  showEmojis,
}: Props) {
  return (
    <form>
      {renderHeader?.()}
      <Input />
      {showAttachments && <Attachments />}
      {renderFooter ? (
        renderFooter()
      ) : (
        <Footer>
          {showFormatting && <Formatting />}
          {showEmojis && <Emojis />}
          {renderActions?.()}
        </Footer>
      )}
    </form>
  )
}
```

**Correct (compound components with shared context):**

```tsx
import { createContext, type ComponentChildren } from 'preact'
import { useContext } from 'preact/hooks'

const ComposerContext = createContext<ComposerContextValue | null>(null)

function useComposer() {
  const context = useContext(ComposerContext)
  if (!context) throw new Error('Composer parts must be inside a Composer provider')
  return context
}

function ComposerProvider({ children, state, actions, meta }: ProviderProps) {
  return (
    <ComposerContext.Provider value={{ state, actions, meta }}>
      {children}
    </ComposerContext.Provider>
  )
}

function ComposerFrame({ children }: { children: ComponentChildren }) {
  return <form>{children}</form>
}

function ComposerInput() {
  const {
    state,
    actions: { update },
    meta: { inputRef },
  } = useComposer()
  return (
    <textarea
      ref={inputRef}
      value={state.input}
      onInput={(event) => {
        const input = event.currentTarget.value
        update((s) => ({ ...s, input }))
      }}
    />
  )
}

function ComposerSubmit() {
  const {
    actions: { submit },
  } = useComposer()
  return <button type="button" onClick={submit}>Send</button>
}

// Export as compound component
const Composer = {
  Provider: ComposerProvider,
  Frame: ComposerFrame,
  Input: ComposerInput,
  Submit: ComposerSubmit,
  Header: ComposerHeader,
  Footer: ComposerFooter,
  Attachments: ComposerAttachments,
  Formatting: ComposerFormatting,
  Emojis: ComposerEmojis,
}
```

**Usage:**

```tsx
function ChannelComposer({ state, actions, meta }: ProviderProps) {
  return (
    <Composer.Provider state={state} actions={actions} meta={meta}>
      <Composer.Frame>
        <Composer.Header />
        <Composer.Input />
        <Composer.Footer>
          <Composer.Formatting />
          <Composer.Submit />
        </Composer.Footer>
      </Composer.Frame>
    </Composer.Provider>
  )
}
```

Consumers explicitly compose exactly what they need. No hidden conditionals. And the state, actions and meta are dependency-injected by a parent provider, allowing multiple usages of the same component structure.

**Preact notes:**

- Read the context with `useContext()` from `preact/hooks`. `use()` exists only in
  `preact/compat`.
- `useComposer()` throws when a part renders outside the provider. The context default is
  `null`, so a part without the provider would otherwise fail later with a less clear error.
- Render the provider as `<ComposerContext.Provider value={...}>`, as the Preact docs do.
- Preact uses native DOM events. Read `event.currentTarget.value` in the handler, before the
  updater function. The browser sets `currentTarget` to `null` after the event dispatch ends.

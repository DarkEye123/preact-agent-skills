---
title: Prefer Composing Children Over Render Props
impact: MEDIUM
impactDescription: cleaner composition, better readability
tags: composition, children, render-props
---

## Prefer Children Over Render Props

Use `children` for composition instead of `renderX` props. Children are more
readable, compose naturally, and don't require understanding callback
signatures.

**Incorrect (render props):**

```tsx
import type { ComponentChildren } from 'preact'

function Composer({
  renderHeader,
  renderFooter,
  renderActions,
}: {
  renderHeader?: () => ComponentChildren
  renderFooter?: () => ComponentChildren
  renderActions?: () => ComponentChildren
}) {
  return (
    <form>
      {renderHeader?.()}
      <Input />
      {renderFooter ? renderFooter() : <DefaultFooter />}
      {renderActions?.()}
    </form>
  )
}

// Usage is awkward and inflexible
function Usage() {
  return (
    <Composer
      renderHeader={() => <CustomHeader />}
      renderFooter={() => (
        <>
          <Formatting />
          <Emojis />
        </>
      )}
      renderActions={() => <SubmitButton />}
    />
  )
}
```

**Correct (compound components with children):**

```tsx
import type { ComponentChildren } from 'preact'

function ComposerFrame({ children }: { children: ComponentChildren }) {
  return <form>{children}</form>
}

function ComposerFooter({ children }: { children: ComponentChildren }) {
  return <footer class='flex'>{children}</footer>
}

// Usage is flexible
function Usage() {
  return (
    <Composer.Frame>
      <CustomHeader />
      <Composer.Input />
      <Composer.Footer>
        <Composer.Formatting />
        <Composer.Emojis />
        <SubmitButton />
      </Composer.Footer>
    </Composer.Frame>
  )
}
```

**When render props are appropriate:**

```tsx
// Render props work well when you need to pass data back
<List
  data={items}
  renderItem={({ item, index }) => <Item item={item} index={index} />}
/>
```

Use render props when the parent needs to provide data or state to the child.
Use children when composing static structure.

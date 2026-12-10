# Prevent Hydration Mismatch Without Flickering

When rendering content that depends on client-side storage (localStorage, cookies), avoid both SSR breakage and post-hydration flickering by injecting a synchronous script that updates the DOM before Preact hydrates.

**Incorrect (breaks SSR):**

```tsx
import type { ComponentChildren } from 'preact'

function ThemeWrapper({ children }: { children: ComponentChildren }) {
  // localStorage is not available on server - throws error
  const theme = localStorage.getItem('theme') || 'light'
  
  return (
    <div class={theme}>
      {children}
    </div>
  )
}
```

Server-side rendering will fail because `localStorage` is undefined.

**Incorrect (visual flickering):**

```tsx
import type { ComponentChildren } from 'preact'
import { useEffect, useState } from 'preact/hooks'

function ThemeWrapper({ children }: { children: ComponentChildren }) {
  const [theme, setTheme] = useState('light')
  
  useEffect(() => {
    // Runs after hydration - causes visible flash
    const stored = localStorage.getItem('theme')
    if (stored) {
      setTheme(stored)
    }
  }, [])
  
  return (
    <div class={theme}>
      {children}
    </div>
  )
}
```

Component first renders with default value (`light`), then updates after hydration, causing a visible flash of incorrect content.

**Correct (no flicker, no hydration mismatch):**

```tsx
import type { ComponentChildren } from 'preact'

function ThemeWrapper({ children }: { children: ComponentChildren }) {
  return (
    <>
      <div id="theme-wrapper">
        {children}
      </div>
      <script
        dangerouslySetInnerHTML={{
          __html: `
            (function() {
              try {
                var theme = localStorage.getItem('theme') || 'light';
                var el = document.getElementById('theme-wrapper');
                if (el) el.className = theme;
              } catch (e) {}
            })();
          `,
        }}
      />
    </>
  )
}
```

The inline script executes synchronously before showing the element, ensuring the DOM already has the correct value. No flickering, no hydration mismatch.

This pattern is especially useful for theme toggles, user preferences, authentication states, and any client-only data that should render immediately without flashing default values.

**Preact notes:**

- `hydrate()` does not diff props. Thus it keeps the class that the script set. Source:
  `src/diff/index.js` of Preact 11.3.0 ("During hydration, props are not diffed at all").
- A Content Security Policy without `'unsafe-inline'` blocks the inline script. Then add a nonce
  or a hash for it.

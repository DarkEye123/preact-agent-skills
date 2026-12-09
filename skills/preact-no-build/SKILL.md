---
name: preact-no-build
description: Use when Preact, hooks or @preact/signals run directly in the browser with no bundler - import maps, CDN ESM imports (esm.sh, unpkg), HTM tagged templates in place of JSX, JSX to HTM translation, or, in such a page, signals or hooks that update internally while components do not rerender.
---

# Preact No-Build

## Contents

- [Core Approach](#core-approach)
- [Working Import Map Pattern](#working-import-map-pattern)
- [HTM](#htm)
- [Diagnosis Checklist](#diagnosis-checklist)
- [Common Failure Modes](#common-failure-modes)
- [What Not To Do](#what-not-to-do)
- [References](#references)

## Core Approach

No-build setups must load one Preact singleton. If HTM, Preact, hooks, and signals each resolve their own copy of Preact, signals and hooks can update internally while components never rerender.

Use an import map. Map both `preact` and `preact/` to the **same version**, so that `preact/hooks` shares core state with `preact`.

## Working Import Map Pattern

Use `htm/preact`, not `htm/preact/standalone`, when signals are involved:

```html
<script type="importmap">
{
  "imports": {
    "preact": "https://esm.sh/preact@11.3.0",
    "preact/": "https://esm.sh/preact@11.3.0/",
    "@preact/signals": "https://esm.sh/@preact/signals@2.11.4?external=preact",
    "htm/preact": "https://esm.sh/htm@3.1.1/preact?external=preact"
  }
}
</script>
<script type="module">
  import { html } from "htm/preact";
  import { render } from "preact";
  import { signal } from "@preact/signals";

  const page = signal("home");

  function App() {
    return html`
      <button onClick=${() => (page.value = "tasks")}>Tasks</button>
      <div>Current page: ${page.value}</div>
    `;
  }

  render(html`<${App} />`, document.getElementById("app"));
</script>
```

`?external=preact` tells esm.sh not to bundle its own copy of Preact. The browser then resolves
`preact` and `preact/hooks` through the import map.

The import map pins `@preact/signals` 2.11.4, the minimum for Preact 11.1.0 or later. The
version rules are in the [preact-11-upgrade](../preact-11-upgrade/SKILL.md) skill.

Add `react`, `react/`, and `react-dom` mappings to `preact/compat` only when using React libraries:

```json
{
  "imports": {
    "preact": "https://esm.sh/preact@11.3.0",
    "preact/": "https://esm.sh/preact@11.3.0/",
    "react": "https://esm.sh/preact@11.3.0/compat",
    "react/": "https://esm.sh/preact@11.3.0/compat/",
    "react-dom": "https://esm.sh/preact@11.3.0/compat"
  }
}
```

Load React libraries from the CDN with `?external=react,react-dom`.

## HTM

HTM is a JSX-like syntax with tagged templates. It needs no build step. The translation rules from
JSX are in [references/htm.md](references/htm.md).

## Diagnosis Checklist

- Replace `htm/preact/standalone` with `htm/preact`.
- Import `render` from `preact`, not from the standalone HTM bundle.
- Pin compatible versions rather than relying on moving CDN defaults.
- Add `?external=preact` to CDN URLs that might otherwise bundle Preact.
- Ensure `preact`, `preact/hooks`, and `@preact/signals` resolve to the same Preact version.
- Check the browser network panel for duplicate Preact module URLs.
- Preact 11 ships only ES modules. Do not load a UMD file such as `preact/dist/preact.min.js`.

## Common Failure Modes

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `effect()` logs updates but UI is stale | Duplicate Preact copy | Use import map singleton |
| Basic REPL or CDN example fails | Version drift | Pin versions |
| Hooks behave oddly | `standalone` bundled Preact | Use `htm/preact` |
| Works after adding a version to imports | CDN resolved mismatched packages | Pin all Preact-related packages |
| Errors or empty output with Preact 11 | `@preact/signals` older than 2.11.4 | Pin `@preact/signals` 2.11.4 or later |

## What Not To Do

- Do not combine `htm/preact/standalone` with `@preact/signals`.
- Do not import Preact from one CDN URL and signals from another URL that bundles its own Preact.
- Do not assume unpkg, esm.sh, and local package-manager output are byte-identical if a runtime or cache is transforming modules.

## References

- Preact no-build guide: https://preactjs.com/guide/v11/no-build-workflows.md
- Preact llms documentation: https://preactjs.com/llms.txt
- HTM: https://github.com/developit/htm

# Sources: preact-ssr-hydration

This skill joins three bases into one skill about SSR and hydration. It is in `ssr/`, the opt-in
folder. The general skills in `skills/` are for a client-only app.

## Bases

- `JoviDeCroock/skills`, path `preact-ssr-prerendering/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-ssr-prerendering/SKILL.md
  - Part used: the intro, "Renderer Choice", "Minimal Node Example", the hydration contract and "Tests".
- `JoviDeCroock/skills`, path `preact-hydration-mismatches/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-hydration-mismatches/SKILL.md
  - Part used: the mismatch intro, "Triage", the invariants, "Fix Patterns" and "Client-Only Content Without Mismatch".
- `vercel-labs/agent-skills`, path `skills/react-best-practices/rules/rendering-hydration-no-flicker.md`
  - Commit: `5a37a6329fbad3666c3207392a6a7c0110e92efb` (the `main` branch on 2026-11-20).
  - License as published: MIT, as the `README.md` of the repository ("## License", "MIT"), its `packages/*/package.json` files and the `SKILL.md` frontmatter (`license: MIT`) say. The repository has no `LICENSE` file and no copyright notice, so there is no license text to copy. GitHub shows no license.
  - Link: https://github.com/vercel-labs/agent-skills/blob/5a37a6329fbad3666c3207392a6a7c0110e92efb/skills/react-best-practices/rules/rendering-hydration-no-flicker.md
  - Part used: the rule text, copied to `references/no-flicker-inline-script.md`.

## Changes

- Moved from `skills/preact-ssr-hydration` to `ssr/preact-ssr-hydration` (2026-12-10). The skill is SSR only. Its text stays, except for the changes below. Relative links to the general skills are now `../../skills/<skill>/SKILL.md` (`../../../skills/...` in `references/`).
- Added an opt-in note at the top of `SKILL.md`.
- Removed the `render()` third-argument (`replaceNode`) item. It is not about SSR, and `preact-11-upgrade` ("Removed core APIs") has it.
- Added, as moved text from the general skills (2026-12-10). The source file of each item names its origin:
  - "Renderer Choice": the `@preact/preset-vite` option `prerender` (from `preact-project-setup`).
  - "Preact 11 Versions and Changes": `preact-render-to-string` does not serialize object properties of custom elements (from `preact-11-upgrade`, `web-components.md`, "Properties and Attributes").
  - "Hydration Contract": a mixed core/compat render path is a mismatch source (from `preact-compat-aliasing`); the `useEffect` and `useLayoutEffect` timing sentence (from `preact-hooks-debugging`); Preact has no `suppressHydrationWarning` (from `preact-render-performance`, "Not Included").
  - "Fix Patterns": the SSR form control sentence (from `preact-forms-events`, section "Hydration"); load third-party libraries after `hydrate()` (from `preact-render-performance`, rule `bundle-defer-third-party`).
  - `references/compat-and-signals.md`: the "Node SSR" alias item and the `hydrateRoot()` wrapper note (from `preact-compat-aliasing`), and the signals notes (from `preact-signals-debugging` and `preact-signals-react-integration`).
  - `references/server-render-speed.md`: two bullets of `web-performance-patterns` (`references/javascript.md`; base `JoviDeCroock/skills`, path `web-performance-patterns`, commit `f4aecad977ce6d82fb88020172dc2961422472ba`, `license: MIT` in its frontmatter).
- New name: `preact-ssr-hydration`. One description covers the SSR setup and the mismatch diagnosis, so that an agent loads one skill for both.
- Merged the hydration contract of the SSR base and the invariants of the mismatch base into "Hydration Contract". Removed the duplicate items.
- Added the import paths of the stream renderers (`preact-render-to-string/stream-node`, `/stream`).
- Added the section "Preact 11 Versions and Changes". It keeps the renderer version rule inline, because SSR is not correct without it, and points to `preact-11-upgrade` for the details.
- Marked the Preact 10 rule (one stable element for each async boundary) as legacy. Removed triage step 4 of the mismatch base (v10 resumed hydration) and replaced it with a version check.
- Added a Contents section, because the file has more than 100 lines.
- `references/no-flicker-inline-script.md`: removed the frontmatter; React to Preact (`ReactNode` to `ComponentChildren`, `className` to `class`, imports from `preact/hooks`); added "Preact notes".
- Not taken from `react-best-practices`: `rendering-hydration-suppress-warning`. Preact has no `suppressHydrationWarning` (no match in the `preact@11.3.0` source).
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| Links to `https://preactjs.com/guide/v10/...` | Links to the `guide/v11/*.md` pages | [llms.txt](https://preactjs.com/llms.txt) |
| "On Preact v10, avoid async boundaries that resolve to zero or several nodes" as a current rule | Legacy note; Preact 11 accepts 0 or 2 and more nodes | https://preactjs.com/guide/v11/upgrade-guide.md "Hydration 2.0" |
| "compatible `preact-render-to-string`" with no version | 6.8.2 or later | https://preactjs.com/guide/v11/upgrade-guide.md "Ecosystem compatibility"; https://preactjs.com/guide/v11/hooks.md "useId" |
| `ReactNode`, `className`, "before React hydrates" (no-flicker rule) | `ComponentChildren`, `class`, Preact | https://preactjs.com/guide/v11/typescript.md "Typing children"; https://preactjs.com/guide/v11/differences-to-react.md "Raw HTML attribute/property names" |

## Checked against

- https://preactjs.com/guide/v11/server-side-rendering.md
- https://preactjs.com/guide/v11/upgrade-guide.md
- https://preactjs.com/guide/v11/preact-iso.md
- release notes 11.3.0 (#5370, #5402, #5423)
- `src/diff/index.js` at tag `11.3.0`: props are not diffed during hydration
- `@preact/preset-vite@2.10.6` `dist/esm/index.d.mts`: the option `prerender`
- https://preactjs.com/guide/v11/web-components.md "Properties and Attributes"

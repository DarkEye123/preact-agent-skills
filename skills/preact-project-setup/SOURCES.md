# Sources: preact-project-setup

This skill adjusts the build-step part of one base skill for Preact 11.3.0. The no-build part of the same base is in `preact-no-build`.

## Bases

- `JoviDeCroock/skills`, path `preact-no-build-vite-setup/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-no-build-vite-setup/SKILL.md
  - Part used: the "Choices" and "JSX Setup" sections.

## Changes

- New name: `preact-project-setup`. The base covered two topics. This skill keeps the setup with a build step.
- New description: no-build triggers moved to `preact-no-build`.
- Moved the "Import Maps" section to `preact-no-build`.
- Changed "JSX Setup": Babel automatic runtime with `importSource: "preact"` first, then the classic runtime, as the v11 Getting Started page does. Added a Babel config example.
- Added: Preact 11 ships only ES modules.
- Added: the section "Ecosystem Versions". It points to `preact-11-upgrade`, which owns the version rules.
- Added: the section "Vite with `@preact/preset-vite`" with a `vite.config.ts` example (type-checked against `vite` 8.4.2 and `@preact/preset-vite` 2.10.6), and what the preset does (compat aliases, `preact/debug` in development, Prefresh). The prerender option moved to `ssr/preact-ssr-hydration` (see the SSR split below).
- SSR split (2026-12-10): moved to `ssr/preact-ssr-hydration` (opt-in): the preset option `prerender`, and `preact-render-to-string` in "Ecosystem Versions" (with "npm does not warn about all of them", which is about the renderer peer range). One pointer line was added.
- Removed the TypeScript JSX bullets. They are in `preact-typescript-jsx`. The description says so.
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| Links to `https://preactjs.com/guide/v10/...` | Links to the `guide/v11/*.md` pages | [llms.txt](https://preactjs.com/llms.txt) |
| Babel classic JSX (`pragma: "h"`) as the only Babel setup | Babel automatic runtime with `importSource: "preact"`; classic as the alternative | https://preactjs.com/guide/v11/getting-started.md "Setting up JSX" |
| UMD or `dist/*.js` bundles possible (not stated) | ESM only; no `preact/dist/preact.min.js` | https://preactjs.com/guide/v11/upgrade-guide.md "Preact is distributed as ESM" |

## Checked against

- https://preactjs.com/guide/v11/getting-started.md
- https://preactjs.com/guide/v11/upgrade-guide.md
- https://preactjs.com/guide/v11/debugging.md (`@preact/preset-vite` imports `preact/debug` in development)
- `@preact/preset-vite@2.10.6` `dist/esm/index.d.mts` (options `reactAliasesEnabled`, `prefreshEnabled`; the option `prerender` is checked in `ssr/preact-ssr-hydration`)

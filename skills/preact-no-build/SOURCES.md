# Sources: preact-no-build

This skill joins three bases into one skill about Preact with no build step.

## Bases

- `JoviDeCroock/skills`, path `preact-signals-no-build/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-signals-no-build/SKILL.md
  - Part used: the main text: the singleton rule, the import map pattern, the checklists and the failure table.
- `JoviDeCroock/skills`, path `preact-no-build-vite-setup/SKILL.md`
  - Commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (the `main` branch on 2026-09-15).
  - License as published: none published. The repository has no `LICENSE` file, and GitHub shows no license.
  - Link: https://github.com/JoviDeCroock/skills/blob/f4aecad977ce6d82fb88020172dc2961422472ba/preact-no-build-vite-setup/SKILL.md
  - Part used: the "Import Maps" section: map `preact` and `preact/` to one version, and the React mappings.
- `oaustegard/claude-skills`, path `developing-preact/SKILL.md`
  - Commit: `0247d6280d7ed8c7ef8fe62d6afc1c275d928ad1` (the `main` branch on 2026-12-08).
  - License as published: MIT (`LICENSE` of the repository, "Copyright (c) 2025 Oskar Austegard").
  - Link: https://github.com/oaustegard/claude-skills/blob/0247d6280d7ed8c7ef8fe62d6afc1c275d928ad1/developing-preact/SKILL.md
  - Part used: the section "JSX to HTM Translation Reference", copied to `references/htm.md`. The license text is in `LICENSE-oaustegard-claude-skills`.

## Changes

- New name: `preact-no-build`. The description covers Preact, hooks and signals with no build step, and HTM.
- The import map pins `preact@11.3.0` and `@preact/signals@2.11.4`, and maps `preact/` in place of `preact/hooks`, as the v11 no-build page does. A request on 2026-12-09 showed that `@preact/signals@2.11.4?external=preact` and `htm@3.1.1/preact?external=preact` import bare `preact` and `preact/hooks`.
- The description limits the rerender symptom to a page with no bundler.
- Added: what `?external=preact` does, a pointer to the version rules of `preact-11-upgrade`, the React mappings with `preact/compat`, the ESM-only rule and one row in the failure table.
- `references/htm.md`: the headings are one level higher, so that the file starts with `#`. Added the section "Closing Tags" (`<//>`). The text is otherwise a copy.
- Not used from `developing-preact`: the rest of the skill. It is a claude.ai artifact workflow, with vendor scripts, Tailwind, WebGL and a Preact 10 guide.
- Not copied: `agents/openai.yaml` (the OpenAI manifest of the base). Its default prompt names the old skill name.

## Obsolete Patterns Replaced

| Old pattern in the base | New pattern | Confirmed by |
| --- | --- | --- |
| Links to `https://preactjs.com/guide/v10/...` | Links to the `guide/v11/*.md` pages | [llms.txt](https://preactjs.com/llms.txt) |
| `preact@10.23.1` and `@preact/signals@2.0.4` in the import map | `preact@11.3.0` and `@preact/signals@2.11.4` | https://preactjs.com/guide/v11/no-build-workflows.md "Preact with Hooks, Signals, and HTM"; https://preactjs.com/guide/v11/upgrade-guide.md "Ecosystem compatibility" |
| `"preact/hooks": "https://esm.sh/preact@10.23.1/hooks?external=preact"` | `"preact/": "https://esm.sh/preact@11.3.0/"` | https://preactjs.com/guide/v11/no-build-workflows.md "Preact with Hooks, Signals, and HTM" |
| `https://esm.sh/htm@3/preact` without `?external=preact` (the no-build-vite-setup base) | `htm@3.1.1/preact?external=preact` | https://preactjs.com/guide/v11/no-build-workflows.md "Basic Usage" |
| "Use an unpinned major" (`preact@10`) | Pin exact versions | https://preactjs.com/guide/v11/upgrade-guide.md "Ecosystem compatibility": minor versions of the ecosystem packages matter since 11.1.0 |

## Checked against

- https://preactjs.com/guide/v11/no-build-workflows.md
- https://preactjs.com/guide/v11/getting-started.md "Alternatives to JSX"
- https://preactjs.com/guide/v11/upgrade-guide.md
- esm.sh responses for the four URLs on 2026-12-09

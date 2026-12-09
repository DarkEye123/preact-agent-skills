# Upstream sources

This file lists each upstream source of this repository. For each source, it gives the URL, the
pinned commit, the date, the license and what this repository takes from it.

## JoviDeCroock/skills

- URL: https://github.com/JoviDeCroock/skills
- Author: Jovi De Croock, a member of the Preact core team.
- Pinned commit: `f4aecad977ce6d82fb88020172dc2961422472ba` (2026-09-15, "docs: cover multiple npm
  trusted publishers"). This was the last commit on `main` on 2026-12-09.
- License: no license. The repository has no `LICENSE` file, and GitHub shows no license for it.
  - The frontmatter of `web-performance-patterns/SKILL.md` has the line `license: MIT`. The
    repository as a whole has no license. Thus this repository treats all its files as
    unlicensed.
- How it is included: a git submodule at `upstream/jovidecroock-skills`. This repository does not
  copy its files.
- What is taken: 18 skill folders. Each one has a relative symlink in `skills/`:
  - `preact-typescript-jsx`
  - `preact-compat-aliasing`
  - `preact-no-build-vite-setup`
  - `preact-hooks-debugging`
  - `preact-debug-warnings`
  - `preact-options-hooks`
  - `preact-forms-events`
  - `preact-ssr-prerendering`
  - `preact-hydration-mismatches`
  - `preact-signals-core`
  - `preact-signals-preact-integration`
  - `preact-signals-models-utils`
  - `preact-signals-testing`
  - `preact-signals-eslint-plugin`
  - `preact-signals-debugging`
  - `preact-signals-react-integration`
  - `preact-signals-no-build`
  - `web-performance-patterns`
- What is left out: `npm-trusted-publishing` and `review`. They are not about Preact.

## preactjs/signals

- URL: https://github.com/preactjs/signals
- Pinned commit: `ec46e0727bda0a4c72487563f8a27980503c4d17` (the `main` branch on 2026-12-09). The
  last commit that changed the skill file is `0a0896aa949143cecbec37c4060e97cb2ddec08e`
  (2026-03-16).
- License: MIT (Copyright (c) 2022-present Preact Team).
- How it is included: a copy in `skills/signals-debugging/`. The copy has the upstream `LICENSE`
  and a `NOTICE.md` with the path and the commit.
- What is taken: `skills/signals-debugging/SKILL.md`, without changes.

### Why both signals-debugging skills stay

This repository has two skills about Signals debugging. They do not have the same text, and
neither one contains the other:

- `signals-debugging` (official, preactjs/signals) reads the event stream of
  `@preact/signals-debug` and of the Vite plugin `@preact/signals-agent-vite`. It tells how to
  build a timeline from the events and how to report the first contradiction.
- `preact-signals-debugging` (Jovi De Croock) classifies a bug by its boundary: core, Preact
  adapter, React adapter, no-build, transform, SSR or devtools. It then sends the agent to the
  related skill. It names `@preact/signals-debug` only as one debug aid.

The skills have different names, so both can load at the same time.

## Companion source (not included)

- `GoogleChrome/modern-web-guidance` (https://github.com/GoogleChrome/modern-web-guidance) has
  guides about custom elements. Use it together with the planned `shadow-widget-patterns` skill.
  This repository does not include it.

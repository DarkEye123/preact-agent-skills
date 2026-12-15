# Preact agent skills

A set of Preact 11 skills for LLM coding agents, for example Claude Code and Codex. Each skill is
a folder with a `SKILL.md` file. An agent loads a skill when its task matches the `description` of
the skill.

- Two folders:
  - `skills/` has the general skills. They are for a client-only app (SPA). They have no SSR
    guidance. Link all of them.
  - `ssr/` has the SSR skills. They are opt-in. An agent must not load them by default. Add them
    only for a project that renders HTML on a server or at build time.
- Target versions: Preact 11.3.0, `@preact/signals` 2.11.4 or later.
- Most skills are based on public skills of other authors, adjusted for Preact 11.3.0. Each skill
  folder has a `SOURCES.md`. It names each base, its license and the changes. When a base
  publishes a license file, the skill folder has a copy of it.

## Contents

- [Skills](#skills) — general skills (SPA), then SSR skills (opt-in)
- [Installation](#installation) — link `skills/*`; add `ssr/*` on purpose
- [Related skills](#related-skills)
- [Credits](#credits)
- [License](#license)

## Skills

### General skills (SPA)

These skills are in `skills/`.

| Skill | Purpose | Based on |
| --- | --- | --- |
| `preact-11-upgrade` | Upgrade from Preact 10, and what changed in each 11.x release. | own |
| `preact-project-setup` | Start a Preact project with Vite and `@preact/preset-vite`, `create-preact` or an existing build. | JoviDeCroock/skills |
| `preact-no-build` | Preact, hooks, signals and HTM with import maps and no build step. | JoviDeCroock/skills, oaustegard/claude-skills |
| `preact-typescript-jsx` | TypeScript and JSX setup, JSX types, DOM attribute and ref types. | JoviDeCroock/skills |
| `preact-compat-aliasing` | React libraries through `preact/compat`, and the bundler and test aliases. | JoviDeCroock/skills |
| `preact-composition-patterns` | Component APIs: compound components, providers, explicit variants, refs as props. | vercel-labs/agent-skills |
| `preact-render-performance` | Fewer rerenders, effect dependencies, memo, lazy loading and bundle size. | vercel-labs/agent-skills |
| `preact-forms-events` | Controlled and uncontrolled inputs, `onInput` and the events of form fields. | JoviDeCroock/skills |
| `preact-hooks-debugging` | Hook errors, two copies of Preact, effect cleanup timing. | JoviDeCroock/skills |
| `preact-debug-warnings` | Enable `preact/debug` and read its warnings and component stacks. | JoviDeCroock/skills |
| `preact-options-hooks` | Plugins and devtools with the `options` hooks and the internal VNode fields. | JoviDeCroock/skills |
| `preact-signals-core` | `@preact/signals-core`: `signal`, `computed`, `effect`, `batch`, `untracked`. | JoviDeCroock/skills |
| `preact-signals-preact-integration` | Signals in Preact components: hooks, `Show`, `For`, `useLiveSignal`, `useSignalRef`. | JoviDeCroock/skills |
| `preact-signals-models` | Models with `createModel` and `useModel`. | JoviDeCroock/skills |
| `preact-signals-testing` | Tests for code that uses signals. | JoviDeCroock/skills |
| `preact-signals-eslint-plugin` | The rules of `@preact/eslint-plugin-signals`. | JoviDeCroock/skills |
| `preact-signals-debugging` | Signals bugs: stale values, missing updates, loops, the debug event stream. | JoviDeCroock/skills, preactjs/signals |
| `preact-signals-react-integration` | `@preact/signals-react` in React 18 or 19. | JoviDeCroock/skills |
| `web-performance-patterns` | Profile and optimize JavaScript, CSS and DOM hot paths. | JoviDeCroock/skills |

### SSR skills (opt-in)

These skills are in `ssr/`. Use them with intention, not by default. They need
`preact-render-to-string` 6.8.2 or later (Preact 11.1.0 or later).

| Skill | Purpose | Based on |
| --- | --- | --- |
| `preact-ssr-hydration` | Server rendering, streaming, prerendering and hydration mismatches. | JoviDeCroock/skills, vercel-labs/agent-skills |

## Installation

1. Add the repository as a submodule:

   ```bash
   git submodule add https://github.com/DarkEye123/preact-agent-skills.git utilities/preact-agent-skills
   ```

   After a clone of the consumer repository, run `git submodule update --init`.

2. Make the general skills visible to the agent. This step uses only `skills/*`. The SSR skills of
   `ssr/` stay out, so that an agent does not load them by default.
   - Copy, when the consumer has its own skills in `.claude/skills/`:

     ```bash
     cp -R utilities/preact-agent-skills/skills/. .claude/skills/
     ```

   - Link each skill folder, when the skills must follow the submodule commit:

     ```bash
     (
       cd .claude/skills
       for s in ../../utilities/preact-agent-skills/skills/*/; do
         ln -s "${s%/}" "$(basename "$s")"
       done
     )
     ```

     Claude Code loads a skill folder that is a symlink
     (https://code.claude.com/docs/en/skills). Prefer links to each skill folder to one link for
     the whole `.claude/skills` folder.

3. Add the SSR skills only with intention: when the project renders HTML on a server or at build
   time. Use the same copy or link step with `ssr/*`, for example:

   ```bash
   (
     cd .claude/skills
     for s in ../../utilities/preact-agent-skills/ssr/*/; do
       ln -s "${s%/}" "$(basename "$s")"
     done
   )
   ```

   The SSR skills have relative links to the general skills (`../../skills/<skill>/`). They resolve
   in a link setup, and in a copy setup that has both sets in `.claude/skills/`. Remove the links
   of `ssr/*` again when the project has no SSR.

4. Make sure that the agent lists the skills, for example with
   `claude -p "List the names of the skills that you can use."`.

## Related skills

- [`GoogleChrome/modern-web-guidance`](https://github.com/GoogleChrome/modern-web-guidance)
  (Apache-2.0): modern web platform guidance, a good base for web development. Its custom element
  guides help with widgets in a shadow root. Install it separately, next to these skills. This
  repository does not copy it.

## Credits

The skills are based on the work of these repositories:

- [`JoviDeCroock/skills`](https://github.com/JoviDeCroock/skills)
- [`vercel-labs/agent-skills`](https://github.com/vercel-labs/agent-skills)
- [`oaustegard/claude-skills`](https://github.com/oaustegard/claude-skills)
- [`preactjs/signals`](https://github.com/preactjs/signals)

## License

The own text of this repository is under the MIT license (see [`LICENSE`](LICENSE)). The text
that comes from other authors keeps the license of its base. The `SOURCES.md` of each skill names
it, and the skill folder has a copy of the license file when the base publishes one.

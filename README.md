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
- Most skills come from public skills of other authors. Each skill was reviewed for Preact 11.3.0,
  then kept, adjusted or joined with similar skills. The [review table](#review-of-the-candidates)
  lists each candidate and the decision.
- Each skill folder has a `SOURCES.md`. It names each base (repository, path, commit, license,
  link), the parts that came from it, the changes, and the obsolete patterns that were replaced.
  When a base publishes a license file, the skill folder has a copy of it.

## Contents

- [Skills](#skills) — general skills (SPA), then SSR skills (opt-in)
- [Use as a submodule](#use-as-a-submodule) — link `skills/*`; add `ssr/*` on purpose
- [Review of the candidates](#review-of-the-candidates) — every researched skill, with the reason
- [Open items](#open-items) — license and scope questions for the developer
- [License](#license) — MIT for the own text; bases keep their license
- [Related sources](#related-sources) — not copied here
- [Planned own skills](#planned-own-skills)

## Skills

Decision: **adjust** = copied and changed for Preact 11; **join** = made from more than one
base. The bases are in the `SOURCES.md` of each skill.

### General skills (SPA)

These skills are in `skills/`.

| Skill | Purpose | Bases | Decision |
| --- | --- | --- | --- |
| `preact-11-upgrade` | Upgrade from Preact 10, and what changed in each 11.x release. | own | adjust |
| `preact-project-setup` | Start a Preact project with Vite and `@preact/preset-vite`, `create-preact` or an existing build. | JoviDeCroock/skills | adjust |
| `preact-no-build` | Preact, hooks, signals and HTM with import maps and no build step. | JoviDeCroock/skills (2), oaustegard/claude-skills | join |
| `preact-typescript-jsx` | TypeScript and JSX setup, JSX types, DOM attribute and ref types. | JoviDeCroock/skills | adjust |
| `preact-compat-aliasing` | React libraries through `preact/compat`, and the bundler and test aliases. | JoviDeCroock/skills | adjust |
| `preact-composition-patterns` | Component APIs: compound components, providers, explicit variants, refs as props. | vercel-labs/agent-skills | adjust |
| `preact-render-performance` | Fewer rerenders, effect dependencies, memo, lazy loading and bundle size. | vercel-labs/agent-skills | adjust |
| `preact-forms-events` | Controlled and uncontrolled inputs, `onInput` and the events of form fields. | JoviDeCroock/skills | adjust |
| `preact-hooks-debugging` | Hook errors, two copies of Preact, effect cleanup timing. | JoviDeCroock/skills | adjust |
| `preact-debug-warnings` | Enable `preact/debug` and read its warnings and component stacks. | JoviDeCroock/skills | adjust |
| `preact-options-hooks` | Plugins and devtools with the `options` hooks and the internal VNode fields. | JoviDeCroock/skills | adjust |
| `preact-signals-core` | `@preact/signals-core`: `signal`, `computed`, `effect`, `batch`, `untracked`. | JoviDeCroock/skills | adjust |
| `preact-signals-preact-integration` | Signals in Preact components: hooks, `Show`, `For`, `useLiveSignal`, `useSignalRef`. | JoviDeCroock/skills | adjust |
| `preact-signals-models` | Models with `createModel` and `useModel`. | JoviDeCroock/skills | adjust |
| `preact-signals-testing` | Tests for code that uses signals. | JoviDeCroock/skills | adjust |
| `preact-signals-eslint-plugin` | The rules of `@preact/eslint-plugin-signals`. | JoviDeCroock/skills | adjust |
| `preact-signals-debugging` | Signals bugs: stale values, missing updates, loops, the debug event stream. | JoviDeCroock/skills, preactjs/signals | join |
| `preact-signals-react-integration` | `@preact/signals-react` in React 18 or 19 (to confirm). | JoviDeCroock/skills | adjust |
| `web-performance-patterns` | Profile and optimize JavaScript, CSS and DOM hot paths (to confirm). | JoviDeCroock/skills | adjust |

### SSR skills (opt-in)

These skills are in `ssr/`. Use them with intention, not by default. They need
`preact-render-to-string` 6.8.2 or later (Preact 11.1.0 or later).

| Skill | Purpose | Bases | Decision |
| --- | --- | --- | --- |
| `preact-ssr-hydration` | Server rendering, streaming, prerendering and hydration mismatches. | JoviDeCroock/skills (2), vercel-labs/agent-skills | join |

## Use as a submodule

Repository: `git@github.com:DarkEye123/preact-agent-skills.git` (private).

1. Add the repository as a submodule. It has no submodules of its own:

   ```bash
   git submodule add git@github.com:DarkEye123/preact-agent-skills.git utilities/preact-agent-skills
   ```

   After a clone of the consumer repository, run `git submodule update --init`.

2. Make the general skills visible to the agent. `skills/` holds real folders, so you can copy or
   link them. This step links only `skills/*`. The SSR skills of `ssr/` stay unlinked, so that an
   agent does not load them by default.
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

## Review of the candidates

The review was done on 2026-12-09. The "to confirm" items come first: the developer decides them.

| Candidate | Source | Decision | Reason |
| --- | --- | --- | --- |
| `preact-signals-react-integration` | JoviDeCroock/skills | adjust, to confirm | It is about `@preact/signals-react` in React apps, not about Preact. Decide: keep or drop. |
| `web-performance-patterns` | JoviDeCroock/skills | adjust, to confirm | Good general web performance rules, but not about Preact. Decide: keep or drop. |
| `npm-trusted-publishing` | JoviDeCroock/skills | drop, to confirm | Release engineering for npm packages, not Preact. It can help a library author. Decide: keep or drop. |
| `preact-stinger` | legioncodeinc/vibe-coding-tools | drop, to confirm | AGPL-3.0-or-later, Preact 10 and 11-beta anchors, a persona, Astro and Fresh parts. Its shadow DOM widget guide can help `shadow-widget-patterns`. Decide: keep or drop. |
| `preact-typescript-jsx` | JoviDeCroock/skills | adjust | Preact 11 types: attribute types from `preact`, refs as props, `useRef` initial value, TS 5.1. |
| `preact-compat-aliasing` | JoviDeCroock/skills | adjust | Alias order, the compiler runtime, and the APIs that moved to `preact/compat` in Preact 11. |
| `preact-no-build-vite-setup` | JoviDeCroock/skills | adjust and join | Split: the build part is `preact-project-setup`; the import map part joined `preact-no-build`. |
| `preact-signals-no-build` | JoviDeCroock/skills | join | Joined into `preact-no-build`: same import map topic. |
| `preact-hooks-debugging` | JoviDeCroock/skills | adjust | ESM-only Preact 11, a new duplicate-copy test, effect cleanup timing. |
| `preact-debug-warnings` | JoviDeCroock/skills | adjust | `import.meta.env.DEV` setup, the 11.x warnings and component stacks. |
| `preact-options-hooks` | JoviDeCroock/skills | adjust | Wrong mangled field names, Preact 11 internals. |
| `preact-forms-events` | JoviDeCroock/skills | adjust | Correct for Preact 11; only the doc links and the description changed. |
| `preact-ssr-prerendering` | JoviDeCroock/skills | join | Joined into `ssr/preact-ssr-hydration`: the same render and hydrate contract. |
| `preact-hydration-mismatches` | JoviDeCroock/skills | join | Joined into `ssr/preact-ssr-hydration`; the Preact 10 boundary rule is now legacy. |
| `preact-signals-core` | JoviDeCroock/skills | adjust | Correct for `@preact/signals-core` 1.14.5; the description no longer names models. |
| `preact-signals-preact-integration` | JoviDeCroock/skills | adjust | Fixed an example, the 2.11.4 minimum, `For` keys. |
| `preact-signals-models-utils` | JoviDeCroock/skills | adjust | Now `preact-signals-models`; fixed the unbound `this` bug; the utilities are in the integration skill. |
| `preact-signals-testing` | JoviDeCroock/skills | adjust | The Preact 11 cleanup timing in tests. |
| `preact-signals-eslint-plugin` | JoviDeCroock/skills | adjust | The new rule `no-useless-computed` (0.3.0). |
| `preact-signals-debugging` | JoviDeCroock/skills | join | Joined with the official `signals-debugging` skill. |
| `review` | JoviDeCroock/skills | drop | A generic review checklist, not about Preact. |
| `signals-debugging` | preactjs/signals | join | Joined into `preact-signals-debugging` as a reference file. |
| `composition-patterns` | vercel-labs/agent-skills | adjust | Now `preact-composition-patterns`: React 19 and React Native to Preact 11 core. |
| `react-best-practices` | vercel-labs/agent-skills | adjust (subset) | Now `preact-render-performance`: 28 of 70 rules apply to Preact; one rule went to `ssr/preact-ssr-hydration`. |
| `react-view-transitions` | vercel-labs/agent-skills | drop | It teaches the React `<ViewTransition>` component, which Preact does not have. |
| `react-native-skills` | vercel-labs/agent-skills | drop | React Native only. |
| `deploy-to-vercel` | vercel-labs/agent-skills | drop | Vercel platform, not Preact. |
| `vercel-cli-with-tokens` | vercel-labs/agent-skills | drop | Vercel platform, not Preact. |
| `vercel-optimize` | vercel-labs/agent-skills | drop | Vercel platform, not Preact. |
| `web-design-guidelines` | vercel-labs/agent-skills | drop | A UI review that does not depend on the framework; `modern-web-guidance` covers the platform. |
| `writing-guidelines` | vercel-labs/agent-skills | drop | Writing style, not Preact. |
| `developing-preact` (HTM part) | oaustegard/claude-skills | join | The JSX to HTM table joined `preact-no-build`. |
| `developing-preact` (other parts) | oaustegard/claude-skills | drop | A claude.ai artifact workflow, vendor scripts, Tailwind, WebGL and a Preact 10 guide. Its `ui-sdk` reference (vercel-labs/ui on Preact 11 through `preact/compat`) is a lead for headless components. |
| `modern-web-guidance` | GoogleChrome/modern-web-guidance | drop, reference | Web platform guidance, not Preact. The developer has it as a plugin. See [Related sources](#related-sources). |
| `chrome-extensions` | GoogleChrome/modern-web-guidance | drop | Chrome extensions, not Preact. |
| 34 `pracht` skills | JoviDeCroock/pracht | drop | Specific to the pracht framework. Install them with `pracht skills add`. |
| `preact-11` | own | adjust | Now `preact-11-upgrade`: the topic skills have the same rules for daily work. |

## Open items

These items are for the developer to decide. This repository does not decide them.

- Reuse of the JoviDeCroock/skills text (to confirm). That repository publishes no license. The
  skills credit it in `SOURCES.md`. Decide if this is enough for a public repository, or ask the
  author.
- Known gap: no skill covers everyday Preact authoring. Examples are hooks in general, context,
  error boundaries, `Suspense`, `preact-iso` routing and custom elements
  (`preact-custom-element`). `preact-composition-patterns` covers only the design of component
  APIs.

## License

The own text of this repository is under the MIT license (see [`LICENSE`](LICENSE)). The text
that comes from other authors keeps the license of its base. The `SOURCES.md` of each skill names
it, and the skill folder has a copy of the license file when the base publishes one.

## Related sources

- [`GoogleChrome/modern-web-guidance`](https://github.com/GoogleChrome/modern-web-guidance)
  (Apache-2.0): a good base for web development. It gives modern web platform guidance, and its
  custom element guides help with widgets in a shadow root. Install it separately, next to these
  skills. This repository does not copy it. Its form of skills is the model for this repository.

## Planned own skills

These skills are not written yet:

- `shadow-widget-patterns`:
  - custom elements with shadow roots;
  - one render root for each element;
  - ids that stay in one shadow root (`aria-labelledby`, `aria-controls`);
  - portals into a container in the shadow root;
  - events do not bubble through portals;
  - focus across roots (`shadowRoot.activeElement`);
  - the outside-press timing of a headless dialog;
  - the own glue of the headless library (Base UI or Zag.js) under `preact/compat`.
- Leads: the custom element guides of `modern-web-guidance`, and the shadow DOM widget guide of
  `preact-stinger` (AGPL-3.0-or-later, so read it, do not copy it).

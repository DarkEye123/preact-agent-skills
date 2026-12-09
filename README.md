# Preact agent skills

A curated set of Preact skills for LLM coding agents, for example Claude Code and Codex. Each
skill is a folder with a `SKILL.md` file. An agent loads a skill when its task matches the
`description` of the skill.

The skills come from upstream sources. This repository does not change them. `AUDIT.md` lists
what the upstream skills get wrong or do not tell for Preact 11.3.0. `UPSTREAM.md` lists the
sources, the pinned commits and the licenses.

## Contents

- [Layout](#layout)
- [Skills](#skills) — the table of skills, with source, commit, license and trigger
- [Use as a submodule](#use-as-a-submodule)
  - [Link the skills](#link-the-skills)
- [Symlinked skill folders](#symlinked-skill-folders) — why the symlinks work in Claude Code
- [Update the upstream pins](#update-the-upstream-pins)
- [Planned own skills](#planned-own-skills)

## Layout

```text
skills/                          one folder for each skill; link this folder or its entries
  <name> -> ../upstream/jovidecroock-skills/<name>    relative symlink into the submodule
  signals-debugging/             copy of the MIT skill from preactjs/signals
upstream/jovidecroock-skills/    git submodule, pinned (no license, so no copy)
AUDIT.md                         drift of each skill against Preact 11.3.0
UPSTREAM.md                      sources, pinned commits, licenses
```

- `skills/` is the only folder that an agent loads.
- The submodule skills are relative symlinks. They resolve only when the submodule is checked out.

## Skills

| Skill | Source | Pinned commit | License | Loads when |
| --- | --- | --- | --- | --- |
| `preact-typescript-jsx` | JoviDeCroock/skills | `f4aecad` | none | You configure TypeScript, the JSX transform, `jsxImportSource` or JSX type augmentation. |
| `preact-compat-aliasing` | JoviDeCroock/skills | `f4aecad` | none | You use React libraries through `preact/compat`, or you set bundler, Jest or Node aliases. |
| `preact-no-build-vite-setup` | JoviDeCroock/skills | `f4aecad` | none | You start a project with Vite, with no build step, or in an existing pipeline. |
| `preact-hooks-debugging` | JoviDeCroock/skills | `f4aecad` | none | Hooks fail with invalid hook calls, `__H` errors or duplicate Preact copies. |
| `preact-debug-warnings` | JoviDeCroock/skills | `f4aecad` | none | You enable `preact/debug` or read its warnings. |
| `preact-options-hooks` | JoviDeCroock/skills | `f4aecad` | none | You write a plugin or devtool with the `options` hooks, or read internal VNode fields. |
| `preact-forms-events` | JoviDeCroock/skills | `f4aecad` | none | You write controlled or uncontrolled inputs, or choose `onInput` or `onChange`. |
| `preact-ssr-prerendering` | JoviDeCroock/skills | `f4aecad` | none | You use `preact-render-to-string`, streaming or `preact-iso` prerender. |
| `preact-hydration-mismatches` | JoviDeCroock/skills | `f4aecad` | none | The server DOM and the first client render do not agree. |
| `preact-signals-core` | JoviDeCroock/skills | `f4aecad` | none | You use `@preact/signals-core`: `signal`, `computed`, `effect`, `batch`, `untracked`. |
| `preact-signals-preact-integration` | JoviDeCroock/skills | `f4aecad` | none | You use `@preact/signals` in Preact components: `useSignal`, `useComputed`, `Show`, `For`. |
| `preact-signals-models-utils` | JoviDeCroock/skills | `f4aecad` | none | You design models with `createModel` and `useModel`, or use the signal utilities. |
| `preact-signals-testing` | JoviDeCroock/skills | `f4aecad` | none | You test code that uses signals. |
| `preact-signals-eslint-plugin` | JoviDeCroock/skills | `f4aecad` | none | You configure the `@preact/eslint-plugin-signals` rules. |
| `preact-signals-debugging` | JoviDeCroock/skills | `f4aecad` | none | You classify a Signals bug: stale values, missing updates, loops. |
| `preact-signals-react-integration` | JoviDeCroock/skills | `f4aecad` | none | You use `@preact/signals-react` with React 18 or 19. |
| `preact-signals-no-build` | JoviDeCroock/skills | `f4aecad` | none | You use signals with import maps or a CDN and no build step. |
| `web-performance-patterns` | JoviDeCroock/skills | `f4aecad` | none (see `UPSTREAM.md`) | You profile or optimize JavaScript, CSS or DOM hot paths, or review a performance PR. |
| `signals-debugging` | preactjs/signals | `ec46e07` | MIT | You read the `@preact/signals-debug` event stream or the `@preact/signals-agent-vite` events. |

Read `AUDIT.md` before you trust a skill for Preact 11. The upstream skills are older than
Preact 11.0.0.

## Use as a submodule

Repository: `git@github.com:DarkEye123/preact-agent-skills.git`

This repository has its own submodule. Thus, initialize the submodules recursively. If you do not,
the skill symlinks do not resolve.

```bash
git submodule add git@github.com:DarkEye123/preact-agent-skills.git utilities/preact-agent-skills
git submodule update --init --recursive utilities/preact-agent-skills
```

After a clone of the consumer repository, run:

```bash
git submodule update --init --recursive
```

### Link the skills

Choose one of these two ways.

1. The consumer has no other skills. Link the whole `skills/` folder:

   ```bash
   ln -s ../utilities/preact-agent-skills/skills .claude/skills
   ```

2. The consumer has its own skills, for example in `.agents/skills/`. Link each skill folder:

   ```bash
   (
     cd .agents/skills
     for s in ../../utilities/preact-agent-skills/skills/*/; do
       ln -s "${s%/}" "$(basename "$s")"
     done
   )
   ```

Make sure that each link resolves:

```bash
find .agents/skills -maxdepth 1 -type l ! -exec test -e {} \; -print
```

The command prints nothing when all links resolve.

## Symlinked skill folders

Claude Code loads a skill folder that is a symlink. The skills page of the Claude Code docs
(https://code.claude.com/docs/en/skills, section on skill folders) says:

> a `<skill-name>` entry in the enterprise, personal, or project location can be a symlink to a
> directory elsewhere on disk. Claude Code reads `SKILL.md` from the target and loads the skill
> once even if several locations point at the same target.

Local tests confirmed it on 2026-12-09 with Claude Code 2.1.340, in `claude -p` mode:

- A project had `.claude/skills/<name>` links to `skills/<name>` of this repository. Each link
  went through a second symlink into the submodule. Claude Code listed all the linked skills.
- A consumer had this repository as a submodule, the links of way 2 in `.agents/skills/`, and
  `.claude/skills -> ../.agents/skills`. Claude Code listed all 19 skills.

The tests did not check the `/` autocomplete of the interactive mode.

The docs do not tell if `.claude/skills` can itself be a symlink. GitHub issues report problems
when a whole skills folder or `.claude` is a symlink:

- anthropics/claude-code#109687 (open): a symlinked `~/.claude/skills` loads each skill two times.
- anthropics/claude-code#36659 (closed): a symlinked `.claude` hides the skills from the
  autocomplete.

Prefer way 2 in [Link the skills](#link-the-skills) when it is possible.

## Update the upstream pins

### JoviDeCroock/skills

1. Keep the old commit, then fetch and check out the new commit:

   ```bash
   old=$(git -C upstream/jovidecroock-skills rev-parse HEAD)
   git -C upstream/jovidecroock-skills fetch origin
   git -C upstream/jovidecroock-skills log --oneline HEAD..origin/main
   git -C upstream/jovidecroock-skills checkout <commit>
   ```

2. Look for skills that were added, renamed or removed:

   ```bash
   git -C upstream/jovidecroock-skills diff --stat "$old" HEAD
   ```

3. Add or remove the symlinks in `skills/`. Make sure that each link resolves:

   ```bash
   find skills -maxdepth 1 -type l ! -exec test -e {} \; -print
   ```

4. Update the commit and the date in `README.md` and `UPSTREAM.md`.
5. Audit the changed skills again, and update `AUDIT.md`.
6. Commit the submodule pointer and the documentation together:

   ```bash
   git add upstream/jovidecroock-skills skills README.md UPSTREAM.md AUDIT.md
   git commit -m "chore: update JoviDeCroock/skills to <short-commit>"
   ```

### preactjs/signals

1. Find the last commit on `main`:

   ```bash
   gh api repos/preactjs/signals/commits/main --jq .sha
   ```

2. Download the skill file and the license at that commit:

   ```bash
   gh api "repos/preactjs/signals/contents/skills/signals-debugging/SKILL.md?ref=<commit>" \
     --jq .content | base64 -d > skills/signals-debugging/SKILL.md
   gh api "repos/preactjs/signals/contents/LICENSE?ref=<commit>" \
     --jq .content | base64 -d > skills/signals-debugging/LICENSE
   ```

3. Read the diff. Do not add local changes to `SKILL.md`.
4. Update the commit and the date in `skills/signals-debugging/NOTICE.md`, `README.md` and
   `UPSTREAM.md`.
5. Audit the skill again, and update `AUDIT.md`.

## Planned own skills

These skills are not written yet:

- `preact-11-overrides`: short delta rules for Preact 11.3.0 over the upstream skills:
  - the findings of `AUDIT.md`;
  - the import policy: `preact` and `preact/hooks`, or `preact/compat`;
  - no `px` suffix in core;
  - refs as props;
  - `useRef` with an initial value;
  - the `useEffect` cleanup after the paint;
  - no uppercase custom event props;
  - `@preact/signals` 2.11.4 or later;
  - ESM only;
  - `createPortal` in core;
  - no `useTransition` or `useDeferredValue` (stubs in `preact/compat`).
- `shadow-widget-patterns`:
  - custom elements with shadow roots;
  - one render root for each element;
  - ids that stay in one shadow root (`aria-labelledby`, `aria-controls`);
  - portals into a container in the shadow root;
  - events do not bubble through portals;
  - focus across roots (`shadowRoot.activeElement`);
  - the outside-press timing of a headless dialog;
  - the own glue of the headless library (Base UI or Zag.js) under `preact/compat`.
- Companion source: `GoogleChrome/modern-web-guidance` (its custom-element guides). This
  repository does not include it.

# Server Render Speed

Two tips from the corpus of `web-performance-patterns`. They are about server rendering and template hot paths. The general rules are in the [web-performance-patterns](../../../skills/web-performance-patterns/SKILL.md) skill.

- **Skip work that cannot affect output.** Non-reactive hooks do not need to run during SSR.
  [TanStack Start#6497](https://github.com/TanStack/router/pull/6497).
- **`Promise`s are not free.** Avoid creating them per-node in SSR and template hot paths.
  [vuejs/core#11340](https://github.com/vuejs/core/pull/11340),
  [astro#13195](https://github.com/withastro/astro/pull/13195),
  [streaming templates](https://lorenzofox.dev/posts/html-streaming-part-2/).

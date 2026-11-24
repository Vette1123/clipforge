# minimatch alert via typescript-eslint

## What

Dependabot #1 (next 16.4.3 → 16.4.5) merged with its Vercel build green. One alert stayed open:
minimatch 10.2.6 (GHSA-g3hv-75wg-m249, fixed in 11.0.1), pulled in by
`@typescript-eslint/typescript-estree` 8.72.1. typescript-eslint 8.73 depends on minimatch ^11,
inside eslint-config-next's `^8.56.0` range. `pnpm update --depth Infinity typescript-eslint
"@typescript-eslint/*"` moved only that family plus its own dependencies. Lint and build pass.

## Mistakes

None this time.

## What worked

- Diffing bare `name@version` lockfile keys before and after the update showed exactly which
  packages moved before anything was committed.

## Rules

- A transitive alert is fixed by updating its parent family by name, then checking the version diff.

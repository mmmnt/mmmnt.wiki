# Contributing

This page follows the repository's [CONTRIBUTING.md](https://github.com/mmmnt/mmmnt/blob/main/CONTRIBUTING.md), which is the source when the two differ.

## License

Moment is licensed under the [Functional Source License, Version 1.1, Apache 2.0 Future License](https://github.com/mmmnt/mmmnt/blob/main/LICENSE.md) (FSL-1.1-Apache-2.0). A contribution is provided under the same terms. Two years after each version is first published, it becomes available under the Apache License 2.0. The FSL prohibits competing commercial use.

## Setup

You need Node.js 22 or newer (CI tests on 22 and 24) and pnpm 10.29.3, the version pinned in `packageManager`. `corepack enable` selects it.

```bash
git clone https://github.com/mmmnt/mmmnt.git
cd mmmnt
corepack enable
pnpm install            # installs dependencies and the git hooks
pnpm turbo run build    # generates the Langium parser, then builds every package
pnpm turbo run test     # unit tests for every package
pnpm turbo run lint     # ESLint for every package
pnpm format:check       # Prettier
```

After a build, `pnpm moment <command>` runs the local CLI, for example `pnpm moment parse examples/ticketwave/spec/`.

### Turborepo

Use `turbo run <task>`. A bare `turbo generate` runs Turbo's own code generator, not the packages' `generate` task.

| Task | Depends on | What it does |
| --- | --- | --- |
| `generate` | | Generates the Langium parser from `src/grammar/*.langium` |
| `build` | `generate`, and the build of each dependency | Builds `dist/` |
| `typecheck` | `generate`, and the build of each dependency | `tsc` without output |
| `test` | `build` | Vitest |
| `test:integration` | `build` | Cross-package tests |
| `lint` | | ESLint |

To work on one package, filter by name: `pnpm turbo run build --filter=@mmmnt/core`, `pnpm --filter @mmmnt/core test`.

## Commits

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/). The `commit-msg` hook checks them with commitlint (`commitlint.config.mjs`), and CI checks every commit of a pull request again.

- **Types:** `feat`, `fix`, `test`, `refactor`, `chore`, `docs`, `ci`
- **Scopes (optional):** `core`, `derive`, `generate`, `harness`, `viz`, `board`, `emit-ts`, `sync`, `schema`, `cli`, `mcp`. Dependabot also uses `deps` and `deps-dev`.

For example: `fix(sync): refuse a rejection without a reason`.

The type decides the release. On a merge to `main`, `release.yml` writes a changeset from the merge commit's title when the pull request has none: `feat` is a minor bump; `fix`, `perf` and `refactor` a patch; `!` after the type, or a `BREAKING CHANGE` footer, a major. Other types release nothing.

The `pre-commit` hook runs ESLint and Prettier on staged files through lint-staged, runs gitleaks when it is installed, and regenerates the Facet scenarios of an example whose `.moment` file is staged. Commits on `main` must be signed, so set up commit signing (GPG or SSH) before you open a pull request.

## Changesets

A change that affects a published package needs a changeset. Run `pnpm changeset`, choose the packages and the bump, and commit the file it writes in `.changeset/`. The `@mmmnt/*` packages are a fixed version group: they are always released together, at the same version.

A changeset lists every package whose published code it changes, not only `@mmmnt/cli`. Each package's CHANGELOG records only the changesets that name it. A package left out shows "Updated dependencies" or "No changes in this release." even when its code changed. A change to a package's tests alone does not count.

```md
---
'@mmmnt/core': minor
'@mmmnt/derive': minor
'@mmmnt/cli': minor
---

A policy declares the condition under which it reacts.

- core: the grammar and the IR.
- derive: the scenario generator.
- cli: the new flag.
```

## Before you push

Run what CI runs, and push only when both pass:

```bash
pnpm turbo run test -- --coverage
node e2e/harness.mjs
```

The first runs every unit test with the coverage thresholds CI enforces (listed on [[CI/CD|CI-CD#coverage-thresholds]]). The second runs every CLI command against TicketWave and checks the output; it needs a built CLI. `pnpm turbo run typecheck`, `pnpm turbo run lint` and `pnpm format:check` cover the rest of CI's `build` job.

## Pull requests

1. Fork the repository and create a branch from `main`. A branch named `<type>/MMNT-<n>-...` links the pull request to a Jira story, and CI then checks the story's input gates.
2. Make the change, with tests, and a changeset where one is needed.
3. Open a pull request to `main`. It needs the required checks, `build (22)` and `build (24)`, and one approving review. An approved pull request goes through the merge queue, which runs the checks again on the merged result and squash-merges it.

## Documentation

- A package's `README.md` is its reference. It is mirrored to this wiki on every push to `main` that changes one: `packages/<pkg>/README.md` becomes `@mmmnt-<pkg>`, and `packages/vscode/README.md` becomes `VS-Code-Extension`. The ADR index, `docs/adr/README.md`, becomes `ADR-Index`, and a push that changes anything under `docs/adr/` runs the sync. Do not edit those wiki pages: the next sync overwrites them. Edit the README or the ADR index.
- The other wiki pages are edited on the wiki. The repository is the source of truth: a wiki page that disagrees with the code or a README is wrong.
- Architecture decisions are ADRs in [`docs/adr/`](https://github.com/mmmnt/mmmnt/tree/main/docs/adr), ADR-001 to ADR-051, listed on [[ADR Index|ADR-Index]]. A new ADR takes the next free number and is added to the index in `docs/adr/README.md`.

## Reporting issues

Open an issue on [GitHub](https://github.com/mmmnt/mmmnt/issues), or ask on the [Discord server](https://discord.gg/YcRqsQUQuu).

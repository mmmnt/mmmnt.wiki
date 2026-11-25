# CI/CD

Moment's automation is four GitHub Actions workflows in [`.github/workflows/`](https://github.com/mmmnt/mmmnt/tree/main/.github/workflows), and a merge queue on `main`.

| Workflow | Runs on | What it does |
| --- | --- | --- |
| [`ci.yml`](https://github.com/mmmnt/mmmnt/blob/main/.github/workflows/ci.yml) | Push to `main`, pull requests to `main`, the merge queue | Build, test and check every package |
| [`release.yml`](https://github.com/mmmnt/mmmnt/blob/main/.github/workflows/release.yml) | A successful CI run on `main`, or by hand | Version the packages with changesets and publish to npm |
| [`dependabot-auto-merge.yml`](https://github.com/mmmnt/mmmnt/blob/main/.github/workflows/dependabot-auto-merge.yml) | Dependabot pull requests | Approve them, and queue minor and patch updates to merge |
| [`wiki-sync.yml`](https://github.com/mmmnt/mmmnt/blob/main/.github/workflows/wiki-sync.yml) | Push to `main` that changes a package README or anything under `docs/adr/`, or by hand | Mirror each package README, and the ADR index, onto this wiki |

## Branch protection and the merge queue

`main` takes changes only through a pull request and the merge queue:

- **Required checks:** `build (22)` and `build (24)`, the two legs of CI's `build` job.
- **Reviews:** one approving review.
- **Signed commits** and **linear history** are required.
- **Merge queue:** the ruleset "main merge queue" queues approved pull requests, runs the required checks on the queued result (CI's `merge_group` trigger), and squash-merges. It builds up to 5 entries at a time, and every entry in a group must pass.

## CI (`ci.yml`)

```
push to main / pull request / merge_group
   |
   +-- build (Node 22, Node 24) ----+-- quality
   |                                +-- e2e
   |                                +-- security
   |
   +-- input-gate-verification          (pull requests only)
   +-- test-traceability-verification   (pull requests only)
   |
   +-- discord-notify   (always; reports build, quality, e2e and security)
```

A newer run on the same ref cancels the older one.

### build

A matrix on Node 22 and Node 24. Each leg:

1. Checks out with full history (commitlint needs the merge base) and installs with `pnpm install --frozen-lockfile`.
2. `pnpm turbo run generate`: the Langium parser.
3. `pnpm turbo typecheck` and `pnpm turbo lint`.
4. `pnpm audit:deps`: fails when a library imports a module its `package.json` does not declare as a dependency.
5. `pnpm turbo build`.
6. `pnpm --filter @mmmnt/site check`: the site type check (`astro check`). `astro build` in the step before does not type-check the site's `.astro` files.
7. `pnpm turbo test -- --coverage --passWithNoTests`: unit tests with each package's coverage thresholds.
8. Node 22 only: `pnpm smoke:install` packs every package, installs the tarballs into a throwaway project, and runs the CLI from there.
9. `pnpm turbo test:integration -- --passWithNoTests`, with `continue-on-error: true`.
10. Node 22 only: regenerates the TicketWave Facet scenarios with `moment simulate --all` and fails when `manifest.json` differs from `examples/ticketwave/facet/`.
11. Uploads coverage as `coverage-node-<version>`.
12. `pnpm turbo test -- --no-update --passWithNoTests`: fails on a stale snapshot.
13. On pull requests: commitlint over every commit since the base branch.

### input-gate-verification and test-traceability-verification

Pull requests only. Each reads a story key from the branch name (`<type>/MMNT-<n>...`) and checks its Jira subtasks: input gates A (Context Review) and B (Test Specification), and D (Traceability Verification), each in status `Done`. A branch with no story key skips the check with a notice. Neither job is a required check.

### quality

After `build`. Runs `pnpm turbo lint` (ESLint, including `complexity` at a maximum of 10), builds the CLI, and checks the size of `packages/cli/dist/moment.mjs`: a warning over 4 MB, a failure over 5 MB. `pnpm audit --audit-level=moderate` runs and never fails the job.

### e2e

After `build`. Builds the CLI and runs `node e2e/harness.mjs`, which runs every CLI command against the TicketWave example and checks the output. It uploads `.moment/generated/` as `e2e-output` and, on a pull request, posts or updates a "Moment E2E Test Results" comment. It is not a required check.

### security

After `build`. Snyk SCA, SAST and license checks run when the repository variable `ENABLE_SNYK` is `true`. Gitleaks runs on every actor but Dependabot, with `.gitleaks.toml`.

### discord-notify

Always runs. Posts the results of `build`, `quality`, `e2e` and `security` to Discord when `DISCORD_CI_WEBHOOK_URL` is set. A failed post is a warning, not a failure.

### Coverage thresholds

Each package's `vitest.config.ts` sets `testTimeout: 30_000`, so a spec may take 30 s, not Vitest's default 5 s. Specs that parse, derive or run the CLI on the whole TicketWave model can take seconds on a loaded runner. The same file sets one coverage threshold for lines, branches, functions and statements:

| Package | Threshold |
| --- | --- |
| `@mmmnt/core` | 95% |
| `@mmmnt/derive`, `@mmmnt/emit-ts`, `@mmmnt/generate`, `@mmmnt/schema` | 90% |
| `@mmmnt/harness`, `@mmmnt/sync` | 85% |
| `@mmmnt/board`, `@mmmnt/viz` | 80% |
| `@mmmnt/cli`, `@mmmnt/mcp` | 75% |

## Release (`release.yml`)

Runs when CI completes successfully on `main`, or by hand. A failed CI run never releases.

1. Generates a token for the mmmnt GitHub App (`APP_ID`, `APP_PRIVATE_KEY`). Pushes made with `GITHUB_TOKEN` do not start other workflows, so the version pull request would get no CI runs; the App token avoids that.
2. Installs and builds on Node 24.
3. Writes a changeset from the merge commit's conventional title, unless the merge already adds one: `feat` gives a minor bump; `fix`, `perf` and `refactor` a patch; `!` or a `BREAKING CHANGE` footer a major; other types none. The file is left uncommitted for the next step.
4. `changesets/action` opens or updates the `chore: version packages` pull request. When that pull request is merged, it runs `pnpm changeset publish`, which publishes to npm with provenance through OIDC trusted publishing, tags the release and creates a GitHub release.

The `@mmmnt/*` packages are one fixed version group, so every package is released at the same version. A Discord job reports whether the run published, updated the version pull request, or failed.

## Dependabot (`dependabot-auto-merge.yml`)

Dependabot opens weekly pull requests for npm (minor and patch grouped) and for GitHub Actions. For each one:

1. `github-actions[bot]` approves it. That satisfies the one-review rule. The approval is dismissed when Dependabot pushes, and the job approves again.
2. For a minor or patch update, the job generates an mmmnt App token and runs `gh pr merge --auto --squash`, which hands the pull request to the merge queue. The App is used because a merge made with `GITHUB_TOKEN` would not start the push run of CI on `main`, which `release.yml` follows.
3. A major update is approved but left for a person to merge.

Dependabot runs only see Dependabot secrets, so `APP_ID` and `APP_PRIVATE_KEY` must be set there as well as in the Actions secrets. The job fails with a message when they are missing.

## Wiki sync (`wiki-sync.yml`)

Runs on a push to `main` that changes a `packages/*/README.md`, anything under `docs/adr/`, the script or the workflow, and by hand. Only in `mmmnt/mmmnt`, not in forks.

1. Clones `https://github.com/mmmnt/mmmnt.wiki.git` with `GITHUB_TOKEN` (`contents: write`).
2. Runs `node scripts/wiki-sync.mjs --wiki-dir wiki`. Each package README becomes one page: `@mmmnt-<pkg>` for the eleven `@mmmnt` packages, and `VS-Code-Extension` for `packages/vscode`. Links to other package READMEs become wiki links; links to other repository files become `github.com/mmmnt/mmmnt/blob/main/...` (or `tree/main/...`) URLs; images become raw URLs; anchors are kept. `docs/adr/README.md` becomes `ADR-Index`, and its links to ADR files point at those files in the repository. Each page starts with a line naming its source file.
3. Commits as `github-actions[bot]` and pushes, only when a page changed.

The workflow has a commented step to use the mmmnt App token instead, if the wiki ever refuses `GITHUB_TOKEN`. To preview a sync locally:

```bash
git clone https://github.com/mmmnt/mmmnt.wiki.git ../mmmnt.wiki
node scripts/wiki-sync.mjs --wiki-dir ../mmmnt.wiki --dry-run
```

Do not edit the package pages or `ADR-Index` on the wiki: the next sync overwrites them. Edit the README or `docs/adr/README.md`.

## Running the checks locally

Before pushing, run what CI runs:

```bash
corepack enable
pnpm install
pnpm turbo run build
pnpm turbo run test -- --coverage
node e2e/harness.mjs
```

`pnpm turbo typecheck`, `pnpm turbo lint` and `pnpm format:check` cover the rest of the `build` job. Use `turbo run <task>`: a bare `turbo generate` runs Turbo's own code generator, not the packages' `generate` task.

## Further reading

- [[Contributing]]: setup, commits, changesets and pull requests
- [[Package Reference|Package-Reference]]: the packages CI builds

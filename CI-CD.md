# CI/CD

> Complete documentation of the GitHub Actions CI pipeline: all jobs, quality gates, Xray integration, shared scripts, coverage thresholds, and branch protection.

---

## Pipeline Overview

The CI pipeline is defined in `.github/workflows/ci.yml`. It runs on every push to `main` and every pull request targeting `main`. Two more workflows sit beside it: `release.yml` (versioning and npm publishing) and `dependabot-auto-merge.yml`.

```
                                push to main / PR
                                       │
                           ┌───────────▼───────────┐
                           │        build           │
                           │  (Node 22 + 24 matrix) │
                           └───┬───────┬───────┬───┘
                               │       │       │
              on success ──────┤       │       ├────── on PR only (independent of build)
                               │       │       │
                    ┌──────────▼┐  ┌───▼────┐  ┌▼─────────────────────┐
                    │xray-import│  │quality │  │input-gate-verification│
                    │           │  │e2e     │  │                       │
                    └───────────┘  │security│  │test-traceability-     │
                                   │        │  │   verification        │
                                   └────────┘  └───────────────────────┘
                                       │
                          ┌────────────▼──────────┐
                          │   close-test-issues    │
                          │   (main push only)     │
                          └────────────────────────┘
                                       │
                          ┌────────────▼──────────┐
                          │    discord-notify      │
                          │ (build, quality, e2e,  │
                          │  security)             │
                          └────────────────────────┘
```

When CI completes successfully on `main`, the **Release** workflow runs (see [Release](#release)).

## Jobs

### build

**Trigger:** All pushes and PRs
**Matrix:** Node.js 22, 24
**Concurrency:** Grouped by branch, cancels in-progress runs

| Step | Command | Purpose |
|------|---------|---------|
| Install | `pnpm install --frozen-lockfile` | Reproducible dependency installation |
| Generate | `pnpm turbo generate` | Langium grammar generation |
| Typecheck | `pnpm turbo typecheck` | `tsc --noEmit` across all packages |
| Lint | `pnpm turbo lint` | ESLint with complexity and comment rules |
| Runtime dependency audit | `pnpm audit:deps` | Fails if a package imports a module not declared in its `dependencies`/`peerDependencies` |
| Build | `pnpm turbo build` | TypeScript compilation and CLI bundle |
| Unit tests | `pnpm turbo test -- --coverage --passWithNoTests` | Vitest with V8 coverage |
| Pack-and-install smoke test | `pnpm smoke:install` (Node 22 only) | Packs every `@mmmnt/*` package, installs the tarballs into a throwaway project, runs the CLI happy path (init → parse → generate → emit-ts → simulate → serve) and imports every library package |
| Integration tests | `pnpm turbo test:integration -- --passWithNoTests` | Cross-package tests (`continue-on-error`) |
| Cucumber JSON | `moment cucumber-json` over `fixtures/valid/unified/*.moment` (Node 22 only) | Results for Xray import |
| Facet scenario freshness | `moment simulate <spec> --all --out-dir` per `examples/*/` (Node 22 only) | Fails if committed Facet scenario files are stale |
| Snapshot freshness | `pnpm turbo test -- --no-update --passWithNoTests` | Ensures snapshots are committed |
| Commitlint | `commitlint --from origin/$base --to HEAD` | Conventional commit enforcement (PR only) |

**Artifacts uploaded:**
- Coverage reports from all packages (both Node versions)
- JUnit XML test results (Node 22 only, used by Xray import)
- Cucumber JSON results (Node 22 only, used by Xray import)

### xray-import

**Trigger:** After successful `build` job (skipped for Dependabot)
**Purpose:** Imports test results to Xray and transitions Test issue statuses

| Step | What it does |
|------|-------------|
| Resolve sprint | Extracts story key from branch name (e.g., `feature/MMNT-39-...` --> `MMNT-39`), queries Jira for sprint ID |
| Authenticate to Xray | Obtains Bearer token from Xray Cloud API |
| Import JUnit XML | Uploads JUnit results as multipart to Xray, creates Test Execution issues scoped to the sprint |
| Import Cucumber JSON | Uploads the Cucumber JSON results to Xray |
| Transition Test issues | Queries test run results via GraphQL (paginated, 100 per page), transitions Planned Test issues: PASS --> Done (transition 31), FAIL --> Blocked (transition 4) |
| Assign sprint | Assigns sprintless Test/Test Execution issues to the active sprint |
| Close executions | Transitions Test Execution issues to Done |
| Link tests | Adds Tests to a Test Set and links them to the story |

### input-gate-verification

**Trigger:** Pull requests only
**Purpose:** Enforces ADR-016 input gates

Checks that the story's subtasks A (Context Review) and B (Test Specification) are both in Done status, and fails the job if not. Extracts the story key from the branch name.

If no story key is found in the branch name (e.g., dependabot PRs), the check is skipped with a notice.

### test-traceability-verification

**Trigger:** Pull requests only
**Purpose:** Enforces ADR-016 traceability gate

Checks:
1. Subtask D (Traceability Verification) is Done
2. The story has at least one Test issue link

Exception: If subtask B's summary contains "zero" (indicating a type-only story with zero behavioral assertions), the check accepts zero Test links.

### quality

**Trigger:** After successful `build` job
**Steps:**

| Check | Threshold | Action |
|-------|-----------|--------|
| Complexity | Cyclomatic complexity <= 10 | Enforced by ESLint |
| Bundle size (CLI) | Warning at 4MB, error at 5MB | `stat` on `packages/cli/dist/moment.mjs` |
| Dependency audit | `moderate` severity | `pnpm audit` (non-blocking) |

### e2e

**Trigger:** After successful `build` job
**Steps:** Builds the CLI, runs the E2E harness (`node e2e/harness.mjs`), uploads `.moment/generated/` as an artifact, and on PRs posts (or updates) a "Moment E2E Test Results" comment from the generated summary.

### security

**Trigger:** After successful `build` job
**Steps:**

| Check | Tool | What it scans |
|-------|------|--------------|
| SCA | Snyk (`snyk test`) | Known vulnerabilities in dependencies |
| SAST | Snyk (`snyk code test`) | Static analysis of source code |
| License | Snyk (`--license`) | License compliance |
| Secrets | Gitleaks | Secrets in commit history |

Snyk steps are conditional on `vars.ENABLE_SNYK == 'true'`. Gitleaks runs for every actor except Dependabot.

### close-test-issues

**Trigger:** Push to `main` only (after successful build)
**Purpose:** Post-merge cleanup

1. Transitions non-Done Test issues to Done if their parent story is Done
2. Transitions non-Done Test Execution issues to Done
3. Assigns sprintless Test/Test Execution issues to the active sprint

### discord-notify

**Trigger:** Always, after `build`, `quality`, `e2e`, and `security`
**Purpose:** Posts the run result to a Discord webhook.

---

## Release

The release pipeline is defined in `.github/workflows/release.yml` and uses [changesets](https://github.com/changesets/changesets).

**Trigger:** CI completing successfully on `main` (`workflow_run`), or manual `workflow_dispatch`.

| Step | What it does |
|------|-------------|
| GitHub App token | Authenticates as the release app so the version PR triggers CI |
| Build | `pnpm turbo build` on Node 24 (npm 11+ for OIDC trusted publishing) |
| Auto-changeset | Writes a changeset from the merge commit's conventional title: `feat!:` / `BREAKING CHANGE:` → major, `feat:` → minor, `fix:` / `perf:` / `refactor:` → patch; other types produce none |
| Release PR or publish | `changesets/action` opens a "chore: version packages" PR, or -- once that PR is merged -- runs `pnpm changeset publish` with npm provenance and creates git tags and GitHub releases |
| discord-notify | Posts the release result |

All ten `@mmmnt/*` packages are a **fixed version group** in `.changeset/config.json`: a changeset for any one of them bumps them all to the same version. The packages were published as 0.0.1 through 0.5.0; this release makes them 0.6.0. (Older git tags such as `v1.0.0` and `v0.1.0-m*` predate npm publishing.)

### dependabot-auto-merge

On Dependabot PRs, approves and enables squash auto-merge for patch and minor updates; major updates are left for review.

---

## Coverage Thresholds

Each package sets its own minimum in its `vitest.config.ts`, applied to all four metrics (lines, branches, functions, statements):

| Package | Threshold |
|---------|-----------|
| `core` | 95% |
| `derive`, `emit-ts`, `generate`, `schema` | 90% |
| `harness`, `sync` | 85% |
| `viz` | 80% |
| `cli`, `mcp` | 75% |

Coverage is collected by `@vitest/coverage-v8` and reported in both the console and as uploaded artifacts.

---

## Shared Scripts

### jira-search.sh

**Location:** `.github/scripts/jira-search.sh`

A cursor-paginated JQL search utility used by multiple CI jobs.

```bash
JIRA_USER_EMAIL=... JIRA_API_TOKEN=... \
  .github/scripts/jira-search.sh \
    --jql "project=MMNT AND issuetype=Test AND status=Planned" \
    --fields "key,issuelinks" \
    --max-results 100 \
    --output /tmp/results.json
```

**Features:**
- Uses Jira's `nextPageToken` for cursor-based pagination (not offset-based)
- Outputs a JSON array of all matched issues
- Logs page counts to stderr for debugging
- Handles `isLast` flag and empty `nextPageToken`

---

## Branch Protection

The `build` matrix jobs are the required status checks for merging to `main`. The `quality`, `e2e`, `security`, `xray-import`, `input-gate-verification`, and `test-traceability-verification` jobs report results but are not required checks.

---

## Concurrency

```yaml
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
```

Multiple pushes to the same branch cancel the previous run. This prevents wasted CI minutes on rapid iterations.

---

## Running CI Locally

Most CI steps can be reproduced locally:

```bash
# Install
pnpm install

# Full pipeline (matches CI build job)
pnpm turbo generate
pnpm turbo typecheck
pnpm turbo lint
pnpm audit:deps
pnpm turbo build
pnpm turbo test -- --coverage --passWithNoTests
pnpm smoke:install

# Integration tests
pnpm turbo test:integration -- --passWithNoTests

# Commitlint (check last commit)
pnpm exec commitlint --from HEAD~1 --to HEAD
```

## Further Reading

- [[ADR Index|ADR-Index]] -- ADR-009 (CI Strategy), ADR-010 (Quality Gates), ADR-016 (Subtask Decomposition)
- [[Contributing]] -- developer workflow and conventions
- [[Package Reference|Package-Reference]] -- Turborepo task configuration

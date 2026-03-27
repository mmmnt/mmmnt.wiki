# CI/CD

> Complete documentation of the GitHub Actions CI pipeline: all jobs, quality gates, Xray integration, shared scripts, coverage thresholds, and branch protection.

---

## Pipeline Overview

The CI pipeline is defined in `.github/workflows/ci.yml`. It runs on every push to `main` and every pull request targeting `main`.

```
                                push to main / PR
                                       │
                           ┌───────────▼───────────┐
                           │       build            │
                           │  (Node 20 + 22 matrix) │
                           └───┬───────┬───────┬───┘
                               │       │       │
              on success ──────┤       │       ├────── on PR only
                               │       │       │
                    ┌──────────▼┐  ┌───▼────┐  ┌▼─────────────────────┐
                    │xray-import│  │quality │  │input-gate-verification│
                    │           │  │        │  │                       │
                    └───────────┘  │security│  │test-traceability-     │
                                   │        │  │   verification        │
                                   └────────┘  └───────────────────────┘
                                       │
                          ┌────────────▼──────────┐
                          │   close-test-issues    │
                          │   (main push only)     │
                          └────────────────────────┘
```

## Jobs

### build

**Trigger:** All pushes and PRs
**Matrix:** Node.js 20, 22
**Concurrency:** Grouped by branch, cancels in-progress runs

| Step | Command | Purpose |
|------|---------|---------|
| Install | `pnpm install --frozen-lockfile` | Reproducible dependency installation |
| Generate | `pnpm turbo generate` | Langium grammar generation |
| Typecheck | `pnpm turbo typecheck` | `tsc --noEmit` across all packages |
| Lint | `pnpm turbo lint` | ESLint with complexity and comment rules |
| Build | `pnpm turbo build` | TypeScript compilation |
| Unit tests | `pnpm turbo test -- --coverage --passWithNoTests` | Vitest with V8 coverage |
| Integration tests | `pnpm turbo test:integration -- --passWithNoTests` | Cross-package tests (`continue-on-error`) |
| Snapshot freshness | `pnpm turbo test -- --no-update --passWithNoTests` | Ensures snapshots are committed |
| Commitlint | `commitlint --from origin/$base --to HEAD` | Conventional commit enforcement (PR only) |

**Artifacts uploaded:**
- Coverage reports from all packages (both Node versions)
- JUnit XML test results (Node 22 only, used by Xray import)

### xray-import

**Trigger:** After successful `build` job
**Purpose:** Imports test results to Xray and transitions Test issue statuses

| Step | What it does |
|------|-------------|
| Resolve sprint | Extracts story key from branch name (e.g., `feature/MMNT-39-...` --> `MMNT-39`), queries Jira for sprint ID |
| Authenticate to Xray | Obtains Bearer token from Xray Cloud API |
| Import JUnit XML | Uploads JUnit results as multipart to Xray, creates Test Execution issues scoped to the sprint |
| Transition Test issues | Queries test run results via GraphQL (paginated, 100 per page), transitions Planned Test issues: PASS --> Done (transition 31), FAIL --> Blocked (transition 4) |
| Assign sprint | Assigns sprintless Test/Test Execution issues to the active sprint |

### input-gate-verification

**Trigger:** Pull requests only
**Purpose:** Enforces ADR-016 input gates

Checks that the story's subtasks A (Context Review) and B (Test Specification) are both in Done status before allowing the PR to proceed. Extracts the story key from the branch name.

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

### security

**Trigger:** After successful `build` job
**Steps:**

| Check | Tool | What it scans |
|-------|------|--------------|
| SCA | Snyk (`snyk test`) | Known vulnerabilities in dependencies |
| SAST | Snyk (`snyk code test`) | Static analysis of source code |
| License | Snyk (`--license`) | License compliance |
| Secrets | Gitleaks | Secrets in commit history |

Snyk jobs are conditional on `vars.ENABLE_SNYK == 'true'`. Gitleaks always runs.

### close-test-issues

**Trigger:** Push to `main` only (after successful build)
**Purpose:** Post-merge cleanup

1. Transitions non-Done Test issues to Done if their parent story is Done
2. Transitions non-Done Test Execution issues to Done
3. Assigns sprintless Test/Test Execution issues to the active sprint

---

## Coverage Thresholds

All packages enforce **90% minimum** coverage across all four metrics:

| Metric | Threshold |
|--------|-----------|
| Lines | 90% |
| Branches | 90% |
| Functions | 90% |
| Statements | 90% |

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

The following checks are required to merge to `main`:

| Check | Required | Purpose |
|-------|----------|---------|
| `build` (Node 20) | Yes | Ensures build + tests pass on LTS |
| `build` (Node 22) | Yes | Ensures build + tests pass on current |
| `input-gate-verification` | Yes (PRs) | ADR-016 subtasks A + B Done |
| `test-traceability-verification` | Yes (PRs) | ADR-016 subtask D Done + Test links |

The `quality`, `security`, and `xray-import` jobs are informational -- they do not block merge but provide visibility.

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
pnpm turbo build
pnpm turbo test -- --coverage --passWithNoTests

# Integration tests
pnpm turbo test:integration -- --passWithNoTests

# Commitlint (check last commit)
pnpm exec commitlint --from HEAD~1 --to HEAD
```

## Further Reading

- [[ADR Index|ADR-Index]] -- ADR-009 (CI Strategy), ADR-010 (Quality Gates), ADR-016 (Subtask Decomposition)
- [[Contributing]] -- developer workflow and conventions
- [[Package Reference|Package-Reference]] -- Turborepo task configuration

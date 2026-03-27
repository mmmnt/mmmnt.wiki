# CI/CD

## GitHub Actions Workflow

The CI pipeline runs on every push to `main` and every pull request.

### Jobs

| Job | Trigger | Description |
|-----|---------|-------------|
| `build` | push + PR | Matrix (Node 20, 22): generate, typecheck, lint, build, test, coverage |
| `input-gate-verification` | PR | Verifies ADR-016 subtasks A + B are Done |
| `test-traceability-verification` | PR | Verifies subtask D Done + Test issue links |
| `xray-import` | build success | Imports JUnit results to Xray, transitions Test issues |
| `quality` | build success | Bundle size check, dependency audit |
| `security` | build success | Snyk SCA/SAST, Gitleaks |
| `close-test-issues` | main push | Transitions Test/Test Execution issues, sprint assignment |

### Xray Integration

- JUnit XML artifacts uploaded from Node 22 build
- Imported to Xray with sprint scoping from feature branch story
- Test issues transitioned: PASS → Done, FAIL → Blocked
- Paginated GraphQL queries for test run results (100 per page)
- Cursor-based Jira pagination via shared `jira-search.sh` script

### Shared Scripts

| Script | Location | Description |
|--------|----------|-------------|
| `jira-search.sh` | `.github/scripts/` | Cursor-paginated JQL search using `nextPageToken` |

### Coverage Thresholds

All packages enforce 90% minimum coverage (lines, branches, functions, statements).

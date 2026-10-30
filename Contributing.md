# Contributing

> Comprehensive guide for contributors: prerequisites, setup, branch naming, commit conventions, PR process, testing, and code standards.

---

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| Node.js | 22 or newer (`engines: node >=22`; CI runs 22 and 24) | Runtime |
| pnpm | 10.29.3 (pinned by `packageManager` in the root `package.json`) | Package manager |
| Turborepo | Via pnpm (dev dependency) | Task orchestration |
| Git | 2.x+ | Version control |

## Setup

```bash
# Clone the repository
git clone https://github.com/mmmnt/mmmnt.git
cd mmmnt

# Install all dependencies (frozen lockfile for reproducibility)
pnpm install

# Generate Langium artifacts (required before first build)
pnpm turbo generate

# Build all packages
pnpm turbo build

# Run all tests
pnpm turbo test
```

### Verify Your Setup

```bash
# This should pass with no errors
pnpm turbo typecheck
pnpm turbo lint
pnpm turbo test -- --coverage --passWithNoTests
```

---

## Branch Naming

Story branches follow a pattern that includes the Jira story key:

| Type | Pattern | Example |
|------|---------|---------|
| Feature | `feature/MMNT-{N}-{description}` | `feature/MMNT-39-define-test-suite-topology` |
| Bug fix | `fix/MMNT-{N}-{description}` | `fix/MMNT-15-tsconfig-resolution` |
| Chore | `chore/MMNT-{N}-{description}` | `chore/MMNT-100-update-dependencies` |

The story key (`<type>/MMNT-{N}...`) is extracted by CI for input gate verification and sprint resolution. Branches without a story key skip those checks.

---

## Commit Conventions

Commits use [Conventional Commits](https://www.conventionalcommits.org/) with package scope. Enforced by commitlint on every PR.

### Format

```
<type>(<scope>): <description>
```

### Allowed Types

| Type | When to use |
|------|-------------|
| `feat` | New feature or capability |
| `fix` | Bug fix |
| `test` | Adding or updating tests |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `chore` | Build, tooling, or dependency changes |
| `docs` | Documentation changes |
| `ci` | CI configuration changes |

### Allowed Scopes

| Scope | Package |
|-------|---------|
| `core` | `@mmmnt/core` |
| `derive` | `@mmmnt/derive` |
| `generate` | `@mmmnt/generate` |
| `emit-ts` | `@mmmnt/emit-ts` |
| `harness` | `@mmmnt/harness` |
| `viz` | `@mmmnt/viz` |
| `sync` | `@mmmnt/sync` |
| `schema` | `@mmmnt/schema` |
| `cli` | `@mmmnt/cli` |
| `mcp` | `@mmmnt/mcp` |
| *(empty)* | Root-level changes |

### Examples

```
feat(derive): implement DerivationEngine with DV-01 through DV-04
test(emit-ts): full pipeline integration test for multi-context flow
ci: add shared jira-search.sh with cursor pagination
fix(core): replace fs.watch with chokidar for cross-platform support
refactor(generate): extract renderFeature as pure function
chore: upgrade vitest to 3.2.4
```

---

## Pull Request Process

### Before Opening a PR

1. Ensure all tests pass locally: `pnpm turbo test -- --coverage --passWithNoTests`
2. Ensure lint passes: `pnpm turbo lint`
3. Ensure typecheck passes: `pnpm turbo typecheck`
4. Commit messages follow conventions (commitlint runs on PR)

### PR Requirements

| Requirement | Enforced by |
|-------------|-------------|
| Build passes (Node 22 + 24) | CI `build` job (required status check) |
| Conventional commits | CI `commitlint` step in `build` |
| Subtask A (Context Review) Done | CI `input-gate-verification` (story branches) |
| Subtask B (Test Specification) Done | CI `input-gate-verification` (story branches) |
| Subtask D (Traceability Verification) Done | CI `test-traceability-verification` (story branches) |
| Test issue links exist | CI `test-traceability-verification` (story branches) |

### Changesets and Versioning

All `@mmmnt/*` packages are released together as one fixed version group (currently 0.6.1). The release workflow generates a changeset from each merge commit's conventional title (`feat:` → minor, `fix:`/`perf:`/`refactor:` → patch, `!` or `BREAKING CHANGE:` → major). For a release note with more detail, add one yourself:

```bash
pnpm changeset
```

### PR Review Checklist

- [ ] Changes are within the scope of the assigned story
- [ ] New code has tests and keeps the package above its coverage threshold
- [ ] No `any` in public API surfaces
- [ ] No `eslint-disable`, `@ts-ignore`, or `v8 ignore` comments
- [ ] Generated files are not hand-edited
- [ ] Value object fields are `readonly`
- [ ] File paths use `safePathSegment` for user-controlled names

---

## Testing

### Running Tests

```bash
# All packages
pnpm turbo test

# Single package
pnpm turbo test --filter=@mmmnt/derive

# With coverage
pnpm turbo test -- --coverage --passWithNoTests

# Integration tests
pnpm turbo test:integration -- --passWithNoTests

# Watch mode (useful during development)
pnpm turbo test -- --watch --filter=@mmmnt/core
```

### Test Organization

| Test Type | Location | Framework |
|-----------|----------|-----------|
| Unit tests | `packages/*/src/**/__tests__/*.spec.ts` or `packages/*/__tests__/*.spec.ts` | Vitest |
| Integration tests | Root `__tests__/` | Vitest |
| Snapshot tests | Inline with unit tests | Vitest snapshots |

### Coverage Thresholds

Each package sets a minimum on all four metrics (lines, branches, functions, statements) in its `vitest.config.ts`:

| Package | Threshold |
|---------|-----------|
| `core` | 95% |
| `derive`, `emit-ts`, `generate`, `schema` | 90% |
| `harness`, `sync` | 85% |
| `viz` | 80% |
| `cli`, `mcp` | 75% |

If your changes drop coverage below the package's threshold, the tests fail. Add tests before opening a PR.

### Writing Good Tests

```typescript
// Good: tests the public API with clear assertions
describe('deriveTopology', () => {
  it('produces one suite per flow (DV-01)', () => {
    const ir = createMockIR({ flows: [flow1, flow2] });
    const topology = deriveTopology(ir, '2025-01-01T00:00:00Z');
    expect(topology.suites).toHaveLength(2);
  });

  it('produces one assertion per crossing (DV-02)', () => {
    const ir = createMockIR({ flows: [flowWithTwoCrossings] });
    const topology = deriveTopology(ir, '2025-01-01T00:00:00Z');
    const assertions = topology.suites[0].testCases.flatMap(tc => tc.assertions);
    expect(assertions).toHaveLength(2);
  });
});
```

```typescript
// Bad: tests implementation details
describe('deriveTopology', () => {
  it('calls computeHash internally', () => {
    // Don't test private functions
  });
});
```

---

## Code Standards

### What's Required

| Standard | Why |
|----------|-----|
| No `any` in public API surfaces | Type safety at package boundaries |
| All value object fields `readonly` | Immutability guarantee (TG-04) |
| Cyclomatic complexity <= 10 | Readability and maintainability |
| `safePathSegment` for user-controlled names | Path traversal prevention |
| `safePropertyKey` for generated property names | Valid TypeScript identifiers |
| `escapeStringLiteral` for generated string content | Injection prevention |
| `sanitizeJsDoc` for generated JSDoc comments | Prevents premature comment closure |

### What's Prohibited

| Prohibition | Why | Enforcement |
|-------------|-----|-------------|
| `eslint-disable` comments | Circumvents lint rules | ESLint plugin (`no-unlimited-disable`, `no-unused-disable`) |
| `@ts-ignore` comments | Hides type errors | ESLint rule (`ban-ts-comment`) |
| `v8 ignore` comments | Hides coverage gaps | ESLint rule (`no-warning-comments`) |
| `@ts-nocheck` comments | Disables type checking for entire file | ESLint rule (`ban-ts-comment`) |

**Exception:** `@ts-expect-error` is allowed with a description explaining why it is necessary.

### File Naming

| Item | Convention | Example |
|------|-----------|---------|
| TypeScript source files | kebab-case | `derivation-engine.ts` |
| Test files | kebab-case with `.spec.ts` | `derivation-engine.spec.ts` |
| Generated type files | kebab-case | `order.types.ts`, `order.aggregate.ts` |
| Generated test files | kebab-case | `order-to-shipment.spec.ts` |
| Package directories | kebab-case | `packages/emit-ts` |

### Import Style

```typescript
// Good: explicit type imports
import type { IntermediateRepresentation } from '@mmmnt/core';
import { deriveTopology } from '@mmmnt/derive';

// Bad: wildcard imports
import * as core from '@mmmnt/core';
```

---

## Formatting

Prettier is configured at the root. Formatting is enforced via lint-staged in the Husky pre-commit hook (which also runs Gitleaks when installed and regenerates `examples/*/facet` scenario files when a staged `.moment` spec changes):

```bash
# Format all files
pnpm format

# Check formatting (CI equivalent)
pnpm format:check
```

Configured extensions: `.ts`, `.mts`, `.mjs`, `.json`, `.yaml`, `.yml`

---

## Turborepo Tips

```bash
# Run a task in a single package
pnpm turbo test --filter=@mmmnt/core

# Run a task in a package and all its dependencies
pnpm turbo build --filter=@mmmnt/generate...

# View the task graph
pnpm turbo build --graph

# Clean all build outputs
pnpm turbo build --force
```

## Further Reading

- [[CI/CD|CI-CD]] -- complete CI pipeline documentation
- [[ADR Index|ADR-Index]] -- architectural decisions that shape the development process
- [[Package Reference|Package-Reference]] -- package overview and dependency graph

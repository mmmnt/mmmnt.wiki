# Contributing

## Prerequisites

- Node.js 20 or 22
- pnpm 10.x
- Turborepo (via pnpm)

## Setup

```bash
git clone https://github.com/mmmnt/mmmnt.git
cd mmmnt
pnpm install
pnpm turbo build
pnpm turbo test
```

## Branch Naming

| Type | Pattern | Example |
|------|---------|---------|
| Feature | `feature/MMNT-{N}-{description}` | `feature/MMNT-39-define-test-suite-topology` |
| Bug fix | `fix/MMNT-{N}-{description}` | `fix/MMNT-15-tsconfig-resolution` |

## Commit Messages

Conventional Commits with package scope:

```
feat(derive): implement DerivationEngine
test(emit-ts): full pipeline integration test
ci: shared jira-search.sh with cursor pagination
fix(core): replace fs.watch with chokidar
```

## Testing

```bash
# All packages
pnpm turbo test

# Single package
pnpm turbo test --filter=@mmmnt/derive

# With coverage
pnpm turbo test -- --coverage --passWithNoTests
```

All packages enforce 90% minimum coverage.

## Code Standards

- No `any` types in public API surfaces
- No `eslint-disable`, `@ts-ignore`, or `v8 ignore` comments
- Cyclomatic complexity ceiling of 10
- All value object fields `readonly`
- Path sanitization for user-controlled names (`safePathSegment`)
- String escaping for generated code (`escapeStringLiteral`)

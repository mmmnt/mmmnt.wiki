# Package Reference

Moment is organized as a monorepo with Turborepo. Each package is an independent bounded context.

## Core Packages

| Package | Path | Description |
|---------|------|-------------|
| `@mmmnt/core` | `packages/core` | Parser (Langium), IR construction, manifest, structural validation, Sift import |
| `@mmmnt/derive` | `packages/derive` | Transforms IR into TestSuiteTopology — structural skeleton of integration tests |
| `@mmmnt/generate` | `packages/generate` | Produces Gherkin `.feature` files and markdown specification documents |
| `@mmmnt/emit-ts` | `packages/emit-ts` | Emits TypeScript type definitions, aggregate interfaces, and test scaffolds |

## Supporting Packages (planned)

| Package | Path | Description |
|---------|------|-------------|
| `@mmmnt/harness` | `packages/harness` | Runtime test harness — replay, contract assertions, infrastructure adapters |
| `@mmmnt/viz` | `packages/viz` | Renders IR as visual artifacts — context maps, flow timelines |
| `@mmmnt/sync` | `packages/sync` | Implementation feedback — AST diff, proposal lifecycle |
| `@mmmnt/schema` | `packages/schema` | Schema governance — deprecation, consumption declarations |

## Application Layer

| Package | Path | Description |
|---------|------|-------------|
| `@mmmnt/cli` | `packages/cli` | CLI orchestration — `moment` commands |
| `@mmmnt/mcp` | `packages/mcp` | MCP server — AI agent integration |

## Dependency Graph

```
@mmmnt/core ◀── @mmmnt/derive ◀── @mmmnt/generate
                       ▲              │
                       │              │
                       └── @mmmnt/emit-ts
```

All packages depend on `@mmmnt/core` for IR types. `@mmmnt/derive` provides topology types consumed by both `@mmmnt/generate` and `@mmmnt/emit-ts`. The generate and emit-ts packages do not depend on each other — they fire in parallel via hooks.

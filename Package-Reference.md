# Package Reference

> Overview of all packages in the Moment monorepo with status, responsibilities, and dependency graph.

---

## Monorepo Structure

Moment is organized as a pnpm workspace with Turborepo for task orchestration. Each package is an independent bounded context with its own build, test, and lint targets.

```
packages/
  core/           @mmmnt/core          Specification Parsing
  derive/         @mmmnt/derive        Derivation
  generate/       @mmmnt/generate      Generation
  emit-ts/        @mmmnt/emit-ts       TypeScript Emission
  harness/        @mmmnt/harness       Runtime Test Harness (planned)
  viz/            @mmmnt/viz           Visualization (planned)
  sync/           @mmmnt/sync          Implementation Feedback (planned)
  schema/         @mmmnt/schema        Schema Governance (planned)
  cli/            @mmmnt/cli           CLI Orchestration (planned)
  mcp/            @mmmnt/mcp           MCP Server (planned)
```

## Core Packages

These packages form the current pipeline and are fully implemented.

| Package | Path | Milestone | Status | Description |
|---------|------|-----------|--------|-------------|
| `@mmmnt/core` | `packages/core` | M2 | Complete | Langium parser, IR types, AST-to-IR transform, custom validators (V-rules), SchemaValidator (SP-rules), ManifestReader, SiftSpecificationImporter, FileWatcher, RegenerateOnMomentFileChanged policy |
| `@mmmnt/derive` | `packages/derive` | M3 | Complete | `deriveTopology()` pure function, TestSuiteTopology types, DeriveOnSpecificationParsed policy, TopologyDerivedHook contract |
| `@mmmnt/generate` | `packages/generate` | M3 | Complete | GherkinGenerator, `renderFeature()` pure function, SpecificationDocumentGenerator, GenerateGherkinOnTopologyDerived policy |
| `@mmmnt/emit-ts` | `packages/emit-ts` | M3 | Complete | TypeScriptEmitter (types + aggregates + index), TestScaffoldEmitter (flow + aggregate specs), EmitTypeScriptOnTopologyDerived policy |

## Planned Packages

| Package | Path | Purpose | Key Capabilities |
|---------|------|---------|-----------------|
| `@mmmnt/harness` | `packages/harness` | Runtime test harness | Event replay, contract assertion helpers, infrastructure adapters |
| `@mmmnt/viz` | `packages/viz` | Visualization | Context map rendering, flow timeline diagrams, SVG/HTML output |
| `@mmmnt/sync` | `packages/sync` | Implementation feedback | AST diff between spec and implementation, proposal lifecycle |
| `@mmmnt/schema` | `packages/schema` | Schema governance | Deprecation tracking, consumption declarations, version lifecycle |
| `@mmmnt/cli` | `packages/cli` | CLI orchestration | `moment parse`, `moment generate`, `moment watch`, `moment import` |
| `@mmmnt/mcp` | `packages/mcp` | MCP server | AI agent integration via Model Context Protocol |

## Dependency Graph

```
                 ┌─────────────┐
                 │ @mmmnt/core │
                 │             │
                 │ IR types    │
                 │ Parser      │
                 │ Validators  │
                 └──────┬──────┘
                        │
                        │ imports IR types
                        │
                 ┌──────▼──────┐
                 │@mmmnt/derive│
                 │             │
                 │ Topology    │
                 │ types       │
                 │ Engine      │
                 └──┬──────┬───┘
                    │      │
      imports IR +  │      │  imports IR +
      topology types│      │  topology types
                    │      │
          ┌─────────▼┐   ┌▼──────────┐
          │@mmmnt/   │   │@mmmnt/    │
          │generate  │   │emit-ts    │
          │          │   │           │
          │ Gherkin  │   │ TS types  │
          │ SpecDocs │   │ Scaffolds │
          └──────────┘   └───────────┘
                 │              │
                 │  NO IMPORTS  │
                 │  BETWEEN     │
                 │  THESE TWO   │
                 └──────────────┘
```

### Dependency Rules

| Rule | Enforced By |
|------|-------------|
| `@mmmnt/generate` never imports `@mmmnt/emit-ts` | Package boundaries, code review |
| `@mmmnt/emit-ts` never imports `@mmmnt/generate` | Package boundaries, code review |
| All packages depend on `@mmmnt/core` for IR types | `pnpm workspace:*` dependencies |
| `@mmmnt/generate` and `@mmmnt/emit-ts` depend on `@mmmnt/derive` for topology types | `pnpm workspace:*` dependencies |
| Cross-context coordination is callback-based only | `TopologyDerivedHook` type contract |
| No circular dependencies | Turborepo build graph, TypeScript project references |

## Build and Task Configuration

Turborepo manages the build graph:

| Task | Dependencies | Outputs | Description |
|------|-------------|---------|-------------|
| `generate` | None | `src/generated/**` | Langium grammar generation (core only) |
| `build` | `generate`, `^build` | `dist/**` | TypeScript compilation |
| `test` | `build` | None | Vitest unit tests |
| `test:integration` | `build` | None | Integration tests |
| `lint` | None | None | ESLint |
| `typecheck` | `generate`, `^build` | None | `tsc --noEmit` |

The `^build` dependency means a package waits for all its upstream dependencies to build first. This ensures `@mmmnt/derive` builds after `@mmmnt/core`, and `@mmmnt/generate`/`@mmmnt/emit-ts` build after `@mmmnt/derive`.

## Further Reading

- [[@mmmnt/core|@mmmnt-core]] -- deep dive into the core package
- [[@mmmnt/derive|@mmmnt-derive]] -- derivation engine documentation
- [[@mmmnt/generate|@mmmnt-generate]] -- Gherkin and spec doc generation
- [[@mmmnt/emit-ts|@mmmnt-emit-ts]] -- TypeScript emission documentation
- [[Architecture Overview|Architecture-Overview]] -- system architecture and design principles

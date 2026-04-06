# Package Reference

> Overview of all 10 packages in the Moment monorepo with status, responsibilities, and dependency graph.

**All packages are published on npm under `@mmmnt`. Version: v1.0.0 — Stable.**

---

## Monorepo Structure

Moment is organized as a pnpm workspace with Turborepo for task orchestration. Each package is an independent bounded context with its own build, test, and lint targets.

```
packages/
  core/           @mmmnt/core          Specification Parsing
  derive/         @mmmnt/derive        Derivation + TopologyEmitter
  generate/       @mmmnt/generate      Generation (Gherkin, Docs, AsyncAPI, Cucumber JSON)
  emit-ts/        @mmmnt/emit-ts       TypeScript Emission
  harness/        @mmmnt/harness       Test Execution (structural validation)
  viz/            @mmmnt/viz           Visualization + Live Preview Server
  sync/           @mmmnt/sync          Implementation Sync + Drift Detection
  schema/         @mmmnt/schema        Schema Governance
  cli/            @mmmnt/cli           CLI (20+ commands including serve)
  mcp/            @mmmnt/mcp           MCP Server (7 tools, fully offline)
```

## All Packages

| Package | Path | Status | Description |
|---------|------|--------|-------------|
| `@mmmnt/core` | `packages/core` | **Complete** | Langium parser, AST-to-IR transform (with `LaneDefinition`), custom validators, SchemaValidator, ManifestReader, SiftSpecificationImporter, FileWatcher |
| `@mmmnt/derive` | `packages/derive` | **Complete** | `deriveTopology()`, `TopologyEmitter` (per-flow SimulationTopology), `generateAllScenarios()`, `deriveNegativeScenarios()`, event catalog, impact analysis, saga state machines (with `earlyExitStates`) |
| `@mmmnt/generate` | `packages/generate` | **Complete** | GherkinGenerator, SpecificationDocumentGenerator, `generateAsyncApiSpec()`, `generateCucumberJson()` (Cucumber JSON for Xray) |
| `@mmmnt/emit-ts` | `packages/emit-ts` | **Complete** | TypeScriptEmitter (types + aggregates + index barrels), TestScaffoldEmitter (flow + aggregate specs) |
| `@mmmnt/harness` | `packages/harness` | **Complete** | TestRunner (structural validation for payload, saga TE-03, policy-chain TE-04), EventReplayEngine, ContractAssertionEngine |
| `@mmmnt/viz` | `packages/viz` | **Complete** | Context map + timeline rendering, VizDataEnvelope, VizEmitter, WatchModePublisher, live preview server |
| `@mmmnt/sync` | `packages/sync` | **Complete** | ASTDiffEngine, cascade reconciliation, Sift event watching, local git artifact store |
| `@mmmnt/schema` | `packages/schema` | **Complete** | SchemaRegistry, 4-phase lifecycle (Active → Deprecated → EndOfLife → Removed), CodexRuleEvaluator |
| `@mmmnt/cli` | `packages/cli` | **Complete** | 20+ commands: parse, derive, generate, emit-ts, test, simulate (--all, --out-dir), **serve** (WebSocket live bridge), cucumber-json, viz, lint, sync, watch, auth |
| `@mmmnt/mcp` | `packages/mcp` | **Complete** | Model Context Protocol server with 7 tools, fully offline, no external API calls |

## Key CLI Commands

| Command | Description |
|---------|-------------|
| `moment serve <file> [--port 4321] [--all]` | WebSocket live bridge to Facet — streams topology, scenario, and artifact updates in real-time (ADR-031) |
| `moment simulate <file> --all --out-dir <path>` | Per-flow topology files, individual scenario files, manifest.json, and artifacts (event-catalog, impact-analysis, saga-state-machines, asyncapi) |
| `moment test <file>` | Structural validation — dispatches on assertionType for payload, saga (TE-03), and policy-chain (TE-04) |
| `moment cucumber-json <file>` | Cucumber JSON output for Xray/QMS import |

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
              ┌─────────┼──────────┐
              │         │          │
       ┌──────▼──────┐  │  ┌──────▼──────┐
       │@mmmnt/derive│  │  │@mmmnt/schema│
       │             │  │  └─────────────┘
       │ Topology    │  │
       │ Scenarios   │  │
       │ Emitter     │  │
       └──┬──────┬───┘  │
          │      │      │
    ┌─────▼┐   ┌▼──────▼───┐
    │gen-  │   │emit-ts     │
    │erate │   │            │
    └──────┘   └────────────┘
                      │
    ┌─────────┐  ┌────▼────┐  ┌─────────┐
    │ harness │  │  sync   │  │   viz   │
    └─────────┘  └─────────┘  └─────────┘
          │           │            │
          └───────────┼────────────┘
                      │
              ┌───────▼───────┐
              │  @mmmnt/cli   │
              │  @mmmnt/mcp   │
              └───────────────┘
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

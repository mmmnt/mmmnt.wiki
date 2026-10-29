# Package Reference

> Overview of all packages in the Moment monorepo with status, responsibilities, and dependency graph.

**Ten packages are published on npm under `@mmmnt`. They form one fixed version group (changesets): every release bumps them together. Current version: 0.6.0.** All packages declare `node >=22`.

The npm history is 0.0.1 … 0.5.0, then 0.6.0. Git tags such as `v0.1.0-m2`, `v0.1.0-m3`, `v0.1.0-m6` and `v1.0.0` predate npm publishing and mark development milestones only.

---

## Monorepo Structure

Moment is organized as a pnpm workspace (`pnpm@10.29.3`) with Turborepo for task orchestration. Each package is an independent bounded context with its own build, test, and lint targets.

```
packages/
  core/           @mmmnt/core          Specification Parsing + project mode
  derive/         @mmmnt/derive        Derivation + TopologyEmitter
  generate/       @mmmnt/generate      Generation (Gherkin, Docs, AsyncAPI, Cucumber JSON)
  emit-ts/        @mmmnt/emit-ts       TypeScript Emission
  harness/        @mmmnt/harness       Test Execution (structural validation)
  viz/            @mmmnt/viz           Visualization
  sync/           @mmmnt/sync          Implementation Sync + Drift Detection
  schema/         @mmmnt/schema        Schema Governance
  cli/            @mmmnt/cli           CLI (the `moment` command)
  mcp/            @mmmnt/mcp           MCP Server (7 tools, fully offline)
  vscode/         moment-language      VS Code syntax highlighting (private, not on npm)
site/             @mmmnt/site          Project website, Astro (private, not on npm)
```

## All Packages

| Package | Path | Status | Description |
|---------|------|--------|-------------|
| `@mmmnt/core` | `packages/core` | **Published** | Langium 4.4 parser, AST-to-IR transform, MomentValidator, model completeness rules V22–V28, palette conformance rules V29–V37, SchemaValidator, `ProjectLoader` / `mergeIrs` / `validateCrossFileReferences` (project mode), ManifestReader, SiftSpecificationImporter, FileWatcher |
| `@mmmnt/derive` | `packages/derive` | **Published** | `deriveTopology()`, `TopologyEmitter` (per-flow SimulationTopology), `generateAllScenarios()`, `deriveNegativeScenarios()`, event catalog, impact analysis (knows projections and queries), saga state machines; query and projection nodes are read steps, not domain events |
| `@mmmnt/generate` | `packages/generate` | **Published** | GherkinGenerator, SpecificationDocumentGenerator (renders projections, queries, rules, terms, externals), `generateAsyncApiSpec()`, `generateCucumberJson()` (Cucumber JSON for Xray) |
| `@mmmnt/emit-ts` | `packages/emit-ts` | **Published** | TypeScriptEmitter (types, aggregates, read-model types for context value objects, projections and queries, index barrels), TestScaffoldEmitter (flow + aggregate specs) |
| `@mmmnt/harness` | `packages/harness` | **Published** | TestRunner (structural validation for payload, saga TE-03, policy-chain TE-04), EventReplayEngine, ContractAssertionEngine |
| `@mmmnt/viz` | `packages/viz` | **Published** | `renderContextMap()` (draws externals), `renderTimeline()`, VizEmitter, VizDataEnvelope |
| `@mmmnt/sync` | `packages/sync` | **Published** | ASTDiffEngine, SyncState and the `.domain/` JSONL logs (`JsonlSyncLogStore`), `planDecision`, ImplementationFeedbackJournal, PushFlowSaga, `commitPathsOnly`, `resolveRepoIdentity`, cascade reconciliation, Sift event reading, local git artifact store, credential strategies |
| `@mmmnt/schema` | `packages/schema` | **Published** | SchemaRegistry, 4-phase lifecycle (Active → Deprecated → EndOfLife → Removed), CodexRuleEvaluator |
| `@mmmnt/cli` | `packages/cli` | **Published** | The `moment` binary: init, parse, watch, derive, generate, emit-ts, test, simulate, viz, **serve**, cucumber-json, lint, sync (status, propose, accept, reject), schema status, import, reconcile, status, auth, quorum |
| `@mmmnt/mcp` | `packages/mcp` | **Published** | Model Context Protocol server (`mcp` binary) with 7 tools: `moment_validate`, `moment_emit_ts`, `moment_get_events`, `moment_viz`, `moment_status`, `moment_reconcile`, `moment_import` |

## Key CLI Commands

| Command | Description |
|---------|-------------|
| `moment parse <file\|dir>` | Parse and validate. A directory is loaded as one merged project: cross-file names are checked and any file's error fails the project (ADR-038) |
| `moment serve <file> [--port 4321] [--all]` | WebSocket live bridge to Facet — streams topology, scenario, and artifact updates in real-time (ADR-031) |
| `moment serve --project <dir>` | Serve a model directory as one project; a bare directory argument is still read as a `simulate --out-dir` folder |
| `moment simulate <file> --all --out-dir <path>` | Per-flow topology files, individual scenario files, manifest.json, and artifacts (event-catalog, impact-analysis, saga-state-machines, asyncapi) |
| `moment test <file>` | Structural validation — dispatches on assertionType for payload, saga (TE-03), and policy-chain (TE-04) |
| `moment cucumber-json <file>` | Cucumber JSON output for Xray/QMS import |
| `moment sync propose\|accept\|reject <file\|dir>` | Record drift proposals in `.domain/`, then accept or reject them; decisions are committed to the local repo (ADR-039) |
| `moment reconcile <file\|dir>` | Reconcile upstream drift (`--local` or `--event <path>`); a directory is one project and its `.domain/` is read |

Every read-only command (parse, derive, generate, emit-ts, test, simulate, viz, cucumber-json, lint, status, schema status, sync status) accepts a model directory in place of a file.

## Dependency Graph

Runtime `@mmmnt/*` dependencies, from each `package.json`:

```
@mmmnt/core            (no @mmmnt dependencies; langium, chokidar, yaml)
 ├── @mmmnt/derive     → core
 ├── @mmmnt/schema     → core
 ├── @mmmnt/viz        → core
 ├── @mmmnt/emit-ts    → core, derive
 ├── @mmmnt/generate   → core, derive
 ├── @mmmnt/harness    → core, derive
 └── @mmmnt/sync       → emit-ts   (core and derive transitively)

@mmmnt/cli  → core, derive, emit-ts, generate, harness, schema, sync, viz
@mmmnt/mcp  → core, derive, emit-ts, generate, schema, sync, viz
```

### Dependency Rules

| Rule | Enforced By |
|------|-------------|
| `@mmmnt/generate` never imports `@mmmnt/emit-ts` | Package boundaries, code review |
| `@mmmnt/emit-ts` never imports `@mmmnt/generate` at runtime (only its full-pipeline integration test uses it, as a dev dependency) | Package boundaries, code review |
| Packages get IR types from `@mmmnt/core` | `pnpm workspace:*` dependencies |
| `@mmmnt/generate` and `@mmmnt/emit-ts` depend on `@mmmnt/derive` for topology types | `pnpm workspace:*` dependencies |
| Every runtime import is a declared dependency | CI `pnpm audit:deps` step (runtime dependency audit) |
| Cross-context coordination is callback-based only | `TopologyDerivedHook` type contract |
| No circular dependencies | Turborepo build graph (`dependsOn: ["^build"]`) |

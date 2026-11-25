# Architecture Overview

Moment is a pnpm and Turborepo monorepo of eleven `@mmmnt/*` packages, released together at one version (0.15.0), plus the VS Code extension. Every package reads one data structure, the Intermediate Representation (IR) that `@mmmnt/core` produces. Nothing downstream reads `.moment` text.

This page covers the packages and how they depend on each other, the data flow from a model to each output, the IR, and the design rules the code follows. [[Pipeline]] walks the same flow stage by stage, with code.

## Packages and dependencies

The graph below is read from the `dependencies` of each `package.json`.

```mermaid
graph TD
  cli["@mmmnt/cli"] --> core & derive & generate & emit-ts & harness & schema & sync & viz & board
  mcp["@mmmnt/mcp"] --> core & derive & emit-ts & sync & viz
  derive["@mmmnt/derive"] --> core["@mmmnt/core"]
  generate["@mmmnt/generate"] --> core & derive & schema
  emit-ts["@mmmnt/emit-ts"] --> core & derive
  harness["@mmmnt/harness"] --> core & derive
  schema["@mmmnt/schema"] --> core
  viz["@mmmnt/viz"] --> core
  board["@mmmnt/board"] --> core
  sync["@mmmnt/sync"] --> emit-ts
```

| Layer | Packages | Role |
| --- | --- | --- |
| Language | `@mmmnt/core` | The grammar, the parser, the IR, validation, project loading, the Sift importer, the manifest and the file watcher. It depends on no other `@mmmnt` package. |
| Derivation | `@mmmnt/derive` | The test topology, simulation scenarios, the event catalog, impact analysis, saga state machines, policy definitions and the per-flow simulation topology. |
| Outputs | `@mmmnt/generate`, `@mmmnt/emit-ts`, `@mmmnt/schema`, `@mmmnt/board`, `@mmmnt/viz` | Gherkin, documents, AsyncAPI and Cucumber JSON; TypeScript and test scaffolds; JSON Schemas and schema lifecycle; the board; the context map and timeline envelope. |
| Checking | `@mmmnt/harness`, `@mmmnt/sync` | Structural test runs; drift between model and code, proposals, reconciliation and the local git store. |
| Applications | `@mmmnt/cli`, `@mmmnt/mcp` | The `moment` command and the MCP server. They read files, call the libraries and write files. |

Rules the code keeps:

- `@mmmnt/core` is the root. No library imports the CLI or the MCP server.
- `@mmmnt/generate` depends on `@mmmnt/schema` (since 0.15.0), so the AsyncAPI payloads and `moment schema emit` type a field the same way.
- `@mmmnt/generate` and `@mmmnt/emit-ts` do not depend on each other at runtime. (`@mmmnt/emit-ts` lists `@mmmnt/generate` as a dev dependency for one integration test.)
- `@mmmnt/board` depends on `@mmmnt/core` only. It has no Miro SDK, no network access and no filesystem access; the CLI writes its files (ADR-047).
- No `@mmmnt` package depends on a Complai service at runtime or at build time.

Each package is described on [[Package Reference|Package-Reference]] and on its own generated page.

## Data flow

```
.moment file                         model directory (project mode)
  MomentParser.parseContent()          ProjectLoader.loadProject()
                                         each file parsed, then mergeIrs()
                                         and validateCrossFileReferences()
            \                          /
             loadSpecification(path) picks one by path
                         |
                         v
              ParseResult { ir, diagnostics, success }
                         |
                 IntermediateRepresentation
                         |
  +------------+---------+---------+-------------+-------------+-------------+
  |            |                   |             |             |             |
deriveTopology  generateAllScenarios  emitPayloadSchemas  projectBoard  VizEmitter  ASTDiffEngine
  |            deriveNegativeScenarios    (@mmmnt/schema)   (@mmmnt/board) (@mmmnt/viz) (@mmmnt/sync)
  |            deriveTimeoutScenarios        |                |              |             |
  |            TopologyEmitter               |                |              |             |
  |            (@mmmnt/derive)               |                |              |             |
  v                 |                        v                v              v             v
TestSuiteTopology   v                  <Event>.schema.json  boardFiles()  VizInitialLoad  DriftReport
  |            scenario-*.json,                             board.svg,                     proposals in
  |            topology-*.json,                             <frame>.svg,                   .domain/
  |            manifest.json (Facet)                        manifest.json
  |
  +-- GherkinGenerator, SpecificationDocumentGenerator (@mmmnt/generate)
  |     features/<flow>.feature, specification.md
  +-- TypeScriptEmitter, TestScaffoldEmitter (@mmmnt/emit-ts)
  |     src/<context>/*.ts, __tests__/**/*.spec.ts
  +-- TestRunner (@mmmnt/harness)
        moment test, moment cucumber-json
```

Beside the scenarios, `moment simulate --out-dir` writes `event-catalog.json`, `impact-analysis.json`, `saga-state-machines.json` and `policy-definitions.json` (from `@mmmnt/derive`) and `asyncapi.yaml` (from `generateAsyncApiSpec` in `@mmmnt/generate`, whose payload schemas come from `emitPayloadSchemas`).

| Stage | Type | Shape |
| --- | --- | --- |
| Parse | `ParseResult` | `{ ir?, diagnostics, success }`. Errors make `success` false; warnings do not. |
| Load | `LoadedSpecification` | A `ParseResult` plus `isProject` and `files`. |
| IR | `IntermediateRepresentation` | `{ contexts, flows, glossary, relationships, externals?, metadata }` |
| Derive | `TestSuiteTopology` | `{ suites, metadata }`. One suite per flow. |
| Scenarios | `SimulationScenario` | `kind` (`happy`, `variant`, `failure`, `negative`, `timeout`), `events`, `expectedPath`, `activeBranches` |
| Generate | `GenerationManifest` | `{ featuresGenerated, docsGenerated }` |
| Emit | `TypeScriptEmitterOutput`, `TestScaffoldEmitterOutput` | `{ result, files }`, `files` a map of path to content |
| Schemas | `emitPayloadSchemas(ir)` | `{ schemas, diagnostics }`, one schema per event |
| Board | `BoardProjection` | `{ frames, manifest, notices }`; `boardFiles(projection)` gives the files |

## The IR

```typescript
interface IntermediateRepresentation {
  contexts: ContextDefinition[]; // bounded contexts and their building blocks
  flows: FlowDefinition[]; // lanes, moments, placements and connections
  glossary: GlossaryEntry[]; // filled by each context's `term` declarations
  relationships: ContextRelationship[];
  externals?: ExternalDefinition[]; // external systems
  metadata: SpecificationMetadata;
}
```

- A **context** holds aggregates, commands, events, value objects, invariants, services, policies, orchestrations, projections, queries, rules and terms.
- A **flow** holds lanes and moments. A moment holds placements, `when` blocks and notes. A placement names its node kind: command, event, policy, saga, projection or query.
- A **connection** is a crossing (with its contract), `triggered-by`, `triggers` or `returns-to`.

Read a command's events with `emittedEvents(cmd)` and its outcomes with `emitOutcomes(cmd)`, not from its fields: a multi-event command keeps `emitsEvent` as the first event of its first outcome (ADR-041). The full type list is on [[@mmmnt/core|@mmmnt-core]].

## Two ways to wire the stages

The CLI calls each stage directly. `moment generate`, for example, calls `deriveTopology(ir)`, then `GherkinGenerator`, `SpecificationDocumentGenerator`, `TypeScriptEmitter` and `TestScaffoldEmitter`, and writes their files.

The libraries also export policy classes, for an application that wants the stages to react to one another:

| Class | Package | What it does |
| --- | --- | --- |
| `DeriveOnSpecificationParsed` | `@mmmnt/derive` | `execute(ir)` derives the topology, then calls every `onTopologyDerived` hook with `(topology, ir)`, in parallel. |
| `GenerateGherkinOnTopologyDerived` | `@mmmnt/generate` | Its `handle(topology, ir)` is such a hook. |
| `EmitTypeScriptOnTopologyDerived` | `@mmmnt/emit-ts` | Its `handle(topology, ir)` is such a hook. |
| `RegenerateOnMomentFileChanged` | `@mmmnt/core` | `onFileChanged(path)` re-parses a changed file. `moment watch` uses it with `FileWatcher`, then runs `generate` and `emit-ts` for the file. |

A hook is a typed function, `(topology: TestSuiteTopology, ir: IntermediateRepresentation) => void | Promise<void>`. There is no event bus.

## Implementation sync

`moment sync` compares the TypeScript the model implies (from `TypeScriptEmitter`) with the files in the project, using `ASTDiffEngine` from `@mmmnt/sync`. It never edits the model or the code. It keeps three append-only JSONL logs in `.domain/`, beside the spec file or inside the model directory:

| Log | Contents |
| --- | --- |
| `sync-state.jsonl` | Proposals, decisions with the deciding actor, and the sync cursor |
| `implementation-feedback.jsonl` | One feedback record per accepted proposal |
| `push-flow-saga.jsonl` | One push-flow saga per accept or reject run |

Every sync command replays the logs and refuses a corrupted one, naming the file and line. `sync propose` records one proposal per new drift; its id comes from the drift, so a re-run records only new drift. `sync accept` and `sync reject` decide pending proposals, commit exactly the `.domain/` logs to the local repository, then advance the cursor in a second commit. Nothing is pushed. `accept` prints the edit each proposal implies for the model, with the file and line.

## Credentials

`moment auth login` signs in to GitHub with the OAuth device flow and stores the token in `~/.moment/credentials.json`. `@mmmnt/sync` exports credential strategies (the `MOMENT_GITHUB_TOKEN` or `GITHUB_TOKEN` environment variable, the GitHub CLI, a git credential helper, and the stored device-flow token) and a `LayeredCredentialResolver` that tries them in the order it is given (ADR-035; the code cites it by its old number, ADR-025). `moment auth quorum` stores a quorum token in `~/.moment/quorum-credentials.json`; `QUORUM_TOKEN` and `QUORUM_SERVER_URL` take precedence.

## Design rules

| Rule | What it means in the code |
| --- | --- |
| The model is the source of truth | Every output is derived. Generated files are not edited by hand; they are regenerated. |
| Flows are first-class | Flows have their own grammar, validation rules and derivations. |
| Crossings carry contracts | A crossing declares the fields the receiving side requires. Derivation asserts each one. |
| Output is deterministic | The same model gives the same output. Project files are merged in sorted path order. `deriveTopology(ir, derivedAt)` is pure when `derivedAt` is given; only timestamps vary otherwise. |
| One IR | Every output package reads the IR, so the grammar is parsed once. |
| Langium-native | The parser and the syntax-level validators are built on Langium 4.4. |
| No service dependency | No `@mmmnt` package needs a network service to run. The Sift import is optional. |

A flow always gets a `.feature` file. It gets a flow test scaffold only when its test cases carry assertion points: TicketWave has eight features and five flow scaffolds.

## Further reading

- [[Pipeline]]: each stage, with code
- [[The Moment DSL|The-Moment-DSL]]: the language
- [[Package Reference|Package-Reference]]: every package, with its dependencies
- [[ADR Index|ADR-Index]]: why the language and the toolchain are the way they are

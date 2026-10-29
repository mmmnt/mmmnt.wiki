# Moment Technical Reference

**Version:** 0.6.0 (all `@mmmnt/*` packages share one version) | **Packages:** 10 published (Turborepo + pnpm monorepo) | **Node.js:** 22 or newer

## Architecture

```
@mmmnt/cli
  ├── @mmmnt/core          (parser, IR, validators, project loader, manifest)
  ├── @mmmnt/derive        (test topology, simulation scenarios)
  ├── @mmmnt/emit-ts       (TypeScript + test scaffold generation)
  ├── @mmmnt/generate      (Gherkin + documentation generation)
  ├── @mmmnt/harness       (test execution runtime)
  ├── @mmmnt/viz           (visualization data envelope)
  ├── @mmmnt/sync          (drift detection, proposals, .domain/ logs, artifact store, auth)
  └── @mmmnt/schema        (schema lifecycle governance)

@mmmnt/mcp                 (MCP server over the same libraries)
```

### Data Flow

```
.moment file  ─or─  model directory (project mode)
  → MomentParser (Langium)            ProjectLoader.loadProject()
    → AST → astToIr()                   → parse each file → mergeIrs()
                                          → validateCrossFileReferences()
      → IntermediateRepresentation (IR)
        ├── TypeScriptEmitter      → .ts files
        ├── TestScaffoldEmitter    → .spec.ts files
        ├── GherkinGenerator       → .feature files
        ├── SpecificationDocumentGenerator → specification.md
        ├── deriveTopology()       → TestSuiteTopology
        ├── generateAllScenarios() → Facet JSON
        ├── VizEmitter             → VizDataEnvelope
        └── ASTDiffEngine          → DriftReport / proposals
```

## CLI Commands

| Command | Usage | Description |
|---------|-------|-------------|
| `moment init` | `--name <name> [--dir <path>]` | Create `.manifest.yaml`, `.moment/contexts/`, `.moment/flows/` |
| `moment parse <file\|dir>` | | Parse and validate |
| `moment derive <file\|dir>` | `--json` | Derive test topology |
| `moment generate <file\|dir>` | `--out <dir>` | Full pipeline: TS + Gherkin + docs |
| `moment emit-ts <file\|dir>` | `--dry-run --out <dir>` | TypeScript only |
| `moment test <file\|dir>` | | Run structural validation |
| `moment viz <file\|dir>` | | Visualization envelope |
| `moment simulate <file\|dir>` | `--json --flow <name> --all --out-dir <path>` | Simulation scenarios |
| `moment serve <file\|facet-dir>` | `--project <dir> --port <n> --all` | WebSocket bridge to Facet (default port 4321) |
| `moment cucumber-json <file\|dir>` | | Cucumber JSON for Xray import |
| `moment lint <file\|dir>` | `--json` | Drift + schema lint |
| `moment schema status <file\|dir>` | `--json` | Schema governance report |
| `moment sync status <file\|dir>` | `--json` | Drift detection |
| `moment sync propose <file\|dir>` | `--json` | Record proposals for new drift in `.domain/` |
| `moment sync accept <file\|dir>` | `<proposal-id>... \| --all` | Accept pending proposals; commit the `.domain/` logs locally |
| `moment sync reject <file\|dir>` | `<proposal-id>... --reason "<why>"` | Reject pending proposals; commit the `.domain/` logs locally |
| `moment reconcile <file\|dir>` | `--local \| --event <path>`, `--json` | Reconcile upstream drift |
| `moment status <file\|dir>` | `--verbose --quiet --json` | Unified project status |
| `moment import --from-sift <dir>` | `--output-dir <dir> --json` | Import a Sift JSONL export |
| `moment watch` | `--dir <path> --no-watch --no-generate` | File watcher |
| `moment auth login` | | OAuth device flow |
| `moment auth status` | | Show auth state |
| `moment auth logout` | | Remove credentials |
| `moment auth quorum` | `--token <t> --server <url> --logout` | Manage quorum credentials |
| `moment quorum watch <stream>` | `--server <url> --out <dir> --interval <ms> --source <s> --once` | Subscribe to a quorum stream into `.domain/` |

## Project Mode (ADR-038)

Every read-only command, `serve --project`, and `reconcile` accept a **model directory** and load all of its `.moment` files as one merged project:

1. Files are sorted lexicographically and parsed independently.
2. The IRs are merged (`mergeIrs`), keeping externals and resolving node kinds and relationship ends across files.
3. Cross-file validation runs on the merged IR: node placement against the lane's context, saga transition events, and External lanes.
4. Model completeness (V22–V28) and palette conformance (V29–V37) rules, which are warnings on a single file, are **errors** over a merged project. A project fails on any file's error.

```bash
moment parse model/
# Parsed project successfully: 3 file(s), 2 context(s), 1 flow(s)
```

The palette and completeness rules can report errors on a model that previously parsed. Run `moment parse <dir>` after upgrading to 0.6.0.

## Intermediate Representation (IR)

```typescript
interface IntermediateRepresentation {
  contexts: ContextDefinition[];    // bounded contexts with their building blocks
  flows: FlowDefinition[];          // temporal sequences with lanes and moments
  glossary: GlossaryEntry[];        // filled by per-context `term` declarations
  relationships: ContextRelationship[];
  externals?: ExternalDefinition[]; // external systems (ADR-037)
  metadata: SpecificationMetadata;
}
```

### Key Types

- **ContextDefinition** — aggregates, commands, events, value objects, invariants, domain services, policies, sagas (orchestrations), projections, queries, rules
- **FlowDefinition** — lanes, moments (temporal steps), connections (crossings, triggers)
- **MomentDefinition** — context entries, branches, terminal flag
- **MomentEntry** — node kind: `command`, `event`, `policy`, `saga`, `projection`, or `query`
- **ConnectionDefinition** — crosses-to (with schema contract), triggered-by, triggers, returns-to
- **SchemaContract** — event type, fields with required flags, relationship type
- **ExternalDefinition** — name, description, gateways

## Code Generation

### TypeScript Emitter

Per-context: `src/{context}/{aggregate}.types.ts`, `{aggregate}.aggregate.ts`, `index.ts`, plus `read-model.types.ts` when the context declares context-level value objects, projections, or queries. A root `src/index.ts` re-exports every context.

### Test Scaffold Emitter

Per-flow: `__tests__/flows/{flow}.spec.ts` | Per-aggregate: `__tests__/{context}/{aggregate}.spec.ts`

### Gherkin Generator

Per-flow: `features/{flow}.feature` — scenarios from moments, assertions from crossings

**Key rule:** Gherkin features are derived from flows only. Context-only specs produce 0 features.

### Specification Document

Markdown: one `specification.md` with the specification overview and per-context inventory, including projections, queries, rules, terms, and external systems.

## Test Derivation

```
1 Flow = 1 TestSuite
  └── 1 Moment = 1+ TestCases (1 per branch variant)
       └── 1 Context Crossing = 1 AssertionPoint
```

## Simulation

`moment simulate` produces Facet-compatible JSON:

- `scenarioId`, `scenarioLabel`, `given`/`when`/`then`
- `expectedPath` — ordered node traversal
- `activeBranches` — which conditions were evaluated
- `events[]` — synthetic events with `eventId`, `eventType`, `causationEventIds`, `correlationId`, `timestamp`, `payload`

Query and projection nodes are kept as read steps, not domain events.

## Drift Detection and Sync (ADR-039)

`moment sync status` compares spec-generated TypeScript against the files on disk and reports drifted and aligned files. It exits 1 when anything has drifted, so CI can gate on it; the report still prints on stdout (`--json` too) for callers that only want to read it.

Implementation changes never edit the specification. Instead, sync keeps three append-only JSONL logs in `.domain/` (beside the spec file, or inside the model directory):

| Log | Contents |
|-----|----------|
| `sync-state.jsonl` | Proposals, decisions with the deciding actor, and the sync cursor |
| `implementation-feedback.jsonl` | One feedback record per accepted proposal |
| `push-flow-saga.jsonl` | One push-flow saga per accept or reject run |

Every sync command replays the logs and refuses a corrupted one, naming the file and line.

- **`sync propose`** records a proposal for each new drift and prints every pending proposal. A proposal's id is derived from its drift, so re-running records only new drift and supersedes proposals whose drift is gone. `--auto-accept` is refused.
- **`sync accept`** (`<id>...` or `--all`) and **`sync reject`** (`<id>... --reason "<why>"`) decide pending proposals. Every named id must be pending or the whole run is refused. The deciding identity is the repo's own git `user.name` / `user.email`; the run commits exactly the `.domain/` logs to the local repository and then advances the sync cursor in a second commit. Nothing is pushed. `accept` prints the spec edit each proposal implies and where the construct is declared.

```bash
$ moment sync propose model/
Recorded 1 new proposal(s); superseded 0.
Pending 1 proposal(s):

  prop-9c831e37c0988e31  ValueObjectFieldAdded — ... Field 'note' (string) was added to 'TokenBudget' ...
    File: src/retrieval/read-model.types.ts

$ moment sync accept model/ --all
Accepted 1 proposal(s) — committed 2d5e42e:
  prop-9c831e37c0988e31

Make these edits to the specification:
  prop-9c831e37c0988e31: add field `note: string` to value-object `TokenBudget`
    at contexts/retrieval.moment:14
```

## Authentication

Layered credential resolution (ADR-025):

1. `MOMENT_GITHUB_TOKEN` / `GITHUB_TOKEN` env var
2. `gh auth token` (GitHub CLI)
3. `~/.moment/credentials.json` (OAuth device flow, ADR-026)
4. `git credential fill` (HTTPS fallback)

## Manifest

`.manifest.yaml` auto-updates after `parse`, `derive`, `generate`, `emit-ts`, and `simulate` — tracks discovered contexts and flows.

## ADRs

| ADR | Title |
|-----|-------|
| ADR-024 | Git Artifact Retrieval — Trees API + Semantic Index |
| ADR-025 | CLI Credential Resolution — Layered Git Authentication |
| ADR-026 | OAuth Device Flow — GitHub App Authentication |
| ADR-027 | Unified .moment File — Spatial + Temporal Coexistence |
| ADR-037 | Grammar completeness |
| ADR-038 | Palette conformance and project mode |
| ADR-039 | Implementation sync over `.domain/` |

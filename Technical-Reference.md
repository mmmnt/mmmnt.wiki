# Moment Technical Reference

**Version:** 0.5.0 | **Packages:** 10 (Turborepo + pnpm monorepo)

## Architecture

```
@mmmnt/cli
  ├── @mmmnt/core          (parser, IR, manifest)
  ├── @mmmnt/derive         (test topology, simulation scenarios)
  ├── @mmmnt/emit-ts        (TypeScript + test scaffold generation)
  ├── @mmmnt/generate       (Gherkin + documentation generation)
  ├── @mmmnt/harness        (test execution runtime)
  ├── @mmmnt/viz            (visualization data envelope)
  ├── @mmmnt/sync           (drift detection, artifact store, auth)
  └── @mmmnt/schema         (schema definitions)
```

### Data Flow

```
.moment file
  → MomentParser (Langium)
    → AST → astToIr() → IntermediateRepresentation (IR)
      ├── TypeScriptEmitter      → .ts files
      ├── TestScaffoldEmitter    → .spec.ts files
      ├── GherkinGenerator       → .feature files
      ├── DocGenerator           → .md files
      ├── deriveTopology()       → TestSuiteTopology
      ├── generateSimulationScenario() → Facet JSON
      ├── VizEmitter             → VizDataEnvelope
      └── ASTDiffEngine          → DriftReport
```

## CLI Commands

| Command | Usage | Description |
|---------|-------|-------------|
| `moment init` | `--dir <path> --name <name>` | Create new project |
| `moment parse <file>` | | Parse and validate |
| `moment derive <file>` | `--json` | Derive test topology |
| `moment generate <file>` | | Full pipeline: TS + Gherkin + docs |
| `moment emit-ts <file>` | `--dry-run` | TypeScript only |
| `moment test <file>` | | Run test harness |
| `moment viz <file>` | | Visualization envelope |
| `moment simulate <file>` | `--json --flow <name>` | Simulation scenarios |
| `moment sync status <file>` | `--json` | Drift detection |
| `moment watch` | `--dir <path>` | File watcher |
| `moment auth login` | | OAuth device flow |
| `moment auth status` | | Show auth state |
| `moment auth logout` | | Remove credentials |

## Intermediate Representation (IR)

```typescript
interface IntermediateRepresentation {
  contexts: ContextDefinition[];    // bounded contexts with aggregates
  flows: FlowDefinition[];          // temporal sequences with moments
  glossary: GlossaryEntry[];
  relationships: ContextRelationship[];
  metadata: SpecificationMetadata;
}
```

### Key Types

- **ContextDefinition** — aggregates, commands, events, value objects, invariants, policies, sagas
- **FlowDefinition** — moments (temporal steps), connections (crossings, triggers)
- **MomentDefinition** — context entries, branches, terminal flag
- **ConnectionDefinition** — crosses-to (with schema contract), triggered-by, triggers, returns-to
- **SchemaContract** — event type, fields with required flags, relationship type

## Code Generation

### TypeScript Emitter

Per-context: `src/{context}/{aggregate}.types.ts`, `{aggregate}.aggregate.ts`, `index.ts`

### Test Scaffold Emitter

Per-flow: `__tests__/flows/{flow}.spec.ts` | Per-aggregate: `__tests__/{context}/{aggregate}.spec.ts`

### Gherkin Generator

Per-flow: `features/{flow}.feature` — scenarios from moments, assertions from crossings

**Key rule:** Gherkin features are derived from flows only. Context-only specs produce 0 features.

### Specification Documents

Markdown: specification overview, architecture palette, per-context inventory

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

## Drift Detection

`moment sync status` compares spec-generated TypeScript against actual files:

- `specification-added` — expected but not on disk
- `implementation-added` — on disk but not expected

## Authentication

Layered credential resolution (ADR-025):

1. `MOMENT_GITHUB_TOKEN` / `GITHUB_TOKEN` env var
2. `gh auth token` (GitHub CLI)
3. `~/.moment/credentials.json` (OAuth device flow, ADR-026)
4. `git credential fill` (HTTPS fallback)

## Manifest

`.manifest.yaml` auto-updates after `parse`, `generate`, `derive`, `emit-ts` — tracks discovered contexts and flows.

## ADRs

| ADR | Title |
|-----|-------|
| ADR-024 | Git Artifact Retrieval — Trees API + Semantic Index |
| ADR-025 | CLI Credential Resolution — Layered Git Authentication |
| ADR-026 | OAuth Device Flow — GitHub App Authentication |
| ADR-027 | Unified .moment File — Spatial + Temporal Coexistence |

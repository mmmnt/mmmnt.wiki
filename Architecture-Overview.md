# Architecture Overview

> A deep dive into Moment's bounded context map, data flow, reactive policy chain, and the design principles that drive every architectural decision.

---

## System Architecture at a Glance

The pipeline at the center of Moment is organized as four bounded contexts, each owning a single responsibility on the way from `.moment` files to generated output. The other packages (harness, viz, sync, schema, cli, mcp) build on them; see [[Package Reference|Package-Reference]]. They communicate via typed interfaces and callback-based policies -- never by direct cross-context imports.

```
 ┌──────────────────────────────────────────────────────────────────────────┐
 │                        Application Layer (CLI / MCP)                    │
 │                                                                         │
 │  Wires policies, invokes pipeline, manages file I/O                     │
 └──────────┬──────────────────────────────────────────────────────────────┘
            │
            │  owns hook wiring
            │
 ┌──────────▼──────────┐     ┌──────────────────┐
 │  Specification       │     │    Derivation     │
 │  Parsing             │────>│                   │
 │  @mmmnt/core         │     │  @mmmnt/derive    │
 │                      │     │                   │
 │  MomentParser        │     │  deriveTopology() │
 │  SchemaValidator     │     │  TestSuiteTopology│
 │  ManifestReader      │     │  DeriveOn...      │
 │  MomentValidator     │     │    Policy         │
 │  SiftImporter        │     └────────┬──────────┘
 │  FileWatcher         │              │
 │  ProjectLoader       │              │
 └──────────────────────┘              │ TopologyDerivedHook callbacks
                                       │
                          ┌────────────┴────────────┐
                          │                         │
               ┌──────────▼──────────┐   ┌──────────▼──────────┐
               │     Generation      │   │  TypeScript Emission │
               │  @mmmnt/generate    │   │  @mmmnt/emit-ts      │
               │                     │   │                      │
               │  GherkinGenerator   │   │  TypeScriptEmitter   │
               │  SpecDocGenerator   │   │  TestScaffoldEmitter │
               │  GenerateGherkinOn..│   │  EmitTypeScriptOn..  │
               │    Policy           │   │    Policy            │
               └─────────────────────┘   └──────────────────────┘
```

## Bounded Context Map

Each package is an independent bounded context with clear ownership boundaries:

| Context | Package | Owns | Consumes |
|---------|---------|------|----------|
| **Specification Parsing** | `@mmmnt/core` | `.moment` grammar, AST, IR types, validation rules (incl. completeness V22–V28 and palette V29–V37), project loading and IR merging, manifest, Sift import, file watching | Nothing (root context) |
| **Derivation** | `@mmmnt/derive` | `TestSuiteTopology` types, derivation rules (DV-01..DV-04), `TopologyDerivedHook` contract | IR types from `@mmmnt/core` |
| **Generation** | `@mmmnt/generate` | Gherkin rendering, specification documents, `GenerationManifest` | IR types from `@mmmnt/core`, topology types from `@mmmnt/derive` |
| **TypeScript Emission** | `@mmmnt/emit-ts` | TypeScript type emission, test scaffold generation, `EmitTypeScriptResult` | IR types from `@mmmnt/core`, topology types from `@mmmnt/derive` |

### Why this decomposition?

**Generation and Emission are separate bounded contexts** because they have fundamentally different output concerns (human-readable Gherkin/markdown vs. machine-consumable TypeScript) and different evolution trajectories. They do not import each other. They fire in parallel via hooks.

**Derivation is separate from Parsing** because the TestSuiteTopology is a derived data structure with its own invariants (DV-01 through DV-04) that do not belong in the parser. Parsing produces an IR; derivation transforms it.

## Data Flow

```
                                     .moment files (contexts, flows, externals)
                                              │
                                              ▼
                                  ┌───────────────────────┐
                                  │  MomentParser          │
                                  │  (Langium AST --> IR)  │
                                  │  or ProjectLoader      │
                                  │  (directory --> one    │
                                  │   merged IR)           │
                                  └───────────┬───────────┘
                                              │
                                              ▼
                                  ┌───────────────────────┐
                                  │  IntermediateRepr.     │
                                  │  (contexts, flows,     │
                                  │   glossary, rels,      │
                                  │   externals)           │
                                  └───────────┬───────────┘
                                              │
                              ┌───────────────▼───────────────┐
                              │  DeriveOnSpecificationParsed   │
                              │  policy                        │
                              └───────────────┬───────────────┘
                                              │
                                              ▼
                                  ┌───────────────────────┐
                                  │  deriveTopology(ir)    │
                                  │  --> TestSuiteTopology  │
                                  └───────────┬───────────┘
                                              │
                         ┌────────────────────┴────────────────────┐
                         │ hook: onTopologyDerived                  │ hook: onTopologyDerived
                         ▼                                         ▼
          ┌──────────────────────────┐              ┌──────────────────────────┐
          │ GenerateGherkinOn...     │              │ EmitTypeScriptOn...      │
          │ policy                   │              │ policy                   │
          └──────────┬───────────────┘              └──────────┬───────────────┘
                     │                                         │
          ┌──────────┴──────────┐                   ┌──────────┴──────────┐
          ▼                     ▼                   ▼                     ▼
  GherkinGenerator    SpecDocGenerator      TypeScriptEmitter    TestScaffoldEmitter
          │                     │                   │                     │
          ▼                     ▼                   ▼                     ▼
   .feature files      specification.md      .types.ts              .spec.ts
                                             .aggregate.ts          (flow + aggregate
                                             read-model.types.ts     scaffolds)
                                             index.ts
```

### Data Types at Each Stage

| Stage | Type | Description |
|-------|------|-------------|
| Parse | `ParseResult` | `{ ir?, diagnostics[], success }` |
| IR | `IntermediateRepresentation` | `{ contexts[], flows[], glossary[], relationships[], externals?[], metadata }` |
| Derive | `TestSuiteTopology` | `{ suites[], metadata: { sourceIrHash, derivedAt } }` |
| Generate | `GenerationManifest` | `{ featuresGenerated[], docsGenerated[] }` |
| Emit (TS) | `TypeScriptEmitterOutput` | `{ result: GenerationResult, files: Map<string, string> }` |
| Emit (Test) | `TestScaffoldEmitterOutput` | `{ result: TestScaffoldResult, files: Map<string, string> }` |

## Reactive Policy Chain

Cross-context coordination uses **callback-based policies**, not direct imports. This is how the pipeline fires:

```typescript
// Application layer wires the policies
const generatePolicy = new GenerateGherkinOnTopologyDerived();
const emitPolicy = new EmitTypeScriptOnTopologyDerived();

const derivePolicy = new DeriveOnSpecificationParsed({
  onTopologyDerived: [
    generatePolicy.handle.bind(generatePolicy),
    emitPolicy.handle.bind(emitPolicy),
  ],
});

// Single call triggers the entire pipeline
const topology = await derivePolicy.execute(ir);
```

### Why callbacks instead of an event bus?

1. **Type safety** -- `TopologyDerivedHook` is a typed function signature: `(topology: TestSuiteTopology, ir: IntermediateRepresentation) => void | Promise<void>`
2. **Determinism** -- hooks fire in a known order via `Promise.all`, not through a non-deterministic event loop
3. **Testability** -- each policy is independently testable with mock hooks
4. **No runtime framework** -- no dependency on RxJS, EventEmitter, or any pub/sub library

## Design Principles with Rationale

| # | Principle | Rationale |
|---|-----------|-----------|
| 1 | **Specification is the source of truth** | Generated code drifts. The `.moment` file is the only thing a developer edits. Everything else is derived. |
| 2 | **Dual format, always both** | Gherkin scenarios test the same contracts that TypeScript types define. If one exists without the other, you have a coverage gap. |
| 3 | **Temporal flows are first-class** | If flows are just annotations, they rot. Making them parsed and validated constructs ensures they stay accurate. |
| 4 | **Context crossings are the primary value** | The boundary is where integration breaks. Moment focuses validation and generation on these crossing points. |
| 5 | **Schema contracts at boundaries** | Implicit crossings (no contract) are validation errors. Every crossing must declare what data traverses the boundary. |
| 6 | **Emission is deterministic** | `deriveTopology(ir, derivedAt)` is a pure function when `derivedAt` is provided. Same input, same output, every time. |
| 7 | **Langium-native** | Langium (4.4) provides the parser and validation infrastructure. No hand-rolled parser maintenance. |
| 8 | **Open-source foundation** | No `@mmmnt` package depends on any proprietary service at runtime or build time. Sift import is optional. |

## Dependency Rules

```
                    @mmmnt/core (IR types, parser, validators)
                         ^
                         |
                    @mmmnt/derive (topology types, engine)
                    ^              ^
                    |              |
             @mmmnt/generate    @mmmnt/emit-ts
```

**Hard rules:**
- `@mmmnt/generate` and `@mmmnt/emit-ts` NEVER import each other
- Downstream packages import only types from upstream packages (IR types, topology types)
- Policy wiring is done by the application layer, never by library code
- No circular dependencies

## Further Reading

- [[Pipeline]] -- detailed pipeline walkthrough with hook wiring
- [[Package Reference|Package-Reference]] -- all packages with dependency graph
- [[@mmmnt/core|@mmmnt-core]] -- parser and validation internals
- [[@mmmnt/derive|@mmmnt-derive]] -- derivation engine and topology types

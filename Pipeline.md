# Pipeline

The Moment pipeline transforms `.moment` specification files into typed TypeScript implementations, Gherkin test scenarios, and specification documents.

## Reactive Policy Chain

```
RegenerateOnMomentFileChanged (file watcher)
    │
    ▼
MomentParser → IntermediateRepresentation
    │
    ▼
DeriveOnSpecificationParsed
    │
    ▼
deriveTopology(ir) → TestSuiteTopology
    │
    ├─── hook ──────────────────── hook ───┐
    ▼                                      ▼
GenerateGherkinOnTopologyDerived    EmitTypeScriptOnTopologyDerived
    │                                      │
    ├─ GherkinGenerator                    ├─ TypeScriptEmitter
    │  → .feature files                    │  → .types.ts
    │                                      │  → .aggregate.ts
    ├─ SpecDocGenerator                    │  → index.ts
    │  → specification.md                  │
    │  → architecture-palette.md           ├─ TestScaffoldEmitter
    │  → {context}/inventory.md            │  → .spec.ts files
    ▼                                      ▼
GenerationManifest                  EmitTypeScriptResult
```

## Hook Wiring

The derive policy fires downstream policies via `TopologyDerivedHook` callbacks:

```typescript
const derivePolicy = new DeriveOnSpecificationParsed({
  onTopologyDerived: [
    generatePolicy.handle.bind(generatePolicy),
    emitPolicy.handle.bind(emitPolicy),
  ],
});

const topology = await derivePolicy.execute(ir);
```

Both hooks fire in parallel via `Promise.all`. Neither downstream policy imports the other — they are independent bounded contexts wired by the application layer.

## Design Principle #2

Every temporal flow produces **both**:
- A `.feature` file (from `@mmmnt/generate`)
- A `.spec.ts` file (from `@mmmnt/emit-ts`)

Never one without the other. This is enforced by the M3 gate integration test.

## Determinism

The entire pipeline is deterministic. Same `.moment` input always produces identical output. `deriveTopology` accepts an optional `derivedAt` parameter for fully pure operation.

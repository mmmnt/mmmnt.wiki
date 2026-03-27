# Architecture Overview

Moment is a DSL and toolchain for temporal DDD modeling. It transforms `.moment` specification files into typed TypeScript implementations, Gherkin test scenarios, and specification documents.

## Bounded Context Map

```
┌─────────────────────┐     ┌──────────────────┐     ┌─────────────────────┐
│  Specification      │     │    Derivation     │     │     Generation      │
│  Parsing            │────▶│                   │────▶│                     │
│  @mmmnt/core        │     │  @mmmnt/derive    │     │  @mmmnt/generate    │
│                     │     │                   │  ┌──│                     │
│  Parser, IR,        │     │  DerivationEngine │  │  │  GherkinGenerator   │
│  Validators,        │     │  TestSuiteTopology│  │  │  SpecDocGenerator   │
│  Manifest, Import   │     │  Policies         │  │  │  Policies           │
└─────────────────────┘     └──────────────────┘  │  └─────────────────────┘
                                     │            │
                                     │            │  ┌─────────────────────┐
                                     │            │  │  TypeScript         │
                                     │            └──│  Generation         │
                                     └──────────────▶│  @mmmnt/emit-ts    │
                                                     │                     │
                                                     │  TypeScriptEmitter  │
                                                     │  TestScaffoldEmitter│
                                                     │  Policies           │
                                                     └─────────────────────┘
```

## Data Flow

```
.moment files
    │
    ▼
MomentParser (Langium) → IntermediateRepresentation
    │
    ▼
DeriveOnSpecificationParsed (policy)
    │
    ▼
DerivationEngine → TestSuiteTopology
    │
    ├──────────────────────────────────┐
    ▼                                  ▼
GenerateGherkinOnTopologyDerived   EmitTypeScriptOnTopologyDerived
    │                                  │
    ├─ GherkinGenerator                ├─ TypeScriptEmitter
    │  → .feature files                │  → .types.ts, .aggregate.ts
    │                                  │
    ├─ SpecDocGenerator                ├─ TestScaffoldEmitter
    │  → specification.md              │  → .spec.ts files
    │  → architecture-palette.md       │
    │  → per-context inventories       │
    ▼                                  ▼
GenerationManifest              EmitTypeScriptResult
```

## Design Principles

1. **Langium-native**: Parser, validator, and LSP built on Langium 3.x
2. **Dual format, always both**: Every temporal flow produces both a `.feature` file (Generation) and a `.spec.ts` file (TypeScript Generation) — Design Principle #2
3. **Context crossings are primary value**: Schema contracts at bounded context boundaries
4. **Emission is deterministic**: Same specification always produces same output
5. **Policies are callback-based**: Cross-context coordination via `TopologyDerivedHook` callbacks, not direct imports

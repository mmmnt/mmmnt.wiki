# @mmmnt/derive

**Package**: `packages/derive`
**Classification**: Core
**Milestone**: M3 (v0.1.0-m3)

## Responsibility

Transforms the IR into TestSuiteTopology — the structural skeleton of integration tests derived from temporal flows.

## Key Exports

| Export | Type | Description |
|--------|------|-------------|
| `TestSuiteTopology` | type | Root type — suites + metadata |
| `TestSuiteDefinition` | type | One per flow — flowId, flowName, testCases, contextsCovered |
| `TestCaseDefinition` | type | One per frame — frameId, frameName, assertions, setupSteps |
| `AssertionPoint` | type | One per crossing — sourceContext, targetContext, schemaContract |
| `SetupStep` | type | Precondition — contextName, aggregateName, precondition |
| `PayloadValidationStep` | type | Schema contract validation — eventType, expectedFields |
| `FieldConstraint` | type | Per-field validation — fieldName, expectedType, required |
| `TopologyMetadata` | type | sourceIrHash, derivedAt |
| `deriveTopology` | function | IR → TestSuiteTopology (pure, deterministic) |
| `DeriveOnSpecificationParsed` | class | Policy: IR → derive → fire hooks |
| `TopologyDerivedHook` | type | Hook signature: `(topology, ir) => void \| Promise<void>` |

## Derivation Rules

| Input | Output | Invariant |
|-------|--------|-----------|
| Each flow | One TestSuiteDefinition | DV-01 |
| Each crossing | At least one AssertionPoint | DV-02 |
| Frame sequence | TestCaseDefinition ordering | DV-03 |
| Schema contract | FieldConstraint entries | DV-04 |
| Branch frame | Multiple TestCaseDefinitions (one per branch) | — |

## Policy Chain

```
DeriveOnSpecificationParsed.execute(ir)
  → deriveTopology(ir) → TestSuiteTopology
  → options.onTopologyDerived hooks fire in parallel (Promise.all)
```

Hooks are callback-based (`TopologyDerivedHook`). The policy does not import `@mmmnt/generate` or `@mmmnt/emit-ts` — wiring is done by the CLI/application layer.

# @mmmnt/derive

> The derivation engine: transforms an IntermediateRepresentation into a TestSuiteTopology -- the structural skeleton of all integration tests, one suite per flow, one case per frame, one assertion per crossing.

**Package path:** `packages/derive`
**Milestone:** M3 (v0.1.0-m3)

---

## Responsibilities

`@mmmnt/derive` owns the transformation from IR to topology:

1. **Derivation Engine** -- `deriveTopology()` pure function
2. **Topology Types** -- `TestSuiteTopology` and all contained types
3. **Policy** -- `DeriveOnSpecificationParsed` with `TopologyDerivedHook` callback contract

## Exports

```typescript
// Types
export type {
  FieldConstraint,
  PayloadValidationStep,
  SetupStep,
  AssertionPoint,
  TestCaseDefinition,
  TestSuiteDefinition,
  TopologyMetadata,
  TestSuiteTopology,
} from './types/index.js';

// Engine
export { deriveTopology } from './engine/derivation-engine.js';

// Policy
export {
  DeriveOnSpecificationParsed,
  type DeriveOnSpecificationParsedOptions,
  type TopologyDerivedHook,
} from './policies/derive-on-specification-parsed.js';
```

---

## TestSuiteTopology Type Hierarchy

```
TestSuiteTopology
  ├── suites: TestSuiteDefinition[]        (one per flow)
  │     ├── flowId: string
  │     ├── flowName: string
  │     ├── contextsCovered: string[]
  │     └── testCases: TestCaseDefinition[] (one per frame, more for branches)
  │           ├── frameId: string
  │           ├── frameName: string
  │           ├── variant?: string          (branch condition)
  │           ├── setupSteps: SetupStep[]
  │           │     ├── contextName: string
  │           │     ├── aggregateName: string
  │           │     └── precondition: string
  │           └── assertions: AssertionPoint[]  (one per crossing)
  │                 ├── crossingId: string
  │                 ├── sourceContext: string
  │                 ├── targetContext: string
  │                 ├── assertionType: 'payload' | 'state'
  │                 └── schemaContract: PayloadValidationStep
  │                       ├── eventType: string
  │                       ├── versionConstraint?: string
  │                       └── expectedFields: FieldConstraint[]
  │                             ├── fieldName: string
  │                             ├── expectedType: string
  │                             ├── required: boolean
  │                             └── constraints?: string
  └── metadata: TopologyMetadata
        ├── sourceIrHash: string           (SHA-256 of IR)
        └── derivedAt: string              (ISO timestamp)
```

### Full Type Definitions

```typescript
interface TestSuiteTopology {
  readonly suites: TestSuiteDefinition[];
  readonly metadata: TopologyMetadata;
}

interface TestSuiteDefinition {
  readonly flowId: string;
  readonly flowName: string;
  readonly testCases: TestCaseDefinition[];
  readonly contextsCovered: string[];
}

interface TestCaseDefinition {
  readonly frameId: string;
  readonly frameName: string;
  readonly assertions: AssertionPoint[];
  readonly setupSteps: SetupStep[];
  readonly variant?: string;
}

interface AssertionPoint {
  readonly crossingId: string;
  readonly sourceContext: string;
  readonly targetContext: string;
  readonly schemaContract: PayloadValidationStep;
  readonly assertionType: 'payload' | 'state';
}

interface PayloadValidationStep {
  readonly eventType: string;
  readonly expectedFields: FieldConstraint[];
  readonly versionConstraint?: string;
}

interface FieldConstraint {
  readonly fieldName: string;
  readonly expectedType: string;
  readonly required: boolean;
  readonly constraints?: string;
}

interface SetupStep {
  readonly contextName: string;
  readonly aggregateName: string;
  readonly precondition: string;
}

interface TopologyMetadata {
  readonly sourceIrHash: string;
  readonly derivedAt: string;
}
```

---

## deriveTopology()

The core derivation function. Pure when `derivedAt` is provided.

```typescript
import { deriveTopology } from '@mmmnt/derive';

// Pure call (deterministic)
const topology = deriveTopology(ir, '2025-01-15T00:00:00.000Z');

// Impure call (uses current time)
const topology2 = deriveTopology(ir);
```

### Derivation Rules

| Rule | Input | Output | Description |
|------|-------|--------|-------------|
| **DV-01** | Each `FlowDefinition` | One `TestSuiteDefinition` | 1:1 mapping. Every flow produces exactly one test suite. |
| **DV-02** | Each `crosses-to` connection | At least one `AssertionPoint` | Every context boundary crossing becomes a test assertion. |
| **DV-03** | Frame ordering in the flow | `TestCaseDefinition` ordering in the suite | Frame sequence is preserved. The test cases appear in the same order as the frames. |
| **DV-04** | `SchemaContract.fields` | `FieldConstraint[]` | Each field in the schema contract becomes a field constraint in the assertion. |

### Branch Handling

When a frame has `BranchDefinition[]` (from `when` blocks), the derivation produces **multiple** `TestCaseDefinition` entries -- one per branch. Each has a `variant` property set to the branch condition:

```typescript
// Input frame with branches
{
  id: 'frame-3',
  name: 'Inventory outcome',
  contextEntries: [],
  branches: [
    { condition: 'available', entries: [...] },
    { condition: 'unavailable', entries: [...] },
  ]
}

// Output: two test cases
[
  { frameId: 'frame-3', frameName: 'Inventory outcome', variant: 'available', ... },
  { frameId: 'frame-3', frameName: 'Inventory outcome', variant: 'unavailable', ... },
]
```

### Source Context Resolution

For crossings, the engine resolves the source context using these rules:

1. If the frame has a single context entry, that is the source
2. If multiple entries exist, filter out the target context ID -- if one remains, that is the source
3. If all entries are the target context (self-crossing), use the first entry
4. If ambiguous (multiple non-target contexts), use the first non-target entry

### IR Hash

The `sourceIrHash` in `TopologyMetadata` is a SHA-256 of `JSON.stringify(ir)`. This enables downstream consumers to detect whether the topology needs rederivation.

---

## DeriveOnSpecificationParsed Policy

The policy that orchestrates derivation and fires downstream hooks:

```typescript
import { DeriveOnSpecificationParsed, type TopologyDerivedHook } from '@mmmnt/derive';

const onTopologyDerived: TopologyDerivedHook = async (topology, ir) => {
  console.log(`Derived ${topology.suites.length} test suites`);
};

const policy = new DeriveOnSpecificationParsed({
  onTopologyDerived: [onTopologyDerived],
});

const topology = await policy.execute(ir);
```

### TopologyDerivedHook

```typescript
type TopologyDerivedHook =
  (topology: TestSuiteTopology, ir: IntermediateRepresentation) => void | Promise<void>;
```

Hooks fire in parallel via `Promise.all`. This is intentional -- `@mmmnt/generate` and `@mmmnt/emit-ts` have no data dependency on each other.

### Hook Wiring Example

The application layer (CLI or test harness) wires the full pipeline:

```typescript
import { DeriveOnSpecificationParsed } from '@mmmnt/derive';
import { GenerateGherkinOnTopologyDerived } from '@mmmnt/generate';
import { EmitTypeScriptOnTopologyDerived } from '@mmmnt/emit-ts';

const generatePolicy = new GenerateGherkinOnTopologyDerived();
const emitPolicy = new EmitTypeScriptOnTopologyDerived();

const derivePolicy = new DeriveOnSpecificationParsed({
  onTopologyDerived: [
    generatePolicy.handle.bind(generatePolicy),
    emitPolicy.handle.bind(emitPolicy),
  ],
});

// Parse
const parser = new MomentParser();
const parseResult = await parser.parseContent(content);

// Derive + Generate + Emit (all triggered by this single call)
const topology = await derivePolicy.execute(parseResult.ir!);
```

### Testing the Policy in Isolation

```typescript
import { DeriveOnSpecificationParsed } from '@mmmnt/derive';

const hookCalls: Array<{ topology: TestSuiteTopology; ir: IntermediateRepresentation }> = [];

const policy = new DeriveOnSpecificationParsed({
  onTopologyDerived: [
    (topology, ir) => { hookCalls.push({ topology, ir }); },
  ],
});

const topology = await policy.execute(mockIr);

expect(hookCalls).toHaveLength(1);
expect(hookCalls[0].topology.suites).toHaveLength(mockIr.flows.length);
```

## Further Reading

- [[Pipeline]] -- how derivation fits in the reactive pipeline
- [[@mmmnt/core|@mmmnt-core]] -- IR types consumed by the engine
- [[@mmmnt/generate|@mmmnt-generate]] -- downstream consumer of topology
- [[@mmmnt/emit-ts|@mmmnt-emit-ts]] -- downstream consumer of topology

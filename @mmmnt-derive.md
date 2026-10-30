# @mmmnt/derive

> The derivation engine: transforms an IntermediateRepresentation into a TestSuiteTopology -- the structural skeleton of all integration tests, one suite per flow, one case per moment (more for branches), one assertion per crossing -- plus the simulation scenarios, per-flow topologies and analysis artifacts that Facet consumes.

**Package path:** `packages/derive`
**Version:** 0.6.1 (all `@mmmnt/*` packages are published to npm as one fixed version group)
**Depends on:** `@mmmnt/core`

---

## Responsibilities

`@mmmnt/derive` owns the transformation from IR to topology and simulation output:

1. **Derivation Engine** -- `deriveTopology()` pure function
2. **Topology Types** -- `TestSuiteTopology` and all contained types
3. **Policy** -- `DeriveOnSpecificationParsed` with `TopologyDerivedHook` callback contract
4. **Simulation** -- `generateSimulationScenario()`, `generateAllScenarios()`, `deriveNegativeScenarios()`, `deriveTimeoutScenarios()`
5. **Per-flow topology** -- `TopologyEmitter` (Facet `SimulationTopology`)
6. **Artifacts** -- event catalog, impact analysis, saga state machines, policy definitions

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

// Simulation
export {
  generateSimulationScenario,
  generateAllScenarios,
  deriveNegativeScenarios,
  deriveTimeoutScenarios,
  type SimulationScenario,
  type SimulationEvent,
  type ActiveBranch,
  type SimulationOptions,
  type ScenarioKind,
} from './engine/simulation-scenario-generator.js';

// Artifacts
export { generatePolicyDefinitions, type PolicyDefinitionArtifact } from './engine/policy-definitions-generator.js';
export { generateEventCatalog, type EventCatalogEntry, type EventCatalog } from './engine/event-catalog-generator.js';
export { generateImpactAnalysis, type ImpactNode, type ImpactAnalysis } from './engine/impact-analysis-generator.js';
export {
  generateSagaStateMachines,
  type SagaStateMachine,
  type SagaState,
  type SagaTransition,
} from './engine/saga-state-machine-generator.js';

// Per-flow topology for Facet
export {
  TopologyEmitter,
  type SimulationTopology,
  type TopologyLane,
  type TopologyFrame,
  type TopologyNode,
  type TopologyConnection,
  type TopologyBranchPredicate,
  type TopologyContextMap,
  type TopologySchemaContract,
} from './engine/topology-emitter.js';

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
  │     └── testCases: TestCaseDefinition[] (one per moment, more for branches;
  │           │                              plus saga and policy-chain cases)
  │           ├── momentId: string
  │           ├── momentName: string
  │           ├── variant?: string          (branch condition)
  │           ├── setupSteps: SetupStep[]
  │           │     ├── contextName: string
  │           │     ├── aggregateName: string
  │           │     └── precondition: string
  │           └── assertions: AssertionPoint[]  (one per crossing)
  │                 ├── crossingId: string
  │                 ├── sourceContext: string
  │                 ├── targetContext: string
  │                 ├── assertionType: 'payload' | 'state' | 'command' | 'event'
  │                 │                  | 'crossing' | 'saga' | 'policy-chain'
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
  readonly momentId: string;
  readonly momentName: string;
  readonly assertions: AssertionPoint[];
  readonly setupSteps: SetupStep[];
  readonly variant?: string;
}

interface AssertionPoint {
  readonly crossingId: string;
  readonly sourceContext: string;
  readonly targetContext: string;
  readonly schemaContract: PayloadValidationStep;
  readonly assertionType: 'payload' | 'state' | 'command' | 'event' | 'crossing' | 'saga' | 'policy-chain';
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
| **DV-02** | Each `crosses-to` connection | At least one `AssertionPoint` | Every context boundary crossing becomes a `payload` assertion. |
| **DV-03** | Moment ordering in the flow | `TestCaseDefinition` ordering in the suite | Moment sequence is preserved. The moment test cases appear in the same order as the moments. |
| **DV-04** | `SchemaContract.fields` | `FieldConstraint[]` | Each field in the schema contract becomes a field constraint in the assertion. |

### Branch Handling

When a moment has branches (from `when` blocks), the derivation produces **multiple** `TestCaseDefinition` entries -- one per branch. Each has a `variant` property set to the branch condition. A crossing declared inside a `when` block is asserted only for that branch's variant:

```typescript
// Output for a [branch] moment with `when available` / `when unavailable`
[
  { momentId: '...', momentName: 'Inventory outcome', variant: 'available', ... },
  { momentId: '...', momentName: 'Inventory outcome', variant: 'unavailable', ... },
]
```

### Saga and Policy-Chain Cases

After the moment cases, each suite carries spec-level cases. Each saga (orchestration) and each policy is assigned to exactly one suite -- the first flow that contains its trigger node (for an orchestration, the event its run starts on), falling back to the first flow -- so they are not duplicated across suites:

| Case | `assertionType` | `momentName` |
|------|-----------------|--------------|
| Saga initiation | `saga` | `saga <Name> is invoked by <Command>` (orchestration) or `saga <Name> starts on <Trigger>` |
| Saga transition (one per consecutive state pair) | `saga` | `saga <Name> transitions <From> → <To>` |
| Saga compensation | `saga` | `saga <Name> compensates via <compensation> after <timeout>` |
| Policy chain | `policy-chain` | `policy <Name> chains <Trigger> → <Command>` |

### Source Context Resolution

For crossings, the engine resolves the source context using these rules:

1. If the moment has a single context entry, that is the source
2. If multiple entries exist, filter out the target context ID -- if one remains, that is the source
3. If all entries are the target context (self-crossing), use the first entry
4. If ambiguous (multiple non-target contexts), use the first non-target entry

### IR Hash

The `sourceIrHash` in `TopologyMetadata` is a SHA-256 of `JSON.stringify(ir)`. This enables downstream consumers to detect whether the topology needs rederivation.

---

## Simulation Scenarios

All scenario functions take `(ir, flow, options?)`:

```typescript
import { generateAllScenarios, deriveNegativeScenarios, deriveTimeoutScenarios } from '@mmmnt/derive';

const flow = ir.flows[0];
const scenarios = generateAllScenarios(ir, flow);       // happy path + branch variants
const negatives = deriveNegativeScenarios(ir, flow);    // precondition violations
const timeouts = deriveTimeoutScenarios(ir, flow);      // saga timeouts
```

`SimulationOptions` accepts `scenarioId`, `branchSelections`, `sessionId` and `baseTimestamp`. A `SimulationScenario` carries `scenarioId`, `flowId`, `flowName`, `scenarioLabel`, `kind` (`'happy' | 'variant' | 'failure' | 'negative' | 'timeout'`), `description`, `given`/`when`/`then`, `expectedPath`, `activeBranches` and `events`. Each `SimulationEvent` has `eventId`, `eventType`, `productSource`, `sessionId`, `causationEventIds`, `correlationId`, `timestamp`, `version` and `payload`.

Only domain events keep their own name as `eventType`. Other steps carry their kind as a prefix, so a read is never simulated as a domain event: commands become `SimProcess.<Name>`, queries `SimQuery.<Name>` and projections `SimProjection.<Name>`. For the `recall` flow in `fixtures/valid/model-completeness`, the happy path's event types are:

```
SimProcess.RecordDecision, DecisionMade, SimQuery.QueryContext, SimProjection.TrajectoryResult, SimSaga.RecallFlow.Waiting
```

## TopologyEmitter

`new TopologyEmitter().emit(ir, flow)` returns the per-flow `SimulationTopology` (`name`, `flowId`, `version`, `lanes`, `frames`, `connections`, `eventRouting`, `branchPredicates`, `contextMap`) that `moment simulate --out-dir` writes as `topology-<flow>.json`. Node types resolve against the lane's context: commands and events by declaration, and otherwise the kind the IR resolved -- including the `query` and `projection` kinds added in ADR-037.

## Artifacts

| Function | Output file (`moment simulate --all --out-dir`) | Content |
|----------|------------------------------------------------|---------|
| `generateEventCatalog(ir)` | `event-catalog.json` | Every event with schema, producer, consumers and temporal location |
| `generateImpactAnalysis(ir)` | `impact-analysis.json` | Dependency graph of nodes typed `event`, `command`, `policy`, `saga`, `projection`, `query` or `crossing` |
| `generateSagaStateMachines(ir)` | `saga-state-machines.json` | One state machine per saga/orchestration: states, transitions, compensation, timeout, reachability |
| `generatePolicyDefinitions(ir)` | `policy-definitions.json` | Each policy's `name`, `contextId`, `trigger`, `actionDescription`, `chainsTo` |

The same run also writes `asyncapi.yaml` (from `@mmmnt/generate`), one `scenario-*.json` per scenario, and `manifest.json`.

### Saga state machines and relay policies

An orchestration (ADR-038) advances on its own commands, each invoked by a relay policy on the previous step's event. The parser binds each transition's `onEvent` to that relay policy's trigger, and `generateSagaStateMachines` emits it verbatim -- it is omitted, never invented, when no relay policy exists. For `RecallFlow` in `fixtures/valid/model-completeness/contexts/retrieval.moment` (`states Waiting -> Recalled on FinishRecall`, with policy `FinishRecallOnDecisionRecalled` chaining `DecisionRecalled` to `FinishRecall`):

```json
{
  "sagaName": "RecallFlow",
  "context": "Retrieval",
  "initialState": "Waiting",
  "finalState": "Recalled",
  "transitions": [{ "from": "Waiting", "to": "Recalled", "onEvent": "DecisionRecalled" }],
  "compensation": "on AbortRecall issues ClearRecall",
  "timeout": "none",
  "reachability": { "allReachable": true, "unreachableStates": [] }
}
```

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
interface TopologyDerivedHook {
  (topology: TestSuiteTopology, ir: IntermediateRepresentation): void | Promise<void>;
}
```

Hooks fire in parallel via `Promise.all`. This is intentional -- `@mmmnt/generate` and `@mmmnt/emit-ts` have no data dependency on each other.

### Hook Wiring Example

The application layer (CLI or test harness) wires the full pipeline:

```typescript
import { MomentParser } from '@mmmnt/core';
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

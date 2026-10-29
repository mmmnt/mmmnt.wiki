# @mmmnt/generate

> Consumes IR and TestSuiteTopology to produce Gherkin `.feature` files, a human-readable markdown specification document, an AsyncAPI specification, and Cucumber JSON.

**Package path:** `packages/generate`
**Version:** 0.6.0 (all `@mmmnt/*` packages are published to npm as one fixed version group)
**Depends on:** `@mmmnt/core`, `@mmmnt/derive`

---

## Responsibilities

`@mmmnt/generate` owns the human- and tool-readable generation targets:

1. **GherkinGenerator** -- IR flows --> `.feature` files with scenarios and data tables
2. **SpecificationDocumentGenerator** -- IR --> one markdown specification document
3. **AsyncAPI** -- `generateAsyncApiSpec(ir)` --> AsyncAPI YAML
4. **Cucumber JSON** -- `generateCucumberJson(manifest, topology, ir)` --> Cucumber JSON for Xray import
5. **Policy** -- `GenerateGherkinOnTopologyDerived` wires the Gherkin and specification generators as a `TopologyDerivedHook`

## Exports

```typescript
export type { GeneratedFeatureFile, GeneratedDocument, GenerationManifest } from './types/index.js';
export { GherkinGenerator, renderFeatureFromIr } from './gherkin/index.js';
export { SpecificationDocumentGenerator } from './services/specification-document-generator.js';
export { GenerateGherkinOnTopologyDerived } from './policies/generate-gherkin-on-topology-derived.js';
export { generateAsyncApiSpec } from './services/asyncapi-generator.js';
export { generateCucumberJson } from './cucumber/cucumber-json-formatter.js';
export type {
  CucumberFeature,
  CucumberScenario,
  CucumberStep,
} from './cucumber/cucumber-json-formatter.js';
```

---

## Output Types

```typescript
interface GeneratedFeatureFile {
  readonly flowId: string;
  readonly filePath: string;      // e.g., "features/order-placed.feature"
  readonly content: string;       // Full Gherkin text
  readonly scenarioCount: number; // Number of Scenario blocks
}

interface GeneratedDocument {
  readonly documentType: string;  // "specification"
  readonly filePath: string;
  readonly content: string;       // Markdown text
}

interface GenerationManifest {
  readonly featuresGenerated: GeneratedFeatureFile[];
  readonly docsGenerated: GeneratedDocument[];
}
```

---

## GherkinGenerator

Renders one `.feature` file per IR flow. `generate(ir, topology)` keeps the topology parameter for API compatibility; the scenarios are rendered from the IR.

```typescript
import { GherkinGenerator } from '@mmmnt/generate';

const generator = new GherkinGenerator();
const manifest = generator.generate(ir, topology);

for (const feature of manifest.featuresGenerated) {
  console.log(`${feature.filePath}: ${feature.scenarioCount} scenarios`);
  console.log(feature.content);
}
```

### Mapping Rules

| Specification Element | Gherkin Element |
|-----------------|-----------------|
| Flow | `Feature: <flow name>`, preceded by `@context:` / `@classification:` tags and followed by the flow description |
| Lane context | `Rule: <Context> [<Classification>]` -- scenarios are grouped by context |
| Preconditions shared by a context's commands | `Background:` with `Given <precondition>` |
| Moment | `Scenario: <moment name>`, tagged `@aggregate:`, `@crossing`, `@invariant:`, `@saga:` as applicable |
| Branch (`when`) | `Scenario: <moment name> [<condition>]` |
| Command node | `Given <precondition>` lines, `And <trigger> has occurred` for `triggered-by`, then `When <Context> performs <Command> with <inputs>` |
| Crossing (`crosses-to`) | `Then <Event> crosses to <Target> via <Relationship>` with a DataTable of the required contract fields |
| Other nodes | `Then <Context> emits <Node>` (`(optional)` / `(terminal)` when marked), with `carrying <fields>` for a declared event |
| Saga / orchestration | `Scenario: <Saga> state transitions` (`Then states progress: A → B`) and a compensation scenario per `compensation on <Command>` line |

### Generation Rules

| Rule | Description |
|------|-------------|
| **GN-01** | Every flow produces exactly one `.feature` file |
| **GN-02** | The resolved node kind decides the step keyword: `Given` = precondition, `When` = command, `Then` = everything else |
| **GN-03** | Exact specification vocabulary preserved -- no renaming, no abbreviation |

### Generated Example

Given the `order-placed` flow of `fixtures/valid/unified/ordering.moment` (its `Ordering` and `Fulfillment` contexts are declared in the same file; `PlaceOrder` carries the precondition "Order has not already been placed"):

```moment
flow "order-placed"
  description "Order submission triggers fulfillment"

  lane ordering "Ordering" [Core]
  lane fulfillment "Fulfillment" [Supporting]

  moment "Order submission"
    ordering: PlaceOrder
    ordering: OrderPlaced crosses-to fulfillment via CustomerSupplier
      contract
        orderId: UUID [required]
        items: OrderItem[] [required]

  moment "Fulfillment initiation"
    fulfillment: InitiateFulfillment
      triggered-by OrderPlaced
    fulfillment: FulfillmentInitiated
```

The generator produces:

```gherkin
@context:Ordering @classification:Core @context:Fulfillment @classification:Supporting
Feature: order-placed
  Order submission triggers fulfillment

  Rule: Ordering [Core]

    Background:
      Given Order has not already been placed

    @aggregate:Order @crossing @invariant:ORD-01
    Scenario: Order submission
      When Ordering performs PlaceOrder with customerId, items
      Then OrderPlaced crosses to Fulfillment via CustomerSupplier
        | orderId | items |
        | UUID | OrderItem[] |

  Rule: Fulfillment [Supporting]

    @aggregate:FulfillmentRequest
    Scenario: Fulfillment initiation
      Given OrderPlaced has occurred
      When Fulfillment performs InitiateFulfillment with orderId, items
      Then Fulfillment emits FulfillmentInitiated
        carrying fulfillmentId, orderId, items, initiatedAt
```

### renderFeatureFromIr() Pure Function

For testing or custom pipelines, use the pure `renderFeatureFromIr` function directly:

```typescript
import { renderFeatureFromIr } from '@mmmnt/generate';

const gherkinText = renderFeatureFromIr(ir.flows[0], ir);
// Returns a complete .feature file string
```

### DataTable Format

The required contract fields of a crossing are rendered as a two-row DataTable:

```gherkin
        | orderId | items |          <-- field names
        | UUID | OrderItem[] |       <-- field types
```

---

## SpecificationDocumentGenerator

Generates human-readable markdown documents from the IR.

```typescript
import { SpecificationDocumentGenerator } from '@mmmnt/generate';

const generator = new SpecificationDocumentGenerator();
const docs = generator.generate(ir);

for (const doc of docs) {
  console.log(`${doc.documentType}: ${doc.filePath}`);
}
```

### Generated Document

`generate(ir)` returns a single `GeneratedDocument` with `documentType: 'specification'` and `filePath: 'specification.md'` (an empty array when the IR has no contexts and no flows). The document is structured around how the domain works:

1. Title and description (inferred from the metadata name, the first flow's description, or the context names)
2. Table of Contents
3. At a Glance -- a context table (role, description, aggregate/command/event counts), a summary line, and Mermaid diagrams
4. What Happens -- each flow as a narrative, with branches
5. Context Boundaries -- crossings with their temporal context
6. Domain Model -- per context: aggregates with commands, events and types, policies, sagas (invoked-by, issues, compensation), and the ADR-037 constructs: projections, queries, rules with their enforcer, glossary terms, and external systems
7. Data Glossary -- value objects and event shapes

### Domain Model Example

Excerpt of the `Retrieval` context, generated from `fixtures/valid/model-completeness`:

```markdown
### Retrieval [Core]

> Query-driven reads over memory

**Sagas:**

- **RecallFlow**: Waiting → Recalled
  - Invoked by: StartRecall (on DecisionMade)
  - Issues: MarkRecalled, HostedService.memoryImport
  - Compensation: on AbortRecall issues ClearRecall

**Projections:**

- **TrajectoryResult** ← DecisionMade: The shape of a retrieval's result

**Queries:**

- **QueryContext** reads TrajectoryResult: Orient, traverse, rank, fit

**Rules:**

- **EmbeddingOrderIsRanking**: Results are returned in embedding-similarity order (enforced by QueryContext)
- **ModelRunsInProcess**: The embedding model runs inside the engine (enforced by the process that runs the system)

**Terms:**

- **Budget**: the tokens a retrieval may fill

**External systems:**

- **HostedService**: An upstream system publishing the shared envelope schema
```

---

## AsyncAPI and Cucumber JSON

```typescript
import { generateAsyncApiSpec, generateCucumberJson, GherkinGenerator } from '@mmmnt/generate';

const asyncApiYaml = generateAsyncApiSpec(ir);          // string (YAML)

const manifest = new GherkinGenerator().generate(ir, topology);
const cucumber = generateCucumberJson(manifest, topology, ir); // CucumberFeature[]
```

`moment simulate --all --out-dir <dir>` writes the AsyncAPI output as `asyncapi.yaml`; `moment cucumber-json <file>` prints the Cucumber JSON. Nothing is executed at generation time, so Cucumber steps backed by a derived test case are `pending` and all others `skipped` -- no step claims a green run.

---

## GenerateGherkinOnTopologyDerived Policy

This policy conforms to `TopologyDerivedHook` and invokes both generators:

```typescript
import { GenerateGherkinOnTopologyDerived } from '@mmmnt/generate';

const policy = new GenerateGherkinOnTopologyDerived();

// As a TopologyDerivedHook callback (void return):
policy.handle(topology, ir);

// As a direct call (returns GenerationManifest):
const manifest = policy.execute(ir, topology);
console.log(`Generated ${manifest.featuresGenerated.length} feature files`);
console.log(`Generated ${manifest.docsGenerated.length} documents`);
```

`docsGenerated` holds the specification document. The `handle` method has the `(topology, ir) => void` signature to match `TopologyDerivedHook`. The `execute` method takes `(ir, topology)` and returns the `GenerationManifest`.

## Further Reading

- [[Pipeline]] -- how generation fits in the reactive pipeline
- [[@mmmnt/derive|@mmmnt-derive]] -- topology types consumed by generators
- [[@mmmnt/emit-ts|@mmmnt-emit-ts]] -- the parallel emission path
- [[The Moment DSL|The-Moment-DSL]] -- what the specification looks like

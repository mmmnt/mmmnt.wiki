# @mmmnt/generate

> Consumes IR and TestSuiteTopology to produce Gherkin `.feature` files and human-readable specification documents in markdown.

**Package path:** `packages/generate`
**Milestone:** M3 (v0.1.0-m3)

---

## Responsibilities

`@mmmnt/generate` owns two generation targets:

1. **GherkinGenerator** -- topology --> `.feature` files with scenarios and data tables
2. **SpecificationDocumentGenerator** -- IR --> markdown specification documents
3. **Policy** -- `GenerateGherkinOnTopologyDerived` wires both generators as a `TopologyDerivedHook`

## Exports

```typescript
// Types
export type {
  GeneratedFeatureFile,
  GeneratedDocument,
  GenerationManifest,
} from './types/index.js';

// Generators
export { GherkinGenerator, renderFeature } from './gherkin/index.js';
export { SpecificationDocumentGenerator } from './services/specification-document-generator.js';

// Policy
export { GenerateGherkinOnTopologyDerived } from './policies/generate-gherkin-on-topology-derived.js';
```

---

## Output Types

```typescript
interface GeneratedFeatureFile {
  readonly flowId: string;
  readonly filePath: string;      // e.g., "features/order-to-shipment.feature"
  readonly content: string;       // Full Gherkin text
  readonly scenarioCount: number; // Number of Scenario blocks
}

interface GeneratedDocument {
  readonly documentType: string;  // "specification" | "architecture-palette" | "context-inventory"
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

Transforms a `TestSuiteTopology` into Gherkin `.feature` files.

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

| Topology Element | Gherkin Element | Rule |
|-----------------|-----------------|------|
| `TestSuiteDefinition` (flow) | `Feature:` | GN-01: Every flow produces a `.feature` file |
| `TestCaseDefinition` (frame) | `Scenario:` | One scenario per test case |
| `TestCaseDefinition` with `variant` | `Scenario: name [variant]` | Branch variants in brackets |
| `SetupStep` (precondition) | `Given <precondition>` | GN-02: `Given` for preconditions |
| Cross-context `AssertionPoint` | `When <event> crosses from <source> to <target>` | GN-02: `When` for crossing events |
| Same-context `AssertionPoint` | `When <event> is emitted` | GN-02: `When` for local events |
| Payload validation | `Then <event> payload is valid` | GN-02: `Then` for assertions |
| `FieldConstraint[]` | DataTable | Field names, types, and required/optional |

### Generation Rules

| Rule | Description |
|------|-------------|
| **GN-01** | Every flow produces exactly one `.feature` file |
| **GN-02** | Step keywords match semantics: `Given` = precondition, `When` = command/event, `Then` = assertion |
| **GN-03** | Exact specification vocabulary preserved -- no renaming, no abbreviation |

### Generated Example

Given this flow with a crossing:

```moment
flow "order-placed"
  lane ordering "Ordering" [Core]
  lane fulfillment "Fulfillment" [Supporting]

  frame "Order submission"
    ordering: PlaceOrder
    ordering: OrderPlaced crosses-to fulfillment via CustomerSupplier
      contract
        orderId: UUID [required]
        items: OrderItem[] [required]

  frame "Fulfillment initiation"
    fulfillment: InitiateFulfillment
      triggered-by OrderPlaced
    fulfillment: FulfillmentInitiated
```

The generator produces:

```gherkin
Feature: order-placed

  Scenario: Order submission
    When OrderPlaced crosses from Ordering to Fulfillment
    Then OrderPlaced payload is valid
      | orderId | items |
      | UUID | OrderItem[] |
      | required | required |

  Scenario: Fulfillment initiation
```

### renderFeature() Pure Function

For testing or custom pipelines, use the pure `renderFeature` function directly:

```typescript
import { renderFeature } from '@mmmnt/generate';

const gherkinText = renderFeature(testSuiteDefinition);
// Returns a complete .feature file string
```

### DataTable Format

Contract fields are rendered as a three-row DataTable:

```gherkin
      | orderId | items | shippingAddress |     <-- field names
      | UUID | OrderItem[] | Address |          <-- field types
      | required | required | required |        <-- optionality
```

This format is parseable by `@cucumber/gherkin` (validated in tests).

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

### Generated Documents

| Document | File Path | Content |
|----------|-----------|---------|
| **Specification** | `specification.md` | Overview of all bounded contexts with aggregate, command, and event counts per context |
| **Architecture Palette** | `architecture-palette.md` | Context relationships and building block totals (aggregates, commands, events, value objects) |
| **Context Inventory** | `{context-name}/inventory.md` | Per-context detailed inventory: aggregates with their commands, events, and VOs; context-level commands, events, and VOs |

### Specification Document Example

```markdown
# Specification: ecommerce-example

## Bounded Contexts

### Ordering

- Classification: Core
- Aggregates: 1
- Commands: 1
- Events: 1

### Fulfillment

- Classification: Supporting
- Aggregates: 2
- Commands: 3
- Events: 4
```

### Context Inventory Example

```markdown
# Ordering Inventory

## Aggregates

### Order

**Commands:**

- PlaceOrder

**Events:**

- OrderPlaced

**Value Objects:**

- OrderItem
- Address

## Commands

No context-level commands defined.

## Events

No context-level events defined.

## Value Objects

No context-level value objects defined.
```

The generator de-duplicates: items already listed under an aggregate are not repeated in the context-level sections.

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

The `handle` method has the `(topology, ir) => void` signature to match `TopologyDerivedHook`. The `execute` method takes `(ir, topology)` and returns the `GenerationManifest`.

## Further Reading

- [[Pipeline]] -- how generation fits in the reactive pipeline
- [[@mmmnt/derive|@mmmnt-derive]] -- topology types consumed by generators
- [[@mmmnt/emit-ts|@mmmnt-emit-ts]] -- the parallel emission path
- [[The Moment DSL|The-Moment-DSL]] -- what the specification looks like

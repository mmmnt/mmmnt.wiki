# Pipeline

> The complete reactive pipeline from `.moment` files to all generated outputs, including hook wiring, determinism guarantees, and the file watcher integration.

---

## Pipeline Overview

The Moment pipeline is a four-stage transformation:

```
 .moment files (on disk)
      │
      │  FileWatcher (chokidar, debounced)
      ▼
 RegenerateOnMomentFileChanged
      │
      │  reads file, invokes parser
      ▼
 MomentParser (Langium)
      │
      │  AST --> astToIr()
      ▼
 IntermediateRepresentation
      │
      │  SchemaValidator.validate(ir)
      ▼
 DeriveOnSpecificationParsed (policy)
      │
      │  deriveTopology(ir)
      ▼
 TestSuiteTopology
      │
      ├──── hook ──────────────────── hook ──────┐
      ▼                                          ▼
 GenerateGherkinOnTopologyDerived    EmitTypeScriptOnTopologyDerived
      │                                          │
      ├── GherkinGenerator                       ├── TypeScriptEmitter
      │   --> .feature files                     │   --> .types.ts
      │                                          │   --> .aggregate.ts
      ├── SpecDocGenerator                       │   --> index.ts
      │   --> specification.md                   │
      │   --> architecture-palette.md            ├── TestScaffoldEmitter
      │   --> {context}/inventory.md             │   --> .spec.ts (flow)
      ▼                                          │   --> .spec.ts (aggregate)
 GenerationManifest                              ▼
                                            EmitTypeScriptResult
```

## Stage 1: File Watching and Parsing

### FileWatcher

The `FileWatcher` class uses chokidar to watch `.moment` and `.yaml` files with configurable debounce:

```typescript
import { FileWatcher } from '@mmmnt/core';

const watcher = new FileWatcher({
  config: {
    enabled: true,
    debounceMs: 300,
    paths: ['contexts/', 'flows/'],
  },
  rootDir: '/path/to/project',
  onFileChange: (filePath) => {
    console.log(`Changed: ${filePath}`);
    // Trigger regeneration
  },
});

watcher.start();
```

The watcher filters for `.moment`, `.yaml`, and `.yml` extensions. Changes are debounced -- multiple rapid edits consolidate into a single callback.

### RegenerateOnMomentFileChanged

This policy reads the changed file and re-parses it:

```typescript
import { RegenerateOnMomentFileChanged, MomentParser } from '@mmmnt/core';

const policy = new RegenerateOnMomentFileChanged(new MomentParser());
const result = await policy.onFileChanged('contexts/ordering.moment');

if (result.parseResult.success) {
  // Proceed with derivation
  const ir = result.parseResult.ir;
}
```

### MomentParser

The parser is Langium-native. It takes a `.moment` string, produces a Langium AST, runs all validation checks, and transforms the AST into an IR:

```typescript
import { MomentParser } from '@mmmnt/core';

const parser = new MomentParser();
const result = await parser.parseContent(`
  context "Ordering" [Core]
    aggregate "Order"
      identity orderId: UUID
      command PlaceOrder
        input customerId: UUID
        emits OrderPlaced
      event OrderPlaced
        orderId: UUID
        customerId: UUID
`);

if (result.success) {
  console.log(result.ir.contexts[0].name); // "Ordering"
}
```

## Stage 2: Validation

Two layers of validation run before derivation:

### Langium Validators (MomentValidator)

These run during parsing on the AST nodes. They enforce structural rules within and across files:

| Rule | What it checks |
|------|---------------|
| SP-01 | Lane labels match declared context names |
| SP-02 | Crossing events exist in target context |
| SP-03 | Crossing contracts have at least one field |
| V1 | Node names resolve to declared building blocks |
| V2 | `crosses-to` must not target a `branch-lane` |
| V5 | `triggered-by` references a node from a prior frame |
| V6 | `returns-to` references an existing prior frame label |
| V7 | Optional nodes must not have `crosses-to` |
| V8 | Terminal node must be last in its block |
| V9 | `crosses-to` only valid on event nodes |
| V10 | Frames must have at least one node or when block |
| V11 | Multiplicity only valid on event nodes |
| V13 | Lane ID must match a declared lane |
| V14 | Partnership crossings should have bidirectional obligations (warning) |
| V16 | Branch-lanes should be referenced in when blocks (warning) |
| V17 | More than one `returns-to` in a flow (warning) |

### SchemaValidator

Post-parsing IR-level validation:

| Rule | What it checks |
|------|---------------|
| SP-01 | Crossing connections reference known context IDs |
| SP-02 | Crossing events exist in target context |
| SP-03 | Crossing contracts are non-empty |
| SP-04 | `returns-to` targets a prior frame (by index) |

## Stage 3: Derivation

The `deriveTopology` function transforms an IR into a `TestSuiteTopology`:

```typescript
import { deriveTopology } from '@mmmnt/derive';

const topology = deriveTopology(ir, '2025-01-15T00:00:00Z');

// topology.suites -- one TestSuiteDefinition per flow
// topology.metadata.sourceIrHash -- SHA-256 of the IR
// topology.metadata.derivedAt -- the timestamp you passed
```

### Derivation Rules

| Rule | Input | Output | Invariant |
|------|-------|--------|-----------|
| DV-01 | Each flow | One `TestSuiteDefinition` | 1:1 mapping, flow to suite |
| DV-02 | Each crossing | At least one `AssertionPoint` | Every boundary gets an assertion |
| DV-03 | Frame sequence | `TestCaseDefinition` ordering | Frame order preserved |
| DV-04 | Schema contract fields | `FieldConstraint` entries | Every contract field becomes a constraint |

Branch frames produce **multiple** `TestCaseDefinition` entries -- one per `when` block, each with a `variant` property.

## Stage 4: Generation and Emission

### Hook Wiring (Design Principle #2)

The application layer wires the derivation policy to both downstream policies:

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

// This single call triggers the entire pipeline:
// 1. deriveTopology(ir) --> TestSuiteTopology
// 2. Promise.all([generatePolicy.handle(...), emitPolicy.handle(...)])
const topology = await derivePolicy.execute(ir);
```

Both hooks fire **in parallel** via `Promise.all`. Neither downstream policy imports the other. They are independent bounded contexts wired by the application layer.

### Why parallel?

Generation and emission have no data dependency on each other. Running them in parallel means the pipeline completes as fast as the slowest generator, not the sum of both.

### GherkinGenerator Output

```
features/
  order-to-shipment.feature      # One per flow
```

### SpecDocGenerator Output

```
specification.md                 # All contexts overview
architecture-palette.md          # Relationships + building block summary
{context-name}/inventory.md      # Per-context detailed inventory
```

### TypeScriptEmitter Output

```
src/
  {context-name}/
    {aggregate-name}.types.ts     # VO, command, event interfaces
    {aggregate-name}.aggregate.ts # Aggregate root interface
    index.ts                      # Re-exports
```

### TestScaffoldEmitter Output

```
__tests__/
  flows/
    {flow-name}.spec.ts           # Per-flow integration scaffolds
  {context-name}/
    {aggregate-name}.spec.ts      # Per-aggregate unit scaffolds
```

## Design Principle #2: Dual Format, Always Both

Every temporal flow produces **both**:
- A `.feature` file (from `@mmmnt/generate`)
- A `.spec.ts` file (from `@mmmnt/emit-ts`)

Never one without the other. This is enforced by the M3 gate integration test. If a flow exists, both output files must exist.

**Why?** Gherkin scenarios and TypeScript tests validate the same crossing contracts from different angles. Gherkin is human-readable and reviewer-friendly. TypeScript scaffolds are developer-friendly and IDE-integrated. Divergence between them is a bug.

## Determinism Guarantees

The entire pipeline is deterministic:

1. **Parser** -- Langium parsing is deterministic for the same input string
2. **IR construction** -- `astToIr` is a pure transformation
3. **Derivation** -- `deriveTopology(ir, derivedAt)` is pure when `derivedAt` is provided. The `sourceIrHash` is a SHA-256 of the JSON-serialized IR.
4. **Generation** -- All generators and emitters are pure transformations with no randomness
5. **File naming** -- Uses deterministic `toKebabCase` and `safePathSegment` functions

Same `.moment` input always produces identical output files. This means generated files can be committed to version control and diffed meaningfully.

## Further Reading

- [[Architecture Overview|Architecture-Overview]] -- bounded context map and dependency rules
- [[@mmmnt/derive|@mmmnt-derive]] -- derivation engine internals
- [[@mmmnt/generate|@mmmnt-generate]] -- Gherkin and spec doc generation
- [[@mmmnt/emit-ts|@mmmnt-emit-ts]] -- TypeScript emission and test scaffolds

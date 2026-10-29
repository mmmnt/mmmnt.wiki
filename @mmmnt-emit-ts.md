# @mmmnt/emit-ts

> Emits TypeScript type definitions, aggregate interfaces, read-model types, barrel files, and test scaffolds from the IR and TestSuiteTopology.

**Package path:** `packages/emit-ts`
**Version:** 0.6.0 (all `@mmmnt/*` packages are published to npm as one fixed version group)
**Depends on:** `@mmmnt/core`, `@mmmnt/derive`

---

## Responsibilities

`@mmmnt/emit-ts` owns all TypeScript output:

1. **TypeScriptEmitter** -- IR --> `.types.ts`, `.aggregate.ts`, `read-model.types.ts`, `index.ts`
2. **TestScaffoldEmitter** -- IR + topology --> `.spec.ts` files (flow + aggregate scaffolds)
3. **Policy** -- `EmitTypeScriptOnTopologyDerived` wires both emitters as a `TopologyDerivedHook`

## Exports

```typescript
// Types
export type {
  GenerationScope,
  GenerationResult,
  TypeScriptConvention,
  TestScaffoldResult,
} from './types/index.js';

// Emitters
export { TypeScriptEmitter } from './services/typescript-emitter.js';
export type { EmitOptions, TypeScriptEmitterOutput } from './services/typescript-emitter.js';
export { TestScaffoldEmitter } from './services/test-scaffold-emitter.js';
export type { TestScaffoldEmitterOutput } from './services/test-scaffold-emitter.js';

// Policy
export { EmitTypeScriptOnTopologyDerived } from './policies/emit-typescript-on-topology-derived.js';
export type { EmitTypeScriptResult } from './policies/emit-typescript-on-topology-derived.js';
```

---

## TypeScriptEmitter

Transforms IR contexts and aggregates into TypeScript interface files.

```typescript
import { TypeScriptEmitter } from '@mmmnt/emit-ts';

const emitter = new TypeScriptEmitter();
const output = emitter.emit(ir, { scope: { level: 'system' } });

for (const [path, content] of output.files) {
  console.log(`${path}:`);
  console.log(content);
}

console.log(`Files written: ${output.result.filesWritten.length}`);
```

### Emission Invariants

| Rule | Description |
|------|-------------|
| **TG-01** | Exact specification vocabulary in emitted types -- no renaming |
| **TG-02** | Deterministic: same IR always produces identical output |
| **TG-04** | All value object fields are `readonly` |
| **TG-05** | `dryRun: true` yields the same file list, flagged `dryRun` in the result. The emitter itself never writes to disk; the caller writes `output.files` |

### Output Structure

```
src/
  index.ts                                # Root barrel: re-exports every context index
  {context-name}/                         # kebab-case context name
    {aggregate-name}.types.ts             # VO, command, event interfaces
    {aggregate-name}.aggregate.ts         # Aggregate root interface
    read-model.types.ts                   # Context value objects, projections, queries (when declared)
    index.ts                              # Re-exports all types + aggregates, plus the context event union
```

The examples below are the real output of `moment emit-ts` on `fixtures/valid/unified/ordering.moment` (Order aggregate with `PlaceOrder` and `CancelOrder`).

### Generated .types.ts Example

```typescript
/**
 * Types for the Order aggregate.
 */

export interface OrderItem {
  readonly productId: string;
  readonly quantity: number;
  readonly unitPrice: Money;
}

export interface PlaceOrder {
  readonly customerId: string;
  readonly items: readonly OrderItem[];
}

export interface CancelOrder {
  readonly orderId: string;
  readonly reason: string;
}

export interface OrderPlaced {
  readonly orderId: string;
  readonly customerId: string;
  readonly items: readonly OrderItem[];
  readonly placedAt: DateTime;
}

export interface OrderCancelled {
  readonly orderId: string;
  readonly reason: string;
  readonly cancelledAt: DateTime;
}
```

### Generated .aggregate.ts Example

```typescript
import type { CancelOrder, OrderCancelled, OrderItem, OrderPlaced, PlaceOrder } from './order.types.js';

/**
 * Aggregate root for Order.
 */
export interface OrderAggregate {
  readonly orderId: string;
  /**
   * Handle PlaceOrder.
   * @precondition Order has not already been placed
   * @emits OrderPlaced
   */
  placeOrder(command: PlaceOrder): OrderPlaced;
  /**
   * Handle CancelOrder.
   * @precondition Order must not have been shipped
   * @emits OrderCancelled
   */
  cancelOrder(command: CancelOrder): OrderCancelled;
}
```

The aggregate interface:
- Imports all referenced types from the `.types.ts` file (deduplicated and sorted)
- Exposes the identity field as `readonly`
- Has one method per command, taking the command type and returning the emitted event type (`void` when the command emits nothing)
- Documents each handler with `@precondition` and `@emits` JSDoc tags
- Method names use camelCase (first character lowercased from PascalCase command name)

### Generated index.ts Example

```typescript
export * from './order.types.js';
export * from './order.aggregate.js';

import type { OrderPlaced, OrderCancelled } from './order.types.js';

export type OrderingEvent = OrderCancelled | OrderPlaced;
```

### Generated read-model.types.ts Example

A context that declares value objects outside its aggregates, projections or queries (ADR-037) gets a `read-model.types.ts`: one interface per context value object and per projection (its `field` lines), and per query a `<Name>Query` interface of its inputs plus a `<Name>Result` type that is the union of what it `reads`. The context `index.ts` re-exports it with `export type * from './read-model.types.js';`. Output for the `Retrieval` context of `fixtures/valid/model-completeness/contexts/retrieval.moment`:

```typescript
/**
 * Read side of the Retrieval context.
 */

export interface TokenBudget {
  readonly tokens: number;
}

export interface TrajectoryResult {
  readonly entryId: string;
}

export interface QueryContextQuery {
  readonly query: string;
  readonly budget: TokenBudget;
}

export type QueryContextResult = TrajectoryResult;
```

Aggregate-scoped emission (`level: 'aggregate'`) does not emit the read side.

### Generation Scope

Control what gets emitted with `GenerationScope`:

```typescript
interface GenerationScope {
  readonly level: 'system' | 'context' | 'aggregate';
  readonly targets?: string[];
}

// Emit everything
emitter.emit(ir, { scope: { level: 'system' } });

// Emit only the Ordering context
emitter.emit(ir, { scope: { level: 'context', targets: ['Ordering'] } });

// Emit only the Order aggregate
emitter.emit(ir, { scope: { level: 'aggregate', targets: ['Order'] } });

// Dry run (no side effects, just compute)
emitter.emit(ir, { scope: { level: 'system' }, dryRun: true });
```

### Type Mapping

| DSL Type | TypeScript Type |
|----------|----------------|
| `string` | `string` |
| `number` | `number` |
| `boolean` | `boolean` |
| `UUID` | `string` |
| `DateTime` | `DateTime` (custom type name, passed through) |
| `Date` | `Date` |
| `Money` | `Money` (custom type name, passed through) |
| `int` | `number` |
| `float` | `number` |
| `decimal` | `number` |
| Custom (e.g., `OrderItem`) | PascalCase (e.g., `OrderItem`) |
| Array (e.g., `OrderItem[]`) | `readonly OrderItem[]` |

### Safety Functions

The emitter uses several safety functions to handle edge cases:

| Function | Purpose |
|----------|---------|
| `safePropertyKey(name)` | Wraps non-identifier property names in quotes |
| `safePathSegment(name)` | Sanitizes names for use in file paths |
| `sanitizeJsDoc(text)` | Escapes `*/` in JSDoc comments |
| `toPascalCase(name)` | Converts any string to PascalCase |
| `toKebabCase(name)` | Converts PascalCase to kebab-case for file names |

These are module-internal helpers, not package exports.

---

## TestScaffoldEmitter

Generates Vitest test scaffold files from IR and topology.

```typescript
import { TestScaffoldEmitter } from '@mmmnt/emit-ts';

const emitter = new TestScaffoldEmitter();
const output = emitter.emit(ir, topology);

for (const [path, content] of output.files) {
  console.log(`${path}:`);
  console.log(content);
}

console.log(`Spec files: ${output.result.specFilesWritten.length}`);
console.log(`Scenarios: ${output.result.scenariosGenerated}`);
```

### Output Structure

```
__tests__/
  flows/
    {flow-name}.spec.ts             # Per-flow integration scaffolds
  {context-name}/
    {aggregate-name}.spec.ts        # Per-aggregate unit scaffolds
```

### Generated Flow Spec Example

Output for the `order-placed` flow of `fixtures/valid/unified/ordering.moment`. Test cases without assertions (moments with no crossing) are not rendered:

```typescript
import { describe, it, expect } from 'vitest';

describe('order-placed', () => {
  describe('Order submission', () => {
    // Crossing: conn-0
    // Assertion type: payload
    // Expected fields:
    //   orderId: UUID (required)
    //   items: OrderItem[] (required)
    it.todo('should verify OrderPlaced crosses from ctx-Ordering to ctx-Fulfillment');
  });
});
```

Saga and policy-chain test cases from the topology render the same way, with a `beforeEach` setup comment, for example:

```typescript
  describe('policy RecallOnDecisionMade chains DecisionMade → StartRecall', () => {
    beforeEach(() => {
      // Setup: Retrieval.RecallOnDecisionMade — DecisionMade occurs → StartRecall must follow
    });

    // Crossing: policy-chain-RecallOnDecisionMade
    // Assertion type: policy-chain
    it.todo('should verify policy RecallOnDecisionMade chains DecisionMade → StartRecall');
  });
```

### Generated Aggregate Spec Example

```typescript
import { describe, it, expect } from 'vitest';

describe('Order', () => {
  it.todo('should handle PlaceOrder');

  it.todo('should handle CancelOrder');

  // TODO: implement invariant violation test
  it.todo('should enforce invariant: Order must contain at least one item');
});
```

### Scaffold Features

| Feature | Description |
|---------|-------------|
| **Flow scaffolds** | `describe` per flow, nested `describe` per test case (moment, branch variant, saga or policy chain), `it.todo` per assertion |
| **Setup steps** | `beforeEach` blocks with setup comments when preconditions exist |
| **Assertion details** | Comments with crossing ID, assertion type, expected fields |
| **Aggregate scaffolds** | `it.todo` per command handler, `it.todo` per invariant violation |
| **String safety** | `escapeStringLiteral` for test descriptions, `sanitizeComment` for inline comments |

### Invariant TG-03

Every flow whose suite carries at least one assertion produces a `.spec.ts` file; a suite whose test cases carry no assertions is skipped, because an all-empty spec file asserts nothing. This is the test scaffold counterpart of the Gherkin generator's GN-01 rule.

---

## EmitTypeScriptOnTopologyDerived Policy

This policy conforms to `TopologyDerivedHook` and invokes both emitters:

```typescript
import { EmitTypeScriptOnTopologyDerived } from '@mmmnt/emit-ts';

const policy = new EmitTypeScriptOnTopologyDerived();

// As a TopologyDerivedHook callback (void return):
policy.handle(topology, ir);

// As a direct call (returns EmitTypeScriptResult):
const result = policy.execute(ir, topology);
console.log(`Types: ${result.typeScriptOutput.result.filesWritten.length} files`);
console.log(`Scaffolds: ${result.scaffoldOutput.result.specFilesWritten.length} files`);
```

### EmitTypeScriptResult

```typescript
interface EmitTypeScriptResult {
  readonly typeScriptOutput: TypeScriptEmitterOutput;
  readonly scaffoldOutput: TestScaffoldEmitterOutput;
}
```

The policy always emits at `system` scope (all contexts, all aggregates). For scoped emission, use `TypeScriptEmitter` directly.

## Further Reading

- [[Pipeline]] -- how emission fits in the reactive pipeline
- [[@mmmnt/derive|@mmmnt-derive]] -- topology types consumed by emitters
- [[@mmmnt/generate|@mmmnt-generate]] -- the parallel generation path
- [[The Moment DSL|The-Moment-DSL]] -- the specification that drives emission

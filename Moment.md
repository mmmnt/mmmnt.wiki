# Moment -- Temporal DDD Modeling Toolkit

> Moment is a domain-specific language and toolchain that treats temporal flows between bounded contexts as first-class specification elements, generating typed TypeScript code, Gherkin scenarios, and specification documents from a single source of truth.

---

## The Problem

Modern event-driven systems break at bounded context boundaries -- the *moments* where events cross from one context to another. This is where schema drift occurs, where integration tests are missing, and where teams lose alignment.

Existing tools model the **spatial** structure well: aggregates, commands, events, value objects. But they treat temporal flows -- how events chain across contexts over time -- as an afterthought. A sequence diagram annotation. A comment in a wiki.

**Moment closes this gap.** It treats temporal flows as first-class specification elements with their own grammar, validation rules, and code generation -- not annotations on spatial models.

## What Moment Does

```
.moment files
     |
     v
  MomentParser (Langium)
     |
     v
  IntermediateRepresentation (IR)
     |
     v
  DerivationEngine
     |
     v
  TestSuiteTopology
     |
     +---> GherkinGenerator -------> .feature files
     |---> SpecificationDocumentGenerator -> specification.md
     |---> TypeScriptEmitter ------> .types.ts, .aggregate.ts, read-model.types.ts
     +---> TestScaffoldEmitter ----> .spec.ts test scaffolds
```

1. **Author** specifications in the `.moment` DSL -- spatial building blocks (contexts, aggregates, commands, events, projections, queries, policies, orchestrations, external systems) and temporal flows (moments, crossings, schema contracts)
2. **Parse** via a Langium-native parser into a validated Intermediate Representation (IR) -- one file, or a whole model directory merged into one project
3. **Derive** a TestSuiteTopology -- one test suite per flow, one test case per moment (one per branch variant), one assertion per crossing
4. **Generate** Gherkin `.feature` files and markdown specification documents
5. **Emit** TypeScript type definitions, aggregate interfaces, and test scaffolds

## Why?

| Without Moment | With Moment |
|---------------|-------------|
| Schema contracts live in Confluence or comments | Schema contracts are validated DSL constructs |
| Integration tests are hand-written and incomplete | Test scaffolds are derived from the specification |
| Temporal flows are informal sequence diagrams | Temporal flows have grammar, validation, and generation |
| Types drift from the specification | Types are generated deterministically |
| Feature files and TypeScript tests diverge | Both are always generated together (Design Principle #2) |

## The Moment DSL in Action

Here is a complete multi-context specification with a temporal flow that branches. The three files form one project (`moment parse model/` → `Parsed project successfully: 3 file(s), 2 context(s), 1 flow(s)`); the outputs below are what `moment generate model/` writes.

### Context files

```moment
context "Ordering" [Core]

  aggregate "Order"
    identity orderId: UUID

    command PlaceOrder
      input customerId: UUID, items: OrderItem[], shippingAddress: Address
      precondition orderNotPlaced: "Order has not already been placed"
      precondition itemsNotEmpty: "Order must contain at least one item"
      emits OrderPlaced

    event OrderPlaced
      orderId: UUID
      customerId: UUID
      items: OrderItem[]
      shippingAddress: Address
      placedAt: DateTime

  value-object OrderItem
    productId: UUID
    quantity: number
    unitPrice: Money

  value-object Address
    street: string
    city: string
    postalCode: string
    country: string

  invariant ORD-01 "Order must contain at least one item"
    scope Order
```

```moment
context "Fulfillment" [Supporting]

  aggregate "Inventory"
    identity warehouseId: UUID

    command CheckInventory
      input orderId: UUID, items: OrderItem[]
      emits InventoryReserved

    command CreateBackorder
      input orderId: UUID
      emits BackorderCreated

    event InventoryReserved
      warehouseId: UUID
      orderId: UUID
      itemId: UUID
      quantity: number
      reservedAt: DateTime

    event BackorderCreated
      orderId: UUID

  policy CheckInventoryOnOrderPlaced
    trigger OrderPlaced
    action "Check inventory for all order items"
    chains-to CheckInventory
```

### Flow file

```moment
flow "order-to-fulfillment"
  description "Order placement triggers inventory check with branching"

  lane ordering "Ordering" [Core]
  lane fulfillment "Fulfillment" [Supporting]
  branch-lane outOfStock "Out of Stock" [Terminal]

  moment "Order placement"
    ordering: PlaceOrder
    ordering: OrderPlaced crosses-to fulfillment via CustomerSupplier
      contract
        orderId: UUID [required]
        items: OrderItem[] [required]
        shippingAddress: Address [required]

  moment "Inventory check"
    fulfillment: CheckInventory
      triggered-by OrderPlaced
    fulfillment: InventoryReserved (× 3)

  moment "Inventory outcome" [branch]
    when available
      fulfillment: InventoryReserved
    when unavailable [outOfStock]
      outOfStock: CreateBackorder
      outOfStock: BackorderCreated [terminal]
```

### What the pipeline produces

**Gherkin** (`features/order-to-fulfillment.feature`):

```gherkin
@context:Ordering @classification:Core @context:Fulfillment @classification:Supporting
Feature: order-to-fulfillment
  Order placement triggers inventory check with branching

  Rule: Ordering [Core]

    Background:
      Given Order has not already been placed
      Given Order must contain at least one item

    @aggregate:Order @crossing @invariant:ORD-01
    Scenario: Order placement
      When Ordering performs PlaceOrder with customerId, items, shippingAddress
      Then OrderPlaced crosses to Fulfillment via CustomerSupplier
        | orderId | items | shippingAddress |
        | UUID | OrderItem[] | Address |

  Rule: Fulfillment [Supporting]

    @aggregate:Inventory @policy:CheckInventoryOnOrderPlaced
    Scenario: Inventory check
      Given OrderPlaced has occurred
      When Fulfillment performs CheckInventory with orderId, items
      Then Fulfillment emits InventoryReserved
        carrying warehouseId, orderId, itemId, quantity, reservedAt

    @aggregate:Inventory @alt-path
    Scenario: Inventory outcome [available]
      Then Fulfillment emits InventoryReserved
        carrying warehouseId, orderId, itemId, quantity, reservedAt

    @terminal @failure-path
    Scenario: Inventory outcome [unavailable]
      Given the inventory outcome is evaluated
      When the outcome is unavailable
      When Out of Stock performs CreateBackorder
      Then Out of Stock emits BackorderCreated (terminal)
      Then the flow terminates at BackorderCreated
```

**TypeScript types** (`src/ordering/order.types.ts`):

```typescript
/**
 * Types for the Order aggregate.
 */

export interface OrderItem {
  readonly productId: string;
  readonly quantity: number;
  readonly unitPrice: Money;
}

export interface Address {
  readonly street: string;
  readonly city: string;
  readonly postalCode: string;
  readonly country: string;
}

export interface PlaceOrder {
  readonly customerId: string;
  readonly items: readonly OrderItem[];
  readonly shippingAddress: Address;
}

export interface OrderPlaced {
  readonly orderId: string;
  readonly customerId: string;
  readonly items: readonly OrderItem[];
  readonly shippingAddress: Address;
  readonly placedAt: DateTime;
}
```

**Aggregate interface** (`src/ordering/order.aggregate.ts`):

```typescript
import type { Address, OrderItem, OrderPlaced, PlaceOrder } from './order.types.js';

/**
 * Aggregate root for Order.
 */
export interface OrderAggregate {
  readonly orderId: string;
  /**
   * Handle PlaceOrder.
   * @precondition Order has not already been placed
   * @precondition Order must contain at least one item
   * @emits OrderPlaced
   */
  placeOrder(command: PlaceOrder): OrderPlaced;
}
```

**Test scaffold** (`__tests__/flows/order-to-fulfillment.spec.ts`):

```typescript
import { describe, it, beforeEach, expect } from 'vitest';

describe('order-to-fulfillment', () => {
  describe('Order placement', () => {
    // Crossing: conn-0
    // Assertion type: payload
    // Expected fields:
    //   orderId: UUID (required)
    //   items: OrderItem[] (required)
    //   shippingAddress: Address (required)
    it.todo('should verify OrderPlaced crosses from ctx-Ordering to ctx-Fulfillment');
  });

  describe('policy CheckInventoryOnOrderPlaced chains OrderPlaced → CheckInventory', () => {
    beforeEach(() => {
      // Setup: Fulfillment.CheckInventoryOnOrderPlaced — OrderPlaced occurs → CheckInventory must follow
    });

    // Crossing: policy-chain-CheckInventoryOnOrderPlaced
    // Assertion type: policy-chain
    it.todo('should verify policy CheckInventoryOnOrderPlaced chains OrderPlaced → CheckInventory');
  });
});
```

## Design Principles

| # | Principle | Rationale |
|---|-----------|-----------|
| 1 | **Specification is the source of truth** | `.moment` files are authoritative. All generated artifacts are derivations. No hand-editing of generated files. |
| 2 | **Dual format, always both** | Every flow produces both a `.feature` file and a `.spec.ts` file. Never one without the other. Enforced by integration tests. |
| 3 | **Temporal flows are first-class** | Flows have their own grammar, validation rules, and generation. Not annotations on spatial models. |
| 4 | **Context crossings are the primary value** | The moments where events traverse boundaries are where integration breaks. Moment delivers the most value here. |
| 5 | **Schema contracts at boundaries** | Every crossing carries an explicit schema contract. Implicit crossings are validation errors. |
| 6 | **Emission is deterministic** | Same specification always produces identical output. `deriveTopology` accepts `derivedAt` for fully pure operation. |
| 7 | **Langium-native** | Parser and validator built on Langium 4.4. TypeScript-native. |
| 8 | **Open-source foundation** | All `@mmmnt` packages are FSL-1.1-Apache-2.0. No runtime dependency on any external service. |

## Packages

All ten packages are published to npm and released together under one version (0.6.0).

| Package | Description | Status |
|---------|-------------|--------|
| `@mmmnt/core` | Parser, IR, validators, project loader, manifest, Sift import | Published |
| `@mmmnt/derive` | `deriveTopology`: IR --> TestSuiteTopology; simulation scenarios | Published |
| `@mmmnt/generate` | GherkinGenerator + SpecificationDocumentGenerator, AsyncAPI, Cucumber JSON | Published |
| `@mmmnt/emit-ts` | TypeScriptEmitter + TestScaffoldEmitter | Published |
| `@mmmnt/harness` | Runtime test harness -- replay, contract assertions | Published |
| `@mmmnt/viz` | Visualization -- context maps, flow timelines | Published |
| `@mmmnt/sync` | Implementation feedback -- AST diff, proposals, `.domain/` logs | Published |
| `@mmmnt/schema` | Schema governance -- deprecation, lifecycle | Published |
| `@mmmnt/cli` | CLI orchestration (`moment`) | Published |
| `@mmmnt/mcp` | MCP server -- AI agent integration | Published |

## Input Paths

Moment supports two input paths that produce identical `.moment` output:

1. **Hand-authored `.moment` files** -- the primary open-source path
2. **Sift import** via `SiftSpecificationImporter` -- optional, imports from Complai Sift automated Event Storming output

No `@mmmnt` package has a runtime or build-time dependency on any external service.

## Further Reading

- [[The Moment DSL|The-Moment-DSL]] -- complete DSL reference
- [[Architecture Overview|Architecture-Overview]] -- bounded context map and data flow
- [[Pipeline]] -- reactive policy chain with hook wiring
- [[Package Reference|Package-Reference]] -- all packages with dependency graph
- [[Contributing]] -- setup, conventions, testing

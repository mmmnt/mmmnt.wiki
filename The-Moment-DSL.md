# The Moment DSL

> Complete reference for the Moment domain-specific language -- 21 constructs organized by spatial (context files) and temporal (flow files), with grammar rules, examples, and manifest configuration.

---

## Overview

A `.moment` file contains either a **context declaration** (spatial constructs) or a **flow declaration** (temporal constructs). Never both. The grammar is defined in Langium and supports full IDE tooling (syntax highlighting, validation, auto-complete) out of the box.

```
MomentFile = ContextDeclaration | FlowDeclaration
```

## File Organization

A typical project has this structure:

```
specs/
  contexts/
    ordering.moment           # Spatial: Ordering bounded context
    fulfillment.moment        # Spatial: Fulfillment bounded context
    shipping.moment           # Spatial: Shipping bounded context
  flows/
    order-to-shipment.moment  # Temporal: cross-context flow
    return-processing.moment  # Temporal: another flow
  moment.manifest.yaml        # Project manifest
```

---

## Part I: Spatial Constructs (Context Files)

Spatial constructs describe the building blocks within a bounded context: aggregates, commands, events, value objects, invariants, services, policies, sagas, and relationships.

### 1. `context`

Declares a bounded context. Every context file has exactly one.

```moment
context "Ordering" [Core]
```

| Element | Required | Description |
|---------|----------|-------------|
| `name` | Yes | Quoted string identifier |
| `classification` | No | One of: `Core`, `Supporting`, `Generic`, `Terminal` |

### 2. `aggregate`

An aggregate root within a context. Contains commands, events, value objects, and invariants.

```moment
  aggregate "Order"
    identity orderId: UUID

    command PlaceOrder
      ...
    event OrderPlaced
      ...
```

| Element | Required | Description |
|---------|----------|-------------|
| `name` | Yes | Quoted string identifier |
| `identity` | Yes | Identity field with name and type |

### 3. `command`

A command that an aggregate handles. Optionally has inputs, preconditions, and an emitted event.

```moment
    command PlaceOrder
      input customerId: UUID, items: OrderItem[]
      precondition orderNotPlaced: "Order has not already been placed"
      precondition itemsNotEmpty: "Order must contain at least one item"
      emits OrderPlaced
```

| Element | Required | Description |
|---------|----------|-------------|
| `name` | Yes | PascalCase identifier |
| `input` | No | Comma-separated list of `name: Type` pairs |
| `precondition` | No | Zero or more `id: "description"` pairs |
| `emits` | Yes | Name of the event this command produces |

### 4. `event`

A domain event with typed fields.

```moment
    event OrderPlaced
      orderId: UUID
      customerId: UUID
      items: OrderItem[]
      placedAt: DateTime
```

| Element | Required | Description |
|---------|----------|-------------|
| `name` | Yes | PascalCase identifier |
| `fields` | No | Zero or more `name: Type` field declarations |

### 5. `value-object`

An immutable value type. All fields are emitted as `readonly` in TypeScript.

```moment
  value-object OrderItem
    productId: UUID
    quantity: number
    unitPrice: Money
```

### 6. `invariant`

A business rule that must hold true.

```moment
  invariant ORD-01 "Order must contain at least one item"
    scope Order
```

| Element | Required | Description |
|---------|----------|-------------|
| `id` | Yes | Short identifier (e.g., `ORD-01`) |
| `description` | Yes | Quoted human-readable rule |
| `scope` | Yes | Aggregate or context the invariant applies to |

### 7. `service`

A domain service that consumes one type and produces another.

```moment
  service PriceCalculator
    consumes OrderItem
    produces OrderTotal
    description "Calculates total price including tax and discounts"
```

### 8. `policy`

A reactive policy triggered by an event, optionally chaining to a command.

```moment
  policy CheckInventoryOnOrderPlaced
    trigger OrderPlaced
    action "Check inventory for all order items"
    chains-to CheckInventory
```

| Element | Required | Description |
|---------|----------|-------------|
| `name` | Yes | PascalCase identifier |
| `trigger` | Yes | Event name or `"file-watcher"` |
| `action` | Yes | Quoted description of what the policy does |
| `chains-to` | No | Command name this policy invokes |

### 9. `saga`

A long-running process with states and compensation.

```moment
  saga OrderFulfillmentSaga
    trigger OrderPlaced
    states Initiated -> InventoryChecked -> Fulfilled
    compensation "Cancel fulfillment and release inventory"
    timeout "30m"
```

### 10. `relationship`

A context-to-context relationship (Context Map pattern).

```moment
  relationship Ordering -> Fulfillment
    type CustomerSupplier
    contract "OrderPlaced event schema"
```

**Supported relationship types:** `CustomerSupplier`, `Partnership`, `Conformist`, `AnticorruptionLayer`, `OpenHostService`, `PublishedLanguage`, `SeparateWays`, or any custom identifier.

---

## Part II: Temporal Constructs (Flow Files)

Temporal constructs describe how events chain across bounded contexts over time.

### 11. `flow`

The top-level temporal construct. A flow contains lanes and frames.

```moment
flow "order-to-shipment"
  description "Full order lifecycle through fulfillment to shipment"
```

### 12. `lane`

A swim lane representing a bounded context in the flow.

```moment
  lane ordering "Ordering" [Core]
  lane fulfillment "Fulfillment" [Supporting]
```

| Element | Required | Description |
|---------|----------|-------------|
| `id` | Yes | Short identifier used in node placements |
| `label` | Yes | Quoted context name (must match a declared context) |
| `classification` | No | One of: `Core`, `Supporting`, `Generic`, `Terminal` |

### 13. `branch-lane`

A lane that represents a terminal or alternative path. Used with `when` blocks.

```moment
  branch-lane outOfStock "Out of Stock" [Terminal]
```

### 14. `frame`

A temporal step in the flow. Contains node placements and/or when blocks.

```moment
  frame "Order placement"
    ordering: PlaceOrder
    ordering: OrderPlaced crosses-to fulfillment via CustomerSupplier
      contract
        orderId: UUID [required]
        items: OrderItem[] [required]
```

A frame can be marked as a branch point:

```moment
  frame "Inventory outcome" [branch]
    when available
      fulfillment: FulfillmentReady crosses-to shipping via Partnership
        contract
          orderId: UUID [required]
    when unavailable
      outOfStock: BackorderCreated [terminal]
```

### 15. `node` (Node Placement)

A node places a building block (command, event, policy, saga) into a lane within a frame.

```moment
    ordering: PlaceOrder
    ordering: OrderPlaced crosses-to fulfillment via CustomerSupplier
      contract ...
```

Syntax: `<laneId>: <nodeName> [modifiers] [crossing] [connections]`

### 16. `crossing` (`crosses-to`)

The core value proposition. Declares that an event crosses a bounded context boundary with an explicit schema contract.

```moment
    ordering: OrderPlaced crosses-to fulfillment via CustomerSupplier
      contract
        orderId: UUID [required]
        items: OrderItem[] [required]
        shippingAddress: Address [required]
```

| Element | Required | Description |
|---------|----------|-------------|
| `targetLaneId` | Yes | Lane identifier of the receiving context |
| `via` | Yes | Relationship type (`CustomerSupplier`, `Partnership`, etc.) |
| `contract` | Yes | One or more fields with type and optionality |

Each contract field:

| Element | Required | Description |
|---------|----------|-------------|
| `name` | Yes | Field name |
| `type` | Yes | Type reference (may include `[]` for arrays) |
| `[required]` | No | If present, field is required; otherwise optional |

### 17. `triggered-by`

Declares that a node is triggered by an event from a prior frame.

```moment
    fulfillment: CheckInventory
      triggered-by OrderPlaced
```

### 18. `triggers`

Declares that a node triggers another node in a later frame.

```moment
    ordering: OrderPlaced
      triggers CheckInventory
```

### 19. `returns-to`

Creates a backward reference to a prior frame (looping flows).

```moment
    fulfillment: RetryInventoryCheck
      returns-to "Inventory check"
```

### 20. `when` (Branch Block)

Conditional branching within a `[branch]` frame.

```moment
  frame "Inventory outcome" [branch]
    when available
      fulfillment: FulfillmentReady crosses-to shipping via Partnership
        contract
          orderId: UUID [required]
    when unavailable
      outOfStock: BackorderCreated [terminal]
```

### 21. Node Modifiers

#### `[optional]`

Marks a node as optional in the flow. Cannot have a `crosses-to` (validator rule V7).

```moment
    shipping: TrackingNumberAssigned [optional]
```

#### `[terminal]`

Marks a node as the terminal point of a branch. Must be the last node in its block (validator rule V8).

```moment
    outOfStock: BackorderCreated [terminal]
```

#### Multiplicity `(xN)`

Indicates an event may occur multiple times. Only valid on event nodes (validator rule V11).

```moment
    fulfillment: InventoryReserved (x3)
```

---

## Type System

The DSL supports these built-in types:

| Type | TypeScript Mapping | Description |
|------|--------------------|-------------|
| `string` | `string` | Text |
| `number` | `number` | Numeric |
| `boolean` | `boolean` | True/false |
| `UUID` | `string` | Universally unique identifier |
| `DateTime` | `Date` | Date and time |
| `Date` | `Date` | Date only |
| `Money` | `Money` | Monetary value (custom type) |
| `int` | `number` | Integer |
| `float` | `number` | Floating point |
| `decimal` | `number` | Decimal |
| Any identifier | PascalCase | Custom type (value object reference) |

Array types use the `[]` suffix: `OrderItem[]`, `string[]`.

---

## Complete Example

### Context file: `contexts/ordering.moment`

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
    state: string
    postalCode: string
    country: string

  invariant ORD-01 "Order must contain at least one item"
    scope Order

  invariant ORD-02 "Shipping address must be complete"
    scope Order
```

### Flow file: `flows/order-to-shipment.moment`

```moment
flow "order-to-shipment"
  description "Full order lifecycle -- placement through fulfillment to shipment"

  lane ordering "Ordering" [Core]
  lane fulfillment "Fulfillment" [Supporting]
  lane shipping "Shipping" [Supporting]
  branch-lane outOfStock "Out of Stock" [Terminal]

  frame "Order placement"
    ordering: PlaceOrder
    ordering: OrderPlaced crosses-to fulfillment via CustomerSupplier
      contract
        orderId: UUID [required]
        items: OrderItem[] [required]
        shippingAddress: Address [required]

  frame "Inventory check"
    fulfillment: CheckInventory
      triggered-by OrderPlaced
    fulfillment: InventoryReserved (xN)

  frame "Inventory check outcome" [branch]
    when available
      fulfillment: FulfillmentReady crosses-to shipping via Partnership
        contract
          orderId: UUID [required]
          reservedItems: ReservedItem[] [required]
    when unavailable
      outOfStock: BackorderCreated [terminal]

  frame "Shipment creation"
    shipping: CreateShipment
      triggered-by FulfillmentReady
    shipping: ShipmentCreated

  frame "Dispatch"
    shipping: DispatchShipment
    shipping: ShipmentDispatched
    shipping: TrackingNumberAssigned [optional]
```

---

## Manifest Configuration

The manifest file (`moment.manifest.yaml`) declares the project structure and generator configuration.

```yaml
name: "ecommerce-example"
version: "1.0.0"
description: "E-commerce order lifecycle specification"

contexts:
  - name: "Ordering"
    path: "contexts/ordering.moment"
  - name: "Fulfillment"
    path: "contexts/fulfillment.moment"
  - name: "Shipping"
    path: "contexts/shipping.moment"

flows:
  - name: "order-to-shipment"
    path: "flows/order-to-shipment.moment"

generators:
  - format: typescript
    outputDir: "generated/ts"
  - format: gherkin
    outputDir: "generated/features"
  - format: markdown
    outputDir: "generated/docs"

watch:
  enabled: true
  debounceMs: 300
  paths:
    - "contexts/"
    - "flows/"
```

### Manifest Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Project name |
| `version` | string | Yes | Semantic version |
| `description` | string | No | Project description |
| `contexts` | FileRef[] | Yes | Context `.moment` file references |
| `flows` | FileRef[] | Yes | Flow `.moment` file references |
| `generators` | GeneratorConfig[] | No | Output format configuration |
| `watch` | WatchConfiguration | No | File watcher settings |

**Generator formats:** `typescript`, `gherkin`, `markdown`

---

## Construct Summary Table

| # | Construct | File Type | Category | Description |
|---|-----------|-----------|----------|-------------|
| 1 | `context` | Context | Spatial | Bounded context declaration |
| 2 | `aggregate` | Context | Spatial | Aggregate root with identity |
| 3 | `command` | Context | Spatial | Command with inputs and preconditions |
| 4 | `event` | Context | Spatial | Domain event with fields |
| 5 | `value-object` | Context | Spatial | Immutable value type |
| 6 | `invariant` | Context | Spatial | Business rule constraint |
| 7 | `service` | Context | Spatial | Domain service |
| 8 | `policy` | Context | Spatial | Reactive policy with trigger/action |
| 9 | `saga` | Context | Spatial | Long-running process |
| 10 | `relationship` | Context | Spatial | Context-to-context mapping |
| 11 | `flow` | Flow | Temporal | Cross-context temporal flow |
| 12 | `lane` | Flow | Temporal | Swim lane for a context |
| 13 | `branch-lane` | Flow | Temporal | Terminal/alternative path lane |
| 14 | `frame` | Flow | Temporal | Temporal step in a flow |
| 15 | `node` | Flow | Temporal | Building block placement in a lane |
| 16 | `crossing` | Flow | Temporal | Context boundary crossing with contract |
| 17 | `triggered-by` | Flow | Temporal | Backward reference to prior event |
| 18 | `triggers` | Flow | Temporal | Forward reference to later node |
| 19 | `returns-to` | Flow | Temporal | Loop back to prior frame |
| 20 | `when` | Flow | Temporal | Conditional branch block |
| 21 | Modifiers | Flow | Temporal | `[optional]`, `[terminal]`, `(xN)` |

## Further Reading

- [[Moment]] -- product overview and design principles
- [[@mmmnt/core|@mmmnt-core]] -- parser internals and validation rules
- [[Pipeline]] -- how the DSL feeds the reactive pipeline

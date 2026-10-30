# The Moment DSL

> Complete reference for the Moment domain-specific language -- spatial constructs (contexts and their building blocks), external systems, and temporal constructs (flows), with grammar rules, examples, and manifest configuration. The grammar lives in `packages/core/src/grammar/moment.langium`.

---

## Overview

A `.moment` file contains any mix of **context declarations** (spatial constructs), **flow declarations** (temporal constructs), and **external system declarations** (ADR-027, ADR-037). The grammar is defined in Langium 4. The Moment VS Code extension (`packages/vscode`) provides syntax highlighting; validation runs through `moment parse`.

```
MomentFile = (ContextDeclaration | FlowDeclaration | ExternalDeclaration)+
```

Comments use `//` (single line) and `/* ... */` (multi-line).

Strings are double-quoted and may span lines. A backslash escapes the next character: `\"` for a double quote, `\\` for a backslash, and `\n`, `\t` and `\r` for a newline, tab and carriage return.

## File Organization

A project can keep everything in one file or split it across files. A directory of `.moment` files is loaded as **one merged project** by every read-only command, `serve --project`, and `reconcile` (ADR-038 project mode):

```
model/
  contexts/
    ordering.moment           # Spatial: Ordering context, PaymentGateway external
    fulfillment.moment        # Spatial: Fulfillment context
  flows/
    order-to-shipment.moment  # Temporal: cross-context flow
```

```bash
moment parse model/
# Parsed project successfully: 3 file(s), 2 context(s), 1 flow(s)
```

Every example on this page is an excerpt from this three-file project, or from the single file shown under [Other Constructs](#other-constructs), and parses with the 0.6.2 CLI.

---

## Part I: Spatial Constructs (Context Members)

Spatial constructs describe the building blocks of a bounded context: aggregates, commands, events, value objects, invariants, services, policies, orchestrations, relationships, and -- since ADR-037 -- projections, queries, context-level rules, context-level value objects, and glossary terms.

### 1. `context`

Declares a bounded context, optionally with a classification and a description.

```moment
context "Ordering" [Core]
  description "Takes and tracks customer orders"
```

| Element | Required | Description |
|---------|----------|-------------|
| `name` | Yes | Quoted string identifier |
| `classification` | No | One of: `Core`, `Supporting`, `Generic`, `Terminal`, `External` |
| `description` | No | Quoted description |

### 2. `aggregate`

An aggregate root within a context. Contains an identity, optional internal states, and then its commands, events, value objects, invariants, and annotations (see the [Complete Example](#complete-example)).

```moment
  aggregate "Order"
    identity orderId: UUID

    state initial Draft
    state Draft -> Placed on PlaceOrder
```

| Element | Required | Description |
|---------|----------|-------------|
| `name` | Yes | Quoted string identifier |
| `identity` | Yes | Identity field with name and type |
| `state` | No | Internal state (ADR-038): one `state initial <Name>`, then `state <From> -> <To> on <Command>` transitions, written right after the identity |

Palette rule V36 requires exactly one initial state, transitions on the aggregate's own commands, and every state reachable from the initial one.

### 3. `command`

A command that an aggregate handles. Optionally has inputs and preconditions; it always names the event it emits.

```moment
    command PlaceOrder
      input customerId: UUID, items: OrderItem[], shippingAddress: Address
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
      shippingAddress: Address
      placedAt: DateTime
```

| Element | Required | Description |
|---------|----------|-------------|
| `name` | Yes | PascalCase identifier |
| `fields` | No | Zero or more `name: Type` field declarations |

A field can be deprecated with a reason and a replacement field (validator rule V12 checks the replacement exists as a sibling):

```moment
      customerEmail: string [deprecated "renamed" -> "email"]
```

### 5. `value-object`

An immutable value type. Declared inside an aggregate or, since ADR-037, directly in the context. All fields are emitted as `readonly` in TypeScript.

```moment
    value-object OrderItem
      productId: UUID
      quantity: number
      unitPrice: Money
```

```moment
  value-object Address
    street: string
    city: string
    postalCode: string
    country: string
```

Completeness rule V25 reports a value object declared more than once in the same context.

### 6. `invariant`

A business rule that must hold true for an aggregate. Declared inside the aggregate.

```moment
    invariant ORD-01 "Order must contain at least one item"
      scope Order
```

| Element | Required | Description |
|---------|----------|-------------|
| `id` | Yes | Short identifier (e.g., `ORD-01`) |
| `description` | Yes | Quoted human-readable rule |
| `scope` | Yes | The aggregate the invariant applies to |

### 7. `rule` (context-level, ADR-037)

A business rule that belongs to the context rather than one aggregate. It names its enforcer: a service or query declared in the same context, or -- as a quoted string -- something outside the model.

```moment
  rule PricesComeFromCatalog "Unit prices are taken from the catalog at placement"
    enforced-by PriceCalculator

  rule CardDataNeverStored "Card numbers are never stored by Moment-modelled systems"
    enforced-by "the payment provider"
```

Completeness rule V24 reports a declared enforcer that is no service or query of the context.

### 8. `service`

A domain service that consumes one type and produces another.

```moment
  service PriceCalculator
    consumes OrderItem
    produces OrderTotal
    description "Calculates the order total including tax and discounts"
```

All four lines are required. Completeness rule V28 reports a `consumes` or `produces` name that is no declared event or value object.

### 9. `projection` (ADR-037)

A read model built from one or more events.

```moment
  projection OrderSummary
    sources OrderPlaced
    description "One row per placed order"
    field orderId: UUID
    field customerId: UUID
    field placedAt: DateTime
```

| Element | Required | Description |
|---------|----------|-------------|
| `name` | Yes | PascalCase identifier |
| `sources` | Yes | Comma-separated event names (V22: each must be a declared event) |
| `description` | No | Quoted description |
| `field` | No | Zero or more `field name: Type` lines |
| `gateway` | No | Zero or more gateways (see [`gateway`](#16-gateway-adr-038)) |

### 10. `query` (ADR-037)

A query that reads projections or value objects.

```moment
  query FindOrder
    reads OrderSummary
    input orderId: UUID
    description "Look up a placed order"
```

| Element | Required | Description |
|---------|----------|-------------|
| `name` | Yes | PascalCase identifier |
| `reads` | Yes | Comma-separated projection or value object names (V23) |
| `input` | No | Comma-separated `name: Type` pairs |
| `description` | No | Quoted description |

Projections and queries can be placed as nodes in a flow; derivation and simulation treat them as read steps, not domain events.

### 11. `term` (ADR-037)

A glossary term for the context. Terms fill the IR glossary and are rendered in the specification document.

```moment
  term "Order" "a customer's request to buy one or more items"
```

Completeness rule V26 reports a term defined more than once in a context.

### 12. `policy`

A reactive policy: when one domain event occurs, one command follows (ADR-038).

```moment
  policy StartFulfillmentOnOrderPlaced
    trigger OrderPlaced
    action "Start fulfilling the placed order"
    chains-to StartFulfillment
```

| Element | Required | Description |
|---------|----------|-------------|
| `name` | Yes | PascalCase identifier |
| `trigger` | Yes | A declared domain event (palette rule V30) |
| `action` | Yes | Quoted description of what the policy does |
| `chains-to` | Yes | A command of an aggregate or an orchestration (palette rule V29) |
| `gateway` | No | Zero or more gateways |

### 13. `orchestration` (alias `saga`)

The palette's Saga (ADR-038). An orchestration declares its own commands, is invoked by one of them, issues commands to aggregates and external systems, advances only on its own commands (each invoked by a relay policy on the previous step's event), and declares its compensation and timeout. `saga` is accepted as an alias for `orchestration`.

```moment
  orchestration FulfillmentProcess
    command StartFulfillment
      input orderId: UUID
    command CompleteFulfillment
    command CancelFulfillment
    invoked-by StartFulfillment
    issues CheckInventory, DispatchShipment, PaymentGateway.capture
    states Started -> Completed on CompleteFulfillment
    compensation on CancelFulfillment issues ReleaseInventory
    timeout fulfillmentTimeout
```

The step `Started -> Completed on CompleteFulfillment` is relayed by a policy that chains to the orchestration's own command:

```moment
  policy CompleteFulfillmentOnShipmentDispatched
    trigger ShipmentDispatched
    action "The shipment left the warehouse"
    chains-to CompleteFulfillment
```

An orchestration with nothing to undo and no timeout, written with the `saga` alias:

```moment
  saga Archiving
    command StartArchiving
    invoked-by StartArchiving
    issues ArchiveOrder
    states Archived
    compensation none
    timeout "none"
```

| Element | Required | Description |
|---------|----------|-------------|
| `command` | No | The orchestration's own commands (optional `input`, `precondition`, `emits`; V31 reports an `emits`, since an orchestration generates no domain event) |
| `invoked-by` | Yes | One of its own commands (V32) |
| `issues` | Yes | Aggregate commands, or `<External>.<operation>` for a declared external (V33) |
| `states` | Yes | Initial state, then `-> <State> [on <Command>]` steps; the command must be its own and relayed by a policy (V34) |
| `compensation` | Yes (one or more) | `compensation on <OwnCommand> issues <Command>, ...` or `compensation none` (V35) |
| `timeout` | Yes | An identifier, or `"none"` |
| `gateway` | No | Zero or more gateways |

### 14. `relationship`

A relationship between two contexts, or between a context and an external system (Context Map pattern).

```moment
  relationship Ordering -> Fulfillment
    type CustomerSupplier
    contract "OrderPlaced event schema"

  relationship Ordering -> PaymentGateway
    type Conformist
    contract "Payment provider API"
```

**Supported relationship types:** `CustomerSupplier`, `Partnership`, `Conformist`, `AnticorruptionLayer`, `OpenHostService`, `PublishedLanguage`, `SeparateWays`, or any custom identifier. Completeness rule V27 reports a relationship end that is no declared context or external.

### 15. `external` (ADR-037)

An external system: not modelled, but usable as a relationship end, as an `External` lane in a flow, and as the target of an orchestration's `issues <External>.<operation>`. Declared at the top level of a file, outside any context.

```moment
external PaymentGateway "Third-party card processor"
  gateway AuthorizePayment
    consumes OrderPlaced
    produces PaymentReference
    description "per order: the authorization reference"
```

### 16. `gateway` (ADR-038)

The palette's Gateway tab: declared under an external, a projection, a policy, or an orchestration. It names what it consumes and produces, with an optional description. Palette rule V37 reports a `consumes` or `produces` name that is no declared event or value object.

```moment
  gateway AuthorizePayment
    consumes OrderPlaced
    produces PaymentReference
    description "per order: the authorization reference"
```

### 17. Annotations

An annotation classifies the next declaration in a context or aggregate. Accepted names are `classification`, `retention`, and `encryption` (V18); a trailing annotation that classifies nothing is a warning (V19).

```moment
  @classification(PII)
  aggregate "Order"
    identity orderId: UUID
```

---

## Part II: Temporal Constructs (Flows)

Temporal constructs describe how events chain across bounded contexts over time.

### 18. `flow`

The top-level temporal construct. A flow contains lanes and moments.

```moment
flow "order-to-shipment"
  description "Order placement through inventory check to dispatch"
```

### 19. `lane`

A swim lane representing a bounded context -- or, with the `External` classification, a declared external system -- in the flow.

```moment
  lane ordering "Ordering" [Core]
  lane fulfillment "Fulfillment" [Supporting]
  lane payments "PaymentGateway" [External]
```

| Element | Required | Description |
|---------|----------|-------------|
| `id` | Yes | Short identifier used in node placements |
| `label` | Yes | Quoted context name (must match a declared context) or, for an `External` lane, a declared external (V27) |
| `classification` | No | One of: `Core`, `Supporting`, `Generic`, `Terminal`, `External` |

### 20. `branch-lane`

A lane for a terminal or alternative path, used with `when` blocks.

```moment
  branch-lane outOfStock "Out of Stock" [Terminal]
```

### 21. `moment`

A temporal step in the flow. Contains node placements and/or `when` blocks. (Earlier versions of the language called this construct `frame`; the keyword is now `moment`.)

```moment
  moment "Order placement"
    ordering: PlaceOrder
    ordering: OrderPlaced crosses-to fulfillment via CustomerSupplier
      contract
        orderId: UUID [required]
        items: OrderItem[] [required]
        shippingAddress: Address [required]
```

A moment can be marked as a branch point:

```moment
  moment "Inventory outcome" [branch]
    when available
      fulfillment: DispatchShipment
      fulfillment: ShipmentDispatched
    when unavailable [outOfStock]
      outOfStock: CreateBackorder
      outOfStock: BackorderCreated [terminal]
```

### 22. Node Placement

A node places a building block (command, event, policy, orchestration, projection, query) into a lane within a moment.

```moment
    ordering: FindOrder
    ordering: OrderSummary [optional]
```

Syntax: `<laneId>: <nodeName> [multiplicity] [modifier] [crossing] [connections]`

In project mode, every node must name a block of its lane's context, checked across files.

### 23. `crosses-to` (Context Crossing)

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
| `contract` | Yes | One or more fields with type and optionality (SP-03) |

Each contract field:

| Element | Required | Description |
|---------|----------|-------------|
| `name` | Yes | Field name |
| `type` | Yes | Type reference (may include `[]` for arrays) |
| `[required]` | No | If present, field is required; otherwise optional |

### 24. `triggered-by`

Declares that a node is triggered by an event from a prior moment.

```moment
    fulfillment: CheckInventory
      triggered-by OrderPlaced
```

### 25. `triggers`

Declares that a node triggers another node in a later moment.

```moment
    ordering: OrderPlaced (× retries)
      triggers RetryPayment
```

### 26. `returns-to`

Creates a backward reference to a prior moment (looping flows). Each `returns-to` loops from its own moment back to the one it names. Several branches of one moment can return to the same step. Two different loops that nest or cross are a warning (V17).

```moment
    ordering: PaymentRetried
      returns-to "Order placement"
```

### 27. `when` (Branch Block)

Conditional branching within a `[branch]` moment. An optional `[<laneId>]` after the condition routes the branch to a lane.

```moment
    when available
      fulfillment: DispatchShipment
      fulfillment: ShipmentDispatched
    when unavailable [outOfStock]
      outOfStock: CreateBackorder
      outOfStock: BackorderCreated [terminal]
```

### 28. Node Modifiers

#### `[optional]`

Marks a node as optional in the flow. Cannot have a `crosses-to` (validator rule V7).

```moment
    ordering: OrderSummary [optional]
```

#### `[terminal]`

Marks a node as the terminal point of a branch. Must be the last node in its block (validator rule V8).

```moment
      outOfStock: BackorderCreated [terminal]
```

#### Multiplicity `(× N)`

Indicates an event may occur multiple times. Written with the `×` sign and either a number or an identifier. Only valid on event nodes (validator rule V11).

```moment
    fulfillment: InventoryReserved (× 3)
```

With an identifier instead of a number:

```moment
    ordering: OrderPlaced (× retries)
```

---

## Validation

Parsing runs three layers of checks:

| Layer | Rules | Severity |
|-------|-------|----------|
| Structural (Langium validator) | SP-01..SP-03, V1..V20 (V3, V4, V15 not implemented) | Errors and warnings |
| Model completeness (ADR-037) | V22..V28 -- projection sources, query reads, rule enforcers, duplicate value objects and terms, relationship ends and External lanes, service inputs and outputs | Warnings on a single file; errors over a merged project |
| Palette conformance (ADR-038) | V29..V37 -- policy chains and triggers, orchestration commands, invocation, issues, steps and compensation, aggregate states, gateways | Warnings on a single file; errors over a merged project |

Because a single file cannot see its siblings, cross-file names are only advisories there. `moment parse <dir>` loads the directory as one project and fails on any file's error. See [[@mmmnt/core|@mmmnt-core]] for the full rule tables.

---

## Type System

Field types are a built-in name or any identifier, with an optional `[]` array suffix. The TypeScript emitter maps them as follows:

| Type | TypeScript Mapping | Description |
|------|--------------------|-------------|
| `string` | `string` | Text |
| `number` | `number` | Numeric |
| `boolean` | `boolean` | True/false |
| `UUID` | `string` | Universally unique identifier |
| `Date` | `Date` | Date |
| `DateTime` | `DateTime` | Date and time (emitted as a named type) |
| `Money` | `Money` | Monetary value (emitted as a named type) |
| `int`, `float`, `decimal` | `number` | Identifiers the emitter maps to `number` |
| Any other identifier | PascalCase | Custom type (value object reference) |

Array types use the `[]` suffix: `OrderItem[]`, `string[]`. Array fields are emitted as `readonly T[]`.

---

## Complete Example

### `model/contexts/ordering.moment`

```moment
external PaymentGateway "Third-party card processor"
  gateway AuthorizePayment
    consumes OrderPlaced
    produces PaymentReference
    description "per order: the authorization reference"

context "Ordering" [Core]
  description "Takes and tracks customer orders"

  aggregate "Order"
    identity orderId: UUID

    state initial Draft
    state Draft -> Placed on PlaceOrder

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

    invariant ORD-01 "Order must contain at least one item"
      scope Order

  value-object Address
    street: string
    city: string
    postalCode: string
    country: string

  value-object OrderTotal
    amount: Money

  value-object PaymentReference
    reference: string

  projection OrderSummary
    sources OrderPlaced
    description "One row per placed order"
    field orderId: UUID
    field customerId: UUID
    field placedAt: DateTime

  query FindOrder
    reads OrderSummary
    input orderId: UUID
    description "Look up a placed order"

  service PriceCalculator
    consumes OrderItem
    produces OrderTotal
    description "Calculates the order total including tax and discounts"

  rule PricesComeFromCatalog "Unit prices are taken from the catalog at placement"
    enforced-by PriceCalculator

  rule CardDataNeverStored "Card numbers are never stored by Moment-modelled systems"
    enforced-by "the payment provider"

  term "Order" "a customer's request to buy one or more items"

  relationship Ordering -> Fulfillment
    type CustomerSupplier
    contract "OrderPlaced event schema"

  relationship Ordering -> PaymentGateway
    type Conformist
    contract "Payment provider API"
```

### `model/contexts/fulfillment.moment`

```moment
context "Fulfillment" [Supporting]

  aggregate "Shipment"
    identity shipmentId: UUID

    state initial Pending
    state Pending -> Reserved on CheckInventory
    state Reserved -> Dispatched on DispatchShipment
    state Reserved -> Pending on ReleaseInventory

    command CheckInventory
      input orderId: UUID, items: OrderItem[]
      emits InventoryReserved

    command DispatchShipment
      input shipmentId: UUID
      emits ShipmentDispatched

    command ReleaseInventory
      input orderId: UUID
      emits InventoryReleased

    command CreateBackorder
      input orderId: UUID
      emits BackorderCreated

    event InventoryReserved
      orderId: UUID
      quantity: number

    event ShipmentDispatched
      shipmentId: UUID
      dispatchedAt: DateTime

    event InventoryReleased
      orderId: UUID

    event BackorderCreated
      orderId: UUID

  policy StartFulfillmentOnOrderPlaced
    trigger OrderPlaced
    action "Start fulfilling the placed order"
    chains-to StartFulfillment

  policy CompleteFulfillmentOnShipmentDispatched
    trigger ShipmentDispatched
    action "The shipment left the warehouse"
    chains-to CompleteFulfillment

  orchestration FulfillmentProcess
    command StartFulfillment
      input orderId: UUID
    command CompleteFulfillment
    command CancelFulfillment
    invoked-by StartFulfillment
    issues CheckInventory, DispatchShipment, PaymentGateway.capture
    states Started -> Completed on CompleteFulfillment
    compensation on CancelFulfillment issues ReleaseInventory
    timeout fulfillmentTimeout
```

### `model/flows/order-to-shipment.moment`

```moment
flow "order-to-shipment"
  description "Order placement through inventory check to dispatch"

  lane ordering "Ordering" [Core]
  lane fulfillment "Fulfillment" [Supporting]
  lane payments "PaymentGateway" [External]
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
      fulfillment: DispatchShipment
      fulfillment: ShipmentDispatched
    when unavailable [outOfStock]
      outOfStock: CreateBackorder
      outOfStock: BackorderCreated [terminal]

  moment "Order lookup"
    ordering: FindOrder
    ordering: OrderSummary [optional]
```

```bash
$ moment parse model/
Parsed project successfully: 3 file(s), 2 context(s), 1 flow(s)

$ moment derive model/
Derived topology: 1 suite(s), 10 case(s)
```

### Other Constructs

Annotations, deprecated fields, the `saga` alias, `triggers`, `returns-to`, and a named multiplicity, in one file:

```moment
context "Ordering" [Core]

  @classification(PII)
  aggregate "Order"
    identity orderId: UUID

    command PlaceOrder
      input customerId: UUID, email: string
      emits OrderPlaced

    command RetryPayment
      input orderId: UUID
      emits PaymentRetried

    command ArchiveOrder
      input orderId: UUID
      emits OrderArchived

    event OrderPlaced
      orderId: UUID
      customerEmail: string [deprecated "renamed" -> "email"]
      email: string

    event PaymentRetried
      orderId: UUID

    event OrderArchived
      orderId: UUID

  saga Archiving
    command StartArchiving
    invoked-by StartArchiving
    issues ArchiveOrder
    states Archived
    compensation none
    timeout "none"

flow "payment-retry"
  lane ordering "Ordering" [Core]

  moment "Order placement"
    ordering: PlaceOrder
    ordering: OrderPlaced (× retries)
      triggers RetryPayment

  moment "Payment retry"
    ordering: RetryPayment
    ordering: PaymentRetried
      returns-to "Order placement"
```

---

## Manifest Configuration

`moment init` creates a `.manifest.yaml` file at the project root. `moment parse`, `derive`, `generate`, `emit-ts`, and `simulate` add the contexts and flows they discover to it.

```yaml
name: my-domain
version: 0.0.0
contexts:
  - name: Ordering
    path: .moment/ordering.moment
  - name: Fulfillment
    path: .moment/ordering.moment
flows:
  - name: order-placed
    path: .moment/ordering.moment
generators:
  - format: typescript
    outputDir: src/generated
  - format: gherkin
    outputDir: tests/features
  - format: markdown
    outputDir: docs
watch:
  enabled: true
  debounceMs: 300
  paths:
    - .moment/contexts
    - .moment/flows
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

| # | Construct | Where | Category | Description |
|---|-----------|-------|----------|-------------|
| 1 | `context` | Top level | Spatial | Bounded context declaration |
| 2 | `aggregate` | Context | Spatial | Aggregate root with identity and optional internal states |
| 3 | `command` | Aggregate, orchestration | Spatial | Command with inputs and preconditions |
| 4 | `event` | Aggregate | Spatial | Domain event with fields |
| 5 | `value-object` | Aggregate, context | Spatial | Immutable value type |
| 6 | `invariant` | Aggregate | Spatial | Aggregate business rule |
| 7 | `rule` | Context | Spatial | Context-level rule with an enforcer |
| 8 | `service` | Context | Spatial | Domain service |
| 9 | `projection` | Context | Spatial | Read model built from events |
| 10 | `query` | Context | Spatial | Query over projections or value objects |
| 11 | `term` | Context | Spatial | Glossary term |
| 12 | `policy` | Context | Spatial | One event, one command |
| 13 | `orchestration` / `saga` | Context | Spatial | Long-running process with steps and compensation |
| 14 | `relationship` | Context | Spatial | Context-to-context or context-to-external mapping |
| 15 | `external` | Top level | Spatial | External system |
| 16 | `gateway` | External, projection, policy, orchestration | Spatial | Palette Gateway |
| 17 | `@annotation` | Context, aggregate | Spatial | Classification of the next declaration |
| 18 | `flow` | Top level | Temporal | Cross-context temporal flow |
| 19 | `lane` | Flow | Temporal | Swim lane for a context or external |
| 20 | `branch-lane` | Flow | Temporal | Terminal/alternative path lane |
| 21 | `moment` | Flow | Temporal | Temporal step in a flow |
| 22 | Node placement | Moment, `when` | Temporal | Building block placement in a lane |
| 23 | `crosses-to` | Node | Temporal | Context boundary crossing with contract |
| 24 | `triggered-by` | Node | Temporal | Backward reference to prior event |
| 25 | `triggers` | Node | Temporal | Forward reference to later node |
| 26 | `returns-to` | Node | Temporal | Loop back to prior moment |
| 27 | `when` | Moment | Temporal | Conditional branch block |
| 28 | Modifiers | Node | Temporal | `[optional]`, `[terminal]`, `(× N)` |

## Further Reading

- [[Moment]] -- product overview and design principles
- [[@mmmnt/core|@mmmnt-core]] -- parser internals and validation rules
- [[Pipeline]] -- how the DSL feeds the reactive pipeline

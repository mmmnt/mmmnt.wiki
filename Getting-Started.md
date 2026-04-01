# Getting Started with Moment

## Prerequisites

- **Node.js** 20 or 22
- **pnpm** (for monorepo development)
- **Git** (for version control and artifact storage)

## Installation

```bash
npm install -g @mmmnt/cli
```

Verify:

```bash
moment --help
# Usage: moment <command> [options]
# Commands: init, parse, watch, derive, generate, emit-ts, test, viz, simulate, sync, auth
```

## Quick Start

### 1. Initialize a Project

```bash
mkdir my-domain && cd my-domain
moment init --name my-domain
```

This creates:

```
.manifest.yaml          # Project configuration
.moment/
  contexts/             # Spatial spec files
  flows/                # Temporal spec files
```

### 2. Write Your First Specification

Create `.moment/ordering.moment`:

```moment
context "Ordering" [Core]

  aggregate "Order"
    identity orderId: UUID

    command PlaceOrder
      input customerId: UUID, items: OrderItem[]
      precondition orderNotPlaced: "Order has not already been placed"
      emits OrderPlaced

    event OrderPlaced
      orderId: UUID
      customerId: UUID
      items: OrderItem[]
      placedAt: DateTime

  value-object OrderItem
    productId: UUID
    quantity: number
    unitPrice: Money

  invariant ORD-01 "Order must contain at least one item"
    scope Order

context "Fulfillment" [Supporting]

  aggregate "FulfillmentRequest"
    identity fulfillmentId: UUID

    command InitiateFulfillment
      input orderId: UUID, items: OrderItem[]
      emits FulfillmentInitiated

    event FulfillmentInitiated
      fulfillmentId: UUID
      orderId: UUID
      initiatedAt: DateTime

  value-object OrderItem
    productId: UUID
    quantity: number
    unitPrice: Money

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

### 3. Parse and Validate

```bash
moment parse .moment/ordering.moment
# Parsed successfully: 2 context(s), 1 flow(s)
```

### 4. Generate All Artifacts

```bash
moment generate .moment/ordering.moment
# Generated: 1 .feature file(s), 3 .spec.ts file(s), 4 document(s)
```

### 5. Simulate the Flow

```bash
moment simulate .moment/ordering.moment --json
# Produces Facet-compatible scenario JSON with events, causation chains, and payloads
```

### 6. Check for Drift

```bash
moment sync status .moment/ordering.moment
# Drift detected: 6 drifted, 0 aligned
```

## Key Concepts

### Spatial vs. Temporal

| Spatial (what exists) | Temporal (what happens) |
|------------------------|-------------------------|
| `context` | `flow` |
| `aggregate` | `lane` |
| `command` | `moment` |
| `event` | `crosses-to` |
| `value-object` | `when` (branches) |
| `invariant` | `triggered-by` |

Both can coexist in a single `.moment` file.

### Context Crossings

When an event crosses a bounded context boundary:

```moment
ordering: OrderPlaced crosses-to fulfillment via CustomerSupplier
  contract
    orderId: UUID [required]
    items: OrderItem[] [required]
```

This generates TypeScript interfaces, test assertions, Gherkin scenarios, and simulation events — all from one declaration.

### Moments and Branches

A `moment` is a point in time when something happens:

```moment
moment "Intake validation outcome" [branch]
  when valid
    reception: RegisterPatientIntake
  when invalid
    intakeFailure: IntakeValidated [terminal]
```

Each branch produces a separate test case and simulation path.

## Next Steps

- **[[The Moment DSL|The-Moment-DSL]]** — Complete keyword and syntax reference
- **[[Technical Reference]]** — Architecture, IR types, CLI details
- **[[Why Moment]]** — Value proposition and Facet integration
- **[[Sample Files]]** — Minimal and complex examples

# Getting Started with Moment

## Prerequisites

- **Node.js** 22 or newer (Node 20 is no longer supported as of 0.6.0)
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
# Commands: init, parse, watch, derive, generate, emit-ts, test, simulate, viz, serve,
#   cucumber-json, lint, sync, schema, import, reconcile, status, auth, quorum
```

The packages are published to npm as `@mmmnt/*` and share one version; this guide matches 0.6.2.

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

`parse` also records the discovered contexts and flows in `.manifest.yaml`.

To validate every `.moment` file in a directory as one merged project (cross-file names are checked, and any file's error fails the project):

```bash
moment parse .moment/
# Parsed project successfully: 1 file(s), 2 context(s), 1 flow(s)
```

### 4. Generate All Artifacts

```bash
moment generate .moment/ordering.moment
# Generated: 1 .feature file(s), 3 .spec.ts file(s), 1 document(s)
# Wrote 12 file(s) to /path/to/my-domain
```

### 5. Simulate the Flow

```bash
moment simulate .moment/ordering.moment --json
# Produces Facet-compatible scenario JSON with events, causation chains, and payloads
```

### 6. Check for Drift

```bash
moment sync status .moment/ordering.moment
# No drift detected. 7 file(s) aligned.
```

When the implementation changes, `moment sync propose` records a proposal per drift in `.domain/`, and `moment sync accept` / `moment sync reject` decide them (see [[Technical Reference]]).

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
| `projection`, `query` | `[branch]` |
| `policy`, `orchestration` | `[optional]`, `[terminal]` |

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
  moment "Inventory outcome" [branch]
    when available
      fulfillment: DispatchShipment
      fulfillment: ShipmentDispatched
    when unavailable [outOfStock]
      outOfStock: CreateBackorder
      outOfStock: BackorderCreated [terminal]
```

Each branch produces a separate test case and simulation path.

## Next Steps

- **[[The Moment DSL|The-Moment-DSL]]** — Complete keyword and syntax reference
- **[[Technical Reference]]** — Architecture, IR types, CLI details
- **[[Why Moment]]** — Value proposition and Facet integration
- **[[Sample Files]]** — Minimal and complex examples

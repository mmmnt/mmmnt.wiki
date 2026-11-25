# Sample Files

Two models, with what the 0.15.0 CLI makes of them. The output below is real: each command was run, and only absolute paths are shortened.

- **The shop model**: the quick-start model from the README. Two contexts, one flow, one branch.
- **TicketWave**: the example ticketing platform in [`examples/ticketwave`](https://github.com/mmmnt/mmmnt/tree/main/examples/ticketwave). Seven contexts, sixteen aggregates, eight flows.

## The shop model

The model is on [[Getting Started|Getting-Started#quick-start]]. Save it as `model/shop.moment`.

```bash
moment parse model/
# Parsed project successfully: 1 file(s), 2 context(s), 1 flow(s)
moment derive model/
# Derived topology: 1 suite(s), 4 case(s)
moment generate model/shop.moment
# Generated: 1 .feature file(s), 3 .spec.ts file(s), 1 document(s)
# Wrote 12 file(s) to <current directory>
moment simulate model/shop.moment --all
# Generated 3 simulation scenario(s), 10 events
moment schema emit model/ --out-dir schemas
# Wrote 3 payload schema(s) to schemas
moment board model/ --out board
# note: context numbers follow the load order for Ordering, Fulfillment; list the contexts in manifest.yaml to fix them
# Board written to board: 11 file(s) and manifest.json (10 frame(s), 22 node(s))
```

### Gherkin: `features/n1-checkout.feature`

One scenario per moment, and one per branch arm. The crossing contract and the payload of each emitted event are tables: a row of field names, then a row of types. Before 0.15.0 the payload was a `carrying <field>, <field>` line, which the Cucumber parser refuses.

```gherkin
@context:Ordering @classification:Core @context:Fulfillment @classification:Supporting
Feature: N1 - Checkout

  Rule: Ordering [Core]

    Background:
      Given An order is placed once

    @aggregate:Order @crossing
    Scenario: The customer places an order
      When Ordering performs PlaceOrder with customerId, total
      Then OrderPlaced crosses to Fulfillment via CustomerSupplier
        | orderId | total |
        | UUID | number |

  Rule: Fulfillment [Supporting]

    @aggregate:Shipment @policy:ReserveStockWhenOrderPlaced @alt-path
    Scenario: Fulfillment reserves the stock [inStock]
      Given OrderPlaced has occurred
      When Fulfillment performs ReserveStock with orderId
      Then Fulfillment emits StockReserved
        | shipmentId | orderId |
        | UUID | UUID |

    @aggregate:Shipment @policy:ReserveStockWhenOrderPlaced @alt-path
    Scenario: Fulfillment reserves the stock [outOfStock]
      Given OrderPlaced has occurred
      When Fulfillment performs ReserveStock with orderId
      Then Fulfillment emits StockBackordered
        | shipmentId | orderId |
        | UUID | UUID |
```

### TypeScript: `src/fulfillment/shipment.types.ts` and `shipment.aggregate.ts`

`ReserveStock` has two outcomes chosen by state, so its handler returns a union.

```typescript
/**
 * Types for the Shipment aggregate.
 */

export interface ReserveStock {
  readonly orderId: string;
}

export interface StockReserved {
  readonly shipmentId: string;
  readonly orderId: string;
}

export interface StockBackordered {
  readonly shipmentId: string;
  readonly orderId: string;
}
```

```typescript
import type { ReserveStock, StockBackordered, StockReserved } from './shipment.types.js';

/**
 * Aggregate root for Shipment.
 */
export interface ShipmentAggregate {
  readonly shipmentId: string;
  /**
   * Handle ReserveStock.
   * @emits StockReserved
   * @emits StockBackordered
   * @outcome InStock: StockReserved
   * @outcome OutOfStock: StockBackordered
   */
  reserveStock(command: ReserveStock): StockReserved | StockBackordered;
}
```

### TypeScript: dates and money

The shop model has no dates. A one-aggregate model shows how `emit-ts` writes `Date`, `DateTime` and `Money`:

```moment
context "Billing" [Supporting]
  aggregate "Invoice"
    identity invoiceId: UUID
    command IssueInvoice
      input dueOn: Date, amount: Money
      emits InvoiceIssued
    event InvoiceIssued
      invoiceId: UUID
      dueOn: Date
      issuedAt: DateTime
      amount: Money
```

`moment emit-ts model/billing.moment --out ts` writes `ts/src/billing/invoice.types.ts`:

```typescript
/**
 * Types for the Invoice aggregate.
 */

export interface IssueInvoice {
  readonly dueOn: string;
  readonly amount: number;
}

export interface InvoiceIssued {
  readonly invoiceId: string;
  readonly dueOn: string;
  readonly issuedAt: string;
  readonly amount: number;
}
```

`Date` is a `string` holding an ISO 8601 date (`2026-11-24`), as `moment schema emit` records it. Before 0.15.0 it was the JavaScript `Date` type, so code that passes a `Date` object into such a field must now pass the string. `DateTime` is a `string` and `Money` a `number`. The emitted files type-check under `tsc --strict`.

### Test scaffold: `__tests__/flows/n1-checkout.spec.ts`

One stub per assertion point: the crossing, with its contract fields, and the policy chain.

```typescript
import { describe, it, beforeEach, expect } from 'vitest';

describe('N1 - Checkout', () => {
  describe('The customer places an order', () => {
    // Crossing: conn-0
    // Assertion type: payload
    // Expected fields:
    //   orderId: UUID (required)
    //   total: number (required)
    it.todo('should verify OrderPlaced crosses from ctx-Ordering to ctx-Fulfillment');
  });

  describe('policy ReserveStockWhenOrderPlaced chains OrderPlaced → ReserveStock', () => {
    beforeEach(() => {
      // Setup: Fulfillment.ReserveStockWhenOrderPlaced — OrderPlaced occurs → ReserveStock must follow
    });

    // Crossing: policy-chain-ReserveStockWhenOrderPlaced
    // Assertion type: policy-chain
    it.todo('should verify policy ReserveStockWhenOrderPlaced chains OrderPlaced → ReserveStock');
  });
});
```

### JSON Schema: `schemas/OrderPlaced.schema.json`

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "OrderPlaced",
  "type": "object",
  "additionalProperties": false,
  "required": ["orderId", "customerId", "total"],
  "properties": {
    "orderId": { "type": "string", "format": "uuid" },
    "customerId": { "type": "string", "format": "uuid" },
    "total": { "type": "number" }
  }
}
```

(The file itself puts each item on its own line.)

### A scenario: the `outOfStock` variant

From `moment simulate model/shop.moment --all --json`, trimmed to the fields shown. With `--out-dir`, this scenario is the file `scenario-n1-checkout-1.json`; its `scenarioId` keeps the flow name. Each event cites its cause. The events inside the selected arm carry the arm in `$branch`, and the command carries the state that chose its outcome.

```json
{
  "scenarioId": "scenario-flow-N1 - Checkout-1",
  "kind": "variant",
  "scenarioLabel": "Variant: N1 - Checkout [outOfStock]",
  "activeBranches": [
    { "momentName": "Fulfillment reserves the stock", "condition": "outOfStock", "routeChosen": "outOfStock" }
  ],
  "events": [
    { "eventType": "SimProcess.PlaceOrder", "causationEventIds": [],
      "payload": { "processName": "PlaceOrder", "customerId": "bc8bd1fc-a683-8f0e-bc3e-25bd4af85575", "total": 0 } },
    { "eventType": "OrderPlaced", "causationEventIds": ["evt-001"],
      "payload": { "orderId": "719e47be-a901-8886-a740-bda8a07e3e19",
                   "customerId": "bc8bd1fc-a683-8f0e-bc3e-25bd4af85575", "total": 0 } },
    { "eventType": "SimProcess.ReserveStock", "causationEventIds": ["evt-002"],
      "payload": { "processName": "ReserveStock", "orderId": "719e47be-a901-8886-a740-bda8a07e3e19",
                   "$branch": "outOfStock", "outcome": "outOfStock", "whenState": "OutOfStock" } },
    { "eventType": "StockBackordered", "causationEventIds": ["evt-003"],
      "payload": { "shipmentId": "a4107cb7-a705-8a26-95d6-997fb20123af",
                   "orderId": "719e47be-a901-8886-a740-bda8a07e3e19",
                   "$branch": "outOfStock", "outcome": "outOfStock" } }
  ]
}
```

Each payload also carries the node's `nodeId`, left out here. A `UUID` sample is a valid version 8 UUID made from the SHA-256 of the field name, so `orderId` has the same value in every event and on every run. Before 0.15.0 it was `orderId-001`.

### The board

`board/` holds `board.svg` and one SVG per frame: `legend`, `grammar`, `context-map`, `context-C1` (Ordering), `aggregate-Order`, `context-C2` (Fulfillment), `aggregate-Shipment`, `policies`, `invariant-coverage` and `thread-N1`, plus `manifest.json`.

## TicketWave

[`examples/ticketwave/spec/ticketwave.moment`](https://github.com/mmmnt/mmmnt/blob/main/examples/ticketwave/spec/ticketwave.moment) is one file of 1,473 lines. Its board is [in Miro](https://miro.com/app/board/uXjVEKasFkQ=/), and [Facet](https://facet.mmmnt.dev) loads its scenarios.

| Context | Classification | Aggregates | Orchestrations |
| --- | --- | --- | --- |
| Catalog | Core | Event, Venue, Artist | |
| Inventory | Core | TicketPool, SeatHold | SeatHoldLifecycle |
| Checkout | Core | Cart, Payment | |
| Presale | Supporting | PresaleWindow, AccessCode, Waitlist | |
| Delivery | Supporting | DigitalTicket, TicketTransfer | TransferLifecycle |
| AntiFraud | Generic | RiskAssessment, VelocityTracker | |
| Notifications | Generic | NotificationDispatch, CommunicationPreference | |

The eight flows and the scenarios `moment simulate --all` derives for each:

| Flow | happy | variant | failure | negative | timeout | Total |
| --- | --- | --- | --- | --- | --- | --- |
| N1 - General admission purchase | 1 | | 3 | 13 | 1 | 18 |
| N2 - Presale access | 1 | 1 | 4 | 13 | | 19 |
| N3 - Ticket transfer | 1 | | 2 | 9 | 1 | 13 |
| N4 - Event cancellation | 1 | | 1 | 4 | | 6 |
| N5 - Seat request | 1 | 1 | | 3 | | 5 |
| N6 - Payment settlement | 1 | 1 | | 4 | | 6 |
| N7 - Hold release | 1 | | | 1 | | 2 |
| N8 - Waitlist offer | 1 | 1 | | 1 | | 3 |
| **All** | 8 | 4 | 10 | 48 | 2 | **72** |

Run from a clone of the repository:

```bash
moment parse examples/ticketwave/spec/
# Parsed project successfully: 1 file(s), 7 context(s), 8 flow(s)

moment derive examples/ticketwave/spec/
# Derived topology: 8 suite(s), 92 case(s)

moment test examples/ticketwave/spec/
# Tests: 92 total, 92 passed, 0 failed, 0 skipped (8 suite(s))

moment generate examples/ticketwave/spec/ --out out
# Generated: 8 .feature file(s), 21 .spec.ts file(s), 1 document(s)
# Wrote 70 file(s) to out

moment simulate examples/ticketwave/spec/
# Generated 8 simulation scenario(s), 111 events

moment simulate examples/ticketwave/spec/ --all --out-dir facet
# Wrote 8 topology file(s), 72 scenario file(s), 5 artifact(s), manifest.json to facet (733 total events)

moment schema emit examples/ticketwave/spec/ --out-dir schemas
# Wrote 59 payload schema(s) to schemas

moment board examples/ticketwave/spec/ --out board
# note: context numbers follow the load order for Catalog, Inventory, Checkout, Presale, Delivery, AntiFraud, Notifications; list the contexts in manifest.yaml to fix them
# Board written to board: 39 file(s) and manifest.json (38 frame(s), 509 node(s))
```

The 21 `.spec.ts` files are 16 aggregate scaffolds and 5 flow scaffolds; the three flows whose test cases have no assertion points get none. The 38 board frames are `legend`, `grammar`, `context-map`, `policies`, `invariant-coverage`, seven `context-C<n>`, sixteen `aggregate-<Name>`, two `services-C<n>` and eight `thread-N<n>`.

`parse` prints no warnings: since 0.15.0, PM-04 accepts a crossing event that its source context declares. The scenario files are named from the flow, as the topology files are: `scenario-n5-seat-request-0.json` for the N5 happy path, `scenario-n5-seat-request-neg-requesthold-ticketsavailable.json` for one of its negative scenarios.

The `simulate --all --out-dir` output is committed as [`examples/ticketwave/facet`](https://github.com/mmmnt/mmmnt/tree/main/examples/ticketwave/facet). A fresh run gives the same file list and the same `manifest.json`, and CI fails when they differ.

### One flow: N5 Seat request

A customer asks for seats. With seats in the pool they get a hold and a cart; with the tier sold out they join the waitlist, a normal outcome, not a failure.

```moment
flow "N5 - Seat request"
  lane inventory "Inventory" [Core]
  lane presale "Presale" [Supporting]
  lane checkout "Checkout" [Core]

  moment "Seat request"
    inventory: RequestHold
    inventory: SeatsHeld

  moment "Availability decision" [branch]
    when seats-available
      checkout: CreateCart
        triggered-by SeatsHeld
      checkout: CartCreated
    when sold-out
      presale: JoinWaitlist
      presale: WaitlistJoined [outcome]
```

| Scenario | Kind | Events |
| --- | --- | --- |
| Happy Path: N5 - Seat request | happy | 5 |
| Variant: N5 - Seat request [sold-out] | variant | 5 |
| Failure: Requested quantity must be available in the pool not met | negative | 2 |
| Failure: Customer must not exceed maximum concurrent holds not met | negative | 2 |
| Failure: Customer must not already be on the waitlist for this tier not met | negative | 5 |

The three negative scenarios come from the preconditions of `RequestHold` and `JoinWaitlist`. [Thread N5 on the board](https://miro.com/app/board/uXjVEKasFkQ=/?moveToWidget=3458764691498020020) shows the two moments, both arms and the three refusals.

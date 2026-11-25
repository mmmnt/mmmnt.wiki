# The Moment DSL

This page describes the Moment language as of 0.15.0, construct by construct. The grammar source is [`packages/core/src/grammar/moment.langium`](https://github.com/mmmnt/mmmnt/blob/main/packages/core/src/grammar/moment.langium). The rule tables and the IR types are on the [[@mmmnt/core|@mmmnt-core]] page, which is generated from the package README.

Every snippet on this page parses with `moment parse` from the 0.15.0 CLI. A snippet that starts with `context`, `flow` or `external` is a whole file. A snippet that starts indented is a fragment of a context; it parses when placed inside one.

## Contents

- [Files and projects](#files-and-projects)
- [Contexts and their building blocks](#contexts-and-their-building-blocks)
- [Field types](#field-types)
- [Commands that record several events](#commands-that-record-several-events)
- [Policy conditions](#policy-conditions)
- [Flows](#flows)
- [Names and keywords](#names-and-keywords)
- [What changed since 0.6](#what-changed-since-06)
- [Validation](#validation)
- [The manifest](#the-manifest)
- [A complete example](#a-complete-example)

## Files and projects

A `.moment` file holds any mix of contexts, flows and external systems:

```
MomentFile = (Context | Flow | External)+
```

Comments are `// line` and `/* block */`. Strings are double-quoted and may span lines. A backslash escapes the next character: `\"` for a double quote, `\\` for a backslash, and `\n`, `\t` and `\r` for a newline, a tab and a carriage return. Parsed strings reach the IR unquoted and unescaped.

A model can be one file or a directory. A directory is loaded as one project: every `.moment` file beneath it, in sorted path order, merged into one IR. Names resolve across files.

```
model/
  contexts/
    ordering.moment
    fulfillment.moment
  flows/
    n1-checkout.moment
```

```bash
moment parse model/
# Parsed project successfully: 3 file(s), 2 context(s), 1 flow(s)
```

The model-level rules are warnings when one file is parsed alone, because a missing name may be in another file. Over a project they are errors. See [Validation](#validation).

## Contexts and their building blocks

### `context`

A bounded context, with an optional classification and description.

```moment
context "Ordering" [Core]
  description "Takes and tracks customer orders"
```

The classification is one of `Core`, `Supporting`, `Generic`, `Terminal` or `External`.

### `aggregate`

An aggregate root. It has an identity, optional states, then its commands, events, value objects, invariants and annotations.

```moment
  aggregate "Order"
    identity orderId: UUID
    state initial Draft
    state Draft -> Placed on PlaceOrder
    command PlaceOrder
      input customerId: UUID, total: Money
      emits OrderPlaced
    event OrderPlaced
      orderId: UUID
      total: Money
```

States come right after the identity: one `state initial <Name>`, then `state <From> -> <To> on <Command>` transitions. Rule V36 requires exactly one initial state, transitions on the aggregate's own commands, and every state reachable from the initial one.

### `command`

A command an aggregate or an orchestration handles. It has optional `input` fields, optional `causes`, preconditions, and an `emits` clause. The clause is optional in an orchestration.

```moment
  aggregate "Order"
    identity orderId: UUID
    command PlaceOrder
      input customerId: UUID, total: Money
      precondition notYetPlaced: "An order is placed once"
      precondition hasItems: "An order has at least one item"
      emits OrderPlaced
    event OrderPlaced
      orderId: UUID
```

A precondition is `precondition <name>: "<text>"`. Each one becomes a derived negative scenario: the command is refused and the flow stops. A command can record more than one event; see [Commands that record several events](#commands-that-record-several-events).

### Causes

A command issued for different reasons names its causes. A precondition that belongs to one cause says so. A precondition with no `cause` applies to every cause (ADR-040).

```moment
  aggregate "Booking"
    identity bookingId: UUID
    command CancelBooking
      causes CustomerRequest, OrganiserCancellation
      precondition withinRefundWindow cause CustomerRequest: "The owner cancels 24 hours ahead"
      emits BookingCancelled
    event BookingCancelled
      bookingId: UUID
```

A flow that places a command with cause-scoped preconditions names the cause it places (V42). See [Placements](#placements).

### `event`

A domain event and its fields. An event belongs to one owner, an aggregate or an orchestration (V40).

```moment
  aggregate "Order"
    identity orderId: UUID
    event OrderPlaced
      orderId: UUID
      customerId: UUID
      placedAt: DateTime
      customerEmail: string [deprecated "renamed" -> "email"]
      email: string
```

A field marked `[deprecated "<reason>" -> "<replacement>"]` names a sibling field that replaces it (V12). Field types are described under [Field types](#field-types).

### `value-object`

A value type, declared in a context or in an aggregate. It has fields, or it is a scalar (`value-object Name: T`), or it is a tagged union. See [Field types](#field-types).

```moment
  value-object Address
    street: string
    city: string
    postalCode: string
```

A value object is declared at most once per context (V25).

### `invariant`

A rule that must hold for an aggregate.

```moment
  aggregate "Order"
    identity orderId: UUID
    invariant ORD-01 "An order has at least one item"
      scope Order
```

### `rule`

A rule of the context, with its enforcer: a service or query of the same context, or a quoted name for something outside the model (V24).

```moment
  rule OrdersAreImmutable "A placed order is never edited"
    enforced-by FindOrder

  rule CardDataStaysOutside "Card numbers never enter the system"
    enforced-by "the payment processor"
```

### `service`

A domain service. All four lines are required. `consumes` and `produces` name a declared event or value object (V28).

```moment
  service PriceCalculator
    consumes Address
    produces Quote
    description "Prices an order for an address"
```

### `projection`

A read model built from events. Each source is a declared event (V22).

```moment
  projection OrderSummary
    sources OrderPlaced
    description "One row per placed order"
    field orderId: UUID
    field total: Money
```

### `query`

A query over projections or value objects (V23).

```moment
  query FindOrder
    reads OrderSummary
    input orderId: UUID
    description "Look up an order by id"
```

A flow can place projections and queries. Derivation treats them as read steps, not domain events.

### `term`

A glossary term. Terms fill the IR glossary and appear in the specification document. A term is defined at most once per context (V26).

```moment
  term "Order" "A customer's request to buy items"
```

### `policy`

A reactive policy: one event in, one command out. The trigger is a declared domain event (V30). `chains-to` is a command of an aggregate or an orchestration (V29).

```moment
  policy ReserveStockWhenOrderPlaced
    trigger OrderPlaced
    action "Reserve stock for the order"
    chains-to ReserveStock
```

A policy can narrow the occurrences it reacts to; see [Policy conditions](#policy-conditions).

### `orchestration` (alias `saga`)

A long-running process. It declares its own commands and the events they emit, is invoked by one of its commands, issues commands to aggregates or externals, and declares its states, compensation and timeout.

```moment
  orchestration PurchaseProcess
    command StartPurchase
      input customerId: UUID
      emits PurchaseStarted
    command AbandonPurchase
      emits PurchaseAbandoned
    event PurchaseStarted
      customerId: UUID
    event PurchaseAbandoned
      customerId: UUID
    invoked-by StartPurchase
    issues RequestFraudCheck, HoldSeats
    states Started
    compensation on AbandonPurchase issues ReleaseSeats
    timeout purchaseWindow
```

| Element | Rule | Meaning |
| --- | --- | --- |
| `command` | V31 | The orchestration's own commands. An event one of them emits is declared by the orchestration. |
| `event` | V40 | A process event (ADR-040). Policies can trigger on it, projections can source from it, and flows can place it. |
| `invoked-by` | V32 | One of its own commands. |
| `issues` | V33 | Aggregate commands, or `<External>.<operation>` for a declared external. |
| `states` | V34 | An initial state, then `-> <State> on <Command>` steps. Each step's command is its own, and some policy chains to it. |
| `compensation` | V35 | `compensation on <OwnCommand> issues <Command>, ...`, or `compensation none` alone. |
| `timeout` | | An identifier, or `"none"`. A timeout derives a timeout scenario. |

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

### `relationship`

A relationship between two contexts, or between a context and an external. Both ends are declared (V27).

```moment
  relationship Ordering -> Fulfillment
    type CustomerSupplier
    contract "OrderPlaced event schema"
```

The types are `CustomerSupplier`, `Partnership`, `Conformist`, `AnticorruptionLayer`, `OpenHostService`, `PublishedLanguage` and `SeparateWays`.

### `external`

An external system, declared at the top level of a file. It is not modelled. It can be a relationship end, an `[External]` lane, and the target of an orchestration's `issues <External>.<operation>`.

```moment
external PaymentGateway "Third-party card processor"
  gateway AuthorizePayment
    consumes OrderPlaced
    produces PaymentReference
    description "The authorisation reference for one order"
```

### `gateway`

A gateway, declared under an external, a projection, a policy or an orchestration. It names what it consumes and what it produces, each a declared event or value object (V37).

```moment
  projection OrderSummary
    sources OrderPlaced
    gateway PublishSummary
      consumes OrderPlaced
      produces OrderSummaryRow
```

### Annotations

An annotation applies to the next declaration in a context or an aggregate. The names are `classification`, `retention` and `encryption` (V18). An annotation that is followed by no declaration is a warning (V19).

```moment
  @classification(PII)
  aggregate "Customer"
    identity customerId: UUID
```

## Field types

Fields appear in events, value objects, projections and inputs. A field is `<name>: <Type>`, and every field is required unless it is marked. ADR-049 added optional fields, code sets, scalar value objects, tagged unions, exclusive fields, maps and patterns. A model that uses none of them parses to the same IR as before.

```moment
context "Intake" [Core]
  value-object ActorKind: "user" | "api" | "system"
  value-object ContentHash: string [pattern "^[0-9a-f]{64}$"]
  value-object RecordRef: string

  value-object Actor
    sub: string
    clientId?: string
    kind: ActorKind

  value-object Arrival
    actor: Actor
    | Live
    | Replay
        replay: "Bootstrap" | "Resume"
    | Document
        location: string
        contentHash?: ContentHash

  aggregate "Receipt"
    identity pointer: string
    event ReplayCompleted
      replayPoint: number{stream}
      pointer: string | recordRef: RecordRef
      rationale?: string [encrypted]
```

| Form | Syntax | Notes |
| --- | --- | --- |
| Built-in types | `string`, `number`, `boolean`, `UUID`, `DateTime`, `Date`, `Money` | Any other name is a value object. |
| Optional | `name?: T` | `required: false` in the IR. |
| Array | `T[]` | |
| Map | `T{}`, or `T{key}` to name the key | Keyed by string. |
| Code set | `"a" \| "b"`, inline or as `value-object Name: "a" \| "b"` | A code that is a keyword or has a space needs no escaping. Each code is listed once (V53). |
| Scalar value object | `value-object Name: T` | The bare value, not an object. This is how a model names an id. |
| Tagged union | common fields, then `\| Variant` lines, each with its own fields | The discriminator is always `kind`, and no field of the union may be named `kind` (V52). Each variant is named once (V53). |
| Exclusive fields | `a: T \| b: U` on one line | Exactly one is present. A member is not marked `?` (V54). |
| Pattern | `[pattern "<regex>"]` | An ECMAScript regular expression on a string-valued type (V55). |
| Encrypted | `[encrypted]` | The JSON Schema records it as `{ dataKeyId, ciphertext }`. |
| Deprecated | `[deprecated "<reason>" -> "<replacement>"]` | The replacement is a sibling field (V12). |

Attributes follow the type, in any order. `moment schema emit` writes a closed JSON Schema (draft 2020-12) for each event from these declarations, and `moment emit-ts` writes TypeScript types. The type mapping is on the [[@mmmnt/emit-ts|@mmmnt-emit-ts]] page.

## Commands that record several events

ADR-041: a command declares its outcomes. An outcome is one or more events recorded together. A command with several outcomes records exactly one of them, chosen by the aggregate's state.

```moment
  aggregate "SeatHold"
    identity holdId: UUID
    command ConvertHoldToReservation
      input holdId: UUID, paymentConfirmationId: UUID
      precondition holdActive: "Hold must be active"
      emits HoldConvertedToReservation, HoldClosed
    event HoldConvertedToReservation
      holdId: UUID
    event HoldClosed
      holdId: UUID

  aggregate "AccessCode"
    identity codeId: UUID
    state initial Open
    state Open -> OneUseLeft on RedeemAccessCode
    command RedeemAccessCode
      input codeId: UUID, code: string
      emits AccessCodeRedeemed when Open
          | AccessCodeRedeemed, AccessCodeExhausted when OneUseLeft
    event AccessCodeRedeemed
      codeId: UUID
    event AccessCodeExhausted
      codeId: UUID
```

| Clause | Meaning |
| --- | --- |
| `emits A` | One event. Unchanged from earlier versions. |
| `emits A, B` | Both events, recorded in one transaction. |
| `emits A \| B` | One of the two. |
| `emits A when Open \| A, B when OneUseLeft` | The declared state in which each outcome is recorded. |

Read `,` as "and" and `|` as "or". `,` binds tighter than `|`, and a `when` belongs to the outcome it follows. The rules:

- A command that records more than one distinct event records only events its own aggregate declares (V44). Events of another aggregate are the job of a policy.
- An event is listed once inside one outcome (V45).
- A `when` names a declared state, no two outcomes share a state, and a command guards every outcome or none (V46).
- A flow places, after the command, the events of one outcome (V47). Every outcome of a command with alternatives is placed by some flow (V48, a warning over a project).

Derived artifacts follow the outcome: a scenario shows exactly one outcome, `moment generate` writes the later events as `And ... emits`, and `moment emit-ts` returns a tuple (`readonly [A, B]`) or a union (`A | B`).

## Policy conditions

By default a policy reacts to every occurrence of its trigger. ADR-045 and ADR-050 let it narrow that:

- `when <field> = <value>`: the trigger event's field has that value. A value is an identifier or a string. Write a number as a string. The field is a field of the trigger event (V49).
- `when <field>.kind = <Variant>`: the field is a tagged union, and the occurrence carries that variant (V56, V57).
- `after <Event>`: the occurrence has that event among its causes. The event is declared (V50), and some flow places it before the trigger (V51, a warning).

`when` and `after` can be combined.

```moment
context "Payments" [Core]
  value-object Decision
    | Approved
    | Declined
        reason: string

  aggregate "Payment"
    identity paymentId: UUID
    command SettlePayment
      input paymentId: UUID
      emits PaymentSettled
    command RefundPayment
      input paymentId: UUID
      emits PaymentRefunded
    event PaymentAuthorised
      paymentId: UUID
      channel: "web" | "box-office"
    event PaymentReviewed
      paymentId: UUID
      decision: Decision
    event PaymentSettled
      paymentId: UUID
    event PaymentRefunded
      paymentId: UUID

  policy SettleWebPayments
    trigger PaymentAuthorised when channel = "web"
    action "settle a web payment at once"
    chains-to SettlePayment

  policy RefundDeclined
    trigger PaymentReviewed when decision.kind = Declined after PaymentAuthorised
    action "refund a payment the review declined"
    chains-to RefundPayment
```

In a derived scenario, the occurrence of the trigger that a placed reaction names carries the declared value.

## Flows

A flow says what happens in which order, and which events cross from one context to another.

### `flow` and `lane`

A flow has an optional description, then lanes and moments. A lane is `lane <id> "<Context>" [<Classification>]`. An `[External]` lane names a declared external (V27).

```moment
flow "N1 - Checkout"
  description "An order is placed and fulfilled"
  lane ordering "Ordering" [Core]
  lane fulfillment "Fulfillment" [Supporting]
  lane payments "PaymentGateway" [External]

  moment "The customer places an order"
    ordering: PlaceOrder
    ordering: OrderPlaced
```

`moment board` numbers flows by an id token at the start of the name, such as `N1 - `. A flow with no id fails `board`. Other commands do not need one.

### `moment`

A step in the flow. It holds placements, `when` blocks and notes, and at least one of them (V10). A `[branch]` moment holds `when` blocks, one per arm.

### Placements

A placement puts a building block into a lane: `<lane>: <Node>`. The node is a command, event, policy, orchestration, projection or query of the lane's context (V1). After the name come optional modifiers, a `cause`, a crossing, and connections.

| Modifier | Meaning | Rule |
| --- | --- | --- |
| `(×N)` | The event may occur several times. `N` is a number or an identifier. | V11: only on an event. |
| `[optional]` | The node may not occur. | V7: no `crosses-to`. |
| `[terminal]` | The arm ends here as a failure. | V8: the last node of its block. |
| `[outcome]` | The arm ends here at a normal outcome (ADR-043). | V8: the last node of its block. |
| `cause <Cause>` | The cause this placement of the command is for (ADR-040). | V41: one of the command's `causes`. |

```moment
flow "N2 - Cancellation"
  lane desk "Booking" [Core]

  moment "Customer asks to cancel"
    desk: CancelBooking cause CustomerRequest
    desk: BookingCancelled
    desk: RefundIssued (×2)
    desk: BookingSummary [optional]
```

### Crossings

A crossing says that an event crosses into another context, and under which contract: the fields the receiving side requires.

```moment
flow "N1 - Checkout"
  lane ordering "Ordering" [Core]
  lane fulfillment "Fulfillment" [Supporting]

  moment "The customer places an order"
    ordering: PlaceOrder
    ordering: OrderPlaced crosses-to fulfillment via CustomerSupplier
      contract
        orderId: UUID [required]
        total: number [required]
        customerId: UUID
```

A crossing is on an event (V9) and does not target a branch-lane (V2). A contract field without `[required]` is optional. A `Partnership` crossing expects a reverse crossing (V14, a warning).

#### Contract fields (V58)

A contract names only fields its event declares (V58). The event is the one the source context declares, else the one the target context declares. This file parses clean, because `OrderPlaced` declares `orderId` and `total`:

```moment
context "Ordering" [Core]
  aggregate "Order"
    identity orderId: UUID
    command PlaceOrder
      input total: number
      emits OrderPlaced
    event OrderPlaced
      orderId: UUID
      total: number

context "Fulfillment" [Supporting]
  description "Ships what Ordering sells"

flow "N1 - Checkout"
  lane ordering "Ordering" [Core]
  lane fulfillment "Fulfillment" [Supporting]

  moment "The customer places an order"
    ordering: PlaceOrder
    ordering: OrderPlaced crosses-to fulfillment via CustomerSupplier
      contract
        orderId: UUID [required]
        total: number
```

Add `comment: string` to the contract, and V58 reports it. It is a warning on the file and an error over a project:

```bash
moment parse model/checkout.moment
# Parsed successfully: 2 context(s), 1 flow(s)
# warning: model/checkout.moment — V58: Flow 'N1 - Checkout': the contract of 'OrderPlaced' crossing to 'Fulfillment' names field 'comment', which 'OrderPlaced' does not declare.

moment parse model/
# Project failed with 1 diagnostic(s)
# error: model/ — V58: Flow 'N1 - Checkout': the contract of 'OrderPlaced' crossing to 'Fulfillment' names field 'comment', which 'OrderPlaced' does not declare.
# (exit 1)
```

Declare the field on the event, or drop it from the contract. V58 is new in 0.15.0, so a project that loaded clean before can fail.

### Connections

| Connection | Meaning | Rule |
| --- | --- | --- |
| `triggered-by <Node>` | The node follows a node placed earlier, in a prior moment or earlier in the same moment. | V5. A same-moment target is a hop a policy declares (V43). |
| `triggers <Node>` | The node leads to a node placed in the same flow. | V39 |
| `returns-to "<moment label>"` | The flow loops back to an earlier moment. | V6. A loop nested in another is a warning (V17). |

One moment can show a whole reactive column (ADR-040). Here a policy and its command are placed in the moment of the event that triggers them:

```moment
flow "N3 - Reserve"
  lane shop "Shop" [Core]

  moment "Order placed"
    shop: OrderPlaced
    shop: ReserveSeatsOnOrderPlaced
      triggered-by OrderPlaced
    shop: ReserveSeats
      triggered-by ReserveSeatsOnOrderPlaced

  moment "Payment retried"
    shop: PaymentRetried
      returns-to "Order placed"
```

### `when` blocks and branch-lanes

A `when` block is one arm of a `[branch]` moment: `when <condition>`, then placements. An arm can end at `[terminal]`, a failure, or at `[outcome]`, a normal end the business names as a result (ADR-043). An outcome arm derives a `variant` scenario, not a failure.

```moment
flow "N5 - Seat request"
  lane inventory "Inventory" [Core]
  lane presale "Presale" [Supporting]
  lane checkout "Checkout" [Core]
  branch-lane refused "Refused" [Terminal]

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
    when blocked [refused]
      refused: HoldRefused [terminal]
```

`branch-lane <id> "<label>"` declares a lane for an arm's route, named after the condition in brackets. A branch-lane that no arm uses is a warning (V16).

In derived scenarios, every event inside a selected arm carries the arm's condition in `payload.$branch` (ADR-046). A topology connection declared inside an arm carries that arm (ADR-044).

### Notes

A step outside the model, or below its grain, is a note: `note "text"` or `note <lane>: "text"`. It is not a node and asserts nothing. A moment may hold only notes (ADR-040).

```moment
flow "N6 - Payment"
  lane checkout "Checkout" [Core]
  lane psp "CardNetwork" [External]

  moment "Card is authorised"
    note psp: "The card network authorises the card"

  moment "Payment confirmed"
    note "The customer sees a confirmation page"
    checkout: PaymentConfirmed
```

## Names and keywords

ADR-051: a field, an input or a lane may be named with any word, a Moment keyword included. A name in those places is followed by `:` (or `?:`, or a label after `lane`), which no declaration that begins with the same word is. So `policy: string` in an event is a field, and `policy P` is a declaration.

```moment
context "Audit" [Core]
  aggregate "Entry"
    identity entryId: UUID
    command Record
      input policy: string, scope: string
      emits Recorded
    event Recorded
      entryId: UUID
      scope: string
      policy: string
      trigger: string
      context: string

flow "N1 - Audit"
  lane context "Audit" [Core]

  moment "An entry is recorded"
    context: Record
    context: Recorded
```

The name of a building block (a command, event, policy, value object and so on) is a plain identifier and cannot be a keyword: `command note` does not parse. The fields of a crossing's `contract` are plain identifiers too, because the next placement has the same shape.

## What changed since 0.6

| ADR | Release | What it adds to the language or its outputs |
| --- | --- | --- |
| ADR-040 | 0.7.0 | Process events declared by an orchestration, `causes` and cause-scoped preconditions, `cause` on a placement, note-only moments, and same-moment `triggered-by` hops. |
| ADR-041 | 0.8.0 | `emits A, B`, `emits A \| B` and `when <State>` on an outcome. |
| ADR-042 | 0.9.0 | Negative scenarios for every path of a flow, not only the first-arm path. |
| ADR-043 | 0.9.0 | `[outcome]`: an arm that ends the flow at a normal outcome. |
| ADR-044 | 0.9.0 | A topology connection declared inside a `when` arm carries that arm. |
| ADR-045 | 0.10.0 | `when <field> = <value>` and `after <Event>` on a policy trigger. |
| ADR-046 | 0.10.0 | The arm a scenario event was derived in is written to `payload.$branch`. |
| ADR-047, ADR-048 | 0.11.0 | `moment board`: the model projected onto a numbered event-storming board. |
| ADR-049 | 0.12.0 | Optional fields, code sets, scalar value objects, tagged unions, exclusive fields, maps and patterns. |
| ADR-050 | 0.13.0 | `when <field>.kind = <Variant>` on a policy trigger. |
| ADR-051 | 0.14.0 | Any keyword may name a field, an input or a lane. |
| ADR-049 | 0.15.0 | The AsyncAPI payloads that `moment simulate --out-dir` writes, and the harness's contract checks, use the ADR-049 type mapping of `@mmmnt/schema`. |
| None | 0.15.0 | V58: a crossing contract names only fields its event declares. PM-04 accepts a crossing event that its source or its target context declares. `moment emit-ts` writes `Date` and `DateTime` as `string` and `Money` as `number`. In a `.feature`, an emitted event's payload is a table of field names and types. |

The release is the one the ADR names; for ADR-040, which names none, it is the `@mmmnt/core` changelog. The 0.15.0 rows come from the 0.15.0 changelogs. Each ADR is summarised on [[ADR Index|ADR-Index]].

## Validation

`moment parse` runs two levels of rules:

| Level | Rules | Severity |
| --- | --- | --- |
| Syntax | V1 to V20, V52 to V55, SP-01 to SP-03 | Fixed. The same in a file and in a project. Errors unless the rule is a warning. |
| Model | V22 to V51, V56 to V58 | Warnings when a file that declares contexts is parsed alone. Errors over a project. |

The rules run from V1 to V58. V3, V4, V15 and V21 are not implemented. V1, V9, V11, SP-01 and SP-02 check names, so in a single file they run only when the file declares both contexts and flows. Every diagnostic carries its rule id in `ruleId`, at both levels; a syntax-level message also begins with the id (`V55: ...`). Project mode adds the PM checks: for example PM-04 warns when a crossing event is declared by neither its source nor its target context. The full tables are on the [[@mmmnt/core|@mmmnt-core]] page.

## The manifest

`moment init` writes `.manifest.yaml`:

```yaml
name: shop
version: 0.0.0
contexts: []
flows: []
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

| Field | Meaning |
| --- | --- |
| `name`, `version`, `description` | The project. |
| `contexts`, `flows` | `{ name, path }` entries. A single-file run of `parse`, `derive`, `generate`, `emit-ts` or `simulate` adds what that file declares. A directory run does not touch the manifest. |
| `generators` | Output formats and directories. `ManifestReader` reads and checks them; the CLI does not use them. `generate` and `emit-ts` write under the manifest's directory, or under `--out`. |
| `watch` | What `moment watch` watches. `enabled: false` turns it off. |

`moment board` takes the context order from a manifest in the model directory.

## A complete example

One file that uses most of the constructs added since 0.6. It parses as a project with no diagnostics, and `moment simulate --all` derives five scenarios from it: the happy path, the `last-seat` variant, a negative scenario for each precondition, and a timeout for `BookingProcess`.

```moment
external CardNetwork "Authorises card payments; not modelled here"

context "Booking" [Core]
  description "Seats held, booked and cancelled"

  value-object SeatRef: string [pattern "^[A-Z][0-9]{1,3}$"]
  value-object Channel: "web" | "box-office"

  value-object Review
    reviewedAt: DateTime
    | Approved
    | Declined
        reason: string

  aggregate "Booking"
    identity bookingId: UUID
    state initial Open
    state Open -> LastSeat on BookSeat
    command BookSeat
      input bookingId: UUID, seat: SeatRef, channel: Channel
      causes CustomerRequest, AgentOverride
      precondition seatFree: "The seat is free"
      precondition withinLimit cause CustomerRequest: "A customer books at most four seats"
      emits SeatBooked when Open
          | SeatBooked, BookingFull when LastSeat
    command CancelBooking
      input bookingId: UUID
      emits BookingCancelled
    command ReviewBooking
      input bookingId: UUID
      emits BookingReviewed
    event SeatBooked
      bookingId: UUID
      seat: SeatRef
      channel: Channel
      note?: string
      scope: string
    event BookingFull
      bookingId: UUID
    event BookingReviewed
      bookingId: UUID
      review: Review
    event BookingCancelled
      bookingId: UUID
      reason?: string [encrypted]
      seats: number{seat}
      cardToken: string | voucher: string

  orchestration BookingProcess
    command StartBooking
      input bookingId: UUID
      emits BookingStarted
    command AbandonBooking
      emits BookingAbandoned
    event BookingStarted
      bookingId: UUID
    event BookingAbandoned
      bookingId: UUID
    invoked-by StartBooking
    issues BookSeat
    states Started
    compensation on AbandonBooking issues CancelBooking
    timeout bookingWindow

  policy ReviewWebBookings
    trigger SeatBooked when channel = "web"
    action "review a booking made on the web"
    chains-to ReviewBooking

  policy CancelDeclined
    trigger BookingReviewed when review.kind = Declined after SeatBooked
    action "cancel a booking the review declined"
    chains-to CancelBooking

flow "N1 - Book a seat"
  lane booking "Booking" [Core]
  lane card "CardNetwork" [External]

  moment "The customer starts a booking"
    booking: StartBooking
    booking: BookingStarted

  moment "The card is authorised"
    note card: "The card network authorises the card"

  moment "The seat is booked" [branch]
    booking: BookSeat cause CustomerRequest
    when seats-left
      booking: SeatBooked
    when last-seat
      booking: SeatBooked
      booking: BookingFull [outcome]

  moment "A web booking is reviewed"
    booking: ReviewWebBookings
      triggered-by SeatBooked
    booking: ReviewBooking
      triggered-by ReviewWebBookings
    booking: BookingReviewed
```

For a full model, see [TicketWave](https://github.com/mmmnt/mmmnt/blob/main/examples/ticketwave/spec/ticketwave.moment) on [[Sample Files|Sample-Files]]: seven contexts and eight flows.

## Further reading

- [[Getting Started|Getting-Started]]: install the CLI and run a first model
- [[Pipeline]]: how a parsed model becomes tests, types, scenarios, schemas and a board
- [[@mmmnt/core|@mmmnt-core]]: the parser, the IR and every validation rule

# Getting Started

This page starts with the quick start from the README, then goes further: project mode, the manifest, and every `moment` command. Every command shown was run with the 0.15.0 CLI, and the output is what it printed. Absolute paths are shortened.

## Install

Moment requires Node.js 22 or newer.

```bash
npm install --save-dev @mmmnt/cli
npx moment --version
# 0.15.0
```

`npm install -g @mmmnt/cli` installs the `moment` command globally. The examples below write `moment`; with a local install, write `npx moment`.

## Quick start

A first model: two contexts and one flow. An order is placed in Ordering, and `OrderPlaced` crosses to Fulfillment under a **contract**, the fields Fulfillment requires. A policy reacts by reserving stock, and the reservation either succeeds or goes to backorder. Save it as `model/shop.moment`:

```moment
context "Ordering" [Core]
  aggregate "Order"
    identity orderId: UUID
    command PlaceOrder
      input customerId: UUID, total: number
      precondition notYetPlaced: "An order is placed once"
      emits OrderPlaced
    event OrderPlaced
      orderId: UUID
      customerId: UUID
      total: number

context "Fulfillment" [Supporting]
  aggregate "Shipment"
    identity shipmentId: UUID
    state initial InStock
    state InStock -> OutOfStock on ReserveStock
    command ReserveStock
      input orderId: UUID
      emits StockReserved when InStock | StockBackordered when OutOfStock
    event StockReserved
      shipmentId: UUID
      orderId: UUID
    event StockBackordered
      shipmentId: UUID
      orderId: UUID
  policy ReserveStockWhenOrderPlaced
    trigger OrderPlaced
    action "Reserve stock for the order"
    chains-to ReserveStock

flow "N1 - Checkout"
  lane ordering "Ordering" [Core]
  lane fulfillment "Fulfillment" [Supporting]

  moment "The customer places an order"
    ordering: PlaceOrder
    ordering: OrderPlaced crosses-to fulfillment via CustomerSupplier
      contract
        orderId: UUID [required]
        total: number [required]

  moment "Fulfillment reserves the stock" [branch]
    fulfillment: ReserveStock
      triggered-by OrderPlaced
    when inStock
      fulfillment: StockReserved
    when outOfStock
      fulfillment: StockBackordered
```

Then:

```bash
moment parse model/
# Parsed project successfully: 1 file(s), 2 context(s), 1 flow(s)

moment generate model/shop.moment
# Generated: 1 .feature file(s), 3 .spec.ts file(s), 1 document(s)
# Wrote 12 file(s) to <current directory>

moment simulate model/shop.moment --all
# Generated 3 simulation scenario(s), 10 events
#
# Scenario: Happy Path: N1 - Checkout
#   Path: 4 nodes
#   Events: 4
#   Branches: 1
#
# Scenario: Variant: N1 - Checkout [outOfStock]
#   Path: 4 nodes
#   Events: 4
#   Branches: 1
#
# Scenario: Failure: An order is placed once not met
#   Path: 1 nodes
#   Events: 2
#   Branches: 0
```

`moment generate` wrote these 12 files:

```
features/n1-checkout.feature
specification.md
src/index.ts
src/ordering/index.ts, order.types.ts, order.aggregate.ts
src/fulfillment/index.ts, shipment.types.ts, shipment.aggregate.ts
__tests__/flows/n1-checkout.spec.ts
__tests__/ordering/order.spec.ts
__tests__/fulfillment/shipment.spec.ts
```

`moment simulate --all` derived three scenarios: the happy path takes the first arm (`inStock`), the variant takes `outOfStock`, and the negative scenario comes from the precondition `notYetPlaced`. Nobody wrote the negative scenario. [[Sample Files|Sample-Files]] shows the generated files.

Two more outputs from the same model:

```bash
moment schema emit model/ --out-dir schemas
# Wrote 3 payload schema(s) to schemas

moment board model/ --out board
# note: context numbers follow the load order for Ordering, Fulfillment; list the contexts in manifest.yaml to fix them
# Board written to board: 11 file(s) and manifest.json (10 frame(s), 22 node(s))
```

`schemas/` holds `OrderPlaced.schema.json`, `StockReserved.schema.json` and `StockBackordered.schema.json`. The `note:` line is on stderr. The board numbers the contexts C1 and C2 in the order the files load, and says so. `board/` holds `board.svg`, ten frame SVGs (`legend`, `grammar`, `context-map`, `context-C1`, `aggregate-Order`, `context-C2`, `aggregate-Shipment`, `policies`, `invariant-coverage`, `thread-N1`) and `manifest.json`.

## Key ideas

- **Spatial and temporal.** A `context` declares the building blocks: aggregates, commands, events, policies and the rest. A `flow` places them in order across lanes, one lane per context.
- **Moments.** A flow is a sequence of moments. A `[branch]` moment has one `when` block per arm. Each arm is a path, and each path is a scenario.
- **Crossings.** `crosses-to <lane> via <Relationship>` says that an event leaves its context, and `contract` lists the fields the receiving side requires. Each crossing becomes an assertion.
- **Preconditions.** Each precondition of a placed command becomes a negative scenario.

[[The Moment DSL|The-Moment-DSL]] describes every construct.

## Project mode

A model can be split across files. Pass a directory, and every `.moment` file beneath it, in sorted path order, is loaded as one project. Names resolve across files.

`moment init` creates a project:

```bash
moment init --name shop --dir .
# Initialized Moment project 'shop' at <dir>
```

It writes `.manifest.yaml` and the empty directories `.moment/contexts/` and `.moment/flows/`. It refuses to overwrite a manifest:

```bash
moment init --dir .
# Error: Manifest already exists at .manifest.yaml. Use a different directory or remove the existing manifest.
```

Split the shop model into `.moment/contexts/ordering.moment`, `.moment/contexts/fulfillment.moment` and `.moment/flows/n1-checkout.moment`, then:

```bash
moment parse .moment/
# Parsed project successfully: 3 file(s), 2 context(s), 1 flow(s)

moment parse .moment/contexts/ordering.moment
# Parsed successfully: 1 context(s), 0 flow(s)
```

### Warnings in a file, errors in a project

A model rule compares names across declarations. Parsed alone, a file may refer to a name declared in another file, so a model rule is only a warning there. Over a project, the same finding is an error and the run fails. Here is a command that emits an event no one declares:

```bash
moment parse bad.moment
# Parsed successfully: 1 context(s), 0 flow(s)
# warning: bad.moment — V38: Command 'Do' emits 'Missing', which is no declared event.

moment parse badp/        # the same file, in a directory
# Project failed with 1 diagnostic(s)
# error: badp/ — V38: Command 'Do' emits 'Missing', which is no declared event.
# (exit 1)
```

Gate CI on the directory form.

## The manifest

`moment init` writes:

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

- A single-file run of `parse`, `derive`, `generate`, `emit-ts` or `simulate` adds what that file declares to `contexts` and `flows`. After `moment parse .moment/contexts/ordering.moment` and `moment parse .moment/flows/n1-checkout.moment`, the manifest lists `{ name: Ordering, path: .moment/contexts/ordering.moment }` and `{ name: N1 - Checkout, path: .moment/flows/n1-checkout.moment }`. A directory run does not touch the manifest.
- `generate` and `emit-ts` write under the directory of the nearest `.manifest.yaml`, else the current directory, unless `--out` is given. The CLI does not read `generators`.
- `watch` tells `moment watch` what to watch and how long to wait after a change.

## Every command

The commands below ran against the shop model in `model/` unless noted. `moment --help` lists them all, and `moment <command> --help` prints one command's usage. The [[@mmmnt/cli|@mmmnt-cli]] page has every option and exit code.

Every command refuses a flag it does not take. It runs nothing, names the flag, lists the flags it takes, and exits 2:

```bash
moment emit-ts model/shop.moment --out-dir x
# Error: Unknown flag --out-dir for 'moment emit-ts'
# Valid flags: --dry-run, --out (-o)
# Run 'moment emit-ts --help' for usage.
# (exit 2)
```

Before 0.15.0, `generate` and `simulate` printed a warning and ran, and every other command ignored the flag.

### Model and check

```bash
moment parse model/
# Parsed project successfully: 1 file(s), 2 context(s), 1 flow(s)

moment lint model/
# No issues found

moment status model/
#   ✓ Specification: Valid — no parse errors
#   ✓ Implementation Sync: 7 file(s) aligned
#   ✓ Schema Lifecycle: All fields active
#   ✓ Upstream Source: No upstream source configured
#
# No drift detected.

moment watch --no-watch
# Dry-run mode: --no-watch specified, exiting.
```

`lint` exits non-zero only on parse errors. `status` also exits non-zero on drift. `moment watch` without `--no-watch` runs until interrupted, and re-runs `generate` and `emit-ts` for each changed file that parses.

### Derive tests

```bash
moment derive model/
# Derived topology: 1 suite(s), 4 case(s)

moment test model/
# Tests: 4 total, 4 passed, 0 failed, 0 skipped (1 suite(s))

moment cucumber-json model/
# [
#   {
#     "keyword": "Feature",
#     "name": "N1 - Checkout",
#     ...
```

`derive --json` prints the topology. `test` exits non-zero when a case fails.

### Generate

```bash
moment generate model/shop.moment
# Generated: 1 .feature file(s), 3 .spec.ts file(s), 1 document(s)
# Wrote 12 file(s) to <current directory>

moment emit-ts model/shop.moment --dry-run
# Dry run — would emit 10 file(s):
# src/ordering/order.types.ts
# src/ordering/order.aggregate.ts
# src/ordering/index.ts
# src/fulfillment/shipment.types.ts
# src/fulfillment/shipment.aggregate.ts
# src/fulfillment/index.ts
# src/index.ts
# __tests__/flows/n1-checkout.spec.ts
# __tests__/ordering/order.spec.ts
# __tests__/fulfillment/shipment.spec.ts
```

`generate` writes everything `emit-ts` writes, plus the `.feature` files and `specification.md`. `--out <dir>` sets the output directory.

### Simulate and serve

```bash
moment simulate model/shop.moment
# Generated 1 simulation scenario(s), 4 events
#
# Scenario: Happy Path: N1 - Checkout
#   Path: 4 nodes
#   Events: 4
#   Branches: 1

moment serve --project .moment/ --all
# Serving .moment (spec file) on ws://localhost:4321
# Flows: N1 - Checkout
# Scenarios: 3 | Press Ctrl+C to stop
```

Without `--all`, `simulate` derives one happy path per flow. With `--all` it adds every branch combination, a negative scenario per unmet precondition, and a timeout scenario per saga timeout. `--out-dir <dir>` writes the topology and scenario files, `manifest.json` and the catalogs. `serve` streams the same data to [Facet](https://facet.mmmnt.dev) and re-serves when the model changes. `--port <n>` changes the port.

### Visualise

```bash
moment viz model/
# {
#   "type": "viz:initial-load",
#   "session": {
#   ...

moment board model/ --out board
# note: context numbers follow the load order for Ordering, Fulfillment; list the contexts in manifest.yaml to fix them
# Board written to board: 11 file(s) and manifest.json (10 frame(s), 22 node(s))
```

`board` needs every flow name to start with an id token, such as `N1 - `. It prints each notice of the projection on stderr as a `note:` line, as `derive` does. `--frame <id>` writes one frame and the manifest. It never talks to Miro.

### Govern contracts

```bash
moment schema emit model/ --out-dir schemas
# Wrote 3 payload schema(s) to schemas

moment schema status model/
# Schema Status:
#
# | Event Type | Field | Type | Phase | Consumers |
# |------------|-------|------|-------|-----------|
# | OrderPlaced | orderId | UUID | active | 0 |
# | OrderPlaced | customerId | UUID | active | 0 |
# | OrderPlaced | total | number | active | 0 |
# | StockReserved | shipmentId | UUID | active | 0 |
# | StockReserved | orderId | UUID | active | 0 |
# | StockBackordered | shipmentId | UUID | active | 0 |
# | StockBackordered | orderId | UUID | active | 0 |
#
# Total: 7 field(s)
```

Without `--out-dir`, `schema emit` prints every schema as one JSON object keyed by event.

### Keep implementation honest

Run after `moment generate`, so the generated TypeScript is on disk:

```bash
moment sync status model/
# No drift detected. 7 file(s) aligned.

moment sync propose model/
# Recorded 0 new proposal(s); superseded 0.
# No pending proposals.

moment sync accept model/ --all
# No pending proposals to accept.

moment reconcile model/ --local
# No upstream source configured — nothing to reconcile
```

`sync accept` and `sync reject` commit the `.domain/` logs to the local git repository, so they need one. Outside a repository:

```bash
moment sync reject model/ prop-0000000000000000 --reason "test"
# Error: model is not inside a git repository — sync decisions are committed locally
```

Edit a generated file (add a field to an interface, say), and `sync status` reports the drift and exits 1; `sync propose` records it as a proposal with an id; `sync accept <id>` prints the edit the model needs, with the file and line. The [[@mmmnt/sync|@mmmnt-sync]] page has a worked example.

### Bring a model in

```bash
moment import --from-sift .domain/
```

This reads the Sift JSONL streams in a `.domain/` directory and writes one `.moment` file per context under `.moment/contexts/`. With no `.jsonl` files there, it says so and exits 1:

```bash
moment import --from-sift empty/.domain
# Error: No .jsonl files found in .domain/
```

### Credentials

```bash
moment auth status
# GitHub: not authenticated. Run `moment auth login` to authenticate.
# Quorum: not authenticated. Run `moment auth quorum --token <jwt>` or set QUORUM_TOKEN.
```

`moment auth login` signs in to GitHub with the device flow. `moment auth quorum` and `moment quorum watch` connect to a quorum server; they are described on the [[@mmmnt/cli|@mmmnt-cli]] page.

## A larger model

[TicketWave](https://github.com/mmmnt/mmmnt/blob/main/examples/ticketwave/spec/ticketwave.moment), in this repository, has seven contexts and eight flows. Clone the repository and point the same commands at `examples/ticketwave/spec/`. [[Sample Files|Sample-Files]] lists what each command makes of it.

## Next steps

- [[The Moment DSL|The-Moment-DSL]]: every construct
- [[Pipeline]]: what each command does with the model
- [[VS Code Extension|VS-Code-Extension]]: syntax highlighting for `.moment` files

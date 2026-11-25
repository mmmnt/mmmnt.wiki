# Why Moment

Moment lets a team rehearse an event-driven domain before building it. You write the model in `.moment` files. Moment checks it, then derives from it the tests, types, simulations, schemas, documents and boards a team would otherwise write by hand. It derives them again, unchanged, every time the model changes.

## The problem

Event-driven systems rarely fail inside one aggregate. They fail at the boundaries:

- an event crosses into another context without a field that context needs
- a policy reacts to the wrong occurrence
- a branch nobody wrote a test for takes the system somewhere unexpected

Most domain modelling describes the spatial structure well: contexts, aggregates, commands, events and value objects. How events chain across contexts over time is left to a sequence diagram, a comment or a wiki page. That is where integration breaks, where schemas drift, and where teams stop agreeing on what the system does.

Domain-driven design gives a team the vocabulary for those boundaries. Its usual output, though, is a whiteboard, a Miro board or a wiki page. That is a static map. It goes into production code with no rehearsal in between, and a missing field is found after weeks of work, not before.

## What Moment adds

- **The model is code.** Contexts, aggregates, commands, events, policies, orchestrations, projections and queries are typed declarations in a file you review like any other change.
- **Time is part of the model.** A `flow` says what happens in which order, which event crosses to which context, and under which **contract**: the fields the receiving side requires. Flows have their own grammar and validation rules. They are not annotations on the spatial model.
- **Every path is derived.** Each branch arm, each crossing and each unmet precondition becomes a test scenario. Nobody has to remember to write it.
- **Nothing rots.** Types, Gherkin features, test scaffolds, JSON Schemas, specification documents and the board are regenerated from the model. Drift between the model and an implementation is detected and recorded as a decision to accept or reject.

| Without Moment | With Moment |
| --- | --- |
| A context map is a picture | Relationships and crossings are declarations, checked by the parser |
| Event storming ends as sticky notes | `moment board` projects the model onto an event-storming board, and the model stays the source |
| A contract lives in a wiki page or a comment | A crossing declares its contract, and `moment schema emit` writes a closed JSON Schema per event |
| Integration tests are written by hand, and some paths are missed | `moment simulate --all` derives a scenario for every path and every unmet precondition |
| Feature files and TypeScript types drift from the design | `moment generate` writes both from the model, the same output for the same input |
| Code changes quietly diverge from the design | `moment sync status` reports drift; `sync propose`, `accept` and `reject` record each decision |

## What you get from a model

| Artifact | Command | What it is for |
| --- | --- | --- |
| Validation | `moment parse` | The grammar and more than fifty validation rules, over one file or a whole model directory |
| Test topology | `moment derive`, `moment test` | One suite per flow, a case per moment and branch arm, an assertion per crossing |
| Simulation scenarios | `moment simulate` | Event chains with causation and payloads for each path, for [Facet](https://facet.mmmnt.dev) |
| Gherkin and documents | `moment generate` | A `.feature` per flow and `specification.md` |
| TypeScript | `moment emit-ts` | Types, aggregate interfaces and test scaffolds |
| JSON Schemas | `moment schema emit` | One closed JSON Schema (draft 2020-12) per event payload |
| A board | `moment board` | SVG frames and a manifest: contexts, aggregates, policies, the threads of the flows |
| Drift records | `moment sync` | Proposals in `.domain/` that you accept or reject |

[[Getting Started|Getting-Started]] runs each of these on a small model.

## Moment, Facet and Feature

Moment is the first of three tools that take a domain from a design to verified code. Each one answers one question, and each hands the next something it can check.

| | The question it answers | What you write | What you get |
| --- | --- | --- | --- |
| **Moment** | Is the design complete and consistent over time? | A `.moment` model | Validation, every path through every flow, a board, scenarios, types and documents |
| **[Facet](https://facet.mmmnt.dev)** | Does the design behave the way it says it does? | Nothing. Facet reads what Moment derives | Every scenario replayed and asserted, before any code exists |
| **[Feature](https://feature.mmmnt.ai)** | Does the code do what the design decided? | A `.feat` spec for each command, taken from the model | Test suites compiled from the spec, the same ones every time, which gate CI |

**Facet** loads the topology and the scenarios Moment derives, replays each scenario's event stream step by step, and asserts at every step: the path taken, each crossing and its contract, the branch evaluated and the terminal state, saga transitions and policy chains. A broken crossing is a red step in a browser, not an incident after launch. `moment serve` streams a model to Facet over WebSocket and re-runs as you edit. `moment simulate --all --out-dir <dir>` writes the same data as files.

**Feature** comes once Facet has proven the flows. A `.feat` file is an execution specification for one command, query, policy or projection. It compiles, deterministically, into a complete test suite. Moment does not write `.feat` files yet; the [README](https://github.com/mmmnt/mmmnt#from-design-to-running-code-moment-facet-and-feature) shows one written from the TicketWave model by hand.

The order matters. A `.feat` spec is cheap to write correctly only once the design has stopped moving, and Facet is where it stops moving.

## Two ways in

A model reaches Moment in one of two ways, and both give the same `.moment` source:

1. **Written by hand.** The open-source path. `moment init` creates a project.
2. **Imported from Sift.** Sift automates event storming. `moment import --from-sift <dir>` turns a Sift export into one `.moment` file per context and records an upstream fingerprint, so `moment reconcile` can report later upstream changes.

No `@mmmnt` package depends on a Complai service at runtime or at build time.

## Who it is for

- Domain architects who model bounded contexts and want a design they can test
- Teams who want contracts settled before implementation begins
- QA engineers who want scenarios derived from the domain, not invented from tickets
- Platform teams who check event schemas across service boundaries

## See it on a real model

[TicketWave](https://github.com/mmmnt/mmmnt/blob/main/examples/ticketwave/spec/ticketwave.moment) is an example ticketing platform modelled in Moment: seven contexts, sixteen aggregates and eight flows. It is [projected as a board in Miro](https://miro.com/app/board/uXjVEKasFkQ=/) and [rehearsed in Facet](https://facet.mmmnt.dev). [[Sample Files|Sample-Files]] shows what each command makes of it.

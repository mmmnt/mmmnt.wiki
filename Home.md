# Moment

**Rehearse an event-driven domain before you build it.**

Moment is a specification language and toolchain for domain-driven design that treats time as part of the model. You describe your bounded contexts, and the flows that carry events between them, in plain-text `.moment` files. Moment checks the model, then derives from it the tests, types, simulations, schemas, documents and boards your team would otherwise write by hand. It derives them again, unchanged, every time the model changes.

The current version is **0.15.0**. Every `@mmmnt/*` package is released at that version. Moment needs Node.js 22 or newer.

## From design to running code

Moment is the first of three tools. Each answers one question, and each hands the next something it can check.

| Tool | The question it answers |
| --- | --- |
| **Moment** | Is the design complete and consistent over time? |
| **[Facet](https://facet.mmmnt.dev)** | Does the design behave the way it says it does? Facet replays every scenario Moment derives and asserts each step, before any code exists. |
| **[Feature](https://feature.mmmnt.ai)** | Does the code do what the design decided? A `.feat` spec per command compiles into the test suite the code must pass. |

**See it on TicketWave.** [TicketWave](https://github.com/mmmnt/mmmnt/blob/main/examples/ticketwave/spec/ticketwave.moment) is an example ticketing platform: seven contexts and eight flows. It is modelled in Moment, [projected as an event-storming board in Miro](https://miro.com/app/board/uXjVEKasFkQ=/), and [rehearsed in Facet](https://facet.mmmnt.dev), before a line of its code exists. [[Sample Files|Sample-Files]] shows what each command makes of it.

## Start here

| Page | What it covers |
| --- | --- |
| [[Why Moment\|Why-Moment]] | The problem Moment solves, what it adds to domain-driven design, and how Moment, Facet and Feature fit together |
| [[Getting Started\|Getting-Started]] | Install, the quick start, project mode, the manifest, and every command with its output |
| [[Sample Files\|Sample-Files]] | The quick-start shop model and TicketWave, with real output |

## The language and the toolchain

| Page | What it covers |
| --- | --- |
| [[The Moment DSL\|The-Moment-DSL]] | Every construct of the language, with examples that parse |
| [[Pipeline]] | How a model becomes tests, types, scenarios, schemas and a board, stage by stage |
| [[Architecture Overview\|Architecture-Overview]] | The packages, the data flow, the IR and the design rules |
| [[Package Reference\|Package-Reference]] | Every package, its version and its dependencies |
| [[ADR Index\|ADR-Index]] | The architecture decision records, ADR-001 to ADR-051, mirrored from [`docs/adr/README.md`](https://github.com/mmmnt/mmmnt/blob/main/docs/adr/README.md) |

## Packages

These pages are generated from each package's `README.md` on every push to `main`. Edit the README, not the page.

| Package | What it does |
| --- | --- |
| [[@mmmnt/cli\|@mmmnt-cli]] | The `moment` command |
| [[@mmmnt/core\|@mmmnt-core]] | Parser and intermediate representation for the Moment language |
| [[@mmmnt/derive\|@mmmnt-derive]] | Test topology, simulation scenarios, event catalogs and impact analysis |
| [[@mmmnt/generate\|@mmmnt-generate]] | Gherkin scenarios, specification documents and AsyncAPI contracts |
| [[@mmmnt/emit-ts\|@mmmnt-emit-ts]] | TypeScript types and test scaffolds |
| [[@mmmnt/harness\|@mmmnt-harness]] | Test execution with event replay and contract assertion |
| [[@mmmnt/schema\|@mmmnt-schema]] | Payload JSON Schemas and schema lifecycle governance |
| [[@mmmnt/sync\|@mmmnt-sync]] | Drift detection between model and implementation, and reconciliation |
| [[@mmmnt/viz\|@mmmnt-viz]] | Context map and flow timeline visualisation |
| [[@mmmnt/board\|@mmmnt-board]] | The model projected onto an event-storming board |
| [[@mmmnt/mcp\|@mmmnt-mcp]] | Model Context Protocol server exposing Moment as agent tools |
| [[VS Code Extension\|VS-Code-Extension]] | Syntax highlighting for `.moment` files |

## Working on Moment

| Page | What it covers |
| --- | --- |
| [[Contributing]] | Setup, commits, changesets, the checks to run before pushing, and pull requests |
| [[CI/CD\|CI-CD]] | The CI, release, Dependabot and wiki-sync workflows, and the merge queue |

## Elsewhere

- [moment.mmmnt.ai](https://moment.mmmnt.ai): the Moment site
- [github.com/mmmnt/mmmnt](https://github.com/mmmnt/mmmnt): the repository and its [README](https://github.com/mmmnt/mmmnt#readme)
- [Discord](https://discord.gg/YcRqsQUQuu): questions and discussion

Moment is licensed under the [Functional Source License, Version 1.1, Apache 2.0 Future License](https://github.com/mmmnt/mmmnt/blob/main/LICENSE.md) (FSL-1.1-Apache-2.0).

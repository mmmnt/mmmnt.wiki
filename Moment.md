# Moment — Temporal DDD Modeling Toolkit

**Moment** (`mmmnt`) is a domain-specific language and toolchain for temporal Domain-Driven Design modeling. It transforms `.moment` specification files into typed TypeScript implementations, Gherkin test scenarios, and specification documents — creating a single source of truth for how bounded contexts communicate through time.

## The Problem

Modern event-driven systems define contracts at bounded context boundaries — the moments where events traverse from one context to another. These crossing points are where integration breaks, where schema drift occurs, and where teams lose alignment. Existing tools model the spatial structure (aggregates, commands, events) but not the temporal flow (how events chain across contexts over time).

Moment closes this gap. It treats temporal flows as first-class specification elements with their own grammar, validation, and generation — not annotations on spatial models.

## What Moment Does

```
.moment files → Parse → IR → Derive → [Generate + Emit] → Output
```

1. **Author** specifications in the `.moment` DSL — spatial building blocks (contexts, aggregates, commands, events) and temporal flows (frames, crossings, schema contracts)
2. **Parse** via a Langium-native parser into a validated Intermediate Representation (IR)
3. **Derive** a TestSuiteTopology — the structural skeleton of integration tests, one test suite per flow, one test case per frame, one assertion per crossing
4. **Generate** Gherkin `.feature` files and markdown specification documents
5. **Emit** TypeScript type definitions, aggregate interfaces, and test scaffolds (`.spec.ts`)

Every temporal flow produces **both** a `.feature` file and a `.spec.ts` file. Never one without the other. This is Design Principle #2.

## Design Principles

| # | Principle |
|---|-----------|
| 1 | **Specification is the source of truth.** `.moment` files are authoritative. All generated artifacts are derivations. |
| 2 | **Dual format, always both.** Every flow produces both TypeScript test scaffolds and Gherkin scenarios. |
| 3 | **Temporal flows are first-class.** Flows have their own grammar, validation, and generation. |
| 4 | **Context crossings are the primary value.** The moments where events traverse boundaries are where Moment delivers the most value. |
| 5 | **Schema contracts at boundaries.** Every crossing carries an explicit schema contract. Implicit crossings are errors. |
| 6 | **Emission is deterministic.** Same specification always produces same output. |
| 7 | **Langium-native.** Parser, validator, and LSP built on Langium. TypeScript-native, built-in IDE support. |
| 8 | **Open-source foundation.** All `@mmmnt` packages are FSL-1.1-Apache-2.0. |

## The Moment DSL

```moment
context Ordering {
  aggregate Order {
    identity orderId: uuid
    command PlaceOrder { input customerId: string }
    event OrderPlaced { field orderId: uuid, field customerId: string }
    invariant "Order must have at least one line item"
  }
}

flow OrderToFulfillment {
  lane Ordering { ... }
  lane Fulfillment { ... }

  frame PlaceOrder {
    node PlaceOrder in Ordering
    crossing OrderPlaced -> Fulfillment {
      contract { field orderId: string required, field items: array required }
    }
  }
}
```

## Packages

| Package | Description | Status |
|---------|-------------|--------|
| [`@mmmnt/core`](https://github.com/mmmnt/mmmnt/wiki/@mmmnt-core) | Parser, IR, validators, manifest, Sift import | M2 ✅ |
| [`@mmmnt/derive`](https://github.com/mmmnt/mmmnt/wiki/@mmmnt-derive) | DerivationEngine: IR → TestSuiteTopology | M3 ✅ |
| [`@mmmnt/generate`](https://github.com/mmmnt/mmmnt/wiki/@mmmnt-generate) | GherkinGenerator + SpecDocGenerator → .feature, .md | M3 ✅ |
| [`@mmmnt/emit-ts`](https://github.com/mmmnt/mmmnt/wiki/@mmmnt-emit-ts) | TypeScriptEmitter + TestScaffoldEmitter → .ts, .spec.ts | M3 ✅ |
| `@mmmnt/harness` | Runtime test harness | Planned |
| `@mmmnt/viz` | Visualization — context maps, flow timelines | Planned |
| `@mmmnt/sync` | Implementation feedback — AST diff, proposals | Planned |
| `@mmmnt/schema` | Schema governance — deprecation, lifecycle | Planned |
| `@mmmnt/cli` | CLI orchestration | Planned |
| `@mmmnt/mcp` | MCP server — AI agent integration | Planned |

## Milestones

| Tag | Milestone | Scope |
|-----|-----------|-------|
| `v0.1.0-m2` | Specification Parsing | Langium grammar (21 constructs), IR, custom validators, manifest reader, Sift import, schema validator, file watcher |
| `v0.1.0-m3` | Derivation + Generation Pipeline | DerivationEngine, GherkinGenerator, SpecDocGenerator, TypeScriptEmitter, TestScaffoldEmitter, reactive policies, full pipeline integration |

## Input Paths

Moment supports two input paths that produce identical `.moment` output:

1. **Hand-authored `.moment` files** — the primary open-source path
2. **Sift import** via `moment import --from-sift` — optional, imports from Complai Sift's automated Event Storming output

No `@mmmnt` package has a runtime or build-time dependency on any Complai service.

## Further Reading

- [[Architecture Overview]] — bounded context map and data flow
- [[Pipeline]] — reactive policy chain with hook wiring
- [[Package Reference]] — all packages with dependency graph
- [[ADR Index]] — architecture decision records
- [[CI/CD]] — GitHub Actions workflow, Xray integration
- [[Contributing]] — setup, conventions, testing

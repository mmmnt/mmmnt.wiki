# Moment — Domain-Driven Design Specification Language

> **Moment** is a specification-first domain modeling tool. Describe your domain in `.moment` files — bounded contexts, aggregates, commands, events, and temporal flows — and generate testable artifacts before writing a single line of implementation code.

```
.moment file → Parse → IR → Generate + Derive + Emit + Simulate → .ts + .feature + .spec.ts + .md + scenario.json
```

One specification. Seven output formats. Zero drift.

---

## Quick Navigation

### For New Users

| Page | What You'll Learn |
|------|-------------------|
| **[[Why Moment]]** | Why specification-first matters, the Moment → Facet pipeline |
| **[[Getting Started]]** | Install, initialize, write your first `.moment` file |
| **[[Sample Files]]** | Minimal ordering example and complex vet clinic scenario |

### DSL & Architecture

| Page | What You'll Learn |
|------|-------------------|
| **[[The Moment DSL\|The-Moment-DSL]]** | Complete DSL reference — all 21 constructs with grammar and examples |
| **[[Technical Reference]]** | Architecture, IR types, code generation, test derivation, sync, auth |
| **[[Architecture Overview\|Architecture-Overview]]** | Bounded context map, data flow, design principles |
| **[[Pipeline]]** | Reactive policy chain from `.moment` files to all outputs |

### Package Documentation

| Package | Page | Summary |
|---------|------|---------|
| `@mmmnt/core` | **[[@mmmnt/core\|@mmmnt-core]]** | Parser, IR, validators, manifest, Sift import, file watcher |
| `@mmmnt/derive` | **[[@mmmnt/derive\|@mmmnt-derive]]** | DerivationEngine, TestSuiteTopology, SimulationScenarioGenerator |
| `@mmmnt/generate` | **[[@mmmnt/generate\|@mmmnt-generate]]** | GherkinGenerator, SpecificationDocumentGenerator |
| `@mmmnt/emit-ts` | **[[@mmmnt/emit-ts\|@mmmnt-emit-ts]]** | TypeScriptEmitter, TestScaffoldEmitter |
| All packages | **[[Package Reference\|Package-Reference]]** | Dependency graph and status overview |

### CLI Commands

| Command | Description |
|---------|-------------|
| `moment init` | Create new project |
| `moment parse <file>` | Parse and validate |
| `moment generate <file>` | Full pipeline: TS + Gherkin + docs |
| `moment emit-ts <file>` | TypeScript only |
| `moment derive <file>` | Test topology |
| `moment test <file>` | Run test harness |
| `moment viz <file>` | Visualization envelope |
| `moment simulate <file>` | Facet-compatible simulation scenarios |
| `moment sync status <file>` | Drift detection |
| `moment watch` | File watcher |
| `moment auth login\|status\|logout` | GitHub OAuth |

### Process and Infrastructure

| Page | What You'll Learn |
|------|-------------------|
| **[[ADR Index\|ADR-Index]]** | Architecture Decision Records |
| **[[CI/CD\|CI-CD]]** | GitHub Actions pipeline, quality gates |
| **[[Contributing]]** | Setup, conventions, testing |

---

## License

All `@mmmnt` packages are licensed under **FSL-1.1-Apache-2.0** (Functional Source License with Apache 2.0 future grant).

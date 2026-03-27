# Moment Wiki

> **Moment** transforms temporal DDD specifications into typed TypeScript code, Gherkin test scenarios, and specification documents -- from a single `.moment` file.

```
.moment files --> Parse --> IR --> Derive --> Generate + Emit --> .feature + .ts + .spec.ts + .md
```

If you model bounded contexts communicating through time, Moment gives you a DSL, a compiler pipeline, and deterministic code generation. One specification, four output formats, zero drift.

---

## Quick Navigation

### Getting Started

| Page | What You'll Learn |
|------|-------------------|
| **[[Moment]]** | What Moment is, why it exists, the DSL in action |
| **[[The Moment DSL\|The-Moment-DSL]]** | Complete DSL reference -- all 21 constructs with grammar and examples |
| **[[Architecture Overview\|Architecture-Overview]]** | Bounded context map, data flow, design principles |
| **[[Pipeline]]** | Reactive policy chain from `.moment` files to all outputs |

### Package Documentation

| Package | Page | Summary |
|---------|------|---------|
| `@mmmnt/core` | **[[@mmmnt/core\|@mmmnt-core]]** | Parser, IR, validators, manifest, Sift import, file watcher |
| `@mmmnt/derive` | **[[@mmmnt/derive\|@mmmnt-derive]]** | DerivationEngine, TestSuiteTopology, derivation rules |
| `@mmmnt/generate` | **[[@mmmnt/generate\|@mmmnt-generate]]** | GherkinGenerator, SpecificationDocumentGenerator |
| `@mmmnt/emit-ts` | **[[@mmmnt/emit-ts\|@mmmnt-emit-ts]]** | TypeScriptEmitter, TestScaffoldEmitter |
| All packages | **[[Package Reference\|Package-Reference]]** | Dependency graph and status overview |

### Process and Infrastructure

| Page | What You'll Learn |
|------|-------------------|
| **[[ADR Index\|ADR-Index]]** | Architecture Decision Records -- full summaries |
| **[[CI/CD\|CI-CD]]** | GitHub Actions pipeline, quality gates, coverage |
| **[[Contributing]]** | Setup, conventions, testing, code standards |

---

## Milestones

| Tag | Milestone | Scope |
|-----|-----------|-------|
| `v0.1.0-m2` | Specification Parsing | Langium grammar (21 constructs), IR, validators, manifest, Sift import, file watcher |
| `v0.1.0-m3` | Derivation + Generation Pipeline | DerivationEngine, GherkinGenerator, SpecDocGenerator, TypeScriptEmitter, TestScaffoldEmitter, reactive policies |

## License

All `@mmmnt` packages are licensed under **FSL-1.1-Apache-2.0** (Functional Source License with Apache 2.0 future grant).

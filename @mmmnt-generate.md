# @mmmnt/generate

**Package**: `packages/generate`
**Classification**: Core
**Milestone**: M3 (v0.1.0-m3)

## Responsibility

Consumes IR + TestSuiteTopology and produces Gherkin `.feature` files and human-readable specification documents (markdown).

## Key Exports

| Export | Type | Description |
|--------|------|-------------|
| `GeneratedFeatureFile` | type | flowId, filePath, content, scenarioCount |
| `GeneratedDocument` | type | documentType, filePath, content |
| `GenerationManifest` | type | featuresGenerated + docsGenerated |
| `GherkinGenerator` | class | Topology → `.feature` files |
| `renderFeature` | function | Pure: TestSuiteDefinition → Gherkin string |
| `SpecificationDocumentGenerator` | class | IR → markdown documents |
| `GenerateGherkinOnTopologyDerived` | class | Policy: topology → invoke both generators |

## Gherkin Generation (GherkinGenerator)

- **GN-01**: Every flow produces a `.feature` file
- **GN-02**: Step keywords match node types (Given=precondition, When=command, Then=event)
- **GN-03**: Exact specification vocabulary preserved
- DataTable rendering for schema contract fields
- `@cucumber/gherkin` parse validation in tests

## Specification Documents (SpecificationDocumentGenerator)

| Document | Content |
|----------|---------|
| `specification.md` | Bounded context overview with aggregate/command/event counts |
| `architecture-palette.md` | Context relationships and building block summary |
| `{context}/inventory.md` | Per-context inventory of aggregates, commands, events, VOs |

## Policy

`GenerateGherkinOnTopologyDerived` conforms to `TopologyDerivedHook` via its `handle(topology, ir)` method. `execute(ir, topology)` returns the `GenerationManifest` for callers who need the result.

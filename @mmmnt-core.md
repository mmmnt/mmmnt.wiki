# @mmmnt/core

**Package**: `packages/core`
**Classification**: Core
**Milestone**: M2 (v0.1.0-m2)

## Responsibility

Parses `.moment` DSL files into a validated Intermediate Representation (IR). Manages manifest configuration. Provides structural validation (SchemaValidator). Optionally imports Sift specification data.

## Key Exports

| Export | Type | Description |
|--------|------|-------------|
| `IntermediateRepresentation` | type | The core data model — contexts, flows, glossary, relationships |
| `ContextDefinition` | type | Bounded context with aggregates, commands, events, value objects |
| `FlowDefinition` | type | Temporal flow with frames and connections |
| `MomentParser` | class | Langium-based parser: `.moment` string → IR |
| `SchemaValidator` | class | Structural validation (SP-01–SP-04) |
| `ManifestReader` | class | YAML manifest reader |
| `SiftSpecificationImporter` | class | Optional Sift import path |
| `MomentValidator` | class | Langium validation checks |
| `RegenerateOnMomentFileChanged` | policy | File watcher → re-parse policy |

## IR Structure

```typescript
interface IntermediateRepresentation {
  contexts: ContextDefinition[];
  flows: FlowDefinition[];
  glossary: GlossaryEntry[];
  relationships: ContextRelationship[];
  metadata: { name: string; version: string; description?: string };
}
```

## Grammar

The Moment DSL grammar is defined in `src/grammar/moment.langium` with 21 constructs:
- **Spatial**: context, aggregate, command, event, value-object, invariant, service, policy, saga, relationship
- **Temporal**: flow, lane, branch-lane, frame, node, crossing, triggered-by, triggers, returns-to, branch, when

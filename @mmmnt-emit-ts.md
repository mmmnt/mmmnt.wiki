# @mmmnt/emit-ts

**Package**: `packages/emit-ts`
**Classification**: Core
**Milestone**: M3 (v0.1.0-m3)

## Responsibility

Emission: specification → TypeScript type definitions, aggregate interfaces, and all test scaffolds (`.spec.ts`). Sole owner of all `.spec.ts` production (SG-01).

## Key Exports

| Export | Type | Description |
|--------|------|-------------|
| `GenerationScope` | type | level: system/context/aggregate, targets? |
| `GenerationResult` | type | filesWritten, filesUnchanged, filesRemoved, dryRun |
| `TypeScriptConvention` | type | fileNaming, directoryStructure, importStyle |
| `TestScaffoldResult` | type | specFilesWritten, scenariosGenerated |
| `TypeScriptEmitter` | class | IR → .types.ts, .aggregate.ts, index.ts |
| `TestScaffoldEmitter` | class | IR + topology → .spec.ts files |
| `EmitTypeScriptOnTopologyDerived` | class | Policy: topology → invoke both emitters |
| `EmitTypeScriptResult` | type | typeScriptOutput + scaffoldOutput |

## TypeScriptEmitter

- **TG-01**: Exact specification vocabulary in emitted types
- **TG-02**: Deterministic — same IR always produces identical output
- **TG-04**: All value object fields `readonly`
- **TG-05**: `dryRun` support
- Safe identifiers (`safePropertyKey`), path sanitization (`safePathSegment`)
- JSDoc sanitization, import deduplication

### Output Structure
```
src/{context-name}/{aggregate-name}.types.ts     — VO, command, event interfaces
src/{context-name}/{aggregate-name}.aggregate.ts  — Aggregate root interface
src/{context-name}/index.ts                       — Re-exports
```

## TestScaffoldEmitter

- **TG-03**: Every flow produces a `.spec.ts` file
- Per-aggregate unit test scaffolds (`describe`/`it`)
- Per-flow integration test scaffolds (`describe`/`it`/`beforeEach`)
- Per-crossing contract test scaffolds with assertion point details
- Invariant violation test case placeholders

### Output Structure
```
__tests__/flows/{flow-name}.spec.ts          — Flow integration scaffolds
__tests__/{context}/{aggregate}.spec.ts      — Aggregate unit scaffolds
```

## Policy

`EmitTypeScriptOnTopologyDerived` conforms to `TopologyDerivedHook` via `handle(topology, ir)`. `execute(ir, topology)` returns `EmitTypeScriptResult`.

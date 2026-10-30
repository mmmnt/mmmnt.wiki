# @mmmnt/core

> The foundation package: Langium-based parser, Intermediate Representation types, custom validators, schema validation, project mode (multi-file loading), manifest reader, Sift import, and file watching.

**Package path:** `packages/core`
**Version:** 0.6.2 -- published to npm as part of the fixed `@mmmnt/*` version group (all packages share one version). The package was first completed at the pre-npm milestone tag `v0.1.0-m2`.
**Runtime dependencies:** `langium` 4.4.0, `chokidar`, `yaml`. Requires Node.js 22 or newer.

---

## Responsibilities

`@mmmnt/core` owns everything from `.moment` text to a validated `IntermediateRepresentation`:

1. **Grammar** -- Langium grammar (`src/grammar/moment.langium`). A file holds any mix of `context`, `flow` and `external` declarations. Context members: `aggregate` (with `state` lines, `command`, `event`, `value-object`, `invariant`), `service`, `policy`, `orchestration` (alias `saga`), `relationship`, `projection`, `query`, `rule`, context-level `value-object`, `term` and `@annotation`. Flows: `lane`/`branch-lane`, `moment`, `when`, node placements with `crosses-to`, `triggered-by`, `triggers`, `returns-to`, modifiers and multiplicity. `gateway` blocks attach to externals, projections, policies and orchestrations. See [[The Moment DSL|The-Moment-DSL]].
2. **Parser** -- `MomentParser` wraps Langium services, produces `ParseResult`
3. **IR** -- All type definitions for the Intermediate Representation
4. **Validation** -- `MomentValidator` (AST-level V- and SP-rules), `SchemaValidator` (IR-level SP-rules), model completeness (V22–V28) and palette conformance (V29–V37)
5. **Project mode** -- `ProjectLoader`, `mergeIrs`, `validateCrossFileReferences`: many `.moment` files loaded as one merged project
6. **Manifest** -- `ManifestReader` parses `.manifest.yaml`; `ManifestScaffolder` and `ManifestUpdater` create and refresh it
7. **Import** -- `SiftSpecificationImporter` converts Sift data to `.moment` files
8. **Infrastructure** -- `FileWatcher` and `RegenerateOnMomentFileChanged` policy

## Exports

```typescript
// IR Types (export * from './ir/index.js')
export type {
  IntermediateRepresentation, SpecificationMetadata,
  GlossaryEntry, ContextRelationship, ExternalDefinition,
  ContextDefinition, AggregateDefinition, CommandDefinition,
  PreconditionDefinition, EventDefinition, ValueObjectDefinition,
  FieldDefinition, InvariantDefinition, DomainServiceDefinition,
  PolicyDefinition, SagaDefinition, SagaTransitionDefinition,
  AnnotationDefinition, ProjectionDefinition, QueryDefinition,
  RuleDefinition, GatewayDefinition, AggregateStatesDefinition,
  OrchestrationCommandDefinition, IssuedCommandDefinition, CompensationDefinition,
  FlowDefinition, LaneDefinition,
  MomentDefinition, MomentEntry, BranchDefinition, MomentSequenceItem,
  ConnectionDefinition, ConnectionType,
  SchemaContract, SchemaFieldDefinition,
  ManifestConfiguration, WatchConfiguration, FileRef, GeneratorConfig,
  ParseResult, ValidationResult, Diagnostic, SourceLocation,
  ImportResult, UpstreamFingerprint,
};

// Services
export { SchemaValidator } from './services/index.js';
export { ManifestReader, ManifestScaffolder, ManifestUpdater } from './manifest/index.js';
export { MomentParser } from './parser/index.js';
export { astToIr } from './parser/ast-to-ir.js';
export { FileWatcher, type FileWatcherOptions } from './infrastructure/index.js';
export { RegenerateOnMomentFileChanged, type RegenerateResult } from './policies/index.js';
export {
  SiftSpecificationImporter,
  type SiftBuildingBlock, type SiftTimelineEvent,
  type SiftImportInput,
} from './import/index.js';

// Project mode
export { ProjectLoader, mergeIrs, validateCrossFileReferences } from './project/index.js';
export type { ProjectLoadResult, MergeResult, CrossFileValidationResult } from './project/index.js';

// Generator registry
export { GeneratorRegistry } from './generators/index.js';
```

The package has a single entry point (`exports: { ".": ... }`). The model completeness and palette conformance checks are not exported; they run inside `MomentParser.parseContent` and `ProjectLoader.loadProject`.

---

## IR Structure

The Intermediate Representation is the central data model that all downstream packages consume.

### Root Type

```typescript
interface IntermediateRepresentation {
  contexts: ContextDefinition[];
  flows: FlowDefinition[];
  glossary: GlossaryEntry[];
  relationships: ContextRelationship[];
  externals?: ExternalDefinition[];   // `external` declarations (ADR-037)
  metadata: SpecificationMetadata;
}

interface ExternalDefinition {
  id: string;
  name: string;
  description: string;
  gateways?: GatewayDefinition[];
}

interface GlossaryEntry {
  term: string;
  definition: string;
  context?: string;                   // filled from `term` declarations
}

interface SpecificationMetadata {
  name: string;
  version: string;
  description?: string;
  generatedAt?: string;
}
```

### Context Types

```typescript
interface ContextDefinition {
  id: string;
  name: string;
  classification?: 'Core' | 'Supporting' | 'Generic' | 'Terminal';
  aggregates: AggregateDefinition[];
  domainServices: DomainServiceDefinition[];
  commands: CommandDefinition[];       // Flattened: includes aggregate commands
  events: EventDefinition[];           // Flattened: includes aggregate events
  policies: PolicyDefinition[];
  sagas: SagaDefinition[];
  valueObjects: ValueObjectDefinition[]; // Flattened: aggregate and context-level VOs
  invariants: InvariantDefinition[];
  description?: string;
  projections?: ProjectionDefinition[];
  queries?: QueryDefinition[];
  rules?: RuleDefinition[];
}

interface ProjectionDefinition {
  id: string;
  name: string;
  sources: string[];                  // events the projection reads
  description?: string;
  fields: FieldDefinition[];
  gateways?: GatewayDefinition[];
}

interface QueryDefinition {
  id: string;
  name: string;
  reads: string[];                    // projections or value objects
  inputs: FieldDefinition[];
  description?: string;
}

interface RuleDefinition {
  id: string;
  description: string;
  enforcedBy: string;
  enforcerKind: 'declared' | 'external'; // a service/query, or an enforcer named in prose
}

interface AggregateDefinition {
  id: string;
  name: string;
  annotations?: AnnotationDefinition[];
  identityField: FieldDefinition;
  commands: CommandDefinition[];
  events: EventDefinition[];
  valueObjects: ValueObjectDefinition[];
  invariants: InvariantDefinition[];
  states?: AggregateStatesDefinition;  // `state initial X` / `state A -> B on Cmd` (ADR-038)
}

interface CommandDefinition {
  id: string;
  name: string;
  annotations?: AnnotationDefinition[];
  inputs: FieldDefinition[];
  preconditions: PreconditionDefinition[];
  emitsEvent: string;
}

interface EventDefinition {
  id: string;
  name: string;
  fields: FieldDefinition[];
}

interface ValueObjectDefinition {
  id: string;
  name: string;
  fields: FieldDefinition[];
}

interface FieldDefinition {
  name: string;
  type: string;
  isArray: boolean;
  required: boolean;
  deprecated?: { reason: string; replacement: string };
}

interface InvariantDefinition {
  id: string;
  description: string;
  scope: string;
}

interface PolicyDefinition {
  id: string;
  name: string;
  trigger: string;                    // the one domain event it reacts to
  action: string;
  chainsTo?: string;                  // required by the grammar
  gateways?: GatewayDefinition[];
}

// Written `orchestration` or `saga`; the IR node kind stays `saga`.
interface SagaDefinition {
  id: string;
  name: string;
  keyword?: 'orchestration' | 'saga';
  trigger: string;                    // the own command named by `invoked-by`
  startEvent?: string;                // trigger of the relay policy that invokes it
  states: string[];
  transitions?: SagaTransitionDefinition[]; // { from, to, onCommand?, onEvent? }
  compensation: string;               // compensation lines as text, `none` when nothing to undo
  timeout: string;
  commands?: OrchestrationCommandDefinition[];
  issues?: IssuedCommandDefinition[]; // { name, external? } -- aggregate command or External.operation
  compensations?: CompensationDefinition[];
  gateways?: GatewayDefinition[];
}

interface GatewayDefinition {
  id: string;
  name: string;
  consumes: string;
  produces: string;
  description?: string;
}
```

`DomainServiceDefinition` (`consumes`, `produces`, `description`), `PreconditionDefinition`, `AnnotationDefinition` and the remaining orchestration types are in `src/ir/context-definition.ts`.

### Flow Types

```typescript
interface FlowDefinition {
  id: string;
  name: string;
  description?: string;
  lanes: LaneDefinition[];
  moments: MomentDefinition[];
  connections: ConnectionDefinition[];
}

interface LaneDefinition {
  id: string;
  label: string;
  contextId: string;
  classification?: string;            // Core | Supporting | Generic | Terminal | External
  isBranch: boolean;
}

interface MomentDefinition {
  id: string;
  name: string;
  contextEntries: MomentEntry[];
  branches?: BranchDefinition[];
  terminal?: boolean;
  isBranch?: boolean;                 // declared with `[branch]`
  sequence?: MomentSequenceItem[];    // textual order of entries and when blocks
}

interface MomentEntry {
  contextId: string;
  nodeName: string;
  nodeKind: 'command' | 'event' | 'policy' | 'saga' | 'projection' | 'query';
  multiplicity?: number | string;
  optional?: boolean;
  terminal?: boolean;
}

interface BranchDefinition {
  condition: string;
  lane?: string;                      // `when <condition> [<lane>]`
  entries: MomentEntry[];
}
```

### Connection Types

```typescript
type ConnectionType = 'crosses-to' | 'triggered-by' | 'triggers' | 'returns-to';

// Discriminated union: crosses-to connections carry a SchemaContract.
// Shared endpoint fields: id, sourceMomentId, targetContextId, eventId,
// sourceNodeName?, targetNodeName?, targetMomentId?, branchCondition?
type ConnectionDefinition =
  | { /* endpoints */ connectionType: 'crosses-to'; schemaContract: SchemaContract }
  | { /* endpoints */ connectionType: Exclude<ConnectionType, 'crosses-to'>;
      targetMomentLabel?: string };

interface SchemaContract {
  eventType: string;
  version?: string;
  fields: SchemaFieldDefinition[];
  relationshipType: string;
}

interface SchemaFieldDefinition {
  name: string;
  type: string;
  required: boolean;
}
```

---

## MomentParser

The parser wraps Langium services to provide a simple `parseContent(content, filePath?)` API. When `filePath` is given, the spec name is its basename and diagnostics carry the path:

```typescript
import { MomentParser } from '@mmmnt/core';

const parser = new MomentParser();
const result = await parser.parseContent(momentFileContent, 'specs/ordering.moment');

if (result.success) {
  const ir = result.ir!;
  console.log(`Parsed ${ir.contexts.length} contexts, ${ir.flows.length} flows`);
} else {
  for (const diag of result.diagnostics) {
    console.error(`${diag.severity}: ${diag.message}`);
  }
}
```

### ParseResult

```typescript
interface ParseResult {
  ir?: IntermediateRepresentation;
  diagnostics: Diagnostic[];
  success: boolean;
}

interface Diagnostic {
  severity: 'error' | 'warning' | 'info';
  message: string;
  source?: SourceLocation;   // { file, line, column, endLine?, endColumn? }, 1-based
  ruleId?: string;
}
```

The parser collects lexer errors, parser errors, and validation diagnostics into a single array. If any diagnostic has `severity: 'error'`, `success` is `false` and `ir` is undefined.

When a file declares both contexts and flows, its own declarations serve as the cross-file context, so the cross-file rules below run on that single file. When a file declares contexts, the parser then runs `SchemaValidator`, model completeness (V22–V28) and palette conformance (V29–V37) on its IR and reports their findings as **warnings**: a single file cannot see its siblings. Over a merged project the same V22–V39 findings are **errors** (see [Project Mode](#project-mode)).

---

## Validator Rules

### MomentValidator (AST-level, runs during parsing)

These are Langium validation checks registered on AST node types:

#### Intra-file Rules

| Rule | Node Type | Severity | Description |
|------|-----------|----------|-------------|
| SP-03 | `ContextCrossing` | Error | Crossing contract must contain at least one field |
| V2 | `ContextCrossing` | Error | `crosses-to` must not target a `branch-lane` |
| V7 | `NodePlacement` | Error | Optional nodes must not have `crosses-to` |
| V8 | `NodePlacement` | Error / Warning | Terminal node must be the last in its block (error); a terminal node textually followed by a `when` block in the same moment (warning) |
| V10 | `MomentDeclaration` | Error | Moment must contain at least one node or when block |
| V12 | `FieldDeclaration`, `InputField` | Warning | A deprecated field's replacement must exist as a sibling field |
| V13 | `NodePlacement` | Error | Lane ID must match a declared lane in the flow |
| V16 | `FlowDeclaration` | Warning | Branch-lane not referenced in any when block or moment |
| V17 | `FlowDeclaration` | Warning | One `returns-to` loop nests inside or crosses another |
| V18 | `AnnotationDeclaration` | Error | Annotation name must be `@classification`, `@retention` or `@encryption` |
| V19 | `ContextDeclaration`, `AggregateDeclaration` | Warning | A trailing annotation classifies nothing |
| V20 | `NodePlacement` | Warning | Declared `triggers` / `triggered-by` direction contradicts flow order |

V3, V4 and V15 are not implemented. V21 is retired: an orchestration step names a command, which V34 checks.

#### Cross-file Rules (require `CrossFileContext`)

| Rule | Severity | Description |
|------|----------|-------------|
| SP-01 | Error | Lane labels must match declared context names |
| SP-02 | Error | Crossing event must be declared in the source or target context |
| V1 | Error | Node name must resolve to a declared building block |
| V5 | Error | `triggered-by` must reference a node from a prior moment |
| V6 | Error | `returns-to` must reference an existing prior moment label |
| V9 | Error | `crosses-to` only valid on event nodes |
| V11 | Error | Multiplicity `(× N)` only valid on event nodes |
| V14 | Warning | Partnership crossings should have bidirectional obligations |

### SchemaValidator (IR-level, runs post-parsing)

Pure validation on the IR structure, no I/O:

```typescript
import { SchemaValidator } from '@mmmnt/core';

const validator = new SchemaValidator();
const result = validator.validate(ir);

if (!result.valid) {
  for (const diag of result.diagnostics) {
    console.error(`${diag.ruleId}: ${diag.message}`);
  }
}
```

| Rule | Description |
|------|-------------|
| SP-01 | Crossing connections reference known context IDs in the IR |
| SP-02 | Crossing events are declared by the source or the target context |
| SP-03 | Crossing connections have non-empty schema contracts |
| SP-04 | `returns-to` connections target a moment that precedes the source moment (by index) |

The `validateManifestFiles` method checks file existence on disk (SP-05):

```typescript
const fileResult = validator.validateManifestFiles(
  manifest.contexts.concat(manifest.flows),
  (path) => fs.existsSync(path)
);
```

### Model Completeness (V22–V28, ADR-037)

Name checks across declarations, run on the IR. Warnings per file, errors over a merged project.

| Rule | Description |
|------|-------------|
| V22 | A projection's `sources` must be declared events |
| V23 | A query's `reads` must be declared projections or value objects |
| V24 | A rule `enforced-by` an identifier must name a service or query of its context |
| V25 | A value object is declared at most once per context |
| V26 | A glossary `term` is defined at most once per context |
| V27 | Relationship ends must be declared contexts or externals; a lane classified `[External]` must name a declared external |
| V28 | A service's `consumes` / `produces` must be declared events or value objects |

### Palette Conformance (V29–V37, ADR-038)

Same severity split as V22–V28.

| Rule | Description |
|------|-------------|
| V29 | A policy's `chains-to` must be a command of an aggregate or an orchestration |
| V30 | A policy's `trigger` must be a declared domain event |
| V31 | An orchestration command must not `emits` an event |
| V32 | An orchestration's `invoked-by` must be one of its own commands |
| V33 | An orchestration's `issues` must name aggregate commands or `<External>.<operation>` of a declared external |
| V34 | A step `-> To on Command` must be on one of its own commands, and some policy must chain to that command |
| V35 | Compensation: `compensation none` stands alone; `compensation on` names an own command; its `issues` resolve as in V33 |
| V36 | Aggregate states: exactly one `state initial`; transitions on the aggregate's own commands; every state reachable from the initial state |
| V37 | A gateway's `consumes` / `produces` must be declared events or value objects |
| V38 | Every aggregate command `emits` an event declared somewhere in the model. |
| V39 | Every `triggers` target is a node placed in the same flow (`triggered-by` targets are checked by V5). |

---

## Project Mode

A model directory can be loaded as one project (ADR-038 §5). The CLI's read-only commands, `serve --project` and `reconcile` use this path when given a directory.

```typescript
import { ProjectLoader } from '@mmmnt/core';

const loader = new ProjectLoader();
const result = await loader.loadProject([
  'model/contexts/memory.moment',
  'model/contexts/retrieval.moment',
  'model/flows/recall.moment',
]);
// result: { success, ir, diagnostics, filesParsed, filesErrored }
```

`loadProject(filePaths, metadataOverride?)`:

1. Sorts the paths lexicographically for a deterministic merge order
2. Parses each file independently; a file with errors is counted in `filesErrored` and left out of the merge, and its diagnostics carry its path
3. Merges the successful IRs with `mergeIrs` (PM-01: a context name may be declared in only one file), resolving node kinds and relationship ends across files and binding each orchestration step to the event of the relay policy that invokes it
4. Runs `validateCrossFileReferences` on the merged IR, then V22–V39 as errors (replacing the per-file advisories)

`success` is `false` if any diagnostic is an error, so a merged project fails on any file's error.

| Rule | Description |
|------|-------------|
| PM-00 | A file could not be read |
| PM-01 | Duplicate context name across files |
| PM-02 | A lane names a context that no loaded file defines (branch, `Terminal` and `External` lanes are skipped) |
| PM-03 | A connection targets an undefined context |
| PM-04 | A crossing event is not declared in the target context |
| PM-05 | A node references an undefined context |
| PM-06 | A relationship end is neither a defined context nor an external |
| PM-07 | A flow node is not a building block of its lane's context |

---

## ManifestReader

Parses `.manifest.yaml` (the file `moment init` creates, via `ManifestScaffolder`) into a `ManifestConfiguration`:

```typescript
import { ManifestReader } from '@mmmnt/core';

const reader = new ManifestReader();
const config = reader.readManifest('path/to/.manifest.yaml');

console.log(config.name);       // "my-domain"
console.log(config.version);    // "0.0.0"
console.log(config.contexts);   // [{ name: "Ordering", path: ".moment/ordering.moment" }, ...]
console.log(config.generators); // [{ format: "typescript", outputDir: "src/generated" }, ...]
console.log(config.watch);      // { enabled: true, debounceMs: 300, paths: [...] }
```

### ManifestConfiguration Type

```typescript
interface ManifestConfiguration {
  name: string;
  version: string;
  description?: string;
  contexts: FileRef[];
  flows: FileRef[];
  generators: GeneratorConfig[];
  watch: WatchConfiguration;
}

interface FileRef {
  name: string;
  path: string;
}

interface GeneratorConfig {
  format: 'typescript' | 'gherkin' | 'markdown';
  outputDir: string;
}

interface WatchConfiguration {
  enabled: boolean;
  debounceMs: number;
  paths: string[];
}
```

Missing `version` defaults to `0.0.0`; a missing `watch` block yields `{ enabled: false, debounceMs: 300, paths: [] }`. The reader validates (throwing an `Error` on failure):
- Root must be a YAML object
- `contexts` and `flows` must be arrays of `{ name, path }` objects
- Generator formats must be one of: `typescript`, `gherkin`, `markdown`
- All referenced files must exist on disk (SP-05 validation at read time)

---

## SiftSpecificationImporter

Converts Complai Sift Event Storming data into `.moment` file content and manifest entries. This is the optional import path -- no `@mmmnt` package depends on Sift at runtime.

```typescript
import { SiftSpecificationImporter, type SiftImportInput } from '@mmmnt/core';

const importer = new SiftSpecificationImporter();

const input: SiftImportInput = {
  sourceProduct: 'complai-sift',
  sourceVersion: '2.1.0',
  buildingBlocks: [
    {
      contextName: 'Ordering',
      classification: 'Core',
      aggregates: [{
        name: 'Order',
        identityField: { name: 'orderId', type: 'UUID' },
        commands: [{ name: 'PlaceOrder', inputs: [...], emitsEvent: 'OrderPlaced' }],
        events: [{ name: 'OrderPlaced', fields: [...] }],
        valueObjects: [],
      }],
    },
  ],
  timelineEvents: [
    {
      flowName: 'order-placed',
      lanes: [{ id: 'ordering', label: 'Ordering' }],
      frames: [{ label: 'Order submission', nodes: [...] }],
    },
  ],
};

// Generate ImportResult with file references and fingerprint
const result = importer.import(input);

// Generate actual .moment file content
const contextContent = importer.generateContextFile(input.buildingBlocks[0]);
const flowContent = importer.generateFlowFile(input.timelineEvents[0]);
```

### ImportResult

```typescript
interface ImportResult {
  contextFiles: FileRef[];
  flowFiles: FileRef[];
  manifestEntries: FileRef[];
  fingerprint: UpstreamFingerprint;
  diagnostics: Diagnostic[];
}

interface UpstreamFingerprint {
  source: string;      // e.g., "complai-sift"
  version: string;     // e.g., "2.1.0"
  hash: string;        // SHA-256 of the input
  importedAt: string;  // ISO timestamp
}
```

---

## FileWatcher

Uses chokidar to watch `.moment` and `.yaml` files with debouncing:

```typescript
import { FileWatcher } from '@mmmnt/core';

const watcher = new FileWatcher({
  config: { enabled: true, debounceMs: 300, paths: ['contexts/', 'flows/'] },
  rootDir: '/path/to/project',
  onFileChange: (filePath) => console.log(`Changed: ${filePath}`),
});

watcher.start();
// watcher.isRunning === true
watcher.stop();
```

The watcher:
- Filters for `.moment`, `.yaml`, `.yml` extensions
- Does nothing when `config.enabled` is `false`
- Debounces rapid changes (configurable `debounceMs`), then calls `onFileChange` once per distinct changed path
- Watches for `add`, `change`, and `unlink` events

---

## RegenerateOnMomentFileChanged

A policy that reads a changed file and re-parses it:

```typescript
import { RegenerateOnMomentFileChanged } from '@mmmnt/core';

const policy = new RegenerateOnMomentFileChanged();
const result = await policy.onFileChanged('contexts/ordering.moment');
// result: { filePath: string, parseResult: ParseResult }
```

This is the entry point for the file watcher integration. The application layer connects `FileWatcher.onFileChange` to `RegenerateOnMomentFileChanged.onFileChanged`, then feeds the resulting IR into the derivation pipeline.

## Further Reading

- [[The Moment DSL|The-Moment-DSL]] -- complete DSL reference
- [[Pipeline]] -- how parsing feeds the reactive pipeline
- [[@mmmnt/derive|@mmmnt-derive]] -- what happens after parsing

# @mmmnt/core

> The foundation package: Langium-based parser, Intermediate Representation types, custom validators, schema validation, manifest reader, Sift import, and file watching.

**Package path:** `packages/core`
**Milestone:** M2 (v0.1.0-m2)

---

## Responsibilities

`@mmmnt/core` owns everything from `.moment` text to a validated `IntermediateRepresentation`:

1. **Grammar** -- 21-construct Langium grammar (`src/grammar/moment.langium`)
2. **Parser** -- `MomentParser` wraps Langium services, produces `ParseResult`
3. **IR** -- All type definitions for the Intermediate Representation
4. **Validation** -- `MomentValidator` (AST-level V-rules) and `SchemaValidator` (IR-level SP-rules)
5. **Manifest** -- `ManifestReader` parses `moment.manifest.yaml`
6. **Import** -- `SiftSpecificationImporter` converts Sift data to `.moment` files
7. **Infrastructure** -- `FileWatcher` and `RegenerateOnMomentFileChanged` policy

## Exports

```typescript
// IR Types
export type {
  IntermediateRepresentation, SpecificationMetadata,
  GlossaryEntry, ContextRelationship,
  ContextDefinition, AggregateDefinition, CommandDefinition,
  PreconditionDefinition, EventDefinition, ValueObjectDefinition,
  FieldDefinition, InvariantDefinition, DomainServiceDefinition,
  PolicyDefinition, SagaDefinition,
  FlowDefinition, FrameDefinition, FrameEntry, BranchDefinition,
  ConnectionDefinition, ConnectionType,
  SchemaContract, SchemaFieldDefinition,
  ManifestConfiguration, WatchConfiguration, FileRef, GeneratorConfig,
  ParseResult, ValidationResult, Diagnostic, SourceLocation,
  ImportResult, UpstreamFingerprint,
} from './ir/index.js';

// Services
export { SchemaValidator } from './services/index.js';
export { ManifestReader } from './manifest/index.js';
export { MomentParser } from './parser/index.js';
export { astToIr } from './parser/ast-to-ir.js';
export { FileWatcher, type FileWatcherOptions } from './infrastructure/index.js';
export { RegenerateOnMomentFileChanged, type RegenerateResult } from './policies/index.js';
export {
  SiftSpecificationImporter,
  type SiftBuildingBlock, type SiftTimelineEvent,
  type SiftImportInput,
} from './import/index.js';
```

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
  metadata: SpecificationMetadata;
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
  valueObjects: ValueObjectDefinition[]; // Flattened: includes aggregate VOs
  invariants: InvariantDefinition[];
}

interface AggregateDefinition {
  id: string;
  name: string;
  identityField: FieldDefinition;
  commands: CommandDefinition[];
  events: EventDefinition[];
  valueObjects: ValueObjectDefinition[];
  invariants: InvariantDefinition[];
}

interface CommandDefinition {
  id: string;
  name: string;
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
}

interface InvariantDefinition {
  id: string;
  description: string;
  scope: string;
}
```

### Flow Types

```typescript
interface FlowDefinition {
  id: string;
  name: string;
  description?: string;
  frames: FrameDefinition[];
  connections: ConnectionDefinition[];
}

interface FrameDefinition {
  id: string;
  name: string;
  contextEntries: FrameEntry[];
  branches?: BranchDefinition[];
  terminal?: boolean;
}

interface FrameEntry {
  contextId: string;
  nodeName: string;
  nodeKind: 'command' | 'event' | 'policy' | 'saga' | 'projection';
  multiplicity?: number | string;
  optional?: boolean;
  terminal?: boolean;
}

interface BranchDefinition {
  condition: string;
  entries: FrameEntry[];
}
```

### Connection Types

```typescript
type ConnectionType = 'crosses-to' | 'triggered-by' | 'triggers' | 'returns-to';

// Discriminated union: crosses-to connections carry a SchemaContract
type ConnectionDefinition =
  | { id; sourceFrameId; targetContextId; eventId;
      connectionType: 'crosses-to'; schemaContract: SchemaContract }
  | { id; sourceFrameId; targetContextId; eventId;
      connectionType: Exclude<ConnectionType, 'crosses-to'>; targetFrameLabel? };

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

The parser wraps Langium services to provide a simple `parseContent` API:

```typescript
import { MomentParser } from '@mmmnt/core';

const parser = new MomentParser();
const result = await parser.parseContent(momentFileContent);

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
  source?: SourceLocation;
  ruleId?: string;
}
```

The parser collects lexer errors, parser errors, and validation diagnostics into a single array. If any diagnostic has `severity: 'error'`, `success` is `false` and `ir` is undefined.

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
| V8 | `NodePlacement` | Error | Terminal node must be the last in its block |
| V10 | `Frame` | Error | Frame must contain at least one node or when block |
| V13 | `NodePlacement` | Error | Lane ID must match a declared lane in the flow |
| V16 | `FlowDeclaration` | Warning | Branch-lane not referenced in any when block or frame |
| V17 | `FlowDeclaration` | Warning | Flow contains more than one `returns-to` connection |

#### Cross-file Rules (require `CrossFileContext`)

| Rule | Severity | Description |
|------|----------|-------------|
| SP-01 | Error | Lane labels must match declared context names |
| SP-02 | Error | Crossing event must be declared in the target context |
| V1 | Error | Node name must resolve to a declared building block |
| V5 | Error | `triggered-by` must reference a node from a prior frame |
| V6 | Error | `returns-to` must reference an existing prior frame label |
| V9 | Error | `crosses-to` only valid on event nodes |
| V11 | Error | Multiplicity `(xN)` only valid on event nodes |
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
| SP-02 | Crossing events exist in the target context's event list |
| SP-03 | Crossing connections have non-empty schema contracts |
| SP-04 | `returns-to` connections target a frame that precedes the source frame (by index) |

The `validateManifestFiles` method checks file existence on disk (SP-05):

```typescript
const fileResult = validator.validateManifestFiles(
  manifest.contexts.concat(manifest.flows),
  (path) => fs.existsSync(path)
);
```

---

## ManifestReader

Parses `moment.manifest.yaml` into a `ManifestConfiguration`:

```typescript
import { ManifestReader } from '@mmmnt/core';

const reader = new ManifestReader();
const config = reader.readManifest('path/to/moment.manifest.yaml');

console.log(config.name);       // "ecommerce-example"
console.log(config.version);    // "1.0.0"
console.log(config.contexts);   // [{ name: "Ordering", path: "contexts/ordering.moment" }, ...]
console.log(config.generators); // [{ format: "typescript", outputDir: "generated/ts" }, ...]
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

The reader validates:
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
- Debounces rapid changes (configurable `debounceMs`)
- Consolidates multiple changes into batch callbacks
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

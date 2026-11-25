# Pipeline

This page follows a model through each stage, from `.moment` text to the outputs, with the functions and classes each stage uses. [[Architecture Overview|Architecture-Overview]] has the same flow as one diagram.

```
.moment files
  -> 1. load and parse      @mmmnt/core      loadSpecification, MomentParser, ProjectLoader
  -> 2. validate            @mmmnt/core      syntax rules, then model rules
  -> IntermediateRepresentation
  -> 3. derive              @mmmnt/derive    deriveTopology, scenarios, catalogs, TopologyEmitter
  -> 4. generate and emit   @mmmnt/generate, @mmmnt/emit-ts
  -> 5. schemas             @mmmnt/schema    emitPayloadSchemas
  -> 6. board               @mmmnt/board     projectBoard, boardFiles
  -> 7. visualise, test, sync  @mmmnt/viz, @mmmnt/harness, @mmmnt/sync
```

Each stage reads the IR. None reads `.moment` text, so the grammar is parsed once.

## The whole pipeline in code

This runs against the [[Getting Started|Getting-Started]] model in `model/`. It is the same sequence `moment generate` runs.

```typescript
import { loadSpecification } from '@mmmnt/core';
import { deriveTopology } from '@mmmnt/derive';
import { GherkinGenerator, SpecificationDocumentGenerator } from '@mmmnt/generate';
import { TypeScriptEmitter, TestScaffoldEmitter } from '@mmmnt/emit-ts';

const { ir } = await loadSpecification('model/');
if (!ir) throw new Error('the model does not parse');

const topology = deriveTopology(ir);
const features = new GherkinGenerator().generate(ir, topology);
const docs = new SpecificationDocumentGenerator().generate(ir);
const types = new TypeScriptEmitter().emit(ir, { scope: { level: 'system' } });
const scaffolds = new TestScaffoldEmitter().emit(ir, topology);

console.log(features.featuresGenerated.map((f) => f.filePath));
// [ 'features/n1-checkout.feature' ]
console.log([...types.files.keys()].length, 'TypeScript file(s)');
// 7 TypeScript file(s)
console.log([...scaffolds.files.keys()]);
// [ '__tests__/flows/n1-checkout.spec.ts', '__tests__/ordering/order.spec.ts',
//   '__tests__/fulfillment/shipment.spec.ts' ]
```

The libraries return file contents in memory. The CLI writes them.

## Stage 1: load and parse

`loadSpecification(path)` loads a file or a directory, the way every CLI command does:

- **A file** goes to `MomentParser.parseContent(text, path)`. The Langium grammar parses it with error recovery, and `astToIr` turns the syntax tree into the IR.
- **A directory** goes to `ProjectLoader.loadProject(files)`. Every `.moment` file beneath it, in sorted path order, is parsed on its own. `mergeIrs` merges the results, keeping externals and resolving node kinds and relationship ends across files. `validateCrossFileReferences` then checks names over the merged IR.

The result is a `LoadedSpecification`: a `ParseResult` (`{ ir, diagnostics, success }`) plus `isProject` and `files`. Errors make `success` false. Warnings do not. Each diagnostic has a 1-based line and column. Since 0.15.0, a diagnostic from a validation rule carries the rule's id in `ruleId` at both levels: V1 to V58, SP-01 to SP-03 and the PM checks. A syntax-level message also still begins with the id (`V55: ...`).

`moment watch` adds a loop around this stage. `FileWatcher` reports changes to `.moment` and YAML files after a debounce (`watch.debounceMs` in the manifest; `moment init` writes 300). `RegenerateOnMomentFileChanged.onFileChanged(path)` re-parses the file, and on success the CLI runs `generate` and `emit-ts` for it.

## Stage 2: validate

Validation runs inside parsing, at two levels:

| Level | Rules | Runs on | Severity |
| --- | --- | --- | --- |
| Syntax | V1 to V20, V52 to V55 | Each file, as Langium validation | Fixed: the same in a file and in a project |
| Model | V22 to V51, V56 to V58 | The whole IR | Warnings for a single file that declares contexts; errors over a project |
| Structural | SP-01 to SP-03 | `SchemaValidator.validate`, and the parser | |
| Project | PM checks | `ProjectLoader` | For example PM-04: a crossing event that neither its source nor its target context declares, a warning |

A model rule compares names across declarations, so it cannot be sure about one file: the missing name may be in another. That is why a model rule is a warning on a file and an error on a project. The newest, V58, checks each crossing's `contract`: every field it names is a field of the crossing event, the one the source context declares, else the target context's. The rule tables are on [[@mmmnt/core|@mmmnt-core]].

PM-04 used to accept only an event the target context declares. A crossing carries the source context's event, so it warned on every crossing of TicketWave. Since 0.15.0 it accepts either context, as SP-02 does.

## Stage 3: derive

`@mmmnt/derive` turns the IR into what a team would otherwise write by hand.

```typescript
import { deriveTopology, generateAllScenarios, deriveNegativeScenarios } from '@mmmnt/derive';

const topology = deriveTopology(ir, '2026-01-01T00:00:00.000Z');
const flow = ir.flows[0];
const scenarios = [...generateAllScenarios(ir, flow), ...deriveNegativeScenarios(ir, flow)];

console.log(topology.suites.length, 'suite(s)');
// 1 suite(s)
console.log(scenarios.map((s) => `${s.kind}: ${s.scenarioLabel}`));
// [ 'happy: Happy Path: N1 - Checkout',
//   'variant: Variant: N1 - Checkout [outOfStock]',
//   'negative: Failure: An order is placed once not met' ]
```

| Function | What it derives |
| --- | --- |
| `deriveTopology(ir, derivedAt?)` | A `TestSuiteTopology`: one suite per flow, a test case per moment and per branch arm, setup steps, and assertion points (`payload`, `state`, `command`, `event`, `crossing`, `saga`, `policy-chain`). Pure when `derivedAt` is given. |
| `generateAllScenarios(ir, flow)` | One `happy`, `variant` or `failure` scenario per distinct path. A path stops at a `[terminal]` or `[outcome]` placement. Each `returns-to` loop is unrolled once. |
| `deriveNegativeScenarios(ir, flow)` | One `negative` scenario per (command, precondition, cause), over every path (ADR-042). |
| `deriveTimeoutScenarios(ir, flow)` | One `timeout` scenario per saga in the flow that declares a timeout, with its compensation. |
| `generateSimulationScenario(ir, flow, options)` | One scenario for one chosen path (`branchSelections`). |
| `generateEventCatalog`, `generateImpactAnalysis`, `generateSagaStateMachines`, `generatePolicyDefinitions` | The catalogs `moment simulate --out-dir` writes beside the scenarios. |
| `TopologyEmitter.emit(ir, flow)` | The `SimulationTopology` of one flow: lanes, frames, connections, branch predicates and the context map. This is the drawing and routing contract [Facet](https://facet.mmmnt.dev) reads. |

How a scenario is built:

- Each placed node becomes one event: `SimProcess.<Command>` for a command, `SimQuery.<Query>`, `SimProjection.<Name>`, or the event's own name.
- Payload fields get sample values of their type. A `UUID` is a version 8 UUID made from the SHA-256 of the field name, so a field has the same value in every payload and on every run.
- A scenario's `kind` comes from the path: `happy` takes the first arm of every branch; `variant` ends at an `[outcome]` placement or at no exit (ADR-043); `failure` ends at `[terminal]`.
- A negative scenario ends with `SimFailure.<Command>.PreconditionViolation`. A timeout ends with `SimSaga.<Saga>.TimedOut`, then `SimSaga.<Saga>.Compensated` unless the compensation is `none`.
- Every event inside a selected arm carries the arm's condition in `payload.$branch`, exported as `BRANCH_KEY` (ADR-046). A topology connection declared inside an arm carries that arm (ADR-044).
- The events of one outcome of a multi-event command take the command step as their cause and share its timestamp (ADR-041).
- A policy condition is reflected in the payload of the trigger occurrence a placed reaction names (ADR-045, ADR-050).

`moment serve` serves the topology and the scenarios to Facet over WebSocket on port 4321. `moment simulate --all --out-dir <dir>` writes them as files with a `manifest.json` for Facet. A scenario file is named with the same slug as the topology file (`scenario-n5-seat-request-0.json`); the `scenarioId` inside keeps the flow name, and `manifest.json` lists each file.

## Stage 4: generate and emit

`@mmmnt/generate` and `@mmmnt/emit-ts` both read the IR and the topology. They do not depend on each other. Since 0.15.0, `@mmmnt/generate` depends on `@mmmnt/schema` for the AsyncAPI payloads.

| Class or function | Package | Output |
| --- | --- | --- |
| `GherkinGenerator.generate(ir, topology)` | generate | A `GenerationManifest`: one `features/<flow>.feature` per flow, a scenario per moment and branch arm. A crossing contract and an emitted event's payload are tables, a row of field names over a row of types. `scenarioCount` is the number of `Scenario:` blocks the feature renders |
| `SpecificationDocumentGenerator.generate(ir)` | generate | `specification.md`: contexts, the domain model, the read side, terms, externals, and Mermaid diagrams of the context map and each flow |
| `generateAsyncApiSpec(ir)` | generate | `asyncapi.yaml`, written by `moment simulate --out-dir`. Each payload is a closed object typed by `@mmmnt/schema`, with value objects under `components.schemas` |
| `generateCucumberJson(...)` | generate | Cucumber JSON, printed by `moment cucumber-json` with each scenario's status from the structural checks. A step's `line` is the line it is on in the feature |
| `TypeScriptEmitter.emit(ir, options)` | emit-ts | `src/<context>/<aggregate>.types.ts`, `.aggregate.ts` and `index.ts` per context, `read-model.types.ts` when the context has context-level value objects, projections or queries, and `src/index.ts`. The files compile under `tsc --strict`: `UUID`, `Date` and `DateTime` are `string`, `Money` is `number`, and a file imports each type it names from the file that declares it |
| `TestScaffoldEmitter.emit(ir, topology)` | emit-ts | `__tests__/<context>/<aggregate>.spec.ts` per aggregate, and `__tests__/flows/<flow>.spec.ts` per flow whose test cases have assertion points |

A flow always gets a `.feature` file. It gets a flow scaffold only when its test cases have assertion points. TicketWave gets 8 features and 5 flow scaffolds; its 16 aggregates get 16 aggregate scaffolds.

An application can also chain these stages through policies instead of calling each one. `DeriveOnSpecificationParsed` derives the topology and calls each `onTopologyDerived` hook; `GenerateGherkinOnTopologyDerived.handle` and `EmitTypeScriptOnTopologyDerived.handle` are such hooks:

```typescript
import { DeriveOnSpecificationParsed } from '@mmmnt/derive';
import { GenerateGherkinOnTopologyDerived } from '@mmmnt/generate';
import { EmitTypeScriptOnTopologyDerived } from '@mmmnt/emit-ts';

const gherkin = new GenerateGherkinOnTopologyDerived();
const typescript = new EmitTypeScriptOnTopologyDerived();
const derive = new DeriveOnSpecificationParsed({
  onTopologyDerived: [gherkin.handle.bind(gherkin), typescript.handle.bind(typescript)],
});

const topology = await derive.execute(ir);
```

The hooks run in parallel through `Promise.all`. The CLI does not use these policies; it calls each stage directly.

## Stage 5: schemas

`emitPayloadSchemas(ir)` from `@mmmnt/schema` returns `{ schemas, diagnostics }`: one closed JSON Schema (draft 2020-12, `additionalProperties: false`) per event, aggregate events and process events alike. A value object an event reaches is written once under `$defs`. The field forms of ADR-049 map to schema keywords: optional fields leave `required`, code sets become `enum`, maps become `additionalProperties`, a pattern becomes `pattern`, an encrypted field becomes `{ dataKeyId, ciphertext }`. A field whose type the model does not declare is a diagnostic, and `moment schema emit` then exits 1 and writes nothing.

The same package holds `SchemaRegistry` (the field lifecycle: active, deprecated, end-of-life, removed), `ConsumptionManifest` and `CodexRuleEvaluator`. `moment schema status` reports the lifecycle.

## Stage 6: board

`projectBoard(ir, options)` from `@mmmnt/board` projects the IR onto a numbered event-storming board (ADR-047, ADR-048) and returns `{ frames, manifest, notices }`. `boardFiles(projection)` turns it into files: `board.svg` with every frame at its place, one SVG per frame, and `manifest.json`. `moment board` writes them.

- Frames, in order: `legend`, `grammar`, `context-map`, `context-C<n>` and its `aggregate-<Name>` frames, `services-C<n>`, `projection-query`, `policies`, `invariant-coverage`, and one `thread-<id>` per flow. A frame with nothing to draw is omitted.
- A thread has the flow's moments as columns and the contexts it crosses as rows.
- Flows are numbered by the id token at the start of their name (`N5 - Seat request`). A flow with no id, or two flows with one id, throws `BoardNumberingError`, and `moment board` exits 1.
- The manifest lists every frame, node and edge, and the IR paths the board does not draw, each with a reason.

The board package writes nothing itself and never talks to Miro. Loading the SVGs onto a board is a separate step.

## Stage 7: visualise, test and sync

| Command | Package | What it does |
| --- | --- | --- |
| `moment viz` | `@mmmnt/viz` | `VizEmitter` builds a `viz:initial-load` message: a session and a `VizDataEnvelope` with the context map and flow timelines. |
| `moment test` | `@mmmnt/harness` | `TestRunner` runs the derived suites as structural checks against the model. |
| `moment sync status`, `propose`, `accept`, `reject` | `@mmmnt/sync` | `ASTDiffEngine` compares the TypeScript `TypeScriptEmitter` implies with the files on disk. Proposals and decisions are kept in `.domain/`. See [[Architecture Overview|Architecture-Overview#implementation-sync]]. |
| `moment reconcile` | `@mmmnt/sync` | Classifies upstream drift from a Sift export as `APPLIED`, `DRIFT` or `BREAKING`. |

## Determinism

The same model gives the same output:

1. Parsing the same text gives the same IR. `astToIr` is a pure transformation.
2. Project files are merged in sorted path order.
3. `deriveTopology(ir, derivedAt)` is pure when `derivedAt` is given. Without it, only the timestamp in the metadata changes.
4. The generators, emitters, schema emitter and board renderer have no randomness.

Generated files can be committed and diffed. CI relies on this: it regenerates the TicketWave scenarios and fails when they differ from `examples/ticketwave/facet/` (see [[CI/CD|CI-CD]]).

# Package Reference

Moment is eleven `@mmmnt/*` packages on npm and a VS Code extension. The `@mmmnt/*` packages are one fixed version group: every release publishes all of them at the same version, now **0.15.0**. Each package has its own wiki page, generated from its `README.md` on every push to `main`.

## Packages

| Package | Version | Page | What it does |
| --- | --- | --- | --- |
| `@mmmnt/cli` | 0.15.0 | [[@mmmnt/cli\|@mmmnt-cli]] | The `moment` command |
| `@mmmnt/core` | 0.15.0 | [[@mmmnt/core\|@mmmnt-core]] | Parser and intermediate representation for the Moment language; validation, project loading, Sift import, manifest and file watching |
| `@mmmnt/derive` | 0.15.0 | [[@mmmnt/derive\|@mmmnt-derive]] | Test topology, simulation scenarios, event catalogs and impact analysis |
| `@mmmnt/generate` | 0.15.0 | [[@mmmnt/generate\|@mmmnt-generate]] | Gherkin scenarios, specification documents, AsyncAPI contracts and Cucumber JSON |
| `@mmmnt/emit-ts` | 0.15.0 | [[@mmmnt/emit-ts\|@mmmnt-emit-ts]] | TypeScript types and test scaffolds |
| `@mmmnt/harness` | 0.15.0 | [[@mmmnt/harness\|@mmmnt-harness]] | Test execution with event replay and contract assertion |
| `@mmmnt/schema` | 0.15.0 | [[@mmmnt/schema\|@mmmnt-schema]] | Payload JSON Schemas and schema lifecycle governance |
| `@mmmnt/sync` | 0.15.0 | [[@mmmnt/sync\|@mmmnt-sync]] | Drift detection between model and implementation, proposals, and reconciliation |
| `@mmmnt/viz` | 0.15.0 | [[@mmmnt/viz\|@mmmnt-viz]] | Context map and flow timeline visualisation |
| `@mmmnt/board` | 0.15.0 | [[@mmmnt/board\|@mmmnt-board]] | The model projected onto an event-storming board, one SVG per frame plus a manifest |
| `@mmmnt/mcp` | 0.15.0 | [[@mmmnt/mcp\|@mmmnt-mcp]] | Model Context Protocol server exposing Moment as agent tools |
| `moment-language` (`packages/vscode`) | 0.1.1 | [[VS Code Extension\|VS-Code-Extension]] | Syntax highlighting for `.moment` files. Private: not published to npm, and not part of the version group |

Two packages install a command: `@mmmnt/cli` installs `moment`, and `@mmmnt/mcp` installs `mcp`.

## Dependency graph

Read from the `dependencies` of each `package.json`. No package has `@mmmnt` peer dependencies.

```
@mmmnt/core        (no @mmmnt dependencies; langium, chokidar, yaml)
 ├── @mmmnt/derive
 │    ├── @mmmnt/generate          (also schema)
 │    ├── @mmmnt/emit-ts
 │    │    └── @mmmnt/sync          (also isomorphic-git, typescript)
 │    └── @mmmnt/harness
 ├── @mmmnt/schema
 │    └── @mmmnt/generate
 ├── @mmmnt/viz                     (also chokidar, picomatch)
 └── @mmmnt/board

@mmmnt/cli   -> board, core, derive, emit-ts, generate, harness, schema, sync, viz
@mmmnt/mcp   -> core, derive, emit-ts, sync, viz   (also @modelcontextprotocol/sdk, zod)
```

| Package | `@mmmnt` dependencies | Other dependencies |
| --- | --- | --- |
| `@mmmnt/core` | none | `langium`, `chokidar`, `yaml` |
| `@mmmnt/derive` | core | |
| `@mmmnt/generate` | core, derive, schema | |
| `@mmmnt/emit-ts` | core, derive | |
| `@mmmnt/harness` | core, derive | |
| `@mmmnt/schema` | core | |
| `@mmmnt/viz` | core | `chokidar`, `picomatch` |
| `@mmmnt/board` | core | |
| `@mmmnt/sync` | emit-ts | `isomorphic-git`, `typescript` |
| `@mmmnt/cli` | board, core, derive, emit-ts, generate, harness, schema, sync, viz | |
| `@mmmnt/mcp` | core, derive, emit-ts, sync, viz | `@modelcontextprotocol/sdk`, `zod` |

`@mmmnt/generate` depends on `@mmmnt/schema` since 0.15.0: its AsyncAPI payloads come from `emitPayloadSchemas`. `@mmmnt/emit-ts` also lists `@mmmnt/generate` as a dev dependency, for one integration test. At runtime the two do not depend on each other.

## Which command uses which package

Read from the imports of each command in `packages/cli/src/commands/`. `sync accept` and `sync reject` go through `packages/cli/src/lib/sync-decide.ts`, which uses core and sync.

| Command | Packages |
| --- | --- |
| `parse`, `init` | core |
| `watch` | core, and through `generate` and `emit-ts` their packages |
| `import --from-sift` | core, sync |
| `derive` | core, derive |
| `test` | core, derive, harness |
| `cucumber-json` | core, derive, generate, harness |
| `generate` | core, derive, generate, emit-ts |
| `emit-ts` | core, derive, emit-ts |
| `simulate` | core, derive, generate (AsyncAPI, and through it schema) |
| `serve` | core, derive |
| `viz` | core, viz |
| `board` | core, board |
| `schema emit`, `schema status` | core, schema |
| `sync status`, `sync propose`, `lint`, `status` | core, emit-ts, sync |
| `reconcile` | core, sync |

The MCP server exposes seven tools over the same libraries: `moment_validate`, `moment_status`, `moment_viz`, `moment_get_events`, `moment_import`, `moment_emit_ts` and `moment_reconcile`. See [[@mmmnt/mcp|@mmmnt-mcp]].

## Repository layout

```
packages/<name>/       one directory per package: src/, README.md, CHANGELOG.md, package.json
examples/ticketwave/   the TicketWave model (spec/) and its committed Facet scenarios (facet/)
fixtures/              valid and invalid models the tests parse
e2e/harness.mjs        every CLI command run against TicketWave
docs/adr/              architecture decision records ADR-001 to ADR-051, and the index README.md
scripts/               audit-deps, smoke-test-install, wiki-sync
site/                  the moment.mmmnt.ai site
```

## Further reading

- [[Architecture Overview|Architecture-Overview]]: how the packages fit together
- [[Pipeline]]: what each package does to a model, stage by stage

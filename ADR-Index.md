# ADR Index

> Architecture Decision Records for the Moment project -- full summaries with context, decisions, and trade-offs.

---

## Overview

All architectural decisions are recorded as ADRs. Each ADR documents the context (why a decision was needed), the decision itself (what was chosen), and the consequences (trade-offs accepted).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| ADR-006 | YAML Manifest Configuration | Accepted | 2024 Q4 |
| ADR-008 | Langium-Native Parser | Accepted | 2024 Q4 |
| ADR-009 | CI and Testing Strategy | Accepted | 2025 Q1 |
| ADR-010 | Quality Gates and Enforcement | Accepted | 2025 Q1 |
| ADR-011 | Environment Variable Manifest | Accepted | 2025 Q1 |
| ADR-012 | Execution Rules for Agent-Driven Tickets | Accepted | 2025 Q1 |
| ADR-013 | FSL-1.1-Apache-2.0 Licensing | Accepted | 2025 Q1 |
| ADR-016 | Subtask Decomposition and Input Gates (v5) | Accepted | 2025 Q2 |
| ADR-017 | Sift Import Path | Accepted | 2025 Q2 |
| ADR-022 | Upstream Drift Reconciliation | Accepted | 2025 Q2 |
| ADR-037 | Grammar Model Completeness — projections, queries, rules, terms, external systems | Accepted | 2026-10-24 |
| ADR-038 | Palette Conformance — policies, orchestrations, aggregate state, gateways, project mode for serve and reconcile | Accepted | 2026-10-24 |
| ADR-039 | Implementation Sync Completion — persisted proposals, accept and reject, local commit, located spec edits | Accepted | 2026-10-24 |

This page summarizes a subset of the ADRs. Others (for example ADR-024 to ADR-027 and ADR-031) are referenced from [[Technical Reference]] and [[Package Reference|Package-Reference]].

---

## ADR-006: YAML Manifest Configuration

**Status:** Accepted

**Context:** The Moment toolchain needs a way to declare project structure -- which `.moment` files exist, how they relate, and what generators to run. JSON is verbose; TOML is unfamiliar to many TypeScript developers; YAML is the de facto standard for configuration in the Node.js ecosystem.

**Decision:** Use a YAML manifest file at the project root (`moment init` creates it as `.manifest.yaml`). The manifest declares context files, flow files, generator configuration, and file watcher settings. Parsed by `ManifestReader` using the `yaml` package.

**Consequences:**
- Familiar format for most developers
- Supports comments (unlike JSON)
- YAML parsing quirks (indentation sensitivity, implicit type coercion) mitigated by strict validation in `ManifestReader`
- SP-05 validation ensures referenced files exist at read time

---

## ADR-008: Langium-Native Parser

**Status:** Accepted

**Context:** The Moment DSL needs a parser with validation, incremental parsing, and IDE integration (syntax highlighting, auto-complete, go-to-definition). Building a hand-rolled parser would require maintaining all of this infrastructure.

**Decision:** Build the grammar in Langium (originally 3.x; 4.4.0 as of 0.6.0). The parser, validator, and LSP are all Langium-native. Custom validation checks are registered as Langium `ValidationChecks`. The AST-to-IR transform (`astToIr`) bridges Langium's generated AST to Moment's domain-specific IR.

**Consequences:**
- Free IDE support via Langium's built-in LSP generation
- Incremental parsing out of the box
- Grammar changes automatically update the AST types
- Dependency on the Langium framework (actively maintained, Eclipse foundation)
- Custom validators must conform to Langium's `ValidationAcceptor` API
- Two validation layers: Langium AST-level (MomentValidator) and post-IR (SchemaValidator)

---

## ADR-009: CI and Testing Strategy

**Status:** Accepted

**Context:** The monorepo needs a CI strategy that scales across packages, provides fast feedback, and, at the time, integrated with the Xray test management system. Test coverage must be enforced to prevent regression.

**Decision:**
- **Runner:** GitHub Actions with matrix strategy (originally Node 20 + 22; Node 22 + 24 as of 0.6.0, when Node 20 support was dropped)
- **Build tool:** Turborepo for task orchestration with dependency-aware caching
- **Test framework:** Vitest with `@vitest/coverage-v8` for coverage
- **Coverage thresholds:** per-package minimums on lines, branches, functions, statements (90% at the time of the decision; today they are set per package and per metric in each package's `vitest.config.ts`, listed on the [CI/CD](CI-CD#coverage-thresholds) page)
- **Test tiers:**
  - Unit tests (`pnpm turbo test`) -- per-package, run in matrix
  - Integration tests (`pnpm turbo test:integration`) -- cross-package, `continue-on-error: true` during development
  - Snapshot tests (`pnpm turbo test -- --no-update`) -- ensures snapshots are fresh
- **Reporting:** JUnit XML artifacts uploaded from Node 22 build, imported to Xray (removed 2026-10-29; ADR-014 superseded)

**Consequences:**
- Fast feedback via Turborepo caching (unchanged packages skip tests)
- High thresholds catch missing tests early
- Matrix testing ensures compatibility across Node LTS versions
- Xray integration added complexity for full test traceability; it was removed on 2026-10-29 after an Xray outage blocked a release
- `continue-on-error` on integration tests allows the pipeline to progress while cross-package tests stabilize

---

## ADR-010: Quality Gates and Enforcement

**Status:** Accepted

**Context:** Without enforcement, code quality standards decay over time. The project needs automated checks that prevent low-quality code from merging.

**Decision:** Multiple quality gates enforced in CI:

| Gate | Enforcement | What it blocks |
|------|------------|----------------|
| Commitlint | PR builds | Non-conventional commit messages |
| ESLint (complexity) | All builds | Cyclomatic complexity > 10 |
| ESLint (comments) | All builds | `eslint-disable`, `@ts-ignore`, `v8 ignore` |
| TypeScript strict | All builds | `any` in public API surfaces |
| Coverage threshold | All builds | Coverage below the package's threshold on any metric |
| Bundle size | Quality job | CLI bundle exceeding 5MB (error) or 4MB (warning) |
| Dependency audit | Quality job | Known vulnerabilities at `moderate` or higher |
| Snyk SCA/SAST | Security job | Supply chain and static analysis findings |
| Gitleaks | Security job | Secrets committed to the repository |
| Input gate (ADR-016) | PR builds | Subtasks A + B not Done |
| Test traceability | PR builds | Subtask D not Done, no Test issue links |

**Consequences:**
- High confidence that merged code meets standards
- Some overhead: developers must complete subtasks before PRs merge
- Snyk and Gitleaks require license/token configuration
- Bundle size check prevents accidental dependency bloat

---

## ADR-011: Environment Variable Manifest

**Status:** Accepted

**Context:** CI jobs use several environment variables and secrets (Jira credentials, Xray tokens, Snyk tokens). Without documentation, new contributors cannot set up their own CI environments.

**Decision:** Document all required environment variables. Secrets are stored in GitHub repository secrets. Non-secret configuration uses GitHub repository variables.

**Consequences:**
- Clear onboarding for CI configuration
- Secrets never appear in logs or code
- Contributors without access to external services can still run local builds (external integrations are optional)

---

## ADR-012: Execution Rules for Agent-Driven Tickets

**Status:** Accepted

**Context:** Development stories are executed by AI agents (Claude). Without strict execution rules, agents may deviate from the specification, skip tests, or produce inconsistent results.

**Decision:** Define a session protocol with these rules:

1. **Closed boundary:** Agents work only within the scope of their assigned story. No changes outside the story's affected packages.
2. **Test-first:** Tests must be written or specified before implementation. The agent creates Xray Test issues (subtask B) before writing code (subtask C).
3. **Failure protocol:** If a test fails, the agent must investigate and fix. If the fix is out of scope, the agent creates a new story and blocks.
4. **Session protocol:** Each session starts by reading governing ADRs, ends by verifying all tests pass and CI is green.

**Consequences:**
- Predictable, traceable development process
- Higher quality: test-first catches specification misunderstandings early
- Slower per-ticket throughput (agent must complete subtasks in order)
- Traceability: every story has linked Test issues and a completed D subtask

---

## ADR-013: FSL-1.1-Apache-2.0 Licensing

**Status:** Accepted

**Context:** The project needs a license that allows open-source use while protecting against competitive SaaS offerings during early development.

**Decision:** License all `@mmmnt` packages under FSL-1.1-Apache-2.0 (Functional Source License 1.1 with Apache 2.0 future grant). After a defined period, the code transitions to the full Apache 2.0 license.

**Consequences:**
- Source code is publicly available and forkable
- Non-competing use is unrestricted
- Competing SaaS use is restricted during the FSL period
- Apache 2.0 future grant ensures long-term open-source status
- Some organizations may hesitate to adopt FSL-licensed software

---

## ADR-016: Subtask Decomposition and Input Gates (v5)

**Status:** Accepted

**Context:** Stories need a structured execution workflow that ensures context is understood, tests are specified, implementation is complete, and traceability is verified -- in that order. Without gates, subtasks may be skipped or completed out of order.

**Decision:** Every development story follows the **A --> B --> C --> D** subtask chain:

| Subtask | Name | What Happens | Gate |
|---------|------|-------------|------|
| **A** | Context Review | Agent reads governing ADRs, posts constraint summary on the story | Must be Done before C starts |
| **B** | Test Specification | Agent creates Xray Test issues, links them to the story | Must be Done before C starts |
| **C** | Implementation | Agent writes code, achieves green tests and CI | Requires A + B Done (input gate) |
| **D** | Traceability Verification | Agent verifies Test links, sprint assignment, CI status | Must be Done before PR merges |

CI enforces this via two jobs:
- `input-gate-verification` -- checks subtasks A + B are Done before allowing PR builds
- `test-traceability-verification` -- checks subtask D is Done and Test issue links exist before allowing merge

**Consequences:**
- Strict ordering prevents skipping steps
- CI enforcement is automated -- no manual review needed for gate compliance
- Every merged PR has full test traceability
- Higher overhead per story (four subtasks instead of one)
- Zero-assertion stories (type-only changes) are handled: B subtask summary indicates "zero behavioral assertions", and traceability check accepts zero Test links

---

## ADR-017: Sift Import Path

**Status:** Accepted

**Context:** Some teams already model their bounded contexts using Complai Sift's automated Event Storming tool. These teams should be able to import their existing models into Moment without re-authoring everything from scratch.

**Decision:** Provide `SiftSpecificationImporter` in `@mmmnt/core` as an optional import path. The importer accepts Sift's building block and timeline event data structures and generates `.moment` files and manifest entries. No `@mmmnt` package depends on Sift at runtime or build time.

**Consequences:**
- Smooth adoption path for existing Sift users
- Import is a one-time operation (or periodic re-import with drift detection)
- No vendor lock-in: imported `.moment` files are identical to hand-authored ones
- Upstream fingerprint tracking enables drift detection (ADR-022)

---

## ADR-022: Upstream Drift Reconciliation

**Status:** Accepted

**Context:** When Sift models are updated upstream, the local `.moment` files may drift. Without detection, teams may not realize their specification is out of date.

**Decision:** The `SiftSpecificationImporter` generates an `UpstreamFingerprint` on every import. This fingerprint contains the source product, version, and a SHA-256 hash of the import input. Comparing fingerprints between imports reveals upstream changes.

**Consequences:**
- Teams can detect when their specification is stale
- Re-import is explicit (not automatic) to prevent unexpected changes
- Fingerprint comparison is lightweight (hash comparison)
- Reconciliation of upstream changes is implemented in `@mmmnt/sync` and exposed as `moment reconcile` (`--local` or `--event <path>`); since ADR-038 it also accepts a model directory and reads its `.domain/`

---

## ADR-037: Grammar Model Completeness — projections, queries, rules, terms, external systems

**Status:** Accepted

**Summary:** Extends the grammar with projections (sources, description, fields), queries, context-level rules with a declared or external enforcer, value objects at the context level, per-context glossary terms, and external systems as relationship ends and `External` lanes. Flow nodes resolve to projection and query kinds. Code generation emits read-model types for context value objects, projections and queries; the specification document renders projections, queries, rules, terms and externals; the context map draws externals. Model completeness rules V22–V28 check the new constructs.

---

## ADR-038: Palette Conformance — policies, orchestrations, aggregate state, gateways, project mode for serve and reconcile

**Status:** Accepted

**Summary:** Holds the grammar to the NDD palette. A policy is one domain event and one command (`chains-to` is required); `orchestration` is the palette's Saga (`saga` stays an alias) -- invoked by one of its own commands, issuing aggregate and `<External>.<operation>` commands, advancing on its own commands relayed by policies, with named or `none` compensation; aggregates may declare internal `state`; projections, policies, orchestrations and externals may declare gateways. Palette rules V29–V37 check this. Project mode: every read-only command, `serve --project`, and `reconcile` load a model directory as one merged project, checking node placement, saga transitions and external lanes across files. Rules V22–V39 are warnings on a single file and errors over a project.

**Consequences:**
- Breaking for existing models: `chains-to` is required on every policy, and the `condition` and `"file-watcher"` policy triggers are removed (this supersedes the condition-triggered policies of ADR-037 §7). V22–V39 are errors over a merged project, so `moment parse <dir>` can fail on a model that previously passed. Run it after upgrading.

---

## ADR-039: Implementation Sync Completion — persisted proposals, accept and reject, local commit, located spec edits

**Status:** Accepted

**Summary:** `moment sync propose` persists drift proposals in append-only JSONL logs in `.domain/`; `moment sync accept` and `moment sync reject` decide them with the deciding identity from git, record feedback in an append-only journal, and commit exactly the paths they name to the local repository. Implementation changes never edit the specification; `accept` prints the spec edit each proposal implies.

## Further Reading

- [[CI/CD|CI-CD]] -- how the CI pipeline implements these decisions
- [[Contributing]] -- how contributors work within these constraints
- [[Architecture Overview|Architecture-Overview]] -- system design driven by these ADRs

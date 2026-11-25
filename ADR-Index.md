# ADR Index

Architecture decision records for Moment. The records in the repository are in [`docs/adr/`](https://github.com/mmmnt/mmmnt/tree/main/docs/adr). Each one states its context, the decision, and the consequences, and most record the founder's ruling verbatim and a build note of what was measured.

## Records in `docs/adr/`

`docs/adr/` holds ADR-040 to ADR-051. The table is read from each record: its title, its status line, the release it names, and a summary of its decision. Every one of them is accepted.

| ADR | Title | Status | Release | Summary |
| --- | --- | --- | --- | --- |
| [ADR-040](https://github.com/mmmnt/mmmnt/blob/main/docs/adr/ADR-040-process-constructs-causes-and-note-moments.md) | Process events, cause-scoped preconditions, note-only moments and intra-moment policy hops | Accepted, 2026-11-04 | 0.7.0 (changelog) | An orchestration declares events its commands emit; a command names its `causes` and a precondition can apply to one cause; a moment may hold only notes; `triggered-by` may name a node earlier in the same moment when a policy declares that hop. |
| [ADR-041](https://github.com/mmmnt/mmmnt/blob/main/docs/adr/ADR-041-commands-record-one-or-more-events.md) | A command records one or more events: events recorded together, and alternative outcomes chosen by state | Accepted, 2026-11-05 | 0.8.0 | `emits A, B` records both events in one transaction; `emits A \| B` records one outcome, chosen by the aggregate's state with `when <State>`. |
| [ADR-042](https://github.com/mmmnt/mmmnt/blob/main/docs/adr/ADR-042-negative-scenarios-for-every-branch-path.md) | Negative scenarios are derived for every path of a flow, not for the first-arm path only | Accepted, 2026-11-07 | 0.9.0 | A precondition of a command placed only in a later arm now derives its negative scenario; a caller that passes `branchSelections` still gets one path. |
| [ADR-043](https://github.com/mmmnt/mmmnt/blob/main/docs/adr/ADR-043-an-arm-may-end-at-an-outcome.md) | A branch arm may end the flow at an outcome, and an outcome exit is not a failure | Accepted, 2026-11-07 | 0.9.0 | `[outcome]` ends an arm at a normal result. The arm is classified by the first terminal placement the walk stops at: an outcome gives a `variant` scenario, `[terminal]` a `failure`. |
| [ADR-044](https://github.com/mmmnt/mmmnt/blob/main/docs/adr/ADR-044-topology-connections-carry-the-arm-they-are-declared-in.md) | A topology connection declared inside a `when` arm carries that arm | Accepted, 2026-11-07 | 0.9.0 | A connection in the simulation topology records the condition of the arm it is declared in, the same string `branchPredicates` and `activeBranches` use. No scenario changes. |
| [ADR-045](https://github.com/mmmnt/mmmnt/blob/main/docs/adr/ADR-045-a-policy-declares-the-condition-under-which-it-reacts.md) | A policy declares the condition under which it reacts | Accepted, 2026-11-07 | 0.10.0 | `trigger <Event> when <field> = <value>` and `after <Event>` narrow the occurrences a policy reacts to. |
| [ADR-046](https://github.com/mmmnt/mmmnt/blob/main/docs/adr/ADR-046-the-branch-condition-stamp-has-its-own-key.md) | The branch condition stamp has its own key | Accepted, 2026-11-07 | 0.10.0 | The selected arm is written to `payload.$branch`, a key no model field can take, and the topology's branch predicate names `$branch`. |
| [ADR-047](https://github.com/mmmnt/mmmnt/blob/main/docs/adr/ADR-047-a-board-renderer-projects-the-ir-onto-the-ndd-board.md) | A board renderer projects the IR onto the NDD board | Accepted, 2026-11-11 (dated 2026-11-12) | 0.11.0 | A new package, `@mmmnt/board`, projects the IR into SVG frames and a manifest with pure functions. It depends only on `@mmmnt/core` and never writes to Miro. |
| [ADR-048](https://github.com/mmmnt/mmmnt/blob/main/docs/adr/ADR-048-board-frames-follow-the-sift-reference-execution.md) | Board frames follow the Sift reference execution | Accepted, 2026-11-11 (dated 2026-11-12) | 0.11.0 | Sets the frame inventory and order, a deterministic grid placement with one `board.svg` beside the per-frame files, the text folded into each sticky (the `USES` table), and the thread layout of moments as columns. A frame with nothing to draw is omitted. |
| [ADR-049](https://github.com/mmmnt/mmmnt/blob/main/docs/adr/ADR-049-fields-declare-optionality-code-sets-unions-maps-and-patterns.md) | Fields declare optionality, code sets, unions, maps and patterns | Accepted, 2026-11-14 | 0.12.0 | Optional fields, code sets, scalar value objects, tagged unions, exclusive fields, maps and patterns, all opt-in; a model that uses none parses to the same IR. `moment schema emit` writes closed JSON Schemas from them. |
| [ADR-050](https://github.com/mmmnt/mmmnt/blob/main/docs/adr/ADR-050-a-policy-condition-reads-the-variant-of-a-union-field.md) | A policy condition reads the variant of a union field | Accepted, 2026-11-14 | 0.13.0 | `when <field>.kind = <Variant>` on a policy trigger reacts only to occurrences that carry that variant of a tagged union. |
| [ADR-051](https://github.com/mmmnt/mmmnt/blob/main/docs/adr/ADR-051-any-keyword-may-name-a-field-an-input-or-a-lane.md) | Any keyword may name a field, an input or a lane | Accepted, 2026-11-16 | 0.14.0 | One `ReservedWord` rule lets any of the 81 keywords name a field, an input or a lane, replacing the escapes earlier ADRs added one by one. |

The release is the one the record names. ADR-040 names none; 0.7.0 is where the `@mmmnt/core` changelog lists it. ADR-047 and ADR-048 carry the ruling date in their status line and a later date in their date line; both are shown.

## Earlier decisions (ADR-001 to ADR-039)

The records before ADR-040 are not in the repository. The code and the later ADRs refer to them by number (for example ADR-025 in `@mmmnt/sync`'s credential strategies, ADR-037 and ADR-038 throughout the grammar and its tests). The titles below are the ones this wiki listed before; they could not be checked against a record, and the list is not complete.

| ADR | Title, as this wiki listed it |
| --- | --- |
| ADR-006 | YAML manifest configuration |
| ADR-008 | Langium-native parser |
| ADR-009 | CI and testing strategy |
| ADR-010 | Quality gates and enforcement |
| ADR-011 | Environment variable manifest |
| ADR-012 | Execution rules for agent-driven tickets |
| ADR-013 | FSL-1.1-Apache-2.0 licensing |
| ADR-016 | Subtask decomposition and input gates |
| ADR-017 | Sift import path |
| ADR-022 | Upstream drift reconciliation |
| ADR-024 | Git artifact retrieval: Trees API and semantic index |
| ADR-025 | CLI credential resolution: layered git authentication |
| ADR-026 | OAuth device flow: GitHub App authentication |
| ADR-027 | Unified `.moment` file: spatial and temporal coexistence |
| ADR-037 | Grammar model completeness: projections, queries, rules, terms, external systems |
| ADR-038 | Palette conformance: policies, orchestrations, aggregate state, gateways, and project mode for serve and reconcile |
| ADR-039 | Implementation sync completion: persisted proposals, accept and reject, local commit, located spec edits |

## Further reading

- [[The Moment DSL|The-Moment-DSL]]: the constructs these decisions added, with examples
- [[Architecture Overview|Architecture-Overview]]: the packages and the data flow

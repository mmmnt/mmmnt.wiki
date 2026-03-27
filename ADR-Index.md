# ADR Index

Architecture Decision Records are maintained in Confluence under the MMMNT space.

| ADR | Title | Status |
|-----|-------|--------|
| ADR-006 | YAML Manifest Configuration | Accepted |
| ADR-008 | Langium-Native Parser | Accepted |
| ADR-009 | CI & Testing Strategy | Accepted |
| ADR-010 | Quality Gates & Enforcement | Accepted |
| ADR-011 | Environment Variable Manifest | Accepted |
| ADR-012 | Execution Rules for Agent-Driven Tickets | Accepted |
| ADR-013 | FSL-1.1-Apache-2.0 Licensing | Accepted |
| ADR-016 | Subtask Decomposition and Input Gates (v5) | Accepted |
| ADR-017 | Sift Import Path | Accepted |
| ADR-022 | Upstream Drift Reconciliation | Accepted |

## ADR-016 Workflow (v5)

Every development story follows the A→B→C→D subtask chain:

1. **Subtask A — Context Review**: Read governing ADRs, post constraint summary
2. **Subtask B — Test Specification**: Create Xray Test issues, link to story
3. **Subtask C — Implementation**: Write code, green tests
4. **Subtask D — Traceability Verification**: Verify Test links, CI gate

CI enforces this via `input-gate-verification` (A+B Done) and `test-traceability-verification` (D Done + Test links).

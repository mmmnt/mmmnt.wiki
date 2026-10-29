# Sample Files

## Example 1: Minimal — Ordering + Fulfillment

A unified `.moment` file with 2 contexts and 1 flow:

**Source:** `fixtures/valid/unified/ordering.moment`

```bash
$ moment parse ordering.moment
Parsed successfully: 2 context(s), 1 flow(s)

$ moment generate ordering.moment
Generated: 1 .feature file(s), 3 .spec.ts file(s), 1 document(s)
Wrote 12 file(s) to /path/to/project

$ moment emit-ts ordering.moment
Emitted: 7 TypeScript file(s), 3 scaffold file(s)
Wrote 10 file(s) to /path/to/project

$ moment simulate ordering.moment
Generated 1 simulation scenario(s), 4 events

Scenario: Happy Path: order-placed
  Path: 4 nodes
  Events: 4
  Branches: 0
```

### Generated Output

```
specification.md
src/
  index.ts
  ordering/
    order.types.ts
    order.aggregate.ts
    index.ts
  fulfillment/
    fulfillment-request.types.ts
    fulfillment-request.aggregate.ts
    index.ts
__tests__/
  flows/order-placed.spec.ts
  ordering/order.spec.ts
  fulfillment/fulfillment-request.spec.ts
features/
  order-placed.feature
```

## Example 2: Complex — Veterinary Clinic

A comprehensive specification modeling a full veterinary visit lifecycle.

**Source:** `fixtures/valid/unified/vet-clinic.moment`

- **4 bounded contexts:** Reception, Clinical, Billing, Records
- **5 aggregates:** PatientIntake, VisitRecord, TreatmentPlan, Invoice, DischargeRecord
- **14 aggregate commands, 14 events, 5 value objects**
- **7 invariants, 7 policies, 1 orchestration** (VisitLifecycle: 5 states, its own `OpenVisit` and `CancelVisit` commands, invoked by a relay policy on `PatientIntakeRegistered`)
- **1 flow with 14 moments**, 3 branch decisions, 3 context crossings

### Flow Structure

```
Patient check-in
  → Intake validation
    → [branch] valid / invalid
      → Triage → Dual-vet assessment
        → [branch] agree / disagree
          → Clinical observation → Record normalization
            → [branch] complete / incomplete
              → Clinical assessment → Treatment planning
                → Treatment confirmation (→ Billing)
                  → Invoice → Billing verification (→ Records)
                    → Discharge → Finalization
```

### CLI Output

```bash
$ moment parse vet-clinic.moment
Parsed successfully: 4 context(s), 1 flow(s)

$ moment derive vet-clinic.moment
Derived topology: 1 suite(s), 30 case(s)

$ moment generate vet-clinic.moment
Generated: 1 .feature file(s), 6 .spec.ts file(s), 1 document(s)

$ moment simulate vet-clinic.moment
Generated 1 simulation scenario(s), 29 events

Scenario: Happy Path: scheduled-visit-happy-path
  Path: 28 nodes
  Events: 29
  Branches: 3
```

The simulation output is a Facet-compatible JSON with 29 synthetic events over a 28-node path, causation chains, and 3 active branch decisions.

## Example 3: Project Mode — Model Directory

**Source:** `fixtures/valid/model-completeness/` (two context files and one flow file)

The ADR-037/ADR-038 exemplar: an external system with a gateway, a projection, a query, context-level rules (one enforced by a query, one by an external enforcer), a context value object, glossary terms, an orchestration that issues an aggregate command and an `<External>.<operation>`, an aggregate with internal states, and a flow that declares an `External` lane and places a query and a projection.

```bash
$ moment parse fixtures/valid/model-completeness
Parsed project successfully: 3 file(s), 2 context(s), 1 flow(s)

$ moment derive fixtures/valid/model-completeness
Derived topology: 1 suite(s), 10 case(s)

$ moment generate fixtures/valid/model-completeness
Generated: 1 .feature file(s), 2 .spec.ts file(s), 1 document(s)
```

The emitted `src/retrieval/read-model.types.ts` holds the read side of the Retrieval context: `TokenBudget`, `TrajectoryResult`, `QueryContextQuery`, and `QueryContextResult`.

## File Organization

A `.moment` file can contain contexts, flows, or both:

```
.moment/
  ordering.moment           # Unified: contexts + flows in one file (recommended)
```

Or use separate directories:

```
.moment/
  contexts/
    ordering.moment         # Context only
    fulfillment.moment      # Context only
  flows/
    order-placed.moment     # Flow only
```

Both conventions work. Unified files are recommended for cohesive domain areas. Pass the directory (`moment parse .moment/`) to validate all files as one merged project: names are resolved across files, and the completeness and palette rules (V22–V39) become errors.

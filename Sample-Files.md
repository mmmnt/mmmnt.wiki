# Sample Files

## Example 1: Minimal — Ordering + Fulfillment

A unified `.moment` file with 2 contexts and 1 flow:

**Source:** `fixtures/valid/unified/ordering.moment`

```bash
$ moment parse ordering.moment
Parsed successfully: 2 context(s), 1 flow(s)

$ moment generate ordering.moment
Generated: 1 .feature file(s), 3 .spec.ts file(s), 4 document(s)

$ moment emit-ts ordering.moment
Emitted: 6 TypeScript file(s), 3 scaffold file(s)

$ moment simulate ordering.moment
Generated 1 simulation scenario(s), 6 events
```

### Generated Output

```
src/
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
- **6 aggregates:** PatientIntake, VisitRecord, TreatmentPlan, Invoice, DischargeRecord
- **12 commands, 14 events, 6 value objects**
- **8 invariants, 5 policies, 1 saga** (VisitLifecycle with 5 states)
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
Derived topology: 1 suite(s), 17 case(s)

$ moment generate vet-clinic.moment
Generated: 1 .feature file(s), 6 .spec.ts file(s), 6 document(s)

$ moment simulate vet-clinic.moment
Generated 1 simulation scenario(s), 28 events

Scenario: Happy Path: scheduled-visit-happy-path
  Path: 28 nodes
  Events: 28
  Branches: 3
```

The simulation output is a Facet-compatible JSON with 28 synthetic events, causation chains, and 3 active branch decisions.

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

Both conventions work. Unified files are recommended for cohesive domain areas.

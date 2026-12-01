# Finite domains objective and independent verifier

Verification does not run search. The objective is one exact integer linear expression, and only one optimum is required; the API does not promise enumeration of all optima.

```mermaid
flowchart TD
    N0["Validate unique variable/constraint IDs, explicit nonempty Int32 domains and table arity."] --> N1
    N1["Keep coefficients/intermediate sums exact using Python integers."] --> N2
    N2["Independently evaluate every original constraint for a candidate/imported assignment."] --> N3
    N3["Report missing/out-of-domain values and all violations in stable ID order."]
```

## Operation

1. Validate unique variable/constraint IDs, explicit nonempty Int32 domains and table arity.
2. Keep coefficients/intermediate sums exact using Python integers.
3. Independently evaluate every original constraint for a candidate/imported assignment.
4. Report missing/out-of-domain values and all violations in stable ID order.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| CH05 | Search returns a satisfying assignment only after an independent full evaluation of every original constraint. A verification failure is an engine error. | CH-A01 |
| CH09 | Verify all imported assignments without running search. Report every violated constraint in stable ID order and missing or out-of-domain variables. | CH-A01, CH-A03 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

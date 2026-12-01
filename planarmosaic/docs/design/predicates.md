# Input rings exact predicates and rational limits

Original coordinates are integers ±1,000,000; intersections are reduced numerator/positive-denominator strings. No floating epsilon or SVG rounding may decide topology.

```mermaid
flowchart TD
    N0["Normalize repeated closing/adjacent vertices and winding without changing the region."] --> N1
    N1["Reject self-crossing/non-adjacent duplicates and same-operand touching/crossing rings."] --> N2
    N2["Use Python integer/Fraction orientation, on-segment and intersection arithmetic."] --> N3
    N3["Return collinear intersection intervals and check numerator/denominator bit limits before growth."]
```

## Operation

1. Normalize repeated closing/adjacent vertices and winding without changing the region.
2. Reject self-crossing/non-adjacent duplicates and same-operand touching/crossing rings.
3. Use Python integer/Fraction orientation, on-segment and intersection arithmetic.
4. Return collinear intersection intervals and check numerator/denominator bit limits before growth.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PM01 | Compute orientation, on-segment and segment intersection using exact arithmetic. Collinear overlap returns an interval, not an arbitrary single intersection point. | PM-A01, PM-A06 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

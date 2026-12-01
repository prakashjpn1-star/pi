# Hole-aware triangulation and independent coverage

Hole bridges create a weakly simple walk with repeated bridge endpoints; plain simple-polygon ear clipping is insufficient without explicit degeneracy handling. Coverage verification includes holes and edges, not only summed area.

```mermaid
flowchart TD
    N0["Choose exact visible hole bridges that remain within the selected component."] --> N1
    N1["Triangulate using robust exact ear/visibility rules, retaining bridge provenance."] --> N2
    N2["Independently check triangle orientation/interior membership and disjoint interiors."] --> N3
    N3["Compare union boundary and exact area with the selected region before publishing."]
```

## Operation

1. Choose exact visible hole bridges that remain within the selected component.
2. Triangulate using robust exact ear/visibility rules, retaining bridge provenance.
3. Independently check triangle orientation/interior membership and disjoint interiors.
4. Compare union boundary and exact area with the selected region before publishing.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PM06 | Triangulate each selected component, including holes, using exact visibility and orientation predicates. Any added bridge must stay within the component and cannot cross another boundary. | PM-A01, PM-A05 |
| PM07 | Verify that every triangle lies in the selected region, triangle interiors are disjoint, and their union has the same boundaries and exact area. Area equality alone is insufficient. | PM-A05 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

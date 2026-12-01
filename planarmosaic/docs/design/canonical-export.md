# Canonical geometry SVG and interruption recovery

Equivalent input permutations must produce byte-identical canonical geometry. The same is not automatically promised for arbitrary equivalent triangulations unless tie-breaking is specified and tested.

```mermaid
flowchart TD
    N0["Normalize ring orientation, lexicographically least exact vertex rotation and component order."] --> N1
    N1["Serialise rationals canonically and keep triangles consistently ordered."] --> N2
    N2["Render a separately labelled decimal SVG approximation."] --> N3
    N3["Select complete checked geometry only; cancellation/limit/interruption leaves the prior result available."]
```

## Operation

1. Normalize ring orientation, lexicographically least exact vertex rotation and component order.
2. Serialise rationals canonically and keep triangles consistently ordered.
3. Render a separately labelled decimal SVG approximation.
4. Select complete checked geometry only; cancellation/limit/interruption leaves the prior result available.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PM08 | Canonicalize output by ring orientation, least coordinate rotation and component ordering. Equivalent reordered inputs produce byte-identical canonical geometry. | PM-A04 |
| PM09 | Enforce limits for segments, intersection points and rational bit length before uncontrolled growth. Return GEOMETRY_LIMIT without selecting a partial result. | PM-A06 |
| PM10 | Preserve exact data in artifact exports. SVG uses a documented decimal display approximation and must never be treated as the exact stored geometry. | PM-A07 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

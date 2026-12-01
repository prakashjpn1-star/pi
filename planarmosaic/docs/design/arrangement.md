# Splitting coincident edges and half-edge topology

The pairwise intersection baseline is acceptable under 400-source-edge acceptance. Nonfinite growth, excessive split edges or invalid twin cycles fails before artifact selection.

```mermaid
flowchart TD
    N0["Split every source segment at proper intersections and overlap endpoints."] --> N1
    N1["Coalesce exact coincident fragments while retaining operand/direction provenance."] --> N2
    N2["Assign vertices by exact coordinate order and create twin half-edges."] --> N3
    N3["Order incident directions by exact half-plane/orientation and construct consistent next/face cycles."]
```

## Operation

1. Split every source segment at proper intersections and overlap endpoints.
2. Coalesce exact coincident fragments while retaining operand/direction provenance.
3. Assign vertices by exact coordinate order and create twin half-edges.
4. Order incident directions by exact half-plane/orientation and construct consistent next/face cycles.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PM02 | Split all segments at intersections and overlap endpoints. Assign deterministic vertex IDs by exact coordinate order, independent of input ring order. | PM-A01, PM-A02 |
| PM03 | Build a consistent half-edge arrangement with twin and next relations. At each vertex, sort directions using exact orientation and half-plane rules rather than floating-point angles. | PM-A05 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

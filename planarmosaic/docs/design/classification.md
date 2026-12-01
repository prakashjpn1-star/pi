# Face membership and Boolean boundary extraction

Multiple cycles can bound one face; the unbounded face and holes need explicit association. An adaptive rational probe is accepted only after an exact no-crossing/interior certificate; guessing a small epsilon is forbidden.

```mermaid
flowchart TD
    N0["Find certified interior rational samples for bounded face regions without floating nudges."] --> N1
    N1["Classify each face against both original operands with even-odd membership and explicit boundary handling."] --> N2
    N2["Select faces for union/intersection/difference/xor and cancel internal edges."] --> N3
    N3["Reconstruct simple outer/hole cycles and assign exact containment/winding."]
```

## Operation

1. Find certified interior rational samples for bounded face regions without floating nudges.
2. Classify each face against both original operands with even-odd membership and explicit boundary handling.
3. Select faces for union/intersection/difference/xor and cancel internal edges.
4. Reconstruct simple outer/hole cycles and assign exact containment/winding.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PM04 | Classify area faces against both operands using a defined even-odd point-in-region rule. Points on a boundary must be handled explicitly instead of nudged by a floating epsilon. | PM-A01, PM-A02 |
| PM05 | Select faces for all four Boolean operations and cancel shared internal edges. Reconstruct outer rings and holes with correct containment and orientation. | PM-A02, PM-A03 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

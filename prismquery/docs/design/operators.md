# Batch operators joins aggregates and ordering

Unordered semantic comparison is a multiset, not set equality. Lineage only resolves internal ties and is not extra visible SQL data. SUM/MIN/MAX of empty inputs are NULL, while COUNT is zero.

```mermaid
flowchart TD
    N0["Implement scan/filter/project plus nested-loop and hash inner/left joins."] --> N1
    N1["Keep bag multiplicity and never match NULL equality join keys."] --> N2
    N2["Implement NULL-aware aggregates, one empty global aggregate row and no empty grouping rows."] --> N3
    N3["Apply binary UTF-8 ordering, explicit NULL placement and deterministic lineage tie breaks."]
```

## Operation

1. Implement scan/filter/project plus nested-loop and hash inner/left joins.
2. Keep bag multiplicity and never match NULL equality join keys.
3. Implement NULL-aware aggregates, one empty global aggregate row and no empty grouping rows.
4. Apply binary UTF-8 ordering, explicit NULL placement and deterministic lineage tie breaks.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PQ02 | Produce a correct unoptimized plan as a baseline. Rewrites include predicate pushdown, projection pruning and inner-join reordering. | PQ-A01, PQ-A03 |
| PQ06 | Stream row batches between operators. Define cancellation checks at batch boundaries, and close files and readers on cancellation or failure. | PQ-A04, PQ-A05 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

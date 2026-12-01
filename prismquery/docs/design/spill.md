# Memory budgets skew fallback and external sort

Repeated repartition of one identical key is not progress. The default operator budget is 32 MiB and tests force 1 MiB; process RSS remains a separately measured shared limit.

```mermaid
flowchart TD
    N0["Reserve operator workspace within a process-wide bounded allocator."] --> N1
    N1["Partition overflowing hash work and write checksummed sorted runs for external merge."] --> N2
    N2["Detect a hot unsplittable hash partition and fall back to a bounded block nested-loop strategy."] --> N3
    N3["Check cancellation at row batches and enforce spill/output caps without returning truncated COMPLETE results."]
```

## Operation

1. Reserve operator workspace within a process-wide bounded allocator.
2. Partition overflowing hash work and write checksummed sorted runs for external merge.
3. Detect a hot unsplittable hash partition and fall back to a bounded block nested-loop strategy.
4. Check cancellation at row batches and enforce spill/output caps without returning truncated COMPLETE results.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PQ05 | Enforce a configurable operator workspace budget. Spill hash partitions and sorted runs to disk when needed. A hot hash partition must fall back to a bounded nested-loop path rather than recurse without limit. | PQ-A04 |
| PQ06 | Stream row batches between operators. Define cancellation checks at batch boundaries, and close files and readers on cancellation or failure. | PQ-A04, PQ-A05 |
| PQ10 | Provide configurable row, join-output, spill-disk and result-size limits. Return RESOURCE_LIMIT with the relevant counter; a truncated result is never COMPLETE. | PQ-A04, PQ-A05 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

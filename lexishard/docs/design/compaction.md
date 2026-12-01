# Compaction retention limits and failure recovery

Corruption never becomes missing hits. Candidate/term limits return explicit failed queries; a partially scored prefix is not a complete top-k result.

```mermaid
flowchart TD
    N0["Merge selected live revisions and preserve tombstones needed to reject stale writes."] --> N1
    N1["Verify the replacement postings/statistics/scores before manifest selection."] --> N2
    N2["Retain old segments until every reader pin closes."] --> N3
    N3["On interruption or quota failure preserve prior selection; selected corrupt postings return INDEX_CORRUPT."]
```

## Operation

1. Merge selected live revisions and preserve tombstones needed to reject stale writes.
2. Verify the replacement postings/statistics/scores before manifest selection.
3. Retain old segments until every reader pin closes.
4. On interruption or quota failure preserve prior selection; selected corrupt postings return INDEX_CORRUPT.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| LS08 | Compaction preserves visible documents, postings, statistics, scores and tombstones needed to prevent stale resurrection. Garbage collection honors reader pins. | LS-A04, LS-A05 |
| LS10 | Expose import, compaction and query limits. Cancellation leaves the prior generation selected. Queries exceeding a configured term or candidate budget return an explicit failure. | LS-A05, LS-A06 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

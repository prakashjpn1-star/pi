# Live statistics manifests and immutable readers

Mixed analyzer versions are rejected. Superseded text contributes no current tf/df/length. Average-length zero has an explicit branch, not division by zero.

```mermaid
flowchart TD
    N0["Resolve visible document revisions/tombstones across segments."] --> N1
    N1["Compute N, live token total and df from the selected live view only."] --> N2
    N2["Publish the complete manifest atomically and pin readers."] --> N3
    N3["Allow imports/compaction to select newer generations without changing existing readers."]
```

## Operation

1. Resolve visible document revisions/tombstones across segments.
2. Compute N, live token total and df from the selected live view only.
3. Publish the complete manifest atomically and pin readers.
4. Allow imports/compaction to select newer generations without changing existing readers.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| LS03 | Resolve updates and tombstones before computing live document frequency, token totals and posting visibility. A superseded body must not affect a current score. | LS-A02, LS-A04 |
| LS07 | Pin readers to one generation. Imports and compaction publish through an atomic manifest; existing readers finish against their original segments. | LS-A05 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

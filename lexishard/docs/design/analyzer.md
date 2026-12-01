# Normalization positions and revision validation

Highlight the normalised view explicitly. Repeated identical revision/body is idempotent; conflicting/older revisions fail and cannot resurrect a tombstone. An empty body still contributes one live document.

```mermaid
flowchart TD
    N0["Validate the entire batch and increasing per-document revision before selection."] --> N1
    N1["Apply NFKC then casefold and emit maximal ASCII a-z/0-9 runs."] --> N2
    N2["Record token positions from zero and offsets into the normalised body."] --> N3
    N3["Write sorted postings with tf, positions, version and checksum."]
```

## Operation

1. Validate the entire batch and increasing per-document revision before selection.
2. Apply NFKC then casefold and emit maximal ASCII a-z/0-9 runs.
3. Record token positions from zero and offsets into the normalised body.
4. Write sorted postings with tf, positions, version and checksum.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| LS01 | Validate a complete import batch before publication. An invalid item rejects the batch without selecting some updates and omitting others. | LS-A03, LS-A04 |
| LS02 | Construct sorted postings with positions and checksummed segment files. Readers validate format/version and reject damaged selected segments with INDEX_CORRUPT. | LS-A06 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

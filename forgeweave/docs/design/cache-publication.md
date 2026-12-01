# Artifact verification ownership and publication

A token check followed by an unguarded rename has a race. Selection and ownership validation share one local control gate; immutable digest paths plus compare-and-select preserve the previous selection. PID reuse alone is not ownership.

```mermaid
flowchart TD
    N0["Verify manifest paths, lengths and SHA-256 before reporting a cache hit."] --> N1
    N1["Acquire one action-key publication owner with process identity and unique token."] --> N2
    N2["Recheck current ownership under a coordinator-serialised gate before selecting the complete artifact."] --> N3
    N3["Publish only after complete file/manifest validation; stale owners cannot rename/select over a replacement."]
```

## Operation

1. Verify manifest paths, lengths and SHA-256 before reporting a cache hit.
2. Acquire one action-key publication owner with process identity and unique token.
3. Recheck current ownership under a coordinator-serialised gate before selecting the complete artifact.
4. Publish only after complete file/manifest validation; stale owners cannot rename/select over a replacement.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| FW05 | Reuse an artifact only after validating its manifest and file digests. Corruption marks that cache entry unusable and forces rebuilding; it must never become a cache hit. | FW-A06 |
| FW06 | Give concurrent requests for the same action key one publication owner. Use a local lock with process identity and a unique ownership token; an old worker cannot publish after ownership changes. | FW-A05, FW-A06 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

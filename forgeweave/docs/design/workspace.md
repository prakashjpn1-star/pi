# Workspace graph and snapshot validation

Source bindings and dependency-artifact bindings are explicit. Reject writing over source paths; consuming a producer output is permitted through its action/output reference, not confused with source overwrite.

```mermaid
flowchart TD
    N0["Normalize source/output paths and reject absolute paths, traversal, symlinks and conflicting ownership."] --> N1
    N1["Validate the complete reachable action DAG and produce a concrete cycle/missing-file error."] --> N2
    N2["Freeze the source bytes and selected declared environment before hashing."] --> N3
    N3["Treat edits after snapshot capture as input to a later run, not a change to this run."]
```

## Operation

1. Normalize source/output paths and reject absolute paths, traversal, symlinks and conflicting ownership.
2. Validate the complete reachable action DAG and produce a concrete cycle/missing-file error.
3. Freeze the source bytes and selected declared environment before hashing.
4. Treat edits after snapshot capture as input to a later run, not a change to this run.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| FW01 | Validate the complete reachable graph before scheduling. Return a concrete cycle path for a cycle and reject missing dependencies or source files without publishing a result. | FW-A01, FW-A07 |
| FW02 | Freeze the source snapshot before key calculation. An edit during a build belongs to the next run and must not create an artifact with mixed revisions. | FW-A04 |
| FW04 | Schedule ready actions in stable ID order. Independent work may run concurrently; a dependent action starts only after verified dependency artifacts are available. | FW-A01, FW-A02 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

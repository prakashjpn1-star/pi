# SQL subset parsing binding and typed semantics

Imported integer cells are decimal strings or NULL. A filter accepts TRUE only. A compatible SQLite comparison does not waive custom overflow or explicit NULL-sort semantics.

```mermaid
flowchart TD
    N0["Parse the declared SELECT/join/filter/group/sort/limit subset with byte spans."] --> N1
    N1["Resolve aliases/columns and reject unsupported syntax or implicit text/number conversion."] --> N2
    N2["Validate aggregate/group projection rules and expression types."] --> N3
    N3["Represent SQL TRUE/FALSE/UNKNOWN explicitly and use checked signed-64-bit arithmetic."]
```

## Operation

1. Parse the declared SELECT/join/filter/group/sort/limit subset with byte spans.
2. Resolve aliases/columns and reject unsupported syntax or implicit text/number conversion.
3. Validate aggregate/group projection rules and expression types.
4. Represent SQL TRUE/FALSE/UNKNOWN explicitly and use checked signed-64-bit arithmetic.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PQ01 | Bind every reference and type-check expressions before execution. Diagnostics identify the source span and invalid name or operation. | PQ-A01, PQ-A02 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

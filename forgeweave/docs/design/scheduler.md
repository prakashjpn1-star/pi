# Ready-action scheduling and built-in execution

The runner never executes arbitrary shell commands. Concatenation preserves declared order and explicit separator bytes. A successful action references verified bytes, not a process exit marker alone.

```mermaid
flowchart TD
    N0["Make an action READY only when every dependency artifact is verified."] --> N1
    N1["Dispatch stable action IDs with at most two workers."] --> N2
    N2["Execute copy, ordered concatenate or literal-include rendering into isolated staging."] --> N3
    N3["Block failed dependents while allowing independent branches to finish; overall success requires every target."]
```

## Operation

1. Make an action READY only when every dependency artifact is verified.
2. Dispatch stable action IDs with at most two workers.
3. Execute copy, ordered concatenate or literal-include rendering into isolated staging.
4. Block failed dependents while allowing independent branches to finish; overall success requires every target.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| FW04 | Schedule ready actions in stable ID order. Independent work may run concurrently; a dependent action starts only after verified dependency artifacts are available. | FW-A01, FW-A02 |
| FW07 | Model actions as PENDING, READY, RUNNING, SUCCEEDED, FAILED, CANCELLED or BLOCKED. A failed action blocks its dependents while independent branches may finish. Overall success requires every requested target. | FW-A01, FW-A07 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

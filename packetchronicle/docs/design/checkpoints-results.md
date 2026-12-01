# Complete checkpoint resume and honest outcomes

Trace-size truncation is declared and does not change simulation state. Completion requires required flows and relevant packet/timer work to settle; a horizon with pending work is not success.

```mermaid
flowchart TD
    N0["Checkpoint only between event executions."] --> N1
    N1["Persist heap, next sequence, PRNGs, deficits, packet/link/flow/timer state and counters together."] --> N2
    N2["Resume only with matching engine/scenario formats and compare final digest/bytes to uninterrupted execution."] --> N3
    N3["Separate COMPLETED from HORIZON_REACHED, EVENT_LIMIT, CANCELLED and FAILED."]
```

## Operation

1. Checkpoint only between event executions.
2. Persist heap, next sequence, PRNGs, deficits, packet/link/flow/timer state and counters together.
3. Resume only with matching engine/scenario formats and compare final digest/bytes to uninterrupted execution.
4. Separate COMPLETED from HORIZON_REACHED, EVENT_LIMIT, CANCELLED and FAILED.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PC08 | Checkpoint only between event executions. Persist the pending heap, generator state, queue deficits, packet states, transport state, counters and next event sequence number atomically. | PC-A06 |
| PC09 | Resume with matching engine and scenario versions. A mismatch fails before execution. The resumed final state and event digest must match uninterrupted execution. | PC-A06 |
| PC10 | Distinguish COMPLETED, HORIZON_REACHED, EVENT_LIMIT, CANCELLED and FAILED. Completion requires every required flow to finish and all relevant packet/timer work to settle; reaching a time horizon is not success by itself. | PC-A07 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

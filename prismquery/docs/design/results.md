# Dataset pins counters and result publication

A saved result can be inspected without rerunning the query. Estimates and nonexistent operator timings are never presented as observations.

```mermaid
flowchart TD
    N0["Pin the dataset revision before binding/planning and retain it until all readers close."] --> N1
    N1["Record actual input/output counts, spill bytes and elapsed work per executed operator."] --> N2
    N2["Write typed rows/plan/counters to staging and select only a validated complete result."] --> N3
    N3["On cancellation/failure close readers/files and reclaim owned orphan spill without altering prior results."]
```

## Operation

1. Pin the dataset revision before binding/planning and retain it until all readers close.
2. Record actual input/output counts, spill bytes and elapsed work per executed operator.
3. Write typed rows/plan/counters to staging and select only a validated complete result.
4. On cancellation/failure close readers/files and reclaim owned orphan spill without altering prior results.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PQ07 | Pin one dataset revision for the entire query. A simultaneous import can become the next selected revision without changing the running query. | PQ-A06 |
| PQ08 | Write a complete result artifact only after successful execution and validation. Temporary spill files must not appear as completed results after restart. | PQ-A05 |
| PQ09 | Return actual rows read, rows emitted, estimated rows, spill bytes and elapsed time for every physical operator. Plans cannot invent timing for operations that did not execute. | PQ-A03, PQ-A04 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

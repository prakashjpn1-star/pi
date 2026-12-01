# Integer time phases and deterministic event heap

Phase order is topology change, tx completion, arrival, timer, application send. Positive packet serialization is at least one nanosecond. Zero-delay operations must respect phase order; no callback can schedule into the simulated past.

```mermaid
flowchart TD
    N0["Validate topology/fixed routes, positive bandwidth/sizes and checked integer nanoseconds."] --> N1
    N1["Order events by time, phase and next monotonic sequence."] --> N2
    N2["Reject same-time scheduling into an earlier phase with EVENT_PHASE_ERROR."] --> N3
    N3["Use deterministic independent loss-source PRNG streams and checkpoint their complete states."]
```

## Operation

1. Validate topology/fixed routes, positive bandwidth/sizes and checked integer nanoseconds.
2. Order events by time, phase and next monotonic sequence.
3. Reject same-time scheduling into an earlier phase with EVENT_PHASE_ERROR.
4. Use deterministic independent loss-source PRNG streams and checkpoint their complete states.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PC01 | Execute events in the total order above and never move simulation time backward. A fixed input and seed produce the same canonical event digest. | PC-A01, PC-A02 |
| PC07 | Use deterministic pseudo-random streams per declared loss source, derived from the scenario seed and source ID. Changing UI animation speed cannot change loss or event order. | PC-A03, PC-A06 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

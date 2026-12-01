# FIFO and persistent deficit round robin

A packet larger than one quantum must eventually transmit. Scheduler rounds are internal finite work, not fake elapsed network time; use a work guard/large-round jump that preserves exact round semantics rather than a spinning event loop.

```mermaid
flowchart TD
    N0["Maintain stable eligible flow order, persistent byte deficit and a declared positive quantum."] --> N1
    N1["Credit rounds without losing a large packet’s accumulated deficit."] --> N2
    N2["Transmit only when head size fits deficit, debit actual full wire bytes and preserve queue policy semantics."] --> N3
    N3["Compare against an independent round-by-round scheduler."]
```

## Operation

1. Maintain stable eligible flow order, persistent byte deficit and a declared positive quantum.
2. Credit rounds without losing a large packet’s accumulated deficit.
3. Transmit only when head size fits deficit, debit actual full wire bytes and preserve queue policy semantics.
4. Compare against an independent round-by-round scheduler.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PC03 | Implement FIFO and deficit round robin with a byte quantum and persistent per-flow deficit. A packet larger than the quantum eventually transmits when sufficient deficit accumulates. | PC-A04 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

# Serialization propagation failure and packet accounting

The topology phase wins against a same-time completion. Cancelled completion events carry service generation so a dropped packet cannot later also arrive. Every packet has one state: waiting, transmitting, propagating, delivered or dropped.

```mermaid
flowchart TD
    N0["On admission count all wire bytes in waiting buffers only."] --> N1
    N1["At transmission start remove one waiting packet and freeze ceil(bits*1e9/bandwidth) completion."] --> N2
    N2["On completion move to propagation and schedule arrival after link delay."] --> N3
    N3["Link down drops waiting and aborts in-service packets once; already propagating packets remain."]
```

## Operation

1. On admission count all wire bytes in waiting buffers only.
2. At transmission start remove one waiting packet and freeze ceil(bits*1e9/bandwidth) completion.
3. On completion move to propagation and schedule arrival after link delay.
4. Link down drops waiting and aborts in-service packets once; already propagating packets remain.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PC02 | Model serialization, propagation, queue admission and tail drop as separate steps. Queue capacity must not be exceeded even when arrivals share a timestamp. | PC-A01, PC-A02 |
| PC04 | Assign every created packet exactly one current state: waiting, transmitting, propagating, delivered or dropped. Record source, flow, sequence range and retransmission lineage. | PC-A03 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

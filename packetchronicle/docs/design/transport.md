# Reliable byte streams ACKs congestion and timers

Initial cwnd is four and maximum 64. Duplicate ACKs do not fast retransmit. The proposed fixed RTO is 50 ms; ACK progress rearms from the oldest outstanding segment’s last-send time, with expired rearm scheduled at a legal next nanosecond. This is an educational protocol, not TCP certification.

```mermaid
flowchart TD
    N0["Segment source bytes with 40-byte headers and declared forward/reverse routes."] --> N1
    N1["Receive/deduplicate byte intervals, bound out-of-order buffer and ACK every arrival immediately."] --> N2
    N2["Advance cumulative acknowledgement only over contiguous bytes and earn credit per newly acknowledged segment."] --> N3
    N3["Invalidate stale timer generations; timeout clears credits, sets cwnd=1 and retransmits oldest unacknowledged "]
```

## Operation

1. Segment source bytes with 40-byte headers and declared forward/reverse routes.
2. Receive/deduplicate byte intervals, bound out-of-order buffer and ACK every arrival immediately.
3. Advance cumulative acknowledgement only over contiguous bytes and earn credit per newly acknowledged segment.
4. Invalidate stale timer generations; timeout clears credits, sets cwnd=1 and retransmits oldest unacknowledged range.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PC05 | Reliable receivers deliver each application byte once and in order. Duplicate packets may consume capacity, but cannot duplicate application output or advance cumulative ACK beyond a missing range. | PC-A05 |
| PC06 | Give each retransmission timer a generation token. ACK processing invalidates stale timers; a stale event cannot retransmit data already acknowledged. | PC-A05 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

# Requirement traceability

| Requirement | Behaviour | Design | Checks |
| --- | --- | --- | --- |
| PC01 | Execute events in the total order above and never move simulation time backward. A fixed input and seed produce the same canonical event digest. | [Integer time phases and deterministic event heap](design/events.md) | PC-A01, PC-A02 |
| PC02 | Model serialization, propagation, queue admission and tail drop as separate steps. Queue capacity must not be exceeded even when arrivals share a timestamp. | [Serialization propagation failure and packet accounting](design/links.md) | PC-A01, PC-A02 |
| PC03 | Implement FIFO and deficit round robin with a byte quantum and persistent per-flow deficit. A packet larger than the quantum eventually transmits when sufficient deficit accumulates. | [FIFO and persistent deficit round robin](design/scheduling.md) | PC-A04 |
| PC04 | Assign every created packet exactly one current state: waiting, transmitting, propagating, delivered or dropped. Record source, flow, sequence range and retransmission lineage. | [Serialization propagation failure and packet accounting](design/links.md) | PC-A03 |
| PC05 | Reliable receivers deliver each application byte once and in order. Duplicate packets may consume capacity, but cannot duplicate application output or advance cumulative ACK beyond a missing range. | [Reliable byte streams ACKs congestion and timers](design/transport.md) | PC-A05 |
| PC06 | Give each retransmission timer a generation token. ACK processing invalidates stale timers; a stale event cannot retransmit data already acknowledged. | [Reliable byte streams ACKs congestion and timers](design/transport.md) | PC-A05 |
| PC07 | Use deterministic pseudo-random streams per declared loss source, derived from the scenario seed and source ID. Changing UI animation speed cannot change loss or event order. | [Integer time phases and deterministic event heap](design/events.md) | PC-A03, PC-A06 |
| PC08 | Checkpoint only between event executions. Persist the pending heap, generator state, queue deficits, packet states, transport state, counters and next event sequence number atomically. | [Complete checkpoint resume and honest outcomes](design/checkpoints-results.md) | PC-A06 |
| PC09 | Resume with matching engine and scenario versions. A mismatch fails before execution. The resumed final state and event digest must match uninterrupted execution. | [Complete checkpoint resume and honest outcomes](design/checkpoints-results.md) | PC-A06 |
| PC10 | Distinguish COMPLETED, HORIZON_REACHED, EVENT_LIMIT, CANCELLED and FAILED. Completion requires every required flow to finish and all relevant packet/timer work to settle; reaching a time horizon is not success by itself. | [Complete checkpoint resume and honest outcomes](design/checkpoints-results.md) | PC-A07 |

All acceptance items are retained in the [execution report](acceptance-report.md). Shared offline/version/artifact/limit/evidence clauses are mandatory in addition to these project IDs; their source is [archived](../../docs/source/requirements-extract.md). Coverage is a plan, not a pass.

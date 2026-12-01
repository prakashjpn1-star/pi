# Product and software requirements

Inspect congestion and reliable byte delivery in a fictional packet network generated entirely in memory. PacketChronicle explains every serialization delay, queued packet, drop, acknowledgement and retransmission through deterministic simulated events.

## Outcome and scope

Build a deterministic discrete event simulator for fictional packet networks. A user compares queueing policies and a simplified reliable transport, then explains how congestion, serialization and retransmission affect delivery. Every delivered byte and every dropped packet must be accounted for through a reproducible event history.

The simulator generates causally related events from network and transport rules. A complete workflow imports a topology, runs a seeded scenario, inspects queues and flow progress, saves a checkpoint and resumes to exactly the same final state.

Implement a priority event queue, topology validator, directed links, bounded queues, fixed routes, packet source/sink, reliable byte-stream transport, checkpoint manager, conservation checker and animation workbench. Required policies are FIFO and per-flow deficit round robin. Include tail-drop buffers and explicit link up/down events.

Everything runs as data in one process. The simulator must not send real packets, open raw sockets, discover networks or model attacks. Exclude security work, protocol certification, wireless radio models, adaptive routing and claims to reproduce a particular TCP implementation. The reliable transport is a documented educational protocol with its own exact semantics.

## Functional requirements

| ID | Required behaviour |
| --- | --- |
| PC01 | Execute events in the total order above and never move simulation time backward. A fixed input and seed produce the same canonical event digest. |
| PC02 | Model serialization, propagation, queue admission and tail drop as separate steps. Queue capacity must not be exceeded even when arrivals share a timestamp. |
| PC03 | Implement FIFO and deficit round robin with a byte quantum and persistent per-flow deficit. A packet larger than the quantum eventually transmits when sufficient deficit accumulates. |
| PC04 | Assign every created packet exactly one current state: waiting, transmitting, propagating, delivered or dropped. Record source, flow, sequence range and retransmission lineage. |
| PC05 | Reliable receivers deliver each application byte once and in order. Duplicate packets may consume capacity, but cannot duplicate application output or advance cumulative ACK beyond a missing range. |
| PC06 | Give each retransmission timer a generation token. ACK processing invalidates stale timers; a stale event cannot retransmit data already acknowledged. |
| PC07 | Use deterministic pseudo-random streams per declared loss source, derived from the scenario seed and source ID. Changing UI animation speed cannot change loss or event order. |
| PC08 | Checkpoint only between event executions. Persist the pending heap, generator state, queue deficits, packet states, transport state, counters and next event sequence number atomically. |
| PC09 | Resume with matching engine and scenario versions. A mismatch fails before execution. The resumed final state and event digest must match uninterrupted execution. |
| PC10 | Distinguish COMPLETED, HORIZON_REACHED, EVENT_LIMIT, CANCELLED and FAILED. Completion requires every required flow to finish and all relevant packet/timer work to settle; reaching a time horizon is not success by itself. |

## Quality and workload

Target 250,000 processed events within 30 seconds on a 50-node, 100-link topology. Record full-trace versus sampled-trace cost. Default limits are one million events, 1,000 active flows and 100 MiB trace output. Trace limits may reduce recorded detail but cannot silently change the simulated state.

Milestones are time/event contracts; links and conservation oracle; FIFO and failures; deficit scheduling; reliable transport and timer generations; checkpoint equivalence; workbench and benchmark. The first slice reproduces one analytically timed packet train. Completion requires all PC checks and a clear account of the simplified transport assumptions.

The [shared contracts](../../shared/engineering-contracts.md) add offline operation, bounded resources, artifact versioning and honest evidence. Numbers above are proposed pass bars, not measured results.

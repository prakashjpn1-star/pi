# PacketChronicle original requirements

## Purpose and end state

Build a deterministic discrete event simulator for fictional packet networks. A user compares queueing policies and a simplified reliable transport, then explains how congestion, serialization and retransmission affect delivery. Every delivered byte and every dropped packet must be accounted for through a reproducible event history.

The earlier replay work consumed events already recorded. This engine generates causally related events from network and transport rules. A complete workflow imports a topology, runs a seeded scenario, inspects queues and flow progress, saves a checkpoint and resumes to exactly the same final state.

## Scope and components

Implement a priority event queue, topology validator, directed links, bounded queues, fixed routes, packet source/sink, reliable byte-stream transport, checkpoint manager, conservation checker and animation workbench. Required policies are FIFO and per-flow deficit round robin. Include tail-drop buffers and explicit link up/down events.

Everything runs as data in one process. The simulator must not send real packets, open raw sockets, discover networks or model attacks. Exclude security work, protocol certification, wireless radio models, adaptive routing and claims to reproduce a particular TCP implementation. The reliable transport is a documented educational protocol with its own exact semantics.

## Scenario and event contracts

Version 1 input contains nodes, directed links, fixed flow routes, packet payload sizes, queue policy, seed and scheduled failures. Each link declares bandwidth_bits_per_second, propagation_delay_ns and buffer_capacity_bytes. Time is a nonnegative integer number of nanoseconds. Serialization time is ceil(packet_bits*1000000000/bandwidth); bandwidth must be positive. Reject disconnected route steps, nonpositive sizes and time overflow.

Events order by simulation_time, phase and monotonic sequence. Phases are topology changes, transmission completions, packet arrivals, timer expirations and application sends. A newly scheduled same-time event may not use an earlier phase than the event currently executing; reject this with EVENT_PHASE_ERROR. Zero-delay causality uses later phases or the next nanosecond as specified by each operation. Sequence numbers and pseudo-random generator state are part of checkpoints.

A link's buffer counts waiting packets only; one transmitting packet is accounted for separately. At transmission start remove the packet from the waiting queue and freeze its completion time. On link down, drop waiting packets and abort the in-service packet with LINK_DOWN; packets whose serialization already completed remain in propagation. Drops are permanent packet outcomes, although a transport may later retransmit the same byte range in a new packet.

Transport uses fixed-size data segments with a shorter final segment, sequence numbers as byte offsets, cumulative ACKs and bounded out-of-order buffering. Each data packet has a 40-byte header; ACK packets are 40 bytes. Link serialization and queue occupancy count all packet bytes. Each flow declares receive_buffer_bytes; excess out-of-order segments are dropped as RECEIVE_BUFFER_FULL. Every data arrival, including a duplicate, immediately produces the current cumulative ACK. ACKs travel on declared reverse routes and consume link capacity.

Use a fixed retransmission timeout, initially four outstanding segments, and a configurable maximum of 64. Maintain a credit counter for newly acknowledged segments; when credits reach the current congestion window, subtract that window and increase it by one segment, up to the maximum. Partial final segments earn one credit. Timeout clears credits, resets the window to one segment and retransmits the oldest unacknowledged segment. Duplicate ACKs do not trigger fast retransmit. This contract is intentionally separate from standardized TCP.

Proposed CLI contracts are packetchronicle validate, run, checkpoint, resume, inspect-flow and verify.

## Small reference example

Send a data packet with 1,000 payload bytes and the 40-byte header over an idle 1,000,000-bit/second link with 1,000,000 ns propagation delay. Its serialization takes 8,320,000 ns and arrival occurs at 9,320,000 ns. An identical queued packet finishes serialization at 16,640,000 ns and arrives at 17,640,000 ns. These exact values form the initial timing fixture.

## Functional requirements

PC01 Execute events in the total order above and never move simulation time backward. A fixed input and seed produce the same canonical event digest.

PC02 Model serialization, propagation, queue admission and tail drop as separate steps. Queue capacity must not be exceeded even when arrivals share a timestamp.

PC03 Implement FIFO and deficit round robin with a byte quantum and persistent per-flow deficit. A packet larger than the quantum eventually transmits when sufficient deficit accumulates.

PC04 Assign every created packet exactly one current state: waiting, transmitting, propagating, delivered or dropped. Record source, flow, sequence range and retransmission lineage.

PC05 Reliable receivers deliver each application byte once and in order. Duplicate packets may consume capacity, but cannot duplicate application output or advance cumulative ACK beyond a missing range.

PC06 Give each retransmission timer a generation token. ACK processing invalidates stale timers; a stale event cannot retransmit data already acknowledged.

PC07 Use deterministic pseudo-random streams per declared loss source, derived from the scenario seed and source ID. Changing UI animation speed cannot change loss or event order.

PC08 Checkpoint only between event executions. Persist the pending heap, generator state, queue deficits, packet states, transport state, counters and next event sequence number atomically.

PC09 Resume with matching engine and scenario versions. A mismatch fails before execution. The resumed final state and event digest must match uninterrupted execution.

PC10 Distinguish COMPLETED, HORIZON_REACHED, EVENT_LIMIT, CANCELLED and FAILED. Completion requires every required flow to finish and all relevant packet/timer work to settle; reaching a time horizon is not success by itself.

## Workbench and operator flow

Provide a topology canvas, event-step control, queue occupancy charts, per-flow delivery and retransmission views, and a packet lifecycle inspector. Animation reads an execution trace or sampled state; it never drives the simulation clock. The user can compare queue policies using the same scenario and inspect checkpoint equivalence.

## Acceptance and failure checks

PC-A01 On a single idle link, independently calculate serialization plus propagation arrival times for one packet and a back-to-back packet train. Match exact nanoseconds.

PC-A02 Hand-check queue overflow, equal-time arrivals, link failure mid-transmission and a failure exactly at completion time using the defined phase order.

PC-A03 Independently assert packet-state conservation after every event on 200 generated small scenarios. No packet is simultaneously delivered and dropped.

PC-A04 Compare deficit round robin output with a separate round-by-round scheduler. Check persistent service for several eligible flows and packets larger than one quantum.

PC-A05 Introduce loss, duplicate packets and late ACKs. Application bytes match the generated source exactly once, and obsolete timers have no effect.

PC-A06 Save and resume at 20 different event boundaries. Final state, counters, delivered bytes and event digest equal uninterrupted execution.

PC-A07 Run to a short horizon with unfinished flows. The result is HORIZON_REACHED, with remaining work explicit; cancellation cannot publish COMPLETED.

## Resource targets and milestones

Target 250,000 processed events within 30 seconds on a 50-node, 100-link topology. Record full-trace versus sampled-trace cost. Default limits are one million events, 1,000 active flows and 100 MiB trace output. Trace limits may reduce recorded detail but cannot silently change the simulated state.

Milestones are time/event contracts; links and conservation oracle; FIFO and failures; deficit scheduling; reliable transport and timer generations; checkpoint equivalence; workbench and benchmark. The first slice reproduces one analytically timed packet train. Completion requires all PC checks and a clear account of the simplified transport assumptions.

The [shared original clauses](../../docs/source/requirements-extract.md) apply as well.

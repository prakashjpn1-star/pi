# Data artifacts and lifecycle

Version 1 input contains nodes, directed links, fixed flow routes, packet payload sizes, queue policy, seed and scheduled failures. Each link declares bandwidth_bits_per_second, propagation_delay_ns and buffer_capacity_bytes. Time is a nonnegative integer number of nanoseconds. Serialization time is ceil(packet_bits*1000000000/bandwidth); bandwidth must be positive. Reject disconnected route steps, nonpositive sizes and time overflow.

Events order by simulation_time, phase and monotonic sequence. Phases are topology changes, transmission completions, packet arrivals, timer expirations and application sends. A newly scheduled same-time event may not use an earlier phase than the event currently executing; reject this with EVENT_PHASE_ERROR. Zero-delay causality uses later phases or the next nanosecond as specified by each operation. Sequence numbers and pseudo-random generator state are part of checkpoints.

A link's buffer counts waiting packets only; one transmitting packet is accounted for separately. At transmission start remove the packet from the waiting queue and freeze its completion time. On link down, drop waiting packets and abort the in-service packet with LINK_DOWN; packets whose serialization already completed remain in propagation. Drops are permanent packet outcomes, although a transport may later retransmit the same byte range in a new packet.

Transport uses fixed-size data segments with a shorter final segment, sequence numbers as byte offsets, cumulative ACKs and bounded out-of-order buffering. Each data packet has a 40-byte header; ACK packets are 40 bytes. Link serialization and queue occupancy count all packet bytes. Each flow declares receive_buffer_bytes; excess out-of-order segments are dropped as RECEIVE_BUFFER_FULL. Every data arrival, including a duplicate, immediately produces the current cumulative ACK. ACKs travel on declared reverse routes and consume link capacity.

Use a fixed retransmission timeout, initially four outstanding segments, and a configurable maximum of 64. Maintain a credit counter for newly acknowledged segments; when credits reach the current congestion window, subtract that window and increase it by one segment, up to the maximum. Partial final segments earn one credit. Timeout clears credits, resets the window to one segment and retransmits the oldest unacknowledged segment. Duplicate ACKs do not trigger fast retransmit. This contract is intentionally separate from standardized TCP.

Proposed CLI contracts are packetchronicle validate, run, checkpoint, resume, inspect-flow and verify.

```mermaid
erDiagram
    SCENARIO ||--o{ DIRECTED_LINK : defines
    FLOW ||--o{ PACKET : creates
    PACKET ||--o{ LIFECYCLE_EVENT : accounts
    LINK_QUEUE ||--o{ FLOW_DEFICIT : schedules
    FLOW ||--o{ TIMER_GENERATION : invalidates
    CHECKPOINT ||--|| PENDING_EVENT_HEAP : restores
```

Formats and [JSON Schemas](../schemas/README.md) define proposed structures. Metadata is canonical UTF-8 JSON; wide integers/rationals use decimal strings. Validation checks identity, version, references and semantic bounds before selection.

## Publication and retained state

Construct candidate files in a controlled staging directory, complete and verify manifest hashes/lengths, flush data and directory metadata where supported, then atomically select one complete generation. Readers pin selected immutable artifacts. Failed/cancelled jobs preserve the previous selection and expose their actual status.

Pin-aware cleanup follows selected manifests and active runs. Reports and counterexamples are separate from regenerable templates. A checksum proves byte identity, not semantic correctness or universal hardware durability.

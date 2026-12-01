# CLI and loopback API contract

Version 1 input contains nodes, directed links, fixed flow routes, packet payload sizes, queue policy, seed and scheduled failures. Each link declares bandwidth_bits_per_second, propagation_delay_ns and buffer_capacity_bytes. Time is a nonnegative integer number of nanoseconds. Serialization time is ceil(packet_bits*1000000000/bandwidth); bandwidth must be positive. Reject disconnected route steps, nonpositive sizes and time overflow.

Events order by simulation_time, phase and monotonic sequence. Phases are topology changes, transmission completions, packet arrivals, timer expirations and application sends. A newly scheduled same-time event may not use an earlier phase than the event currently executing; reject this with EVENT_PHASE_ERROR. Zero-delay causality uses later phases or the next nanosecond as specified by each operation. Sequence numbers and pseudo-random generator state are part of checkpoints.

A link's buffer counts waiting packets only; one transmitting packet is accounted for separately. At transmission start remove the packet from the waiting queue and freeze its completion time. On link down, drop waiting packets and abort the in-service packet with LINK_DOWN; packets whose serialization already completed remain in propagation. Drops are permanent packet outcomes, although a transport may later retransmit the same byte range in a new packet.

Transport uses fixed-size data segments with a shorter final segment, sequence numbers as byte offsets, cumulative ACKs and bounded out-of-order buffering. Each data packet has a 40-byte header; ACK packets are 40 bytes. Link serialization and queue occupancy count all packet bytes. Each flow declares receive_buffer_bytes; excess out-of-order segments are dropped as RECEIVE_BUFFER_FULL. Every data arrival, including a duplicate, immediately produces the current cumulative ACK. ACKs travel on declared reverse routes and consume link capacity.

Use a fixed retransmission timeout, initially four outstanding segments, and a configurable maximum of 64. Maintain a credit counter for newly acknowledged segments; when credits reach the current congestion window, subtract that window and increase it by one segment, up to the maximum. Partial final segments earn one credit. Timeout clears credits, resets the window to one segment and retransmits the oldest unacknowledged segment. Duplicate ACKs do not trigger fast retransmit. This contract is intentionally separate from standardized TCP.

Proposed CLI contracts are packetchronicle validate, run, checkpoint, resume, inspect-flow and verify.

## Proposed HTTP interface

| Route | Behaviour |
| --- | --- |
| POST /v1/inputs | Validate and import one bounded immutable input revision. |
| POST /v1/runs | Start one engine operation with input revision, config and stable request key. |
| GET /v1/runs/{id} | Return status, accepted input/config identity and bounded progress. |
| POST /v1/runs/{id}/cancel | Request cancellation at a documented safe boundary. |
| GET /v1/results/{id} | Read only selected complete result or typed incomplete outcome. |
| GET /v1/reports/{id} | Inspect retained checker/benchmark evidence. |
| GET /api/health and /api/ready | Separate process response from input/store/config readiness. |

The CLI commands above and HTTP routes call the same application services. Input/selected result IDs are immutable. Scoped request keys deduplicate control intent only; they do not replace algorithm-specific source/revision identities. Run snapshots expose a revision; stale controls return conflict.

Malformed JSON is 400, invalid structure/semantics 422, absent target 404, stale identity/version 409, excess bytes 413, unavailable/bounded admission 503. Domain outcomes are COMPLETED, HORIZON_REACHED, EVENT_LIMIT and CANCELLED. Preserve these distinctions in the result payload; the run controller must not infer a domain proof or successful result from process exit alone. Errors include code/message/correlation ID and field/span. Inspection defaults to 50 and at most 200 items; large results use artifacts rather than truncated successful pages.

All paths resolve through a controlled local registry. Browser roles/Origin checks and worker limits are enforced on the backend, not only by disabled controls.

# High-level design

Inspect congestion and reliable byte delivery in a fictional packet network generated entirely in memory. PacketChronicle explains every serialization delay, queued packet, drop, acknowledgement and retransmission through deterministic simulated events.

```mermaid
flowchart LR
    Scenario --> Heap["Ordered simulation event heap"] --> Link["Queues, serialization and propagation"] --> Receiver["Byte receiver and ACK path"] --> Timers["Generation-checked retransmission"] --> Heap
    Heap --> Conservation["Packet-state conservation"]
```

This engine sends no network packets and performs no discovery or security modelling. Simulation time, phase and sequence—not animation speed or wall time—determine causality.

The browser and CLI share an application service layer. A lightweight local controller validates immutable input identity, admits one heavy job and launches at most two workers. It never supplies the algorithmic answer. A result is selected only when complete and verified; cancellation and limits remain explicit outcomes.

## Responsibilities

| Component | Owns |
| --- | --- |
| [Integer time phases and deterministic event heap](design/events.md) | Validate topology/fixed routes, positive bandwidth/sizes and checked integer nanoseconds. |
| [Serialization propagation failure and packet accounting](design/links.md) | On admission count all wire bytes in waiting buffers only. |
| [FIFO and persistent deficit round robin](design/scheduling.md) | Maintain stable eligible flow order, persistent byte deficit and a declared positive quantum. |
| [Reliable byte streams ACKs congestion and timers](design/transport.md) | Segment source bytes with 40-byte headers and declared forward/reverse routes. |
| [Complete checkpoint resume and honest outcomes](design/checkpoints-results.md) | Checkpoint only between event executions. |

## Example journey

A 1,000-byte payload plus 40-byte header over 1 Mbit/s serializes in 8,320,000 ns. With 1,000,000 ns propagation, arrivals are 9,320,000 ns and 17,640,000 ns for two back-to-back packets.

```mermaid
sequenceDiagram
    actor U as Workbench user
    participant A as Shared CLI and API layer
    participant W as Engine worker
    participant V as Independent checker
    participant S as Artifact selector
    U->>A: Validate a fixed input revision
    A->>W: Admit bounded run with configuration
    W->>W: Execute engine stages with cancellation checks
    W->>V: Candidate result and provenance
    V-->>W: Semantic verification or concrete discrepancy
    W->>S: Complete verified artifact manifest
    S-->>U: Selected result or explicit failure/limit
```

No network/cloud or private data dependency enters the required core.

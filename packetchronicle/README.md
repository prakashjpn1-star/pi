# PacketChronicle

Inspect congestion and reliable byte delivery in a fictional packet network generated entirely in memory. PacketChronicle explains every serialization delay, queued packet, drop, acknowledgement and retransmission through deterministic simulated events.

This engine sends no network packets and performs no discovery or security modelling. Simulation time, phase and sequence—not animation speed or wall time—determine causality.

```mermaid
flowchart LR
    Scenario --> Heap["Ordered simulation event heap"] --> Link["Queues, serialization and propagation"] --> Receiver["Byte receiver and ACK path"] --> Timers["Generation-checked retransmission"] --> Heap
    Heap --> Conservation["Packet-state conservation"]
```

Start with [requirements](docs/requirements.md), [high-level design](docs/high-level-design.md), [low-level component index](docs/design/README.md) and [acceptance plan](docs/acceptance-plan.md).

[JSON Schemas](schemas/README.md), [examples](examples/README.md) and [format/protocol notes](formats/README.md) make the proposed contracts concrete. [Shared offline contracts](../shared/engineering-contracts.md) and [Indian English conventions](../shared/indian-context.md) apply.

**Stage:** documentation baseline, 1 December 2026. Product implementation and acceptance are NOT RUN. MIT [licence](LICENSE). These are AI-assisted design documents; participant-authored submissions and programme approval remain separate.

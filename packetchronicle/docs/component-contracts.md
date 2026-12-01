# Component hand-offs

These are implementation boundaries for PacketChronicle. The controller, CLI and browser call the same headless services; none may bypass an engine invariant. Data passed between stages is immutable unless the owner below explicitly maintains reversible or simulated state.

| Component | Input | Output | Invariant |
| --- | --- | --- | --- |
| Event kernel | scenario + ordered heap + exact integer time | next state + newly scheduled events + event identity | Order is time/phase/sequence; no same-time move to an earlier phase. |
| Link service and failure handler | directed link + waiting queue + service generation | serialisation completion + propagation arrival or drops | In-service bytes excluded from waiting capacity; down at completion time wins. |
| FIFO/DRR scheduler | waiting packets + per-flow persistent deficits | next admitted packet + updated deficits | DRR is byte based; a packet larger than one quantum eventually gains enough credit. |
| Reliable transport | fixed routes + byte offsets + cumulative ACKs + timer generations | new/retransmitted segments + exactly-once delivered byte ranges | Duplicate data still triggers ACK; timeout resets cwnd/credit and retransmits oldest. |
| Checkpoint and result recorder | between-event state + heap + PRNG + queues + flow/timer state | resumable checkpoint + explicit terminal reason | All causal state is restored; horizon/event cap/cancellation is not COMPLETED. |

The [component designs](design/README.md) describe the algorithms and diagrams. The [schema catalogue](../schemas/README.md) defines transport structure; [format contracts](../formats/README.md) define cross-field and semantic checks that JSON Schema cannot prove. Every implementation change must keep [traceability](traceability.md) current.

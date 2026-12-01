# Component hand-offs

These are implementation boundaries for ForgeWeave. The controller, CLI and browser call the same headless services; none may bypass an engine invariant. Data passed between stages is immutable unless the owner below explicitly maintains reversible or simulated state.

| Component | Input | Output | Invariant |
| --- | --- | --- | --- |
| Workspace validator | build manifest + controlled source root | normalised reachable DAG + frozen snapshot | No source/output overlap, cycles, missing binding or mutable input can enter execution. |
| Include scanner and key builder | snapshot + parameters + implementation versions + dependency artifacts | transitive include closure + action key + change reasons | Include closure is complete before final key; lengths/mtimes are not content identities. |
| Ready scheduler and executor | DAG + verified dependency artifacts + cancellation token | bounded action states + built-in output staging | At most two workers; ready-ID ordering; failure blocks only descendants. |
| Cache verifier and publisher | action key + staged output + fenced owner | immutable manifest + selected artifact | Serialise ownership check and selection; stale owner cannot publish. |
| Recovery and collector | selected roots + live pins + ownership records | recovered state + deletion plan | A pinned/selected/live-owned artifact is never reclaimed. |

The [component designs](design/README.md) describe the algorithms and diagrams. The [schema catalogue](../schemas/README.md) defines transport structure; [format contracts](../formats/README.md) define cross-field and semantic checks that JSON Schema cannot prove. Every implementation change must keep [traceability](traceability.md) current.

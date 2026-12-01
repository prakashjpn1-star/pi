# Component hand-offs

These are implementation boundaries for CinderVM. The controller, CLI and browser call the same headless services; none may bypass an engine invariant. Data passed between stages is immutable unless the owner below explicitly maintains reversible or simulated state.

| Component | Input | Output | Invariant |
| --- | --- | --- | --- |
| Frontend and AST interpreter | ASCII source + typed function environment | typed AST + independent evaluation + stable spans | Definite assignment, all-path return, trapping Int64 and left-to-right effects. |
| CFG and SSA construction | typed AST + explicit edge identities | dominators/frontiers + renamed SSA + verified phi inputs | A phi use belongs to an incoming edge; all definitions dominate their relevant uses. |
| Optimisation passes | verified SSA + pass settings | verified optimised SSA + before/after trace | Possible traps and prints are observable; dead values do not imply removable effects. |
| SSA destruction | SSA + critical edges + parallel copy sets | edge-split mutable-register CFG | Use a temporary for copy cycles; validate register flow after SSA ends. |
| Bytecode loader and VM | versioned bytecode + typed metadata + execution budget | verified image + return/trap/limit + output trace | Reject bad indices/types/targets before execution; limit is separate from language trap. |

The [component designs](design/README.md) describe the algorithms and diagrams. The [schema catalogue](../schemas/README.md) defines transport structure; [format contracts](../formats/README.md) define cross-field and semantic checks that JSON Schema cannot prove. Every implementation change must keep [traceability](traceability.md) current.

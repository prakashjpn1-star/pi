# Component hand-offs

These are implementation boundaries for ConstraintHarbor. The controller, CLI and browser call the same headless services; none may bypass an engine invariant. Data passed between stages is immutable unless the owner below explicitly maintains reversible or simulated state.

| Component | Input | Output | Invariant |
| --- | --- | --- | --- |
| Model validator | variables + constraints + optional objective | typed model + reverse incidence lists | Int32 domain values, exact integer coefficients; duplicate/unknown IDs fail early. |
| Domain store and propagation queue | model + assignment decision + trail marker | fixed point or contradiction + reversible removals | Every removal is sound and explained; backtracking restores all reversible state. |
| All-different matching | current variable/value graph | full matching or Hall infeasibility witness | Matching feasibility plus singleton filtering is promised; full GAC is not. |
| Search and branch-and-bound | root fixed point + node budget + objective | verified incumbent + proof-aware termination | Root counts as a node; a zero budget enters no node; incomplete search cannot prove UNSAT/OPTIMAL. |
| Conflict reducer and trace writer | completed UNSAT model + separate reduction budget | irreducible subset or PARTIAL_CONFLICT + bounded trace | Each deletion test must finish completely; trace truncation never truncates search. |

The [component designs](design/README.md) describe the algorithms and diagrams. The [schema catalogue](../schemas/README.md) defines transport structure; [format contracts](../formats/README.md) define cross-field and semantic checks that JSON Schema cannot prove. Every implementation change must keep [traceability](traceability.md) current.

# Component hand-offs

These are implementation boundaries for PrismQuery. The controller, CLI and browser call the same headless services; none may bypass an engine invariant. Data passed between stages is immutable unless the owner below explicitly maintains reversible or simulated state.

| Component | Input | Output | Invariant |
| --- | --- | --- | --- |
| Parser and binder | query text + immutable typed catalogue | bound AST + logical plan or source-span error | No implicit type conversions or unknown symbols. |
| Logical optimiser | bound plan + deterministic statistics | rewritten plan + rule history + costs | Left-join NULL extension is preserved; inner reordering limited to four tables. |
| Physical operators | typed row streams + physical plan | row batches + counters | Bag multiplicities, three-valued filters and checked Int64 arithmetic survive every operator. |
| Workspace and spill manager | operator budget + run-owned spill root | versioned sorted runs/partitions + bounded fallback | A hot hash partition makes progress by bounded block join; disk errors cannot produce COMPLETE. |
| Result writer and comparator | complete typed stream + order contract | selected result + multiset/ordered comparison report | SQLite is an independent test oracle only; never an execution fallback. |

The [component designs](design/README.md) describe the algorithms and diagrams. The [schema catalogue](../schemas/README.md) defines transport structure; [format contracts](../formats/README.md) define cross-field and semantic checks that JSON Schema cannot prove. Every implementation change must keep [traceability](traceability.md) current.

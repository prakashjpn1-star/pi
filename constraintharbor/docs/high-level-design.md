# High-level design

Model a fictional workshop allocation and see the difference between a feasible answer, a completed proof and an unfinished search. ConstraintHarbor combines reversible domains, sound propagation and deterministic search with inspectable explanations.

```mermaid
flowchart LR
    Model --> Validate["Domains and constraint validation"] --> Propagate["Reversible domain propagation"] --> Search["Deterministic DFS and objective bounds"] --> Verify["Independent assignment check"] --> Status["Proof-aware result and trace"]
```

SAT proves feasibility; UNSAT requires a complete proof of no assignment; OPTIMAL requires an incumbent plus proof no better result exists. LIMIT/CANCELLED never stand in for a proof.

The browser and CLI share an application service layer. A lightweight local controller validates immutable input identity, admits one heavy job and launches at most two workers. It never supplies the algorithmic answer. A result is selected only when complete and verified; cancellation and limits remain explicit outcomes.

## Responsibilities

| Component | Owns |
| --- | --- |
| [Finite domains objective and independent verifier](design/model.md) | Validate unique variable/constraint IDs, explicit nonempty Int32 domains and table arity. |
| [Reversible domains and propagation queue](design/trail.md) | Queue affected constraints and propagate to a fixed point after each decision. |
| [All-different matching and declared strength](design/matching.md) | Build the current variable/value bipartite graph. |
| [Deterministic DFS branch bounds and status](design/search.md) | Count a node on entry, including root; choose smallest remaining domain then variable ID. |
| [Irreducible conflict reduction and bounded traces](design/conflicts-traces.md) | Start only with an UNSAT-proven original model. |

## Example journey

For the fictional Mysuru workshop, x,y,z each in {1,2} with all-different is UNSAT. Giving z the domain {1,2,3} and minimising x+y+z yields a verified optimum of 6 when search/proof completes.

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

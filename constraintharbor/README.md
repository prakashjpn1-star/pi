# ConstraintHarbor

Model a fictional workshop allocation and see the difference between a feasible answer, a completed proof and an unfinished search. ConstraintHarbor combines reversible domains, sound propagation and deterministic search with inspectable explanations.

SAT proves feasibility; UNSAT requires a complete proof of no assignment; OPTIMAL requires an incumbent plus proof no better result exists. LIMIT/CANCELLED never stand in for a proof.

```mermaid
flowchart LR
    Model --> Validate["Domains and constraint validation"] --> Propagate["Reversible domain propagation"] --> Search["Deterministic DFS and objective bounds"] --> Verify["Independent assignment check"] --> Status["Proof-aware result and trace"]
```

Start with [requirements](docs/requirements.md), [high-level design](docs/high-level-design.md), [low-level component index](docs/design/README.md) and [acceptance plan](docs/acceptance-plan.md).

[JSON Schemas](schemas/README.md), [examples](examples/README.md) and [format/protocol notes](formats/README.md) make the proposed contracts concrete. [Shared offline contracts](../shared/engineering-contracts.md) and [Indian English conventions](../shared/indian-context.md) apply.

**Stage:** documentation baseline, 1 December 2026. Product implementation and acceptance are NOT RUN. MIT [licence](LICENSE). These are AI-assisted design documents; participant-authored submissions and programme approval remain separate.

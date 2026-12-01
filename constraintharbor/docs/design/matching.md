# All-different matching and declared strength

The baseline promises matching-based feasibility plus singleton propagation, not full generalized arc consistency. It detects three {1,2} variables as impossible even with no duplicate singleton.

```mermaid
flowchart TD
    N0["Build the current variable/value bipartite graph."] --> N1
    N1["Compute deterministic augmenting-path maximum matching."] --> N2
    N2["If no matching covers all variables, produce a Hall infeasibility reason."] --> N3
    N3["Additionally remove singleton-used values and rerun affected propagators to a fixed point."]
```

## Operation

1. Build the current variable/value bipartite graph.
2. Compute deterministic augmenting-path maximum matching.
3. If no matching covers all variables, produce a Hall infeasibility reason.
4. Additionally remove singleton-used values and rerun affected propagators to a fixed point.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| CH04 | For all-different, build the variable/value bipartite graph and detect absence of a full matching. A Hall conflict can prove infeasibility even when no two domains are singleton-equal. | CH-A03 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

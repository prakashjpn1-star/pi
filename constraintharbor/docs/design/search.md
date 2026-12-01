# Deterministic DFS branch bounds and status

The baseline returns one solution for satisfaction; objective optimisation explores until proof or limit. A wall timeout is separate from deterministic node budget. Budget zero returns LIMIT before entering root, even if a later propagation could prove infeasibility.

```mermaid
flowchart TD
    N0["Count a node on entry, including root; choose smallest remaining domain then variable ID."] --> N1
    N1["Try ascending values and propagate before descending."] --> N2
    N2["Maintain verified incumbent and a sign-aware optimistic objective bound; prune only sound non-improving branch"] --> N3
    N3["On node budget/cancel return LIMIT/CANCELLED with incumbent; report UNSAT/OPTIMAL only after proof completion."]
```

## Operation

1. Count a node on entry, including root; choose smallest remaining domain then variable ID.
2. Try ascending values and propagate before descending.
3. Maintain verified incumbent and a sign-aware optimistic objective bound; prune only sound non-improving branches.
4. On node budget/cancel return LIMIT/CANCELLED with incumbent; report UNSAT/OPTIMAL only after proof completion.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| CH05 | Search returns a satisfying assignment only after an independent full evaluation of every original constraint. A verification failure is an engine error. | CH-A01 |
| CH06 | Branch-and-bound maintains an incumbent and a sound optimistic objective bound. Equal objective branches may be pruned only if the output contract does not promise enumeration of all optima. | CH-A01, CH-A04 |
| CH07 | Cancellation and node limits preserve the strongest proven result. Report LIMIT with an incumbent when search is incomplete; UNSAT is forbidden after an incomplete search. | CH-A04 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

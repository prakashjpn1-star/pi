# Logical rewrites cardinalities and join order

For WHERE right.value > 7 after a left join, pushing only into the right scan and dropping the post-filter is invalid. A conservative optimiser leaves unsafe rules unapplied.

```mermaid
flowchart TD
    N0["Build an unoptimised correct plan and retain its nodes for comparison."] --> N1
    N1["Push safe predicates, prune projections and enumerate inner-join orders up to four tables."] --> N2
    N2["Treat left joins as semantic barriers unless the full post-join effect is preserved/proved."] --> N3
    N3["Record each rule, estimates and chosen physical cost with deterministic statistics."]
```

## Operation

1. Build an unoptimised correct plan and retain its nodes for comparison.
2. Push safe predicates, prune projections and enumerate inner-join orders up to four tables.
3. Treat left joins as semantic barriers unless the full post-join effect is preserved/proved.
4. Record each rule, estimates and chosen physical cost with deterministic statistics.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PQ02 | Produce a correct unoptimized plan as a baseline. Rewrites include predicate pushdown, projection pruning and inner-join reordering. | PQ-A01, PQ-A03 |
| PQ03 | Do not push a predicate across a left join if that changes NULL-extension behavior. Every rewrite records its rule and before/after plan nodes. | PQ-A02, PQ-A03 |
| PQ04 | Estimate table sizes and distinct counts using deterministic catalog statistics. Enumerate inner-join orders for up to four relations; explain estimated cost and selected algorithm. | PQ-A03 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

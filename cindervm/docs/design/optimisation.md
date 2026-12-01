# Trap-aware propagation folding CSE and DCE

An unused division by zero still traps, and a branch-local overflow cannot be hoisted. A folded known trap remains at its source evaluation point rather than becoming unrelated compile rejection.

```mermaid
flowchart TD
    N0["Propagate constants and simplify genuinely unreachable branches."] --> N1
    N1["Keep possibly trapping arithmetic and output/call effects in source order."] --> N2
    N2["CSE only when both evaluation and trap semantics remain equivalent within a block."] --> N3
    N3["Run SSA verification after every pass that promises valid SSA."]
```

## Operation

1. Propagate constants and simplify genuinely unreachable branches.
2. Keep possibly trapping arithmetic and output/call effects in source order.
3. CSE only when both evaluation and trap semantics remain equivalent within a block.
4. Run SSA verification after every pass that promises valid SSA.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| CV05 | Optimize with constant propagation, constant branch folding, dead-code elimination and common subexpression elimination within a block. Preserve the order and presence of possible traps and output effects. | CV-A01, CV-A04 |
| CV06 | Do not erase an unused division that may trap or hoist a potentially trapping expression over a branch. Pure total expressions can be removed when their values are unused. | CV-A04 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

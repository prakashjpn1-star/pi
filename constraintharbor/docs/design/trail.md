# Reversible domains and propagation queue

Equality/table propagation removes unsupported values; linear <=/>=/= filtering uses sound extrema with sign-aware coefficients. A zero-support domain is a contradiction, not a silently removed variable.

```mermaid
flowchart TD
    N0["Queue affected constraints and propagate to a fixed point after each decision."] --> N1
    N1["Record each removal with decision level, constraint, variable and value."] --> N2
    N2["Trail every mutable domain/propagator/objective field before changing it."] --> N3
    N3["Restore precisely to the saved marker before entering a sibling branch."]
```

## Operation

1. Queue affected constraints and propagate to a fixed point after each decision.
2. Record each removal with decision level, constraint, variable and value.
3. Trail every mutable domain/propagator/objective field before changing it.
4. Restore precisely to the saved marker before entering a sibling branch.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| CH01 | Propagate to a fixed point after each assignment. Each domain removal records its variable, removed value, constraint ID and current decision level. | CH-A01, CH-A02 |
| CH02 | Use a reversible trail so backtracking restores domains, propagator state and objective bounds exactly. Sibling branches cannot inherit removals from an abandoned branch. | CH-A05 |
| CH03 | Equality and table constraints remove unsupported values. Linear constraints perform sound bounds filtering. Stronger filtering is allowed only with independent soundness checks. | CH-A02, CH-A03 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

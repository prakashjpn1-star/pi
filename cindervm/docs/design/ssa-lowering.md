# Critical-edge splitting and parallel-copy resolution

For a<-b,b<-a, save old a in tmp, assign a<-b then b<-tmp. Sequentially writing a before saving it is invalid. SSA no longer holds after destruction, so use a register/bytecode verifier rather than falsely claiming SSA verification still applies.

```mermaid
flowchart TD
    N0["Collect phi assignments per predecessor edge."] --> N1
    N1["Split critical edges so copies execute only on the selected edge."] --> N2
    N2["Emit copies whose destinations are not still-needed sources."] --> N3
    N3["Break cycles with a fresh temporary, then finish lowering to mutable registers."]
```

## Operation

1. Collect phi assignments per predecessor edge.
2. Split critical edges so copies execute only on the selected edge.
3. Emit copies whose destinations are not still-needed sources.
4. Break cycles with a fresh temporary, then finish lowering to mutable registers.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| CV07 | Lower phi nodes through edge copies. Split critical edges and resolve parallel-copy cycles with temporary registers. A sequential copy implementation that overwrites a needed source is invalid. | CV-A03 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

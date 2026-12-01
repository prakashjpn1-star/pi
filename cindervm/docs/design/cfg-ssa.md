# Control flow dominance and SSA verification

Loop-carried values and critical edges are real fixtures. Phi uses are checked on incoming edges, not as ordinary uses in the successor block. Duplicate edges need explicit edge identity.

```mermaid
flowchart TD
    N0["Build explicit terminators and predecessor edges after consistent type checking."] --> N1
    N1["Compute dominators/dominance frontier and insert required phi nodes."] --> N2
    N2["Rename with dominator-tree stacks, assigning each SSA value one definition."] --> N3
    N3["Verify definition dominance, operand types and exact predecessor-edge phi coverage."]
```

## Operation

1. Build explicit terminators and predecessor edges after consistent type checking.
2. Compute dominators/dominance frontier and insert required phi nodes.
3. Rename with dominator-tree stacks, assigning each SSA value one definition.
4. Verify definition dominance, operand types and exact predecessor-edge phi coverage.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| CV03 | Build control-flow graphs with explicit terminators and predecessor lists. Remove unreachable blocks only after type-checking rules have been applied consistently. | CV-A03 |
| CV04 | Compute dominance, insert phi nodes and rename variables into SSA. A verifier checks dominance of every use, unique definitions and complete phi edge coverage. | CV-A03 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

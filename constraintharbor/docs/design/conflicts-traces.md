# Irreducible conflict reduction and bounded traces

Irreducible means removing any remaining constraint makes the set satisfiable; it does not mean minimum cardinality. Trace truncation is declared and affects storage only, never the actual search/proof.

```mermaid
flowchart TD
    N0["Start only with an UNSAT-proven original model."] --> N1
    N1["Try removing constraints in stable order and completely solve each reduced candidate."] --> N2
    N2["Retain a deletion only when the reduced set remains proven UNSAT."] --> N3
    N3["If any reduction check hits its budget return PARTIAL_CONFLICT, while preserving the original UNSAT proof."]
```

## Operation

1. Start only with an UNSAT-proven original model.
2. Try removing constraints in stable order and completely solve each reduced candidate.
3. Retain a deletion only when the reduced set remains proven UNSAT.
4. If any reduction check hits its budget return PARTIAL_CONFLICT, while preserving the original UNSAT proof.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| CH08 | For an UNSAT model, offer a deletion-based irreducible conflict subset. Each constraint removal is checked by a complete solve. If conflict reduction hits its own limit, return PARTIAL_CONFLICT without claiming irreducibility. | CH-A06 |
| CH10 | Persist bounded explanation traces and complete result manifests. Trace truncation must be declared and cannot truncate the actual search or change its outcome. | CH-A07 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

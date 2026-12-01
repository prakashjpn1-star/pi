# BM25 explanations and bounded exact top-k

No approximate/pruned scorer is silently substituted. An admissible bound is required before adding pruning. Empty corpus returns no hits; all-zero-length average contributes no term score.

```mermaid
flowchart TD
    N0["Score each distinct positive term using pinned N, df, tf and live document length."] --> N1
    N1["Use k1=1.2, b=0.75 and the declared natural-log idf."] --> N2
    N2["Maintain bounded top-k with descending score/ascending doc_id semantics."] --> N3
    N3["Return per-term contributions and phrase positions; compare IDs with full scoring/sorting."]
```

## Operation

1. Score each distinct positive term using pinned N, df, tf and live document length.
2. Use k1=1.2, b=0.75 and the declared natural-log idf.
3. Maintain bounded top-k with descending score/ascending doc_id semantics.
4. Return per-term contributions and phrase positions; compare IDs with full scoring/sorting.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| LS06 | Implement bounded top-k selection and compare it against full scoring/sorting. Any pruning optimization must have an admissible upper bound and separate equivalence checks. | LS-A02 |
| LS09 | Explain every hit using matching terms, tf, df, document length, generation statistics, score contributions and phrase positions. | LS-A01, LS-A02 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

# Boolean precedence phrases and negative terms

A single occurrence cannot match "red red". A phrase constrains the Boolean result but adds no score bonus; odd-NOT terms do not contribute scores.

```mermaid
flowchart TD
    N0["Parse unary NOT, parentheses, implicit/explicit AND and lower-precedence OR."] --> N1
    N1["Complement against all live IDs in the pinned generation."] --> N2
    N2["Require a term under an even number of NOT operators and collect distinct positive scoring terms."] --> N3
    N3["Join phrase positions with exact adjacent offsets, including repeated terms."]
```

## Operation

1. Parse unary NOT, parentheses, implicit/explicit AND and lower-precedence OR.
2. Complement against all live IDs in the pinned generation.
3. Require a term under an even number of NOT operators and collect distinct positive scoring terms.
4. Join phrase positions with exact adjacent offsets, including repeated terms.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| LS04 | Evaluate phrase adjacency using positions. Repeated terms such as "red red" require two consecutive occurrences; matching a single position twice is invalid. | LS-A01, LS-A03 |
| LS05 | Evaluate Boolean precedence exactly and report a query error span for malformed syntax. NOT complements against all live document IDs in the pinned generation. Require at least one term under an even number of NOT operators; only such positive terms contribute scores. | LS-A01, LS-A03 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

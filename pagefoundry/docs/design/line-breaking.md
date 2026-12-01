# Optimal line breaks and source-range accounting

An unbreakable token wider than the box returns UNBREAKABLE_TEXT. Widows/orphans and keep constraints apply during pagination; if an indivisible group cannot fit an empty page return BLOCK_TOO_LARGE.

```mermaid
flowchart TD
    N0["Enumerate legal space breaks and exact integer advances, preserving repeated spaces."] --> N1
    N1["Minimise squared unused width with zero final-line penalty using dynamic programming."] --> N2
    N2["Resolve equal costs by earlier break sequence."] --> N3
    N3["Include consumed break spaces in coverage while not painting trailing breaking space."]
```

## Operation

1. Enumerate legal space breaks and exact integer advances, preserving repeated spaces.
2. Minimise squared unused width with zero final-line penalty using dynamic programming.
3. Resolve equal costs by earlier break sequence.
4. Include consumed break spaces in coverage while not painting trailing breaking space.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PF03 | Break paragraphs using the specified cost function. Support minimum widow and orphan line counts, keep-with-next and keep-together. If a required indivisible group exceeds an empty page, return BLOCK_TOO_LARGE. | PF-A01, PF-A02 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

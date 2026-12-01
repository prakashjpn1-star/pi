# Footnote reservation keeps and monotonic page progress

A note plus indivisible callout block that cannot fit an otherwise empty page returns FOOTNOTE_TOO_LARGE. Keep chains and backtracking must not create empty-page loops or duplicate note allocations.

```mermaid
flowchart TD
    N0["Tentatively place main fragments and their callouts."] --> N1
    N1["Reserve complete nonsplitting notes on the same page in callout order."] --> N2
    N2["On overflow remove the affected main fragment/callout and release its note reservation before retry."] --> N3
    N3["Consume at least one legal fragment per page or return the specific oversize failure."]
```

## Operation

1. Tentatively place main fragments and their callouts.
2. Reserve complete nonsplitting notes on the same page in callout order.
3. On overflow remove the affected main fragment/callout and release its note reservation before retry.
4. Consume at least one legal fragment per page or return the specific oversize failure.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PF03 | Break paragraphs using the specified cost function. Support minimum widow and orphan line counts, keep-with-next and keep-together. If a required indivisible group exceeds an empty page, return BLOCK_TOO_LARGE. | PF-A01, PF-A02 |
| PF06 | Tentatively place main text and callouts, reserve the corresponding footnote area, then backtrack overflowing lines and their callouts. Footnotes follow callout order. A removed callout releases its note allocation before retrying. | PF-A03 |
| PF07 | Require monotonic progress when forming each page: consume at least one legal content fragment or return a specific oversize error. Prevent loops caused by keeps or footnote backtracking. | PF-A03 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

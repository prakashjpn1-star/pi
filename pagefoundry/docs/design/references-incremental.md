# Fixed-width references incremental reuse and publication

A conservative full relayout is the baseline. Prefix reuse requires source/style/metrics and continuation-state agreement; a local edit can move later footnotes/references even when earlier text is unchanged.

```mermaid
flowchart TD
    N0["Reserve a four-digit-width box before line breaking."] --> N1
    N1["Resolve page numbers after pagination without changing widths and reject >9,999 pages."] --> N2
    N2["Reuse only provably unaffected prefix pages; compare incremental output byte-for-byte with full relayout."] --> N3
    N3["Publish one complete page-set generation and retain previous selection on cancellation."]
```

## Operation

1. Reserve a four-digit-width box before line breaking.
2. Resolve page numbers after pagination without changing widths and reject >9,999 pages.
3. Reuse only provably unaffected prefix pages; compare incremental output byte-for-byte with full relayout.
4. Publish one complete page-set generation and retain previous selection on cancellation.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PF08 | Resolve page references after pagination using the reserved fixed-width boxes. Resolution cannot change line widths or trigger another pagination pass. | PF-A04, PF-A06 |
| PF09 | Support incremental relayout by reusing pages before the earliest affected block. Reused pages must match a complete fresh layout byte for byte. A conservative full relayout is the correctness baseline. | PF-A06 |
| PF10 | Publish page sets atomically. If layout is cancelled or validation fails, the previously selected complete document remains available. | PF-A07 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

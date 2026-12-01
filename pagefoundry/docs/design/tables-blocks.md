# Block spacing table fragments and repeated headers

Use a documented row line grid based on the maximum cell line height so fragment cuts align; finished cells continue empty while remaining cells advance. Repeated headers are labelled duplicates excluded from main-flow coverage.

```mermaid
flowchart TD
    N0["Add before/after spacing rather than silently collapsing it."] --> N1
    N1["Lay table cell lines against fixed declared column widths."] --> N2
    N2["Split rows only at shared legal line-grid fragment boundaries and repeat headers."] --> N3
    N3["Reject an empty-page header plus minimum row fragment that cannot fit."]
```

## Operation

1. Add before/after spacing rather than silently collapsing it.
2. Lay table cell lines against fixed declared column widths.
3. Split rows only at shared legal line-grid fragment boundaries and repeat headers.
4. Reject an empty-page header plus minimum row fragment that cannot fit.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PF04 | Place blocks within page content bounds with explicit before/after spacing. Document whether adjacent spacing collapses; baseline spacing adds both values. | PF-A04 |
| PF05 | Allocate table rows and repeated headers deterministically. A header plus the minimum legal row fragment must fit on an empty page or fail with TABLE_FRAGMENT_TOO_LARGE. | PF-A02, PF-A04 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

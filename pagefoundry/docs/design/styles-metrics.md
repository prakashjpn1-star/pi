# Document styles exact units and glyph metrics

No merged cells/nested tables or arbitrary HTML/CSS is accepted. The proposed initial glyph set is fixed-advance and versioned; actual vector outlines remain a runtime deliverable, not assumed to exist in this documentation baseline.

```mermaid
flowchart TD
    N0["Validate stable IDs, acyclic style inheritance, references and declared geometry."] --> N1
    N1["Resolve styles deterministically using integer 1/100-point units."] --> N2
    N2["Measure each ASCII glyph with the bundled original advance/path set."] --> N3
    N3["Use the exact same advances in layout JSON and SVG, independent of host fonts."]
```

## Operation

1. Validate stable IDs, acyclic style inheritance, references and declared geometry.
2. Resolve styles deterministically using integer 1/100-point units.
3. Measure each ASCII glyph with the bundled original advance/path set.
4. Use the exact same advances in layout JSON and SVG, independent of host fonts.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| PF01 | Validate block IDs, style inheritance, figure dimensions, references and table spans before layout. The baseline permits no merged cells; reject them explicitly. | PF-A02 |
| PF02 | Measure every glyph from bundled metrics. The layout JSON and SVG must use the same advances; host font availability cannot change pagination. | PF-A04, PF-A05 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.

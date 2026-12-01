# Fictional worked examples

These examples use fictional Indian settings or exact source fixtures. They are hand-derived inputs/expected semantics, not executed results or fabricated checksums.

| Example | Schema | Meaning |
| --- | --- | --- |
| [plot-overlap.json](plot-overlap.json) | [overlay](../schemas/overlay.schema.json) | Pure fictional Cartesian coordinates, not actual land records. |
| [area-identities.json](area-identities.json) | [area-oracle](../schemas/area-oracle.schema.json) | Hand-derived exact areas. |
| [intersection-triangles.json](intersection-triangles.json) | [exact-output](../schemas/exact-output.schema.json) | Two CCW triangles cover the unit square. This is an expected fixture, not runtime output. |
| [point-touch.json](point-touch.json) | [overlay](../schemas/overlay.schema.json) | Regularised intersection is empty; an isolated touching point is not an area polygon. |

The runtime must enforce the [format contracts](../formats/README.md), independently verify results and preserve actual failures. Large generators, engine source and benchmark/checker reports remain implementation deliverables. Indian English does not change the engine’s declared character set, numeric rules or proof obligations.

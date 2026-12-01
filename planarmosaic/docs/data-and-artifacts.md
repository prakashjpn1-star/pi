# Data artifacts and lifecycle

Version 1 input contains coordinate_system="cartesian", operands A and B, operation and polygon arrays. Original coordinates are signed integers in [-1000000,1000000]. Exact intersections are reduced rationals with a positive denominator, serialized as decimal numerator and denominator strings. Adjacent duplicate vertices are removed; a repeated closing vertex is accepted and removed. Reject non-adjacent duplicates and self-intersections. Collinear intermediate vertices may be normalized without changing the region.

Outer rings are normalized counterclockwise and holes clockwise. Boolean operations use regularized area semantics: isolated points and line-only intersections do not become area polygons. Two components touching at one point may be represented as separate polygons; a self-touching ring is forbidden. Coincident edges are split at all endpoints, coalesced geometrically and labeled with source ownership and direction.

The arrangement has vertices, directed half-edges, twins and face boundary cycles. The output manifest records input digest, operation, rational polygons, triangles, exact signed areas and topology statistics. Triangles have positive orientation and rational vertices. The sum of triangle areas must equal the selected region's exact area. Proposed CLI contracts are planarmosaic validate, overlay, triangulate, verify and export-svg.

```mermaid
erDiagram
    INPUT_OPERAND ||--o{ RING : contains
    RING ||--o{ SOURCE_EDGE : directs
    ARRANGEMENT_VERTEX ||--o{ HALF_EDGE : originates
    HALF_EDGE }o--|| FACE : bounds
    SELECTED_REGION ||--o{ OUTPUT_RING : reconstructs
    OUTPUT_RING ||--o{ TRIANGLE : covers
```

Formats and [JSON Schemas](../schemas/README.md) define proposed structures. Metadata is canonical UTF-8 JSON; wide integers/rationals use decimal strings. Validation checks identity, version, references and semantic bounds before selection.

## Publication and retained state

Construct candidate files in a controlled staging directory, complete and verify manifest hashes/lengths, flush data and directory metadata where supported, then atomically select one complete generation. Readers pin selected immutable artifacts. Failed/cancelled jobs preserve the previous selection and expose their actual status.

Pin-aware cleanup follows selected manifests and active runs. Reports and counterexamples are separate from regenerable templates. A checksum proves byte identity, not semantic correctness or universal hardware durability.

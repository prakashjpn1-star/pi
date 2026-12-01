# Requirement traceability

| Requirement | Behaviour | Design | Checks |
| --- | --- | --- | --- |
| PM01 | Compute orientation, on-segment and segment intersection using exact arithmetic. Collinear overlap returns an interval, not an arbitrary single intersection point. | [Input rings exact predicates and rational limits](design/predicates.md) | PM-A01, PM-A06 |
| PM02 | Split all segments at intersections and overlap endpoints. Assign deterministic vertex IDs by exact coordinate order, independent of input ring order. | [Splitting coincident edges and half-edge topology](design/arrangement.md) | PM-A01, PM-A02 |
| PM03 | Build a consistent half-edge arrangement with twin and next relations. At each vertex, sort directions using exact orientation and half-plane rules rather than floating-point angles. | [Splitting coincident edges and half-edge topology](design/arrangement.md) | PM-A05 |
| PM04 | Classify area faces against both operands using a defined even-odd point-in-region rule. Points on a boundary must be handled explicitly instead of nudged by a floating epsilon. | [Face membership and Boolean boundary extraction](design/classification.md) | PM-A01, PM-A02 |
| PM05 | Select faces for all four Boolean operations and cancel shared internal edges. Reconstruct outer rings and holes with correct containment and orientation. | [Face membership and Boolean boundary extraction](design/classification.md) | PM-A02, PM-A03 |
| PM06 | Triangulate each selected component, including holes, using exact visibility and orientation predicates. Any added bridge must stay within the component and cannot cross another boundary. | [Hole-aware triangulation and independent coverage](design/triangulation.md) | PM-A01, PM-A05 |
| PM07 | Verify that every triangle lies in the selected region, triangle interiors are disjoint, and their union has the same boundaries and exact area. Area equality alone is insufficient. | [Hole-aware triangulation and independent coverage](design/triangulation.md) | PM-A05 |
| PM08 | Canonicalize output by ring orientation, least coordinate rotation and component ordering. Equivalent reordered inputs produce byte-identical canonical geometry. | [Canonical geometry SVG and interruption recovery](design/canonical-export.md) | PM-A04 |
| PM09 | Enforce limits for segments, intersection points and rational bit length before uncontrolled growth. Return GEOMETRY_LIMIT without selecting a partial result. | [Canonical geometry SVG and interruption recovery](design/canonical-export.md) | PM-A06 |
| PM10 | Preserve exact data in artifact exports. SVG uses a documented decimal display approximation and must never be treated as the exact stored geometry. | [Canonical geometry SVG and interruption recovery](design/canonical-export.md) | PM-A07 |

All acceptance items are retained in the [execution report](acceptance-report.md). Shared offline/version/artifact/limit/evidence clauses are mandatory in addition to these project IDs; their source is [archived](../../docs/source/requirements-extract.md). Coverage is a plan, not a pass.

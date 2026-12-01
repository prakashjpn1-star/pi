# Product and software requirements

Overlay two fictional site-plan polygon sets and inspect exact intersections, faces, holes and triangles. PlanarMosaic keeps rational geometry authoritative; the SVG is only a readable approximation.

## Outcome and scope

Build a two-dimensional polygon geometry engine that computes union, intersection, difference and exclusive-or, then triangulates the resulting regions. A user draws or imports fictional shapes, inspects their arrangement and verifies area and topology. The central challenge is handling intersections, holes and touching boundaries without numerical guesses.

This follows the mathematical ambition of ImpulseAtlas while tackling static computational geometry. The full workflow validates two polygon sets, constructs their arrangement, selects a Boolean region, reconstructs boundaries, triangulates it and exports a checked artifact.

Implement exact predicates, segment intersection, an arrangement builder, a half-edge graph, region classification, boundary reconstruction, hole-aware triangulation, topology validation and an SVG workbench. Use exact rational coordinates throughout core geometry. A pairwise segment intersection algorithm is an acceptable baseline; optimization follows correctness.

Inputs are valid multipolygons with straight edges. Each ring is simple, has nonzero area and at least three distinct vertices. Holes are strictly inside their outer ring, and rings within one input may not touch or cross. Components within an input are disjoint. Boundaries from the two different operands may cross, overlap or touch. Exclude curves, arbitrary self-intersecting input rings, 3D geometry and a general CAD constraint system.

## Functional requirements

| ID | Required behaviour |
| --- | --- |
| PM01 | Compute orientation, on-segment and segment intersection using exact arithmetic. Collinear overlap returns an interval, not an arbitrary single intersection point. |
| PM02 | Split all segments at intersections and overlap endpoints. Assign deterministic vertex IDs by exact coordinate order, independent of input ring order. |
| PM03 | Build a consistent half-edge arrangement with twin and next relations. At each vertex, sort directions using exact orientation and half-plane rules rather than floating-point angles. |
| PM04 | Classify area faces against both operands using a defined even-odd point-in-region rule. Points on a boundary must be handled explicitly instead of nudged by a floating epsilon. |
| PM05 | Select faces for all four Boolean operations and cancel shared internal edges. Reconstruct outer rings and holes with correct containment and orientation. |
| PM06 | Triangulate each selected component, including holes, using exact visibility and orientation predicates. Any added bridge must stay within the component and cannot cross another boundary. |
| PM07 | Verify that every triangle lies in the selected region, triangle interiors are disjoint, and their union has the same boundaries and exact area. Area equality alone is insufficient. |
| PM08 | Canonicalize output by ring orientation, least coordinate rotation and component ordering. Equivalent reordered inputs produce byte-identical canonical geometry. |
| PM09 | Enforce limits for segments, intersection points and rational bit length before uncontrolled growth. Return GEOMETRY_LIMIT without selecting a partial result. |
| PM10 | Preserve exact data in artifact exports. SVG uses a documented decimal display approximation and must never be treated as the exact stored geometry. |

## Quality and workload

Target Boolean overlay plus triangulation in under 30 seconds for 400 total source edges and at most 20,000 split edges. Limit rational numerators and denominators to 4,096 bits and report peak growth. Small interactive examples of at most 40 source edges should finish within two seconds.

Milestones are input normalization and exact predicates; intersections and splitting; arrangement topology; Boolean classification; boundary reconstruction; hole-aware triangulation and independent verification; SVG inspection and evidence. The first slice validates rings and reports exact intersections. Completion requires topology and coverage checks, rather than attractive output alone.

The [shared contracts](../../shared/engineering-contracts.md) add offline operation, bounded resources, artifact versioning and honest evidence. Numbers above are proposed pass bars, not measured results.

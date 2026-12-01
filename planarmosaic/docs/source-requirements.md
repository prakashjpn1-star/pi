# PlanarMosaic original requirements

## Purpose and end state

Build a two-dimensional polygon geometry engine that computes union, intersection, difference and exclusive-or, then triangulates the resulting regions. A user draws or imports fictional shapes, inspects their arrangement and verifies area and topology. The central challenge is handling intersections, holes and touching boundaries without numerical guesses.

This follows the mathematical ambition of ImpulseAtlas while tackling static computational geometry. The full workflow validates two polygon sets, constructs their arrangement, selects a Boolean region, reconstructs boundaries, triangulates it and exports a checked artifact.

## Scope and components

Implement exact predicates, segment intersection, an arrangement builder, a half-edge graph, region classification, boundary reconstruction, hole-aware triangulation, topology validation and an SVG workbench. Use exact rational coordinates throughout core geometry. A pairwise segment intersection algorithm is an acceptable baseline; optimization follows correctness.

Inputs are valid multipolygons with straight edges. Each ring is simple, has nonzero area and at least three distinct vertices. Holes are strictly inside their outer ring, and rings within one input may not touch or cross. Components within an input are disjoint. Boundaries from the two different operands may cross, overlap or touch. Exclude curves, arbitrary self-intersecting input rings, 3D geometry and a general CAD constraint system.

## Geometry and artifact contracts

Version 1 input contains coordinate_system="cartesian", operands A and B, operation and polygon arrays. Original coordinates are signed integers in [-1000000,1000000]. Exact intersections are reduced rationals with a positive denominator, serialized as decimal numerator and denominator strings. Adjacent duplicate vertices are removed; a repeated closing vertex is accepted and removed. Reject non-adjacent duplicates and self-intersections. Collinear intermediate vertices may be normalized without changing the region.

Outer rings are normalized counterclockwise and holes clockwise. Boolean operations use regularized area semantics: isolated points and line-only intersections do not become area polygons. Two components touching at one point may be represented as separate polygons; a self-touching ring is forbidden. Coincident edges are split at all endpoints, coalesced geometrically and labeled with source ownership and direction.

The arrangement has vertices, directed half-edges, twins and face boundary cycles. The output manifest records input digest, operation, rational polygons, triangles, exact signed areas and topology statistics. Triangles have positive orientation and rational vertices. The sum of triangle areas must equal the selected region's exact area. Proposed CLI contracts are planarmosaic validate, overlay, triangulate, verify and export-svg.

## Small reference example

A is the square with opposite corners (0,0) and (2,2). B is the square with opposite corners (1,1) and (3,3). Their intersection area is exactly 1, union area 7, A minus B area 3 and exclusive-or area 6. The triangulated area must match each result exactly, with no overlapping triangle interiors. Moving B to start at (2,2) makes the regularized intersection empty.

## Functional requirements

PM01 Compute orientation, on-segment and segment intersection using exact arithmetic. Collinear overlap returns an interval, not an arbitrary single intersection point.

PM02 Split all segments at intersections and overlap endpoints. Assign deterministic vertex IDs by exact coordinate order, independent of input ring order.

PM03 Build a consistent half-edge arrangement with twin and next relations. At each vertex, sort directions using exact orientation and half-plane rules rather than floating-point angles.

PM04 Classify area faces against both operands using a defined even-odd point-in-region rule. Points on a boundary must be handled explicitly instead of nudged by a floating epsilon.

PM05 Select faces for all four Boolean operations and cancel shared internal edges. Reconstruct outer rings and holes with correct containment and orientation.

PM06 Triangulate each selected component, including holes, using exact visibility and orientation predicates. Any added bridge must stay within the component and cannot cross another boundary.

PM07 Verify that every triangle lies in the selected region, triangle interiors are disjoint, and their union has the same boundaries and exact area. Area equality alone is insufficient.

PM08 Canonicalize output by ring orientation, least coordinate rotation and component ordering. Equivalent reordered inputs produce byte-identical canonical geometry.

PM09 Enforce limits for segments, intersection points and rational bit length before uncontrolled growth. Return GEOMETRY_LIMIT without selecting a partial result.

PM10 Preserve exact data in artifact exports. SVG uses a documented decimal display approximation and must never be treated as the exact stored geometry.

## Workbench and operator flow

Show operands, split edges, selected faces and final triangles as separate layers. Selecting an edge reveals exact endpoint fractions and source provenance. Invalid rings show the offending edge pair. The user can toggle the four operations, zoom into shared boundaries and compare exact area with the displayed approximation.

## Acceptance and failure checks

PM-A01 Check hand-derived rectangles, containment, disjoint polygons, holes, edge overlap, endpoint touch, T junctions and intersections with non-integer coordinates.

PM-A02 For 500 seeded axis-aligned integer rectangle-set pairs, compare area and coverage against an independent exact cell-decomposition oracle. Include holes produced by the operations.

PM-A03 Verify A union B equals B union A, A intersection B equals B intersection A, A difference A is empty and area(union)+area(intersection)=area(A)+area(B).

PM-A04 Repeat operations after reversing ring direction, rotating starting vertices and permuting components. Canonical output must remain identical.

PM-A05 Validate half-edge twins, closed cycles, containment and full triangle coverage for every accepted fixture. Use independent exact edge-crossing and interior-overlap checks.

PM-A06 Feed bow ties, crossing holes, enormous intersection counts and rational growth limits. Failure leaves no selected partial artifact and names the violated rule.

PM-A07 Terminate during triangulation or export publication. Reopening shows a complete previous result or an interrupted job.

## Resource targets and milestones

Target Boolean overlay plus triangulation in under 30 seconds for 400 total source edges and at most 20,000 split edges. Limit rational numerators and denominators to 4,096 bits and report peak growth. Small interactive examples of at most 40 source edges should finish within two seconds.

Milestones are input normalization and exact predicates; intersections and splitting; arrangement topology; Boolean classification; boundary reconstruction; hole-aware triangulation and independent verification; SVG inspection and evidence. The first slice validates rings and reports exact intersections. Completion requires topology and coverage checks, rather than attractive output alone.

The [shared original clauses](../../docs/source/requirements-extract.md) apply as well.

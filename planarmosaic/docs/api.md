# CLI and loopback API contract

Version 1 input contains coordinate_system="cartesian", operands A and B, operation and polygon arrays. Original coordinates are signed integers in [-1000000,1000000]. Exact intersections are reduced rationals with a positive denominator, serialized as decimal numerator and denominator strings. Adjacent duplicate vertices are removed; a repeated closing vertex is accepted and removed. Reject non-adjacent duplicates and self-intersections. Collinear intermediate vertices may be normalized without changing the region.

Outer rings are normalized counterclockwise and holes clockwise. Boolean operations use regularized area semantics: isolated points and line-only intersections do not become area polygons. Two components touching at one point may be represented as separate polygons; a self-touching ring is forbidden. Coincident edges are split at all endpoints, coalesced geometrically and labeled with source ownership and direction.

The arrangement has vertices, directed half-edges, twins and face boundary cycles. The output manifest records input digest, operation, rational polygons, triangles, exact signed areas and topology statistics. Triangles have positive orientation and rational vertices. The sum of triangle areas must equal the selected region's exact area. Proposed CLI contracts are planarmosaic validate, overlay, triangulate, verify and export-svg.

## Proposed HTTP interface

| Route | Behaviour |
| --- | --- |
| POST /v1/inputs | Validate and import one bounded immutable input revision. |
| POST /v1/runs | Start one engine operation with input revision, config and stable request key. |
| GET /v1/runs/{id} | Return status, accepted input/config identity and bounded progress. |
| POST /v1/runs/{id}/cancel | Request cancellation at a documented safe boundary. |
| GET /v1/results/{id} | Read only selected complete result or typed incomplete outcome. |
| GET /v1/reports/{id} | Inspect retained checker/benchmark evidence. |
| GET /api/health and /api/ready | Separate process response from input/store/config readiness. |

The CLI commands above and HTTP routes call the same application services. Input/selected result IDs are immutable. Scoped request keys deduplicate control intent only; they do not replace algorithm-specific source/revision identities. Run snapshots expose a revision; stale controls return conflict.

Malformed JSON is 400, invalid structure/semantics 422, absent target 404, stale identity/version 409, excess bytes 413, unavailable/bounded admission 503. Domain outcomes are COMPLETE, INVALID_TOPOLOGY, RESOURCE_LIMIT and CANCELLED. Preserve these distinctions in the result payload; the run controller must not infer a domain proof or successful result from process exit alone. Errors include code/message/correlation ID and field/span. Inspection defaults to 50 and at most 200 items; large results use artifacts rather than truncated successful pages.

All paths resolve through a controlled local registry. Browser roles/Origin checks and worker limits are enforced on the backend, not only by disabled controls.

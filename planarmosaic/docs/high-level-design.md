# High-level design

Overlay two fictional site-plan polygon sets and inspect exact intersections, faces, holes and triangles. PlanarMosaic keeps rational geometry authoritative; the SVG is only a readable approximation.

```mermaid
flowchart LR
    Rings --> Validate["Exact ring normalization"] --> Split["Intersections and overlaps"] --> DCEL["Half-edge arrangement"] --> Select["Boolean face classification"] --> Boundary["Outer and hole cycles"] --> Triangulate["Exact triangulation and coverage checks"]
```

Core predicates and coordinates are exact rationals, with regularised area semantics. Isolated points or line-only overlaps are not area polygons, and area equality alone does not prove triangulation coverage.

The browser and CLI share an application service layer. A lightweight local controller validates immutable input identity, admits one heavy job and launches at most two workers. It never supplies the algorithmic answer. A result is selected only when complete and verified; cancellation and limits remain explicit outcomes.

## Responsibilities

| Component | Owns |
| --- | --- |
| [Input rings exact predicates and rational limits](design/predicates.md) | Normalize repeated closing/adjacent vertices and winding without changing the region. |
| [Splitting coincident edges and half-edge topology](design/arrangement.md) | Split every source segment at proper intersections and overlap endpoints. |
| [Face membership and Boolean boundary extraction](design/classification.md) | Find certified interior rational samples for bounded face regions without floating nudges. |
| [Hole-aware triangulation and independent coverage](design/triangulation.md) | Choose exact visible hole bridges that remain within the selected component. |
| [Canonical geometry SVG and interruption recovery](design/canonical-export.md) | Normalize ring orientation, lexicographically least exact vertex rotation and component order. |

## Example journey

Two fictional plot squares A=[0,2]x[0,2] and B=[1,3]x[1,3] have intersection 1, union 7, difference 3 and xor 6. If B starts at (2,2), regularised intersection is empty.

```mermaid
sequenceDiagram
    actor U as Workbench user
    participant A as Shared CLI and API layer
    participant W as Engine worker
    participant V as Independent checker
    participant S as Artifact selector
    U->>A: Validate a fixed input revision
    A->>W: Admit bounded run with configuration
    W->>W: Execute engine stages with cancellation checks
    W->>V: Candidate result and provenance
    V-->>W: Semantic verification or concrete discrepancy
    W->>S: Complete verified artifact manifest
    S-->>U: Selected result or explicit failure/limit
```

No network/cloud or private data dependency enters the required core.

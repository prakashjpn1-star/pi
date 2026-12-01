# PlanarMosaic

Overlay two fictional site-plan polygon sets and inspect exact intersections, faces, holes and triangles. PlanarMosaic keeps rational geometry authoritative; the SVG is only a readable approximation.

Core predicates and coordinates are exact rationals, with regularised area semantics. Isolated points or line-only overlaps are not area polygons, and area equality alone does not prove triangulation coverage.

```mermaid
flowchart LR
    Rings --> Validate["Exact ring normalization"] --> Split["Intersections and overlaps"] --> DCEL["Half-edge arrangement"] --> Select["Boolean face classification"] --> Boundary["Outer and hole cycles"] --> Triangulate["Exact triangulation and coverage checks"]
```

Start with [requirements](docs/requirements.md), [high-level design](docs/high-level-design.md), [low-level component index](docs/design/README.md) and [acceptance plan](docs/acceptance-plan.md).

[JSON Schemas](schemas/README.md), [examples](examples/README.md) and [format/protocol notes](formats/README.md) make the proposed contracts concrete. [Shared offline contracts](../shared/engineering-contracts.md) and [Indian English conventions](../shared/indian-context.md) apply.

**Stage:** documentation baseline, 1 December 2026. Product implementation and acceptance are NOT RUN. MIT [licence](LICENSE). These are AI-assisted design documents; participant-authored submissions and programme approval remain separate.

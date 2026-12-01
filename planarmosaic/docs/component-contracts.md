# Component hand-offs

These are implementation boundaries for PlanarMosaic. The controller, CLI and browser call the same headless services; none may bypass an engine invariant. Data passed between stages is immutable unless the owner below explicitly maintains reversible or simulated state.

| Component | Input | Output | Invariant |
| --- | --- | --- | --- |
| Input and predicate layer | integer multipolygon operands | canonical rings + exact orientation/intersection predicates | Within-operand crossing/touching is rejected; cross-operand contact is allowed. |
| Arrangement builder | ring segments + exact pair intersections | split rational edges + twin half-edges + face cycles | Coincident intervals split consistently; no epsilon or rounded topology. |
| Face classifier and Boolean selector | arrangement + operation + operand membership | selected regularised faces + boundary cycles | Certified rational interior points; remove isolated lines/points from area output. |
| Hole bridging and triangulator | valid selected components + hole cycles | positive rational triangles | Visibility exact; weakly simple bridge walk handled; verify coverage, containment and disjoint interiors. |
| Canonical exporter and verifier | exact rings/triangles + provenance | byte-stable JSON + approximate SVG | Winding/rotation/component order canonical; SVG coordinates never become geometry inputs. |

The [component designs](design/README.md) describe the algorithms and diagrams. The [schema catalogue](../schemas/README.md) defines transport structure; [format contracts](../formats/README.md) define cross-field and semantic checks that JSON Schema cannot prove. Every implementation change must keep [traceability](traceability.md) current.

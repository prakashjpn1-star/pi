# Architecture decisions

## ADR 1 Offline reference stack

Python 3.11+ standard library is the shared reference. Core modules use their own algorithms; json/hashlib/pathlib/heapq/fractions/sqlite3 may provide only the primitive roles explicitly permitted. Exact interpreter and available offline test tools require inventory before implementation. Plain HTML/CSS/JavaScript and optional original SVG provide the workbench.

## ADR 2 Algorithm and state boundary

Core predicates and coordinates are exact rationals, with regularised area semantics. Isolated points or line-only overlaps are not area polygons, and area equality alone does not prove triangulation coverage.

### Input rings exact predicates and rational limits

Original coordinates are integers ±1,000,000; intersections are reduced numerator/positive-denominator strings. No floating epsilon or SVG rounding may decide topology.

### Splitting coincident edges and half-edge topology

The pairwise intersection baseline is acceptable under 400-source-edge acceptance. Nonfinite growth, excessive split edges or invalid twin cycles fails before artifact selection.

### Face membership and Boolean boundary extraction

Multiple cycles can bound one face; the unbounded face and holes need explicit association. An adaptive rational probe is accepted only after an exact no-crossing/interior certificate; guessing a small epsilon is forbidden.

### Hole-aware triangulation and independent coverage

Hole bridges create a weakly simple walk with repeated bridge endpoints; plain simple-polygon ear clipping is insufficient without explicit degeneracy handling. Coverage verification includes holes and edges, not only summed area.

### Canonical geometry SVG and interruption recovery

Equivalent input permutations must produce byte-identical canonical geometry. The same is not automatically promised for arbitrary equivalent triangulations unless tie-breaking is specified and tested.

## ADR 3 Immutable artifacts and honest status

Canonical metadata, schema version, input digest, implementation version/config and seed identify each run. A temporary artifact is not a selected result. Flush complete files and directory metadata where supported, validate all manifest hashes, then atomically select; document process-crash versus hardware guarantees. Reports retain raw failures, limits and inconclusive checks.

## Open implementation gates

Pin configured count/byte limits, test exact parser/format compatibility and measure the supplied desktop. Original fixtures, checker code and actual performance remain implementation work. These gates cannot be replaced by a polished workbench or a rewritten proposal.

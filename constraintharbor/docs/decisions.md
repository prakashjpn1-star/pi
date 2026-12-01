# Architecture decisions

## ADR 1 Offline reference stack

Python 3.11+ standard library is the shared reference. Core modules use their own algorithms; json/hashlib/pathlib/heapq/fractions/sqlite3 may provide only the primitive roles explicitly permitted. Exact interpreter and available offline test tools require inventory before implementation. Plain HTML/CSS/JavaScript and optional original SVG provide the workbench.

## ADR 2 Algorithm and state boundary

SAT proves feasibility; UNSAT requires a complete proof of no assignment; OPTIMAL requires an incumbent plus proof no better result exists. LIMIT/CANCELLED never stand in for a proof.

### Finite domains objective and independent verifier

Verification does not run search. The objective is one exact integer linear expression, and only one optimum is required; the API does not promise enumeration of all optima.

### Reversible domains and propagation queue

Equality/table propagation removes unsupported values; linear <=/>=/= filtering uses sound extrema with sign-aware coefficients. A zero-support domain is a contradiction, not a silently removed variable.

### All-different matching and declared strength

The baseline promises matching-based feasibility plus singleton propagation, not full generalized arc consistency. It detects three {1,2} variables as impossible even with no duplicate singleton.

### Deterministic DFS branch bounds and status

The baseline returns one solution for satisfaction; objective optimisation explores until proof or limit. A wall timeout is separate from deterministic node budget. Budget zero returns LIMIT before entering root, even if a later propagation could prove infeasibility.

### Irreducible conflict reduction and bounded traces

Irreducible means removing any remaining constraint makes the set satisfiable; it does not mean minimum cardinality. Trace truncation is declared and affects storage only, never the actual search/proof.

## ADR 3 Immutable artifacts and honest status

Canonical metadata, schema version, input digest, implementation version/config and seed identify each run. A temporary artifact is not a selected result. Flush complete files and directory metadata where supported, validate all manifest hashes, then atomically select; document process-crash versus hardware guarantees. Reports retain raw failures, limits and inconclusive checks.

## Open implementation gates

Pin configured count/byte limits, test exact parser/format compatibility and measure the supplied desktop. Original fixtures, checker code and actual performance remain implementation work. These gates cannot be replaced by a polished workbench or a rewritten proposal.

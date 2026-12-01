# Data artifacts and lifecycle

A version 1 model contains model_id, variables, constraints and optional objective. A variable has a unique ID and a nonempty explicit set of signed 32-bit integers. A linear constraint has integer coefficients and a constant. Intermediate arithmetic uses exact integers. Reject duplicate IDs, unknown variables, an invalid table arity and values outside declared bounds.

The objective is a single integer linear expression to minimize or maximize. A result contains model_digest, solver_version, status, assignment if available, objective value, visited nodes, propagation counters and a trace digest. SAT proves feasibility only. UNSAT requires a completed search proving no assignment. OPTIMAL requires an incumbent and a completed proof that no better solution exists. LIMIT or CANCELLED may include an incumbent but must never imply optimality or infeasibility.

Search is deterministic using minimum remaining domain size, then variable ID, then ascending values. A node is counted when a search state is entered, including the root. A fixed node budget is the reproducible limit; a wall-clock limit is optional and separately reported. Proposed CLI contracts are constraintharbor validate, solve, verify, explain-conflict and inspect-trace.

```mermaid
erDiagram
    MODEL ||--o{ VARIABLE : declares
    MODEL ||--o{ CONSTRAINT : restricts
    SEARCH_NODE ||--o{ TRAIL_ENTRY : reverses
    RESULT ||--o| INCUMBENT : verifies
    UNSAT_RESULT ||--o| CONFLICT_SUBSET : reduces
    TRACE ||--o{ REMOVAL_REASON : explains
```

Formats and [JSON Schemas](../schemas/README.md) define proposed structures. Metadata is canonical UTF-8 JSON; wide integers/rationals use decimal strings. Validation checks identity, version, references and semantic bounds before selection.

## Publication and retained state

Construct candidate files in a controlled staging directory, complete and verify manifest hashes/lengths, flush data and directory metadata where supported, then atomically select one complete generation. Readers pin selected immutable artifacts. Failed/cancelled jobs preserve the previous selection and expose their actual status.

Pin-aware cleanup follows selected manifests and active runs. Reports and counterexamples are separate from regenerable templates. A checksum proves byte identity, not semantic correctness or universal hardware durability.

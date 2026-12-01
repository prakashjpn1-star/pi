# CLI and loopback API contract

A version 1 model contains model_id, variables, constraints and optional objective. A variable has a unique ID and a nonempty explicit set of signed 32-bit integers. A linear constraint has integer coefficients and a constant. Intermediate arithmetic uses exact integers. Reject duplicate IDs, unknown variables, an invalid table arity and values outside declared bounds.

The objective is a single integer linear expression to minimize or maximize. A result contains model_digest, solver_version, status, assignment if available, objective value, visited nodes, propagation counters and a trace digest. SAT proves feasibility only. UNSAT requires a completed search proving no assignment. OPTIMAL requires an incumbent and a completed proof that no better solution exists. LIMIT or CANCELLED may include an incumbent but must never imply optimality or infeasibility.

Search is deterministic using minimum remaining domain size, then variable ID, then ascending values. A node is counted when a search state is entered, including the root. A fixed node budget is the reproducible limit; a wall-clock limit is optional and separately reported. Proposed CLI contracts are constraintharbor validate, solve, verify, explain-conflict and inspect-trace.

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

Malformed JSON is 400, invalid structure/semantics 422, absent target 404, stale identity/version 409, excess bytes 413, unavailable/bounded admission 503. Domain outcomes are SAT, UNSAT, OPTIMAL, LIMIT and CANCELLED. Preserve these distinctions in the result payload; the run controller must not infer a domain proof or successful result from process exit alone. Errors include code/message/correlation ID and field/span. Inspection defaults to 50 and at most 200 items; large results use artifacts rather than truncated successful pages.

All paths resolve through a controlled local registry. Browser roles/Origin checks and worker limits are enforced on the backend, not only by disabled controls.

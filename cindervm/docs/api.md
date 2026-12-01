# CLI and loopback API contract

INTEGER is a signed 64-bit value. Addition, subtraction, multiplication and unary negation trap on overflow. Division truncates toward zero; division by zero and minimum-integer divided by -1 trap. Boolean operators short-circuit left to right. Operands and function arguments evaluate left to right. A variable must be definitely assigned on every path before use. Functions are checked for a return on every reachable exit; recursion is permitted within a configured call-depth limit.

The grammar uses braces for blocks, semicolons for statements, explicit variable declarations and == for equality. Strings are outside scope. Print accepts one integer or Boolean and writes a canonical line, with lowercase true/false. The observable result is ordered output, returned main value or a trap code and original source span. An internal instruction count is diagnostic, not a language result.

SSA must give each value one definition and associate phi inputs with predecessor edges. The bytecode format contains magic, version, typed functions, constants, instructions and a source map. Instructions are fixed decoded records with numeric indices; branch targets identify instruction boundaries. Imported bytecode must pass type, stack/register, branch and call-signature checks before execution. Proposed CLI contracts are cindervm check, interpret, compile, inspect-ir, verify-bytecode and run.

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

Malformed JSON is 400, invalid structure/semantics 422, absent target 404, stale identity/version 409, excess bytes 413, unavailable/bounded admission 503. Domain outcomes are RETURNED, LANGUAGE_TRAP, EXECUTION_LIMIT and CANCELLED. Preserve these distinctions in the result payload; the run controller must not infer a domain proof or successful result from process exit alone. Errors include code/message/correlation ID and field/span. Inspection defaults to 50 and at most 200 items; large results use artifacts rather than truncated successful pages.

All paths resolve through a controlled local registry. Browser roles/Origin checks and worker limits are enforced on the backend, not only by disabled controls.

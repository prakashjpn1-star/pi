# CLI and loopback API contract

The version 1 build document contains workspace_id, targets and actions. Each action has id, kind, ordered inputs, declared outputs, parameters, allowed_environment and dependency action IDs. Paths are relative to the workspace and normalized before validation. Reject absolute paths, path traversal, symlinks, duplicate output ownership and output paths that overlap input paths. Source files are read from an immutable build snapshot.

The action key hashes the engine contract version, action kind and implementation version, canonical parameters, ordered input path and content digests, selected environment values and the dependency output digests. Source modification time is never sufficient. A dynamic include is a real input; changing, removing or adding an included file changes the key or produces a missing-input error.

The run manifest contains run_id, graph_digest, snapshot_digest, requested targets, action keys, artifact digests, state and rebuild explanations. An artifact manifest lists normalized paths, lengths and SHA-256 digests. Proposed CLI contracts are forgeweave validate, plan, build, explain, verify and gc. Each command accepts JSON input or returns a JSON report through an explicit flag.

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

Malformed JSON is 400, invalid structure/semantics 422, absent target 404, stale identity/version 409, excess bytes 413, unavailable/bounded admission 503. Domain outcomes are BUILD_SUCCEEDED, BUILD_FAILED, CANCELLED and INTERRUPTED. Preserve these distinctions in the result payload; the run controller must not infer a domain proof or successful result from process exit alone. Errors include code/message/correlation ID and field/span. Inspection defaults to 50 and at most 200 items; large results use artifacts rather than truncated successful pages.

All paths resolve through a controlled local registry. Browser roles/Origin checks and worker limits are enforced on the backend, not only by disabled controls.

# CLI and loopback API contract

The dataset manifest declares schema_version, dataset_id, immutable revision and tables. Each table has a name, typed columns and rows. Types are signed 64-bit INTEGER, UTF-8 TEXT and NULL. JSON import uses decimal strings for integer cells. Reject unknown columns, duplicate aliases, invalid types and out-of-range values before selecting the dataset revision.

Expressions include typed literals, column references, integer addition and subtraction, comparisons, IS NULL, AND, OR and NOT. Arithmetic overflow returns INTEGER_OVERFLOW. NULL comparisons yield UNKNOWN; filters retain only TRUE. COUNT(*) counts rows, COUNT(column) excludes NULL, SUM/MIN/MAX ignore NULL and return NULL over an empty input. A global aggregate over no rows returns one row, including COUNT zero; grouping without rows returns no groups. GROUP BY treats NULL values as one group. A left join creates one NULL-extended right side when no match exists.

TEXT uses binary UTF-8 ordering. Explicit sort defaults to NULLS LAST ascending and NULLS FIRST descending; syntax also allows NULLS FIRST or LAST. Results have bag semantics unless ordered. Ties are resolved internally by deterministic source-row lineage, but this is not part of SQL equality. Compare unordered results as multisets, including duplicate counts. Non-aggregate projected columns must appear in GROUP BY. No implicit numeric/text conversion is allowed.

Proposed CLI contracts are prismquery import, validate, explain, run and inspect-result. A result records query text, dataset revision, logical plan, selected physical plan, operator counters, typed rows and COMPLETE, CANCELLED or FAILED status.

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

Malformed JSON is 400, invalid structure/semantics 422, absent target 404, stale identity/version 409, excess bytes 413, unavailable/bounded admission 503. Domain outcomes are COMPLETE, INTEGER_OVERFLOW, CANCELLED and FAILED. Preserve these distinctions in the result payload; the run controller must not infer a domain proof or successful result from process exit alone. Errors include code/message/correlation ID and field/span. Inspection defaults to 50 and at most 200 items; large results use artifacts rather than truncated successful pages.

All paths resolve through a controlled local registry. Browser roles/Origin checks and worker limits are enforced on the backend, not only by disabled controls.

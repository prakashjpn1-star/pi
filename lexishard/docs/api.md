# CLI and loopback API contract

A document has schema_version, doc_id, revision and body. doc_id is a stable ASCII identifier; revision is a strictly increasing positive integer. Updates replace the complete body. A repeated identical revision/body is idempotent; a repeated revision with different content returns REVISION_CONFLICT. Deletes carry a revision and create a tombstone. Older writes cannot resurrect a deleted document.

Analyzer version 1 applies Unicode NFKC, then casefold, then maximal runs of ASCII a-z and 0-9 as tokens. No stop words are removed. Other characters separate tokens. Positions count emitted tokens from zero. Highlight offsets refer to the normalized body, not the original source; the UI labels that view explicitly. Store analyzer version in every segment and reject mixed analyzer versions in a selected generation.

Postings contain term, doc_id, live revision, term frequency and increasing positions. A generation manifest identifies segments, visible document versions, tombstones, live document count N and total live token count. All query statistics come from the pinned generation. Empty documents count toward N and have length zero; average length is total tokens/N, with an explicit zero-length branch.

Use BM25 with k1=1.2 and b=0.75. For each distinct positive query term, idf=ln(1+(N-df+0.5)/(df+0.5)); its contribution is idf*tf*(k1+1)/(tf+k1*(1-b+b*length/average_length)). Empty corpora return no hits. No term contribution exists when average length is zero. Phrases constrain matching but add no bonus. Negative terms contribute no score. Sort by descending score, then ascending doc_id; return enough precision to reproduce ordering. Proposed CLI contracts are lexishard import, delete, search, explain, compact and verify.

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

Malformed JSON is 400, invalid structure/semantics 422, absent target 404, stale identity/version 409, excess bytes 413, unavailable/bounded admission 503. Domain outcomes are COMPLETE, QUERY_LIMIT, CANCELLED and FAILED. Preserve these distinctions in the result payload; the run controller must not infer a domain proof or successful result from process exit alone. Errors include code/message/correlation ID and field/span. Inspection defaults to 50 and at most 200 items; large results use artifacts rather than truncated successful pages.

All paths resolve through a controlled local registry. Browser roles/Origin checks and worker limits are enforced on the backend, not only by disabled controls.

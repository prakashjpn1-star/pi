# CLI and loopback API contract

Version 1 input contains document_id, page geometry, named styles and ordered blocks with stable IDs. Use integer layout units, 1/100 of a point. Styles define font size, line spacing, margins, text alignment and paragraph controls. All metrics and break calculations use integer units. Source text offsets are code-point offsets in the supported ASCII subset.

Each output page contains numbered content boxes, text lines with source ranges, table fragments, footnote boxes and reference resolutions. Store a digest of the source, resolved styles and glyph metrics. Every source text range appears exactly once in the main flow, excluding declared references and repeated table headers. Truncated content is never a successful layout.

Line breaking uses dynamic programming over legal spaces to minimize the sum of squared unused line widths, with zero penalty on the final paragraph line. Ties choose the earlier break. Preserve multiple spaces through explicitly defined advance widths; legal breaks consume the breaking space. The line source range includes consumed spaces, which are recorded without painting at line end, so coverage remains exact. An unbreakable token wider than the content box returns UNBREAKABLE_TEXT. Justification is outside baseline scope.

Tables have declared column widths; rows can split only at line boundaries shared by their cells. Repeat the header on subsequent pages. Footnotes stay on the same page as their callout and do not split. A callout block with a note that cannot fit on an otherwise empty page returns FOOTNOTE_TOO_LARGE. Page references reserve the width of four digits; right-align the resolved number within that fixed-width box and reject more than 9,999 pages.

Proposed CLI contracts are pagefoundry validate, layout, verify, inspect-page and export-svg.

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

Malformed JSON is 400, invalid structure/semantics 422, absent target 404, stale identity/version 409, excess bytes 413, unavailable/bounded admission 503. Domain outcomes are COMPLETE, UNBREAKABLE_TEXT, FOOTNOTE_TOO_LARGE and CANCELLED. Preserve these distinctions in the result payload; the run controller must not infer a domain proof or successful result from process exit alone. Errors include code/message/correlation ID and field/span. Inspection defaults to 50 and at most 200 items; large results use artifacts rather than truncated successful pages.

All paths resolve through a controlled local registry. Browser roles/Origin checks and worker limits are enforced on the backend, not only by disabled controls.

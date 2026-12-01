# Architecture decisions

## ADR 1 Offline reference stack

Python 3.11+ standard library is the shared reference. Core modules use their own algorithms; json/hashlib/pathlib/heapq/fractions/sqlite3 may provide only the primitive roles explicitly permitted. Exact interpreter and available offline test tools require inventory before implementation. Plain HTML/CSS/JavaScript and optional original SVG provide the workbench.

## ADR 2 Algorithm and state boundary

Integer layout units and original bundled glyph metrics determine the page model. SVG and zoom observe that model. The baseline supports printable ASCII, so Indian English does not imply Devanagari or complex-script shaping.

### Document styles exact units and glyph metrics

No merged cells/nested tables or arbitrary HTML/CSS is accepted. The proposed initial glyph set is fixed-advance and versioned; actual vector outlines remain a runtime deliverable, not assumed to exist in this documentation baseline.

### Optimal line breaks and source-range accounting

An unbreakable token wider than the box returns UNBREAKABLE_TEXT. Widows/orphans and keep constraints apply during pagination; if an indivisible group cannot fit an empty page return BLOCK_TOO_LARGE.

### Block spacing table fragments and repeated headers

Use a documented row line grid based on the maximum cell line height so fragment cuts align; finished cells continue empty while remaining cells advance. Repeated headers are labelled duplicates excluded from main-flow coverage.

### Footnote reservation keeps and monotonic page progress

A note plus indivisible callout block that cannot fit an otherwise empty page returns FOOTNOTE_TOO_LARGE. Keep chains and backtracking must not create empty-page loops or duplicate note allocations.

### Fixed-width references incremental reuse and publication

A conservative full relayout is the baseline. Prefix reuse requires source/style/metrics and continuation-state agreement; a local edit can move later footnotes/references even when earlier text is unchanged.

## ADR 3 Immutable artifacts and honest status

Canonical metadata, schema version, input digest, implementation version/config and seed identify each run. A temporary artifact is not a selected result. Flush complete files and directory metadata where supported, validate all manifest hashes, then atomically select; document process-crash versus hardware guarantees. Reports retain raw failures, limits and inconclusive checks.

## Open implementation gates

Pin configured count/byte limits, test exact parser/format compatibility and measure the supplied desktop. Original fixtures, checker code and actual performance remain implementation work. These gates cannot be replaced by a polished workbench or a rewritten proposal.

# Architecture decisions

## ADR 1 Offline reference stack

Python 3.11+ standard library is the shared reference. Core modules use their own algorithms; json/hashlib/pathlib/heapq/fractions/sqlite3 may provide only the primitive roles explicitly permitted. Exact interpreter and available offline test tools require inventory before implementation. Plain HTML/CSS/JavaScript and optional original SVG provide the workbench.

## ADR 2 Algorithm and state boundary

SQLite is an external test oracle only. Production queries run through this engine’s own parser, planner and executor against one pinned immutable dataset revision.

### SQL subset parsing binding and typed semantics

Imported integer cells are decimal strings or NULL. A filter accepts TRUE only. A compatible SQLite comparison does not waive custom overflow or explicit NULL-sort semantics.

### Logical rewrites cardinalities and join order

For WHERE right.value > 7 after a left join, pushing only into the right scan and dropping the post-filter is invalid. A conservative optimiser leaves unsafe rules unapplied.

### Batch operators joins aggregates and ordering

Unordered semantic comparison is a multiset, not set equality. Lineage only resolves internal ties and is not extra visible SQL data. SUM/MIN/MAX of empty inputs are NULL, while COUNT is zero.

### Memory budgets skew fallback and external sort

Repeated repartition of one identical key is not progress. The default operator budget is 32 MiB and tests force 1 MiB; process RSS remains a separately measured shared limit.

### Dataset pins counters and result publication

A saved result can be inspected without rerunning the query. Estimates and nonexistent operator timings are never presented as observations.

## ADR 3 Immutable artifacts and honest status

Canonical metadata, schema version, input digest, implementation version/config and seed identify each run. A temporary artifact is not a selected result. Flush complete files and directory metadata where supported, validate all manifest hashes, then atomically select; document process-crash versus hardware guarantees. Reports retain raw failures, limits and inconclusive checks.

## Open implementation gates

Pin configured count/byte limits, test exact parser/format compatibility and measure the supplied desktop. Original fixtures, checker code and actual performance remain implementation work. These gates cannot be replaced by a polished workbench or a rewritten proposal.

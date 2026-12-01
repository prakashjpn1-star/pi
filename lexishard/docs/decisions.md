# Architecture decisions

## ADR 1 Offline reference stack

Python 3.11+ standard library is the shared reference. Core modules use their own algorithms; json/hashlib/pathlib/heapq/fractions/sqlite3 may provide only the primitive roles explicitly permitted. Exact interpreter and available offline test tools require inventory before implementation. Plain HTML/CSS/JavaScript and optional original SVG provide the workbench.

## ADR 2 Algorithm and state boundary

Queries pin one complete index generation. Analyzer v1 is Unicode NFKC then casefold then ASCII alphanumeric tokens; Indian English examples do not imply Hindi or other language morphology support.

### Normalization positions and revision validation

Highlight the normalised view explicitly. Repeated identical revision/body is idempotent; conflicting/older revisions fail and cannot resurrect a tombstone. An empty body still contributes one live document.

### Live statistics manifests and immutable readers

Mixed analyzer versions are rejected. Superseded text contributes no current tf/df/length. Average-length zero has an explicit branch, not division by zero.

### Boolean precedence phrases and negative terms

A single occurrence cannot match "red red". A phrase constrains the Boolean result but adds no score bonus; odd-NOT terms do not contribute scores.

### BM25 explanations and bounded exact top-k

No approximate/pruned scorer is silently substituted. An admissible bound is required before adding pruning. Empty corpus returns no hits; all-zero-length average contributes no term score.

### Compaction retention limits and failure recovery

Corruption never becomes missing hits. Candidate/term limits return explicit failed queries; a partially scored prefix is not a complete top-k result.

## ADR 3 Immutable artifacts and honest status

Canonical metadata, schema version, input digest, implementation version/config and seed identify each run. A temporary artifact is not a selected result. Flush complete files and directory metadata where supported, validate all manifest hashes, then atomically select; document process-crash versus hardware guarantees. Reports retain raw failures, limits and inconclusive checks.

## Open implementation gates

Pin configured count/byte limits, test exact parser/format compatibility and measure the supplied desktop. Original fixtures, checker code and actual performance remain implementation work. These gates cannot be replaced by a polished workbench or a rewritten proposal.

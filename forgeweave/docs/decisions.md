# Architecture decisions

## ADR 1 Offline reference stack

Python 3.11+ standard library is the shared reference. Core modules use their own algorithms; json/hashlib/pathlib/heapq/fractions/sqlite3 may provide only the primitive roles explicitly permitted. Exact interpreter and available offline test tools require inventory before implementation. Plain HTML/CSS/JavaScript and optional original SVG provide the workbench.

## ADR 2 Algorithm and state boundary

Source snapshots, action keys and selected manifests are different identities. File timestamps never prove content identity; downstream inputs reference immutable producer outputs.

### Workspace graph and snapshot validation

Source bindings and dependency-artifact bindings are explicit. Reject writing over source paths; consuming a producer output is permitted through its action/output reference, not confused with source overwrite.

### Dynamic include discovery and cache keys

The proposed template syntax is {{include "relative-path"}} with UTF-8 literal text and no scripts/expressions. Include discovery finishes before key finalisation; missing/new/changed included content changes the key or fails.

### Ready-action scheduling and built-in execution

The runner never executes arbitrary shell commands. Concatenation preserves declared order and explicit separator bytes. A successful action references verified bytes, not a process exit marker alone.

### Artifact verification ownership and publication

A token check followed by an unguarded rename has a race. Selection and ownership validation share one local control gate; immutable digest paths plus compare-and-select preserve the previous selection. PID reuse alone is not ownership.

### Interrupted builds reader pins and garbage collection

Cancellation cannot select a partial target set as a complete build. GC traces selected/active roots, not last-access timestamps; a stale temporary directory is not automatically safe if its owner is alive.

## ADR 3 Immutable artifacts and honest status

Canonical metadata, schema version, input digest, implementation version/config and seed identify each run. A temporary artifact is not a selected result. Flush complete files and directory metadata where supported, validate all manifest hashes, then atomically select; document process-crash versus hardware guarantees. Reports retain raw failures, limits and inconclusive checks.

## Open implementation gates

Pin configured count/byte limits, test exact parser/format compatibility and measure the supplied desktop. Original fixtures, checker code and actual performance remain implementation work. These gates cannot be replaced by a polished workbench or a rewritten proposal.

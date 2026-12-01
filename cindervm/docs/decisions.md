# Architecture decisions

## ADR 1 Offline reference stack

Python 3.11+ standard library is the shared reference. Core modules use their own algorithms; json/hashlib/pathlib/heapq/fractions/sqlite3 may provide only the primitive roles explicitly permitted. Exact interpreter and available offline test tools require inventory before implementation. Plain HTML/CSS/JavaScript and optional original SVG provide the workbench.

## ADR 2 Algorithm and state boundary

The language has trapping signed Int64 arithmetic and no strings, heap objects, closures or modules. SSA construction and destruction are mandatory core work, not optional labels.

### Grammar types and independent AST semantics

The source uses let as a declared mutable local, including the given loop example. Add/subtract/multiply/negate overflow trap; MIN/-1 traps rather than wrapping. Print supports int/bool only with lowercase Boolean text.

### Control flow dominance and SSA verification

Loop-carried values and critical edges are real fixtures. Phi uses are checked on incoming edges, not as ordinary uses in the successor block. Duplicate edges need explicit edge identity.

### Trap-aware propagation folding CSE and DCE

An unused division by zero still traps, and a branch-local overflow cannot be hoisted. A folded known trap remains at its source evaluation point rather than becoming unrelated compile rejection.

### Critical-edge splitting and parallel-copy resolution

For a<-b,b<-a, save old a in tmp, assign a<-b then b<-tmp. Sequentially writing a before saving it is invalid. SSA no longer holds after destruction, so use a register/bytecode verifier rather than falsely claiming SSA verification still applies.

### Bytecode verification quotas and publication

Default limits are 100,000 AST nodes, one million IR instructions, 256 frames and ten million VM steps. EXECUTION_LIMIT is not a language trap or normal return. Stop invalid bytecode before its first instruction.

## ADR 3 Immutable artifacts and honest status

Canonical metadata, schema version, input digest, implementation version/config and seed identify each run. A temporary artifact is not a selected result. Flush complete files and directory metadata where supported, validate all manifest hashes, then atomically select; document process-crash versus hardware guarantees. Reports retain raw failures, limits and inconclusive checks.

## Open implementation gates

Pin configured count/byte limits, test exact parser/format compatibility and measure the supplied desktop. Original fixtures, checker code and actual performance remain implementation work. These gates cannot be replaced by a polished workbench or a rewritten proposal.

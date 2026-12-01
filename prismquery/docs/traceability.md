# Requirement traceability

| Requirement | Behaviour | Design | Checks |
| --- | --- | --- | --- |
| PQ01 | Bind every reference and type-check expressions before execution. Diagnostics identify the source span and invalid name or operation. | [SQL subset parsing binding and typed semantics](design/frontend.md) | PQ-A01, PQ-A02 |
| PQ02 | Produce a correct unoptimized plan as a baseline. Rewrites include predicate pushdown, projection pruning and inner-join reordering. | [Logical rewrites cardinalities and join order](design/rewrites.md) | PQ-A01, PQ-A03 |
| PQ03 | Do not push a predicate across a left join if that changes NULL-extension behavior. Every rewrite records its rule and before/after plan nodes. | [Logical rewrites cardinalities and join order](design/rewrites.md) | PQ-A02, PQ-A03 |
| PQ04 | Estimate table sizes and distinct counts using deterministic catalog statistics. Enumerate inner-join orders for up to four relations; explain estimated cost and selected algorithm. | [Logical rewrites cardinalities and join order](design/rewrites.md) | PQ-A03 |
| PQ05 | Enforce a configurable operator workspace budget. Spill hash partitions and sorted runs to disk when needed. A hot hash partition must fall back to a bounded nested-loop path rather than recurse without limit. | [Memory budgets skew fallback and external sort](design/spill.md) | PQ-A04 |
| PQ06 | Stream row batches between operators. Define cancellation checks at batch boundaries, and close files and readers on cancellation or failure. | [Batch operators joins aggregates and ordering](design/operators.md) | PQ-A04, PQ-A05 |
| PQ07 | Pin one dataset revision for the entire query. A simultaneous import can become the next selected revision without changing the running query. | [Dataset pins counters and result publication](design/results.md) | PQ-A06 |
| PQ08 | Write a complete result artifact only after successful execution and validation. Temporary spill files must not appear as completed results after restart. | [Dataset pins counters and result publication](design/results.md) | PQ-A05 |
| PQ09 | Return actual rows read, rows emitted, estimated rows, spill bytes and elapsed time for every physical operator. Plans cannot invent timing for operations that did not execute. | [Dataset pins counters and result publication](design/results.md) | PQ-A03, PQ-A04 |
| PQ10 | Provide configurable row, join-output, spill-disk and result-size limits. Return RESOURCE_LIMIT with the relevant counter; a truncated result is never COMPLETE. | [Memory budgets skew fallback and external sort](design/spill.md) | PQ-A04, PQ-A05 |

All acceptance items are retained in the [execution report](acceptance-report.md). Shared offline/version/artifact/limit/evidence clauses are mandatory in addition to these project IDs; their source is [archived](../../docs/source/requirements-extract.md). Coverage is a plan, not a pass.

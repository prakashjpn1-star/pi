# Product and software requirements

A query plan is useful only if every execution strategy preserves the answer. PrismQuery runs fictional Indian workshop catalogue queries with its own planner and operators, explaining joins, NULLs, estimates and disk spill.

## Outcome and scope

Build an inspectable relational query engine with its own parser, logical planner, optimizer and physical operators. A developer loads fictional relational data, runs a query, compares alternative plans and sees where memory limits cause disk spill. The result must preserve the defined SQL semantics across every plan.

A full workflow imports a dataset revision, validates a query, inspects its plan, executes it with a bounded workspace, compares it against an independent database and reopens the result after restart.

Implement a tokenizer, parser, binder, catalog, logical plan representation, rewrite engine, cardinality estimator, physical planner, executor, spill manager and plan workbench. Required operators include scan, filter, projection, inner join, left join, grouping, sort and limit. Supply both nested-loop and hash joins, and both in-memory and external merge sort.

Support SELECT over one to four named tables, aliases, explicit joins, WHERE, GROUP BY, HAVING, ORDER BY, LIMIT and OFFSET. Aggregates are COUNT, SUM, MIN and MAX. Exclude subqueries, window functions, transactions, UPDATE, collations, arbitrary functions and distributed queries. SQLite may act as an external reference in tests; it must not execute production queries.

## Functional requirements

| ID | Required behaviour |
| --- | --- |
| PQ01 | Bind every reference and type-check expressions before execution. Diagnostics identify the source span and invalid name or operation. |
| PQ02 | Produce a correct unoptimized plan as a baseline. Rewrites include predicate pushdown, projection pruning and inner-join reordering. |
| PQ03 | Do not push a predicate across a left join if that changes NULL-extension behavior. Every rewrite records its rule and before/after plan nodes. |
| PQ04 | Estimate table sizes and distinct counts using deterministic catalog statistics. Enumerate inner-join orders for up to four relations; explain estimated cost and selected algorithm. |
| PQ05 | Enforce a configurable operator workspace budget. Spill hash partitions and sorted runs to disk when needed. A hot hash partition must fall back to a bounded nested-loop path rather than recurse without limit. |
| PQ06 | Stream row batches between operators. Define cancellation checks at batch boundaries, and close files and readers on cancellation or failure. |
| PQ07 | Pin one dataset revision for the entire query. A simultaneous import can become the next selected revision without changing the running query. |
| PQ08 | Write a complete result artifact only after successful execution and validation. Temporary spill files must not appear as completed results after restart. |
| PQ09 | Return actual rows read, rows emitted, estimated rows, spill bytes and elapsed time for every physical operator. Plans cannot invent timing for operations that did not execute. |
| PQ10 | Provide configurable row, join-output, spill-disk and result-size limits. Return RESOURCE_LIMIT with the relevant counter; a truncated result is never COMPLETE. |

## Quality and workload

Use a 100,000-row fact table and three 1,000-row dimensions. Target under 30 seconds for a specified selective join and grouped aggregate, and under 60 seconds for external sorting of the fact table. Record row widths and selected plan. The default operator workspace is 32 MiB; peak process memory has the shared 1 GiB target. Check cancellation within one second at the supported fixture scale.

Milestones are semantic fixtures and importer; parser and binder; unoptimized executor; joins and aggregates; optimizer and cost estimates; spill and cancellation; browser plans and release comparison. The first slice handles scan, typed projection and filter. Completion requires all PQ checks and an explicit unsupported-syntax catalogue.

The [shared contracts](../../shared/engineering-contracts.md) add offline operation, bounded resources, artifact versioning and honest evidence. Numbers above are proposed pass bars, not measured results.

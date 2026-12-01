# PrismQuery original requirements

## Purpose and end state

Build an inspectable relational query engine with its own parser, logical planner, optimizer and physical operators. A developer loads fictional relational data, runs a query, compares alternative plans and sees where memory limits cause disk spill. The result must preserve the defined SQL semantics across every plan.

This extends the earlier data-engine work into query processing. A full workflow imports a dataset revision, validates a query, inspects its plan, executes it with a bounded workspace, compares it against an independent database and reopens the result after restart.

## Scope and components

Implement a tokenizer, parser, binder, catalog, logical plan representation, rewrite engine, cardinality estimator, physical planner, executor, spill manager and plan workbench. Required operators include scan, filter, projection, inner join, left join, grouping, sort and limit. Supply both nested-loop and hash joins, and both in-memory and external merge sort.

Support SELECT over one to four named tables, aliases, explicit joins, WHERE, GROUP BY, HAVING, ORDER BY, LIMIT and OFFSET. Aggregates are COUNT, SUM, MIN and MAX. Exclude subqueries, window functions, transactions, UPDATE, collations, arbitrary functions and distributed queries. SQLite may act as an external reference in tests; it must not execute production queries.

## Data and semantic contracts

The dataset manifest declares schema_version, dataset_id, immutable revision and tables. Each table has a name, typed columns and rows. Types are signed 64-bit INTEGER, UTF-8 TEXT and NULL. JSON import uses decimal strings for integer cells. Reject unknown columns, duplicate aliases, invalid types and out-of-range values before selecting the dataset revision.

Expressions include typed literals, column references, integer addition and subtraction, comparisons, IS NULL, AND, OR and NOT. Arithmetic overflow returns INTEGER_OVERFLOW. NULL comparisons yield UNKNOWN; filters retain only TRUE. COUNT(*) counts rows, COUNT(column) excludes NULL, SUM/MIN/MAX ignore NULL and return NULL over an empty input. A global aggregate over no rows returns one row, including COUNT zero; grouping without rows returns no groups. GROUP BY treats NULL values as one group. A left join creates one NULL-extended right side when no match exists.

TEXT uses binary UTF-8 ordering. Explicit sort defaults to NULLS LAST ascending and NULLS FIRST descending; syntax also allows NULLS FIRST or LAST. Results have bag semantics unless ordered. Ties are resolved internally by deterministic source-row lineage, but this is not part of SQL equality. Compare unordered results as multisets, including duplicate counts. Non-aggregate projected columns must appear in GROUP BY. No implicit numeric/text conversion is allowed.

Proposed CLI contracts are prismquery import, validate, explain, run and inspect-result. A result records query text, dataset revision, logical plan, selected physical plan, operator counters, typed rows and COMPLETE, CANCELLED or FAILED status.

## Small reference example

Table a contains id values 1 and 2. Table b contains (id,value) rows (1,7) and (1,8). SELECT a.id, b.value FROM a LEFT JOIN b ON a.id = b.id ORDER BY a.id, b.value returns (1,7), (1,8), (2,NULL). Adding WHERE b.value > 7 keeps only (1,8). Pushing that predicate into b without retaining its post-join effect would change the answer and is forbidden.

## Functional requirements

PQ01 Bind every reference and type-check expressions before execution. Diagnostics identify the source span and invalid name or operation.

PQ02 Produce a correct unoptimized plan as a baseline. Rewrites include predicate pushdown, projection pruning and inner-join reordering.

PQ03 Do not push a predicate across a left join if that changes NULL-extension behavior. Every rewrite records its rule and before/after plan nodes.

PQ04 Estimate table sizes and distinct counts using deterministic catalog statistics. Enumerate inner-join orders for up to four relations; explain estimated cost and selected algorithm.

PQ05 Enforce a configurable operator workspace budget. Spill hash partitions and sorted runs to disk when needed. A hot hash partition must fall back to a bounded nested-loop path rather than recurse without limit.

PQ06 Stream row batches between operators. Define cancellation checks at batch boundaries, and close files and readers on cancellation or failure.

PQ07 Pin one dataset revision for the entire query. A simultaneous import can become the next selected revision without changing the running query.

PQ08 Write a complete result artifact only after successful execution and validation. Temporary spill files must not appear as completed results after restart.

PQ09 Return actual rows read, rows emitted, estimated rows, spill bytes and elapsed time for every physical operator. Plans cannot invent timing for operations that did not execute.

PQ10 Provide configurable row, join-output, spill-disk and result-size limits. Return RESOURCE_LIMIT with the relevant counter; a truncated result is never COMPLETE.

## Workbench and operator flow

Provide a schema browser, query editor, source-span diagnostics, logical and physical plan trees and a typed result table. Highlight estimates that differ greatly from observed row counts. The user can rerun the same query with a smaller workspace, compare plans and inspect a saved result without executing the query again.

## Acceptance and failure checks

PQ-A01 Run at least 300 generated valid queries over small datasets against SQLite using a compatible subset and canonical typed comparison. Independently assert custom overflow and sort-NULL rules where SQLite differs.

PQ-A02 Hand-check fixtures for duplicate joins, NULL join keys, left joins with filters, empty global aggregates, empty groups, HAVING and limit/offset boundaries.

PQ-A03 Every enabled rewrite produces the same multiset or ordered result as the unoptimized plan across the generated corpus.

PQ-A04 Force 1 MiB operator workspace and hot-key skew. Spill and non-spill execution must return identical results without unbounded repartitioning.

PQ-A05 Cancel during merge, deny a spill write and terminate before result publication. No incomplete result is marked COMPLETE and restart removes orphan temporary files safely.

PQ-A06 Import a replacement dataset during a paused query. The query uses only the pinned revision; a new query uses the replacement.

## Resource targets and milestones

Use a 100,000-row fact table and three 1,000-row dimensions. Target under 30 seconds for a specified selective join and grouped aggregate, and under 60 seconds for external sorting of the fact table. Record row widths and selected plan. The default operator workspace is 32 MiB; peak process memory has the shared 1 GiB target. Check cancellation within one second at the supported fixture scale.

Milestones are semantic fixtures and importer; parser and binder; unoptimized executor; joins and aggregates; optimizer and cost estimates; spill and cancellation; browser plans and release comparison. The first slice handles scan, typed projection and filter. Completion requires all PQ checks and an explicit unsupported-syntax catalogue.

The [shared original clauses](../../docs/source/requirements-extract.md) apply as well.

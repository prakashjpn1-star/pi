# Independent checks and acceptance

PQ-A01 Run at least 300 generated valid queries over small datasets against SQLite using a compatible subset and canonical typed comparison. Independently assert custom overflow and sort-NULL rules where SQLite differs.

PQ-A02 Hand-check fixtures for duplicate joins, NULL join keys, left joins with filters, empty global aggregates, empty groups, HAVING and limit/offset boundaries.

PQ-A03 Every enabled rewrite produces the same multiset or ordered result as the unoptimized plan across the generated corpus.

PQ-A04 Force 1 MiB operator workspace and hot-key skew. Spill and non-spill execution must return identical results without unbounded repartitioning.

PQ-A05 Cancel during merge, deny a spill write and terminate before result publication. No incomplete result is marked COMPLETE and restart removes orphan temporary files safely.

PQ-A06 Import a replacement dataset during a paused query. The query uses only the pinned revision; a new query uses the replacement.

## Oracle and test layers

The Pune workshop left-join fixture has stock IDs 1 and 2, with two matching rows (1,7) and (1,8). It returns (1,7),(1,8),(2,NULL); the post-join filter value > 7 retains only (1,8).

Unit fixtures establish exact semantics. Integration tests exercise publication, immutable pins and failure boundaries. Independent generated comparisons use the source’s exact case counts. Browser tests demonstrate one complete and one interrupted/error journey offline. Benchmarks use frozen input, five measured runs and median, with resource failures retained.

Every requirement maps to a check in [traceability](traceability.md). Passing-looking screenshots, UI labels and generated report templates are not evidence. All execution outcomes remain NOT RUN.

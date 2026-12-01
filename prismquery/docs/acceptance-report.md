# Acceptance execution report

Implementation: NOT STARTED. Tests/benchmarks: NOT RUN.

| ID | Required evidence | Outcome | Evidence path |
| --- | --- | --- | --- |
| PQ-A01 | Run at least 300 generated valid queries over small datasets against SQLite using a compatible subset and canonical typed comparison. Independently assert custom overflow and sort-NULL rules where SQLite differs. | NOT RUN | None |
| PQ-A02 | Hand-check fixtures for duplicate joins, NULL join keys, left joins with filters, empty global aggregates, empty groups, HAVING and limit/offset boundaries. | NOT RUN | None |
| PQ-A03 | Every enabled rewrite produces the same multiset or ordered result as the unoptimized plan across the generated corpus. | NOT RUN | None |
| PQ-A04 | Force 1 MiB operator workspace and hot-key skew. Spill and non-spill execution must return identical results without unbounded repartitioning. | NOT RUN | None |
| PQ-A05 | Cancel during merge, deny a spill write and terminate before result publication. No incomplete result is marked COMPLETE and restart removes orphan temporary files safely. | NOT RUN | None |
| PQ-A06 | Import a replacement dataset during a paused query. The query uses only the pinned revision; a new query uses the replacement. | NOT RUN | None |

Record actual seed, code/config/input identity, commands, machine/interpreter, checker outcomes, raw failures, resource samples and five-run measurements. Incomplete/limited/inconclusive outcomes remain explicit. This report must not be overwritten by template regeneration after tests begin.

# Acceptance execution report

Implementation: NOT STARTED. Tests/benchmarks: NOT RUN.

| ID | Required evidence | Outcome | Evidence path |
| --- | --- | --- | --- |
| PF-A01 | Compare line breaks for 200 short paragraphs against an independent exhaustive break enumerator using the exact cost and tie rules. | NOT RUN | None |
| PF-A02 | Hand-check fixtures for a widow, orphan, chained keeps, oversized figure, long token, repeated table header and a row split across pages. | NOT RUN | None |
| PF-A03 | Build cases where adding a footnote moves its callout and changes the note set. All accepted layouts must terminate with correct callout/note page equality. | NOT RUN | None |
| PF-A04 | Independently verify source coverage, no overlapping boxes, page bounds, baseline spacing, table continuation and reference page numbers. | NOT RUN | None |
| PF-A05 | Repeat on the same source and metrics; canonical layout JSON must be byte-identical. Browser zoom cannot alter layout data. | NOT RUN | None |
| PF-A06 | Apply 100 seeded edits to an original document. Incremental output must match full relayout, including references and table fragments. | NOT RUN | None |
| PF-A07 | Cancel export and terminate page-set publication. Reopening must never combine pages from different layout generations. | NOT RUN | None |

Record actual seed, code/config/input identity, commands, machine/interpreter, checker outcomes, raw failures, resource samples and five-run measurements. Incomplete/limited/inconclusive outcomes remain explicit. This report must not be overwritten by template regeneration after tests begin.

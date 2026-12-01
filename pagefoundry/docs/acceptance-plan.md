# Independent checks and acceptance

PF-A01 Compare line breaks for 200 short paragraphs against an independent exhaustive break enumerator using the exact cost and tie rules.

PF-A02 Hand-check fixtures for a widow, orphan, chained keeps, oversized figure, long token, repeated table header and a row split across pages.

PF-A03 Build cases where adding a footnote moves its callout and changes the note set. All accepted layouts must terminate with correct callout/note page equality.

PF-A04 Independently verify source coverage, no overlapping boxes, page bounds, baseline spacing, table continuation and reference page numbers.

PF-A05 Repeat on the same source and metrics; canonical layout JSON must be byte-identical. Browser zoom cannot alter layout data.

PF-A06 Apply 100 seeded edits to an original document. Incremental output must match full relayout, including references and table fragments.

PF-A07 Cancel export and terminate page-set publication. Reopening must never combine pages from different layout generations.

## Oracle and test layers

Three 2,000-unit one-line paragraphs fill a 6,000-unit content box. A 1,000-unit footnote on paragraph three moves that paragraph and note to page two. Its reserved-width page reference resolves to 2.

Unit fixtures establish exact semantics. Integration tests exercise publication, immutable pins and failure boundaries. Independent generated comparisons use the source’s exact case counts. Browser tests demonstrate one complete and one interrupted/error journey offline. Benchmarks use frozen input, five measured runs and median, with resource failures retained.

Every requirement maps to a check in [traceability](traceability.md). Passing-looking screenshots, UI labels and generated report templates are not evidence. All execution outcomes remain NOT RUN.

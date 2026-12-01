# Independent checks and acceptance

LS-A01 Compare Boolean sets and phrase hits for 500 generated queries against the independent corpus scan over at least 200 small generated corpora.

LS-A02 Compare scores to the stated formula within 1e-10 absolute error on small fixtures. The top-k IDs must match full sorting, including exact score ties.

LS-A03 Test empty documents, empty corpus, repeated phrase terms, punctuation, mixed case and normalization-changing characters.

LS-A04 Update and delete documents with out-of-order revisions. Verify both results and corpus statistics; compact and repeat the same assertions.

LS-A05 Pause a reader, import and compact, then resume. Its generation is unchanged, and pinned segments remain available until release.

LS-A06 Terminate segment publication and corrupt selected postings. The prior manifest remains readable after interruption; corruption produces a clear failure rather than missing hits.

## Oracle and test layers

Fictional notes d1="red red blue" and d2="red blue" demonstrate repeated phrase positions. Deleting d1 at revision 2 removes its hits and statistics; a reader pinned earlier still sees its old generation.

Unit fixtures establish exact semantics. Integration tests exercise publication, immutable pins and failure boundaries. Independent generated comparisons use the source’s exact case counts. Browser tests demonstrate one complete and one interrupted/error journey offline. Benchmarks use frozen input, five measured runs and median, with resource failures retained.

Every requirement maps to a check in [traceability](traceability.md). Passing-looking screenshots, UI labels and generated report templates are not evidence. All execution outcomes remain NOT RUN.

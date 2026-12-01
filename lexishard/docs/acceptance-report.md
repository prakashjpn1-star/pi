# Acceptance execution report

Implementation: NOT STARTED. Tests/benchmarks: NOT RUN.

| ID | Required evidence | Outcome | Evidence path |
| --- | --- | --- | --- |
| LS-A01 | Compare Boolean sets and phrase hits for 500 generated queries against the independent corpus scan over at least 200 small generated corpora. | NOT RUN | None |
| LS-A02 | Compare scores to the stated formula within 1e-10 absolute error on small fixtures. The top-k IDs must match full sorting, including exact score ties. | NOT RUN | None |
| LS-A03 | Test empty documents, empty corpus, repeated phrase terms, punctuation, mixed case and normalization-changing characters. | NOT RUN | None |
| LS-A04 | Update and delete documents with out-of-order revisions. Verify both results and corpus statistics; compact and repeat the same assertions. | NOT RUN | None |
| LS-A05 | Pause a reader, import and compact, then resume. Its generation is unchanged, and pinned segments remain available until release. | NOT RUN | None |
| LS-A06 | Terminate segment publication and corrupt selected postings. The prior manifest remains readable after interruption; corruption produces a clear failure rather than missing hits. | NOT RUN | None |

Record actual seed, code/config/input identity, commands, machine/interpreter, checker outcomes, raw failures, resource samples and five-run measurements. Incomplete/limited/inconclusive outcomes remain explicit. This report must not be overwritten by template regeneration after tests begin.

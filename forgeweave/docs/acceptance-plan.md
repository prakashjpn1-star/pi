# Independent checks and acceptance

FW-A01 On a 100-action branching fixture, a clean build produces exactly the bytes specified by an independent direct evaluator. The second build executes zero actions.

FW-A02 Mutate one leaf input without changing length or modification time. Exactly its transitive dependents execute, and unrelated artifacts keep their digests.

FW-A03 Change a nested include, parameter and declared environment value separately. Each change invalidates the affected action and reports the correct reason.

FW-A04 Edit sources while a worker is paused. The current result matches the old snapshot and the next build matches the new one.

FW-A05 Terminate a worker before artifact rename and after artifact rename but before run selection. Restart exposes a valid prior selection or a fully valid new selection, with no partial success.

FW-A06 Corrupt a cached output and submit two builds for its key. Verification rejects it and at most one owner publishes the replacement.

FW-A07 Run 200 generated DAGs of at most 40 actions against the direct evaluator. Include missing files, cycles, duplicate outputs, cancellation and stale-owner publication.

## Oracle and test layers

a.txt contains A; b.txt contains B. The Pune workshop join/publish chain yields AB, reuses both actions unchanged, then yields AC when b.txt changes to C even if length and modification time stay the same.

Unit fixtures establish exact semantics. Integration tests exercise publication, immutable pins and failure boundaries. Independent generated comparisons use the source’s exact case counts. Browser tests demonstrate one complete and one interrupted/error journey offline. Benchmarks use frozen input, five measured runs and median, with resource failures retained.

Every requirement maps to a check in [traceability](traceability.md). Passing-looking screenshots, UI labels and generated report templates are not evidence. All execution outcomes remain NOT RUN.

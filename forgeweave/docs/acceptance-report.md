# Acceptance execution report

Implementation: NOT STARTED. Tests/benchmarks: NOT RUN.

| ID | Required evidence | Outcome | Evidence path |
| --- | --- | --- | --- |
| FW-A01 | On a 100-action branching fixture, a clean build produces exactly the bytes specified by an independent direct evaluator. The second build executes zero actions. | NOT RUN | None |
| FW-A02 | Mutate one leaf input without changing length or modification time. Exactly its transitive dependents execute, and unrelated artifacts keep their digests. | NOT RUN | None |
| FW-A03 | Change a nested include, parameter and declared environment value separately. Each change invalidates the affected action and reports the correct reason. | NOT RUN | None |
| FW-A04 | Edit sources while a worker is paused. The current result matches the old snapshot and the next build matches the new one. | NOT RUN | None |
| FW-A05 | Terminate a worker before artifact rename and after artifact rename but before run selection. Restart exposes a valid prior selection or a fully valid new selection, with no partial success. | NOT RUN | None |
| FW-A06 | Corrupt a cached output and submit two builds for its key. Verification rejects it and at most one owner publishes the replacement. | NOT RUN | None |
| FW-A07 | Run 200 generated DAGs of at most 40 actions against the direct evaluator. Include missing files, cycles, duplicate outputs, cancellation and stale-owner publication. | NOT RUN | None |

Record actual seed, code/config/input identity, commands, machine/interpreter, checker outcomes, raw failures, resource samples and five-run measurements. Incomplete/limited/inconclusive outcomes remain explicit. This report must not be overwritten by template regeneration after tests begin.

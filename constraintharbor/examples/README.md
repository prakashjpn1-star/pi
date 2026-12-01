# Fictional worked examples

These examples use fictional Indian settings or exact source fixtures. They are hand-derived inputs/expected semantics, not executed results or fabricated checksums.

| Example | Schema | Meaning |
| --- | --- | --- |
| [hall-conflict.json](hall-conflict.json) | [model](../schemas/model.schema.json) | Three variables cannot match two values; no real personal timetable is used. |
| [feasible-objective.json](feasible-objective.json) | [model](../schemas/model.schema.json) | Every feasible assignment uses 1,2,3 and sums to 6. |
| [optimum-oracle.json](optimum-oracle.json) | [expected-solve](../schemas/expected-solve.schema.json) | Hand-calculated optimum with a witness and explanation; no run counters or executed proof are claimed. |
| [zero-budget.json](zero-budget.json) | [solve](../schemas/solve.schema.json) | Must return LIMIT before root entry, not OPTIMAL/UNSAT. |

The runtime must enforce the [format contracts](../formats/README.md), independently verify results and preserve actual failures. Large generators, engine source and benchmark/checker reports remain implementation deliverables. Indian English does not change the engine’s declared character set, numeric rules or proof obligations.

# Acceptance execution report

Implementation: NOT STARTED. Tests/benchmarks: NOT RUN.

| ID | Required evidence | Outcome | Evidence path |
| --- | --- | --- | --- |
| CH-A01 | Compare feasibility and optimum against an independent Cartesian-product enumerator for 500 generated models with at most eight variables and domain size at most four. | NOT RUN | None |
| CH-A02 | Check propagation soundness by enumerating all satisfying assignments of small models. No value used by a satisfying assignment may be removed at the corresponding search state. | NOT RUN | None |
| CH-A03 | Test a Hall conflict, contradictory tables, negative coefficients, empty-support propagation and exact arithmetic beyond 64-bit intermediate range. | NOT RUN | None |
| CH-A04 | Interrupt at each of several node counts. Results must remain LIMIT or CANCELLED unless a proof already completed. A verified incumbent remains feasible. | NOT RUN | None |
| CH-A05 | Construct sibling branches that require restored values. Their results must match fresh solves with the branch decisions added as constraints. | NOT RUN | None |
| CH-A06 | For each completed irreducible conflict, the subset is UNSAT and removing any one of its constraints makes it SAT. Do not call it minimum-cardinality. | NOT RUN | None |
| CH-A07 | Terminate trace publication and restart the viewer. It reads a complete previous result or reports an interrupted run without inventing a proof. | NOT RUN | None |

Record actual seed, code/config/input identity, commands, machine/interpreter, checker outcomes, raw failures, resource samples and five-run measurements. Incomplete/limited/inconclusive outcomes remain explicit. This report must not be overwritten by template regeneration after tests begin.

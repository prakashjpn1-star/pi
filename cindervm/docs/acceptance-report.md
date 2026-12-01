# Acceptance execution report

Implementation: NOT STARTED. Tests/benchmarks: NOT RUN.

| ID | Required evidence | Outcome | Evidence path |
| --- | --- | --- | --- |
| CV-A01 | Run 1,000 generated terminating well-typed programs through the interpreter, unoptimized compiler and optimized compiler. Ordered output and return value or trap code/span must match exactly. | NOT RUN | None |
| CV-A02 | Hand-check short-circuit expressions, negative division, integer boundaries, nested scopes, definite assignment, recursive calls and early returns. | NOT RUN | None |
| CV-A03 | Include loops with loop-carried phi nodes, diamonds, critical edges and copy cycles. IR verification must pass after each transformation that promises valid SSA. | NOT RUN | None |
| CV-A04 | Test an unused division by zero, an overflow on only one branch and output before a trap. Every optimization preserves the observable order and trap source span. | NOT RUN | None |
| CV-A05 | Mutate at least 200 valid bytecode artifacts with wrong types, invalid targets and truncated functions. Verification rejects them without executing an instruction. | NOT RUN | None |
| CV-A06 | Repeat compilation with the same source and options. Canonical bytecode and source maps must be byte-identical. | NOT RUN | None |
| CV-A07 | Run an infinite loop and excessive recursion with fixed limits. The engine returns EXECUTION_LIMIT and never labels either case a normal result. Terminated publication leaves no selected invalid artifact. | NOT RUN | None |

Record actual seed, code/config/input identity, commands, machine/interpreter, checker outcomes, raw failures, resource samples and five-run measurements. Incomplete/limited/inconclusive outcomes remain explicit. This report must not be overwritten by template regeneration after tests begin.

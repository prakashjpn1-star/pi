# Independent checks and acceptance

CV-A01 Run 1,000 generated terminating well-typed programs through the interpreter, unoptimized compiler and optimized compiler. Ordered output and return value or trap code/span must match exactly.

CV-A02 Hand-check short-circuit expressions, negative division, integer boundaries, nested scopes, definite assignment, recursive calls and early returns.

CV-A03 Include loops with loop-carried phi nodes, diamonds, critical edges and copy cycles. IR verification must pass after each transformation that promises valid SSA.

CV-A04 Test an unused division by zero, an overflow on only one branch and output before a trap. Every optimization preserves the observable order and trap source span.

CV-A05 Mutate at least 200 valid bytecode artifacts with wrong types, invalid targets and truncated functions. Verification rejects them without executing an instruction.

CV-A06 Repeat compilation with the same source and options. Canonical bytecode and source maps must be byte-identical.

CV-A07 Run an infinite loop and excessive recursion with fixed limits. The engine returns EXECUTION_LIMIT and never labels either case a normal result. Terminated publication leaves no selected invalid artifact.

## Oracle and test layers

The loop programme starts x=2, increments while x<5, prints 5 and returns 5. A programme computing unused 1/0 must still trap. SSA loop phis and lowered edge copies must preserve these observations.

Unit fixtures establish exact semantics. Integration tests exercise publication, immutable pins and failure boundaries. Independent generated comparisons use the source’s exact case counts. Browser tests demonstrate one complete and one interrupted/error journey offline. Benchmarks use frozen input, five measured runs and median, with resource failures retained.

Every requirement maps to a check in [traceability](traceability.md). Passing-looking screenshots, UI labels and generated report templates are not evidence. All execution outcomes remain NOT RUN.

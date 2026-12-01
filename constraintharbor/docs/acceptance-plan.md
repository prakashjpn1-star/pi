# Independent checks and acceptance

CH-A01 Compare feasibility and optimum against an independent Cartesian-product enumerator for 500 generated models with at most eight variables and domain size at most four.

CH-A02 Check propagation soundness by enumerating all satisfying assignments of small models. No value used by a satisfying assignment may be removed at the corresponding search state.

CH-A03 Test a Hall conflict, contradictory tables, negative coefficients, empty-support propagation and exact arithmetic beyond 64-bit intermediate range.

CH-A04 Interrupt at each of several node counts. Results must remain LIMIT or CANCELLED unless a proof already completed. A verified incumbent remains feasible.

CH-A05 Construct sibling branches that require restored values. Their results must match fresh solves with the branch decisions added as constraints.

CH-A06 For each completed irreducible conflict, the subset is UNSAT and removing any one of its constraints makes it SAT. Do not call it minimum-cardinality.

CH-A07 Terminate trace publication and restart the viewer. It reads a complete previous result or reports an interrupted run without inventing a proof.

## Oracle and test layers

For the fictional Mysuru workshop, x,y,z each in {1,2} with all-different is UNSAT. Giving z the domain {1,2,3} and minimising x+y+z yields a verified optimum of 6 when search/proof completes.

Unit fixtures establish exact semantics. Integration tests exercise publication, immutable pins and failure boundaries. Independent generated comparisons use the source’s exact case counts. Browser tests demonstrate one complete and one interrupted/error journey offline. Benchmarks use frozen input, five measured runs and median, with resource failures retained.

Every requirement maps to a check in [traceability](traceability.md). Passing-looking screenshots, UI labels and generated report templates are not evidence. All execution outcomes remain NOT RUN.

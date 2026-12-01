# Model exact arithmetic and proof status

Domain cells are signed Int32 JSON integers. Coefficients/constants/objective values are canonical decimal strings parsed as exact Python integers. Validate variable IDs, duplicate terms policy and table arity before search. Intermediate arithmetic may exceed 64 bits and must remain exact.

Search order is MRV, variable ID, ascending value. Count each entered state including root; fixed node budget controls reproducibility. SAT is feasibility only, UNSAT is a complete infeasibility proof and OPTIMAL combines a feasible incumbent with proof no better exists. LIMIT/CANCELLED can retain an incumbent without implying either proof.

Trail records every mutation required for sibling restoration. Matching all-different baseline checks full matching and singleton removals; it does not claim complete value-support filtering. The independent Cartesian-product oracle checks small models and propagation removals.

Conflict reduction needs complete sub-solves. A limited check yields PARTIAL_CONFLICT, not an irreducible or minimum-cardinality claim. Trace caps declare dropped explanation detail but cannot change search. Oracle JSON files are expected answers, not executed evidence.

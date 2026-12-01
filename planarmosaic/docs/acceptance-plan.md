# Independent checks and acceptance

PM-A01 Check hand-derived rectangles, containment, disjoint polygons, holes, edge overlap, endpoint touch, T junctions and intersections with non-integer coordinates.

PM-A02 For 500 seeded axis-aligned integer rectangle-set pairs, compare area and coverage against an independent exact cell-decomposition oracle. Include holes produced by the operations.

PM-A03 Verify A union B equals B union A, A intersection B equals B intersection A, A difference A is empty and area(union)+area(intersection)=area(A)+area(B).

PM-A04 Repeat operations after reversing ring direction, rotating starting vertices and permuting components. Canonical output must remain identical.

PM-A05 Validate half-edge twins, closed cycles, containment and full triangle coverage for every accepted fixture. Use independent exact edge-crossing and interior-overlap checks.

PM-A06 Feed bow ties, crossing holes, enormous intersection counts and rational growth limits. Failure leaves no selected partial artifact and names the violated rule.

PM-A07 Terminate during triangulation or export publication. Reopening shows a complete previous result or an interrupted job.

## Oracle and test layers

Two fictional plot squares A=[0,2]x[0,2] and B=[1,3]x[1,3] have intersection 1, union 7, difference 3 and xor 6. If B starts at (2,2), regularised intersection is empty.

Unit fixtures establish exact semantics. Integration tests exercise publication, immutable pins and failure boundaries. Independent generated comparisons use the source’s exact case counts. Browser tests demonstrate one complete and one interrupted/error journey offline. Benchmarks use frozen input, five measured runs and median, with resource failures retained.

Every requirement maps to a check in [traceability](traceability.md). Passing-looking screenshots, UI labels and generated report templates are not evidence. All execution outcomes remain NOT RUN.

# Acceptance execution report

Implementation: NOT STARTED. Tests/benchmarks: NOT RUN.

| ID | Required evidence | Outcome | Evidence path |
| --- | --- | --- | --- |
| PM-A01 | Check hand-derived rectangles, containment, disjoint polygons, holes, edge overlap, endpoint touch, T junctions and intersections with non-integer coordinates. | NOT RUN | None |
| PM-A02 | For 500 seeded axis-aligned integer rectangle-set pairs, compare area and coverage against an independent exact cell-decomposition oracle. Include holes produced by the operations. | NOT RUN | None |
| PM-A03 | Verify A union B equals B union A, A intersection B equals B intersection A, A difference A is empty and area(union)+area(intersection)=area(A)+area(B). | NOT RUN | None |
| PM-A04 | Repeat operations after reversing ring direction, rotating starting vertices and permuting components. Canonical output must remain identical. | NOT RUN | None |
| PM-A05 | Validate half-edge twins, closed cycles, containment and full triangle coverage for every accepted fixture. Use independent exact edge-crossing and interior-overlap checks. | NOT RUN | None |
| PM-A06 | Feed bow ties, crossing holes, enormous intersection counts and rational growth limits. Failure leaves no selected partial artifact and names the violated rule. | NOT RUN | None |
| PM-A07 | Terminate during triangulation or export publication. Reopening shows a complete previous result or an interrupted job. | NOT RUN | None |

Record actual seed, code/config/input identity, commands, machine/interpreter, checker outcomes, raw failures, resource samples and five-run measurements. Incomplete/limited/inconclusive outcomes remain explicit. This report must not be overwritten by template regeneration after tests begin.

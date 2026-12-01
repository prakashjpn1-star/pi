# Product and software requirements

Model a fictional workshop allocation and see the difference between a feasible answer, a completed proof and an unfinished search. ConstraintHarbor combines reversible domains, sound propagation and deterministic search with inspectable explanations.

## Outcome and scope

Build a finite domain constraint solver and a visual explanation workbench. A user models a fictional allocation or timetable problem, watches domain propagation, inspects search choices and understands why a model has no solution. Correctness means every reported solution satisfies the original model and every infeasibility claim follows exhaustive search or a valid proof.

The solver finds assignments that satisfy combinations of constraints. A complete workflow imports a model, validates it, solves under a deterministic node budget, inspects a result or conflict explanation, changes one constraint and reruns.

Implement a model parser, constraint validator, propagation queue, reversible domain store, depth-first search, branch-and-bound optimizer, conflict reducer, independent verifier and browser workbench. Required constraints are equality, inequality, all-different, integer linear <=, >= and =, and an allowed-tuples table. All-different must include matching-based feasibility checks, with a documented filtering strength.

Required examples are a fictional workshop allocation, a small Sudoku and a job-to-machine assignment. No external solver supplies the core. Exclude continuous variables, probabilistic models, learning heuristics, AI/ML, distributed search and real personal schedules.

## Functional requirements

| ID | Required behaviour |
| --- | --- |
| CH01 | Propagate to a fixed point after each assignment. Each domain removal records its variable, removed value, constraint ID and current decision level. |
| CH02 | Use a reversible trail so backtracking restores domains, propagator state and objective bounds exactly. Sibling branches cannot inherit removals from an abandoned branch. |
| CH03 | Equality and table constraints remove unsupported values. Linear constraints perform sound bounds filtering. Stronger filtering is allowed only with independent soundness checks. |
| CH04 | For all-different, build the variable/value bipartite graph and detect absence of a full matching. A Hall conflict can prove infeasibility even when no two domains are singleton-equal. |
| CH05 | Search returns a satisfying assignment only after an independent full evaluation of every original constraint. A verification failure is an engine error. |
| CH06 | Branch-and-bound maintains an incumbent and a sound optimistic objective bound. Equal objective branches may be pruned only if the output contract does not promise enumeration of all optima. |
| CH07 | Cancellation and node limits preserve the strongest proven result. Report LIMIT with an incumbent when search is incomplete; UNSAT is forbidden after an incomplete search. |
| CH08 | For an UNSAT model, offer a deletion-based irreducible conflict subset. Each constraint removal is checked by a complete solve. If conflict reduction hits its own limit, return PARTIAL_CONFLICT without claiming irreducibility. |
| CH09 | Verify all imported assignments without running search. Report every violated constraint in stable ID order and missing or out-of-domain variables. |
| CH10 | Persist bounded explanation traces and complete result manifests. Trace truncation must be declared and cannot truncate the actual search or change its outcome. |

## Quality and workload

Limit the baseline to 100 variables, 100 values per domain and 1,000 constraints. Include one 40-job assignment and one timetable with 30 fictional activities. Target complete solutions for ten fixed feasible models within 30 seconds each; publish their exact sizes and optima. Harder cases may return LIMIT under a 100,000-node budget. Limit explanation storage to 50 MiB by default.

Milestones are model and exhaustive oracle; reversible domains; propagators and matching; deterministic search; objective bounds; irreducible conflict reduction; trace workbench and evidence. The first slice validates a tiny model and independently checks a supplied assignment. Completion requires all CH checks, including proof-status discipline.

The [shared contracts](../../shared/engineering-contracts.md) add offline operation, bounded resources, artifact versioning and honest evidence. Numbers above are proposed pass bars, not measured results.
